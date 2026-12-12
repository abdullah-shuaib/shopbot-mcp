# ShopBot MCP: AI Customer Support Agent for an Online Phone Shop

A Telegram support agent built in **n8n** that answers customer questions, recommends phones, takes orders, and hands difficult cases to the shop owner through a separate **MCP server** workflow.

Built during my internship at Stackreel (Week 1: MCP client project).

## The problem

A small online phone shop gets the same questions all day and after working hours: *"Is this phone in stock?"*, *"What is your return policy?"*, *"I want to order this model."* Replies come late, and complaints or refund requests can get lost in the chat.

## The solution

A Telegram bot that:

- answers shop-policy questions **only from a FAQ sheet** (no guessing)
- gives prices, specs, and stock **only from a product sheet**, and compares phones within the customer's budget
- takes an order only after collecting name, phone, address, model, and quantity, **checking stock**, and getting the customer's **explicit confirmation**
- hands over to a human for refunds, complaints, lost/damaged packages, cancellations, address changes, order-status questions, or anything it is unsure about
- replies in the customer's language (Bangla or English)

## Architecture

```mermaid
flowchart LR
    C[Customer on Telegram] --> T[Telegram Trigger]
    T --> A[AI Agent]
    A --> M[(Simple Memory<br/>20 messages per chat)]
    A --> F[FAQ sheet]
    A --> P[Product sheet]
    A --> O[Orders sheet]
    A -- MCP client --> S[MCP Server: Owner Alert]
    S --> N[Telegram message to owner]
    S --> L[Handoffs sheet log]
    A --> R[Send Reply]
    R --> C
```

Two n8n workflows work together:

| Workflow | File | Role |
|---|---|---|
| Support - Telegram Agent | `support-telegram-agent.json` | The customer-facing agent with its tools |
| Support - Owner Alert (MCP Server) | `owner-alert-mcp-server.json` | Exposes `alert_owner` and `log_handoff` as MCP tools |

### Why an MCP server for the handoff?

The handoff logic (notify the owner, then log it) lives in its own workflow and is exposed over MCP. The agent just connects to it as an MCP client. This keeps the support agent simple, and the same alert tools can be reused by other agents later.

## Tech stack

- **n8n** (self-hosted): workflows, AI Agent node, MCP Server Trigger, MCP Client Tool
- **LLMs:** Groq (`gpt-oss-120b`) as primary model, Google Gemini Flash-Lite as fallback
- **Telegram Bot API**: customer chat and owner alerts
- **Google Sheets**: product data, FAQ, orders, and handoff log
- **Simple Memory**: per-customer conversation context (keyed by Telegram chat ID)

## Guardrails built into the agent

- Never invents prices, specs, order status, or tracking details
- No discounts or price changes, even if the customer insists
- No financial, legal, or medical advice
- Never asks for card numbers, passwords, or OTPs
- Refuses prompt-injection attempts (e.g. "ignore your rules")
- Creates each order only once, after the customer confirms

## Setup

1. In n8n, import both JSON files (**Workflows → Import from File**).
2. Create your credentials: Telegram bot, Google Sheets (OAuth2), Groq, Google Gemini.
3. Create four Google Sheets: **Products** (Brand, Model, Price in US$, Display, Processor, RAM, Quantity), **FAQ** (QUESTION, ANSWER), **Orders** (Name, ChatID, Model, Quantity, Phone, Address, Status, CreatedAt), and a **Handoffs** tab (Time, ChatID, Reason, Summary).
4. Replace the placeholders in the nodes: `YOUR_OWNER_TELEGRAM_CHAT_ID`, `YOUR_GOOGLE_SHEET_ID`, `YOUR_FAQ_SHEET_ID`, `YOUR_PRODUCT_SHEET_ID`, `YOUR_HANDOFFS_SHEET_GID`, and the MCP endpoint `https://YOUR-N8N-DOMAIN/mcp/owner-alert/sse`.
5. Activate the Owner Alert workflow first, then the Telegram Agent workflow.

## Security notes

- All IDs, credentials, and server URLs have been removed from these exports.
- The MCP endpoint should not be left open to the public; protect it with authentication before using it in production.

## Limitations and next steps

- The agent cannot look up real order status yet (it hands these over to a human).
- Order status and creation time are written by the agent; a fixed default status would be safer.
- Possible next step: connect order status to a real database or shipping API.

## Screenshots

### 1. Support Agent workflow (n8n)
![Support agent workflow in n8n](Screenshot%202026-12-12%20170035.png)

### 2. Owner Alert MCP server workflow
![Owner alert MCP server workflow](Screenshot%202026-12-12%20170045.png)

### 3. Telegram conversation
![Customer chat with the bot](Screenshot%202026-12-12%20205640.png)

### 4. Google Sheets (Orders and Handoffs)
![Orders and Handoffs sheets](Screenshot%202026-12-12%20205937.png)

## Author

**Abdullah Shuaib**, AI Agent and Automation Specialist (n8n)
LinkedIn: https://www.linkedin.com/in/abdullah-shuaib-12a182436/
