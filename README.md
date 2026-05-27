# ⚙️ Automação UneCont — Desativação Mensal de Clientes

![n8n](https://img.shields.io/badge/n8n-Self--Hosted-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?style=for-the-badge&logo=google-sheets&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Status](https://img.shields.io/badge/Status-Produção-brightgreen?style=for-the-badge)

## 🖥️ Workflow
![Workflow n8n](Captura%20de%20tela%202026-05-27%20153537.png)

> Workflow n8n que automatiza a desativação de clientes no sistema UneCont, cruzando dados de uma planilha Google Sheets com o sistema web — sem API oficial, simulando navegação autenticada.

---

## 📋 Sobre o Projeto

A **TCT Contabilidade** gerencia milhares de clientes no sistema **UneCont**. Clientes encerrados precisavam ser desativados manualmente — processo lento, sujeito a esquecimentos e sem histórico.

Esta automação roda todo mês no dia 25 às 08h e:

- Lê a aba **Desativadas** da planilha de clientes (3575+ registros)
- Cruza com um **histórico inteligente** para não reprocessar o que já foi tratado
- Analisa a **data de saída** de cada cliente (Coluna Z)
- Busca cada CNPJ no UneCont via HTTP Request
- **Desativa automaticamente** as empresas encontradas
- Grava um **log completo** no Google Sheets

---

## 🏗️ Arquitetura do Workflow

```
[Cron - Dia 25 às 08h]
        ↓
[BLOCO 1 — AUTENTICAÇÃO]
  GET Login → Extrai CSRF → POST Login → Extrai Cookie → GET Empresas → Extrai CSRF Final
        ↓
[BLOCO 2 — LEITURA DE DADOS]
  Lê Aba Desativadas (Google Sheets)
  Lê Logs Históricos (Google Sheets) → Monta Dicionário de CNPJs em memória
        ↓
[BLOCO 3 — FILTRO INTELIGENTE]
  Remove Já Processados (DESATIVADO / NÃO ENCONTRADO)
  Analisa Prazo Coluna Z → Decide: DESATIVAR ou AGUARDAR
        ↓
[BLOCO 4 — PROCESSAMENTO]
  Delay 1s → Busca CNPJ na UneCont → Encontrado?
  ├── SIM → Desativa Empresa → Log DESATIVADO
  └── NÃO → Log NÃO ENCONTRADO
  (AGUARDAR) → Log AGUARDANDO PRAZO
```

---

## 🧠 Destaques Técnicos

### Autenticação sem API oficial
O UneCont não possui API pública. O workflow simula um navegador humano:
1. Faz GET na página de login para capturar o `__RequestVerificationToken` (CSRF)
2. Envia POST com credenciais e extrai o cookie de sessão
3. Acessa a página de Empresas para obter um novo CSRF válido para as operações

### Sistema de Memória Anti-reprocessamento
A cada execução, o workflow carrega o histórico completo de logs e constrói um dicionário JavaScript em memória:

```javascript
// Dicionário montado a partir dos logs históricos
const cnpjProcessados = {
  "21.658.434/0001-53": "NÃO ENCONTRADO",
  "10.702.423/0001-07": "DESATIVADO",
  // ...
}

// CNPJs com DESATIVADO ou NÃO ENCONTRADO são pulados automaticamente
if (resultadoAnterior === 'DESATIVADO') return false;
if (resultadoAnterior === 'NÃO ENCONTRADO') return false;
```

**Resultado prático:** Na primeira execução processou 3575 clientes em ~3 minutos. Nas seguintes, processa apenas os novos e os que estavam aguardando prazo.

### Lógica da Coluna Z (Situação Especial)

| Conteúdo | Ação | Motivo |
|---|---|---|
| Texto (SUMIU, MORREU, etc.) | DESATIVAR | Desativação imediata |
| Vazio | DESATIVAR | Sem prazo definido |
| Data com > 30 dias restantes | AGUARDAR | Reprocessado no próximo mês |
| Data com ≤ 30 dias ou já vencida | DESATIVAR | Prazo atingido |

### Tratamento de Erros em Produção
- **Timeout UneCont:** Retry automático (3x com 1s de intervalo) + `On Error: Continue` — workflow não para
- **Rate limit Google Sheets (429):** `Execute Once` no node de leitura de logs — evita múltiplas chamadas
- **CNPJ não encontrado:** Gravado no log — ignorado nas execuções futuras

---

## 📊 Resultado da Primeira Execução Real

| Métrica | Valor |
|---|---|
| Total de clientes na lista | 3.575 |
| Clientes processados | 3.575 |
| Desativados na UneCont | 28 |
| Não encontrados na UneCont | 3.513 |
| Aguardando prazo | 34 |
| Tempo de execução | ~3 minutos |

---

## 🗂️ Estrutura do Repositório

```
/
├── workflow/
│   └── unecont-desativacao-mensal.json   # Workflow exportado do n8n
├── docs/
│   └── Documentacao_Automacao_UneCont_v1.docx  # Documentação técnica completa
└── README.md
```

---

## ⚙️ Como Configurar

### Pré-requisitos
- n8n Self-Hosted (v2.13.2+)
- Conta Google com acesso às planilhas
- Acesso ao sistema UneCont

### Passo a passo

**1. Importe o workflow no n8n**
```
Menu → Import from file → selecione unecont-desativacao-mensal.json
```

**2. Configure as credenciais**

| Credencial | Tipo | Uso |
|---|---|---|
| `Google Sheets - [seu nome]` | OAuth2 Google | Leitura e escrita nas planilhas |
| `UneCont Login` | Custom Auth | Usuário e senha do UneCont |

**3. Ajuste as planilhas**

No node **"Lê Aba Desativadas"**, aponte para sua planilha com as colunas:
- Coluna C: `RAZÃO SOCIAL`
- Coluna D: `CNPJ`
- Coluna Z: `SITUAÇÃO ESPECIAL` (texto ou data)

No node **"Lê Logs Históricos"**, aponte para sua planilha de logs com as colunas:
`Data/Hora | Linha Planilha | Cliente | CNPJ | Situação Especial | Ação Decidida | Encontrado na UneCont? | Resultado Final | Mensagem/Erro`

**4. Publique o workflow**
```
Clique em Publish no canto superior direito do n8n
```

---

## 🔒 Segurança

> ⚠️ **Importante:** O arquivo JSON exportado do n8n **não contém credenciais**. Usuário, senha e tokens são gerenciados pelo sistema de credenciais do n8n e nunca ficam expostos no workflow.

Nunca versione:
- Usuários e senhas
- Cookies ou tokens de sessão
- IDs de planilhas com dados reais de clientes

---

## 📈 Nodes do Workflow

| Node | Tipo | Função |
|---|---|---|
| Cron - Todo dia 25 às 08h | Schedule Trigger | Disparo automático mensal |
| Auth - GET Login UneCont | HTTP Request | Captura CSRF inicial |
| Auth - Extrai CSRF Token | Code JS | Parse do HTML de login |
| Auth - POST Login UneCont | HTTP Request | Autenticação com credenciais |
| Auth - Extrai Cookie | Code JS | Extração do cookie de sessão |
| Auth - GET Página Empresas | HTTP Request | Acesso à área de empresas |
| Auth - Extrai CSRF + Cookie Final | Code JS | Consolida tokens para uso |
| Lê Aba Desativadas | Google Sheets | Lê lista de clientes |
| Lê Logs Históricos | Google Sheets | Carrega histórico de execuções |
| Memória - Monta Dicionário de CNPJs | Code JS | Cria dicionário anti-reprocessamento |
| Filtro - Remove Já Processados | Code JS | Filtra e mapeia clientes |
| Lógica - Analisa Prazo Coluna Z | Code JS | Decide DESATIVAR ou AGUARDAR |
| Decisão - DESATIVAR ou AGUARDAR | IF | Bifurca o fluxo |
| Delay - 1s entre requisições | Wait | Evita sobrecarga na UneCont |
| UneCont - Busca CNPJ | HTTP Request | Consulta empresa por CNPJ |
| Decisão - Encontrado na UneCont? | IF | Verifica se empresa existe |
| UneCont - Desativa Empresa | HTTP Request | Executa a desativação |
| Log - Grava DESATIVADO | Google Sheets | Registra resultado |
| Log - Grava NÃO ENCONTRADO | Google Sheets | Registra resultado |
| Log - Grava AGUARDANDO | Google Sheets | Registra resultado |

---

## 🛠️ Tecnologias

- **[n8n](https://n8n.io/)** — Plataforma de automação self-hosted
- **JavaScript** — Lógica de negócio nos Code nodes
- **Google Sheets API** — Leitura e escrita de dados
- **HTTP Requests** — Integração com UneCont via simulação de navegador

---

## 👨‍💻 Autor

**Eduardo Garcia Ribeiro**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/eduardo-garcia-ribeiro)

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

<p align="center">Desenvolvido com 💙 por Eduardo Garcia Ribeiro</p>
