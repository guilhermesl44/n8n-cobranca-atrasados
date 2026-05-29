# ⚠️ Sistema de Cobrança Automática de Boletos Atrasados

<div align="center">

![N8N](https://img.shields.io/badge/N8N-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Banco Inter](https://img.shields.io/badge/Banco_Inter-FF6600?style=for-the-badge&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?style=for-the-badge&logo=google-sheets&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)

**Categoria:** Financeiro · **Complexidade:** ⭐⭐⭐⭐ · **Status:** ✅ Em Produção

</div>

---

> ⚠️ **Confidencialidade:** O arquivo JSON do workflow não está disponível publicamente por questões de propriedade intelectual.

---

## 📝 Visão Geral

Criei este workflow para fazer o acompanhamento ativo de boletos em atraso. Ele roda diariamente, identifica todos os boletos com status "ATRASADO", busca o PDF atualizado e envia automaticamente um email de lembrete personalizado para cada cliente com pendência.

O diferencial é que o email não é genérico — ele busca o nome do responsável financeiro na planilha de clientes e envia uma mensagem profissional e empática, com o boleto atualizado em anexo.

## 📊 Resultados & Impacto

| Métrica | Resultado |
|---------|-----------|
| Execução | Diária, automática às 08:10 |
| Follow-up manual de inadimplência | Eliminado |
| Boletos sem acompanhamento | 0 — todo atraso é detectado e notificado |
| Personalização do email | Nome do responsável financeiro + 2ª via anexada |
| Cobertura de busca | 90 dias anteriores + 30 dias futuros |

---

## 🎯 Por Que Criei Esta Automação

**O problema:**
- Boletos vencem e ficam em aberto sem acompanhamento
- Enviar lembretes manualmente consome muito tempo
- Buscar e enviar 2ª via manualmente é trabalhoso
- Perda de receita por falta de follow-up

**A solução:**
Um sistema que identifica automaticamente boletos atrasados, busca o responsável financeiro, gera a 2ª via atualizada e envia email profissional — tudo sem intervenção manual.

## 🏗️ Como Funciona

### Fluxo do Processo

```
1. Schedule Trigger (08:10 AM diariamente)
   ↓
2. Define período de busca (90 dias atrás até 30 dias à frente)
   ↓
3. Autentica no Banco Inter (OAuth2)
   ↓
4. Busca lista de cobranças (paginada)
   ↓
5. Para cada cobrança:
   ├─ Filtra apenas status "ATRASADO"
   ├─ Busca detalhes completos
   └─ Se atrasado, continua processamento
   ↓
6. Loop por cobrança atrasada:
   ├─ Formata dados (datas, valores)
   ├─ Busca responsável financeiro no Google Sheets
   ├─ Busca PDF atualizado do boleto
   ├─ Converte Base64 → arquivo binário
   ├─ Envia email personalizado com PDF anexo
   └─ Aguarda e processa próxima
   ↓
7. Verifica se há mais páginas:
   ├─ Se sim: aguarda 1 minuto e busca próxima
   └─ Se não: finaliza
```

### Diagrama Visual

![Fluxo de Cobrança](./Imagens/Atrasados.jpg)

## ⚙️ Componentes e Integrações

### Tecnologias Utilizadas:
- **N8N:** Plataforma de automação
- **Banco Inter API:** Listagem, detalhes e PDF de cobranças
- **Google Sheets:** Dados de clientes e responsáveis financeiros
- **Gmail:** Envio de emails com PDF anexo
- **Schedule:** Execução diária automática

### Nodes do Workflow:
- **Schedule Trigger:** Dispara às 08:10
- **Range vencimento:** Define período de busca
- **Request Token:** Autenticação OAuth2
- **Request Listar Cobranças:** Busca lista paginada
- **Split Out:** Separa cobranças individuais
- **IF:** Filtra apenas status ATRASADO
- **Request Recuperar Cobrança:** Busca detalhes completos
- **Edit Fields:** Formata datas e organiza dados
- **Get row(s) in sheet:** Busca responsável financeiro
- **Request PDF:** Busca PDF da 2ª via
- **Convert to File:** Converte Base64 para binário
- **Send a message:** Envia email com anexo
- **Wait:** Delay de 1 minuto entre páginas
- **IF (paginação):** Controla loop de páginas

## 🔧 Funcionalidades Principais

### 1. Filtro Inteligente de Atrasados

Diferente da sincronização que busca tudo, este workflow age apenas onde há problema:

```javascript
IF (situacao === "ATRASADO") → Processa
ELSE                         → Ignora
```

### 2. Busca de Responsável Financeiro

Antes de enviar, busca quem é o responsável no Google Sheets por matching de nome:

```json
{ "Responsável financeiro": "Maria Silva" }
```

Usado na saudação do email para personalizar o contato.

### 3. Geração de 2ª Via Atualizada

```
GET /cobranca/v3/cobrancas/{codigoSolicitacao}/pdf
```

Retorna PDF em Base64, convertido para arquivo binário e anexado ao email via `Convert to File`.

### 4. Email Profissional e Empático

Template HTML responsivo com tom educado mas firme:
- Saudação personalizada com nome do responsável
- Alerta visual sobre pendência
- Dados do boleto (cliente, valor, vencimento)
- Informação sobre 2ª via anexada
- Abertura para negociação: "entre em contato para que possamos encontrar uma solução juntos"

### 5. Paginação com Delay Anti-Rate-Limit

```
Página 0 → Filtra atrasados → Processa → Wait 1 min
  ↓
Página 1 → Filtra atrasados → Processa → Wait 1 min
  ↓
... até ultimaPagina = true
```

## 📊 Estrutura de Dados

### Google Sheets — Aba "Clientes"

| Coluna | Descrição |
|--------|-----------|
| nome | Nome do cliente (matching com a cobrança) |
| Responsável financeiro | Nome para personalizar o email |
| email | Email para envio |

### Dados da Cobrança Processados

```javascript
{
  Nome: "Empresa Cliente Ltda",
  Situação: "ATRASADO",
  Vencimento: "01/10/2025",
  Valor: 150.00,
  Email: "financeiro@cliente.com"
}
```

## 🛡️ Tratamento de Erros

- **Falha no envio:** registrado no log, não afeta os demais envios
- **Cliente não encontrado no Sheets:** email não é enviado, workflow continua
- **Falha ao buscar PDF:** pula o boleto, próxima execução tenta novamente

## 🏗️ Padrões de Arquitetura Aplicados

- **Conditional processing** — filtra antes de consumir recursos
- **Data enrichment** — une dados do banco (API) com dados do cliente (Sheets)
- **Binary data handling** — converte PDF em Base64 para anexo de email
- **Paginated loop** — processa volumes ilimitados de cobranças

## 🤝 Complementaridade com o Ecossistema Financeiro

Este workflow faz parte de um conjunto integrado:

| Workflow | Função |
|----------|--------|
| **Emissão de Boletos** | Gera e envia boletos no vencimento programado |
| **Cobrança de Atrasados** | Follow-up diário de inadimplentes com 2ª via |
| **Sincronização** | Mantém planilha master atualizada para dashboards |

## 🚀 Como Usar

1. Configure credenciais (Banco Inter, Google Sheets OAuth2, Gmail)
2. Garanta coluna "Responsável financeiro" preenchida na aba "Clientes"
3. Personalize o template de email se necessário
4. Ative o schedule — executa automaticamente às 08:10

---

**Criado em:** 2025 · **Frequência:** Diária (08:10) · **Status:** ✅ Em produção
