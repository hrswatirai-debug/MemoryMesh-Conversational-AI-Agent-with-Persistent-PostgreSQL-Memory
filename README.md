# 🧠 MemoryMesh — Conversational AI Agent with Persistent PostgreSQL Memory

> A production-ready, agentic AI chatbot built on **n8n**, **PostgreSQL**, and **GPT-4o-mini** — featuring persistent multi-session memory, structured conversation logging, and webhook-based API access.

---

## 📌 Overview

**MemoryMesh** is an enterprise-grade conversational AI agent workflow that remembers every conversation across sessions. Unlike stateless chatbots, MemoryMesh persists full conversation history in PostgreSQL — enabling context-aware, intelligent multi-turn dialogue at scale.

Built as part of the **Black Elephant AI Learning Ecosystem**, this project demonstrates applied agentic AI design using industry-standard tools.

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    MemoryMesh Workflow                   │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Webhook/Chat ──► Session Manager ──► AI Agent          │
│                                           │   │         │
│                                     OpenAI  Postgres    │
│                                     GPT-4o  Chat        │
│                                     mini    Memory      │
│                                           │             │
│                                    Upsert Conversation  │
│                                    (chat_sessions)      │
│                                           │             │
│                                    Chat — Send Message   │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Node Breakdown

| Node | Type | Purpose |
|------|------|---------|
|  **Chat Trigger** | Chat UI | Hosts a publicly accessible chat interface; also accepts messages via HTTP POST to the webhook URL |
| **Session Manager** | Code (JS) | Generates or reuses session IDs per conversation |
| **AI Agent** | LangChain Agent | Processes messages using GPT-4o-mini with memory |
| **OpenAI Chat Model** | LLM | GPT-4o-mini as the language model backbone |
| **Postgres Chat Memory** | Memory | Rolling 20-turn context window via `n8n_chat_history` |
| **Upsert Conversation** | Postgres | Stores full structured conversation in `chat_sessions` |
| **Chat (Send Message)** | Chat Response | Sends the AI Agent's response back to the chat UI and webhook caller |

---

## 🗄️ Database Schema

### `n8n_chat_history`
Used by n8n's native Postgres memory node for rolling context window.

```sql
CREATE TABLE IF NOT EXISTS n8n_chat_history (
  id SERIAL PRIMARY KEY,
  session_id VARCHAR NOT NULL,
  message JSONB NOT NULL DEFAULT '[]',
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_session_id ON n8n_chat_history(session_id);
```

### `chat_sessions`
Stores complete structured conversation history per session.

```sql
CREATE TABLE IF NOT EXISTS chat_sessions (
    id SERIAL PRIMARY KEY,
    session_id VARCHAR UNIQUE NOT NULL,
    conversation JSONB NOT NULL DEFAULT '[]',
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

---

## 🚀 Quick Start

### Prerequisites

| Tool | Version | Notes |
|------|---------|-------|
| n8n | 2.14+ | Self-hosted |
| PostgreSQL | 17 / 18 | EDB or Homebrew |
| OpenAI API Key | — | GPT-4o-mini access required |
| Node.js | 18+ | Required by n8n |

---

### Step 1 — PostgreSQL Setup

#### Configure `pg_hba.conf`
Add the following lines to allow external connections:

```
host    all    all    0.0.0.0/0    md5
host    all    all    ::0/0        md5
```

Reload PostgreSQL:
```bash
# macOS (EDB)
sudo -u postgres /Library/PostgreSQL/18/bin/pg_ctl reload -D /Library/PostgreSQL/18/data

# Linux
sudo systemctl reload postgresql
```

#### Create the Database
```sql
CREATE DATABASE "Chatbot-n8n";
```

#### Create Tables
Connect to your database and run the SQL from the [Database Schema](#️-database-schema) section above.

---

### Step 2 — n8n Setup

#### Install n8n
```bash
npm install -g n8n
n8n start
```

Open n8n at `http://localhost:5678`

#### Create Postgres Credential
In n8n → Credentials → New:

| Field | Value |
|-------|-------|
| Host | Your machine's local IP (e.g. `192.168.x.x`) |
| Database | `Chatbot-n8n' |
| User | `postgres` |
| Password | Postgres password |
| Port | `5432` |
| SSL | Disable |

> ⚠️ Use your **actual LAN IP address**, not `localhost` — n8n requires it for reliable local Postgres connectivity.

#### Create OpenAI Credential
In n8n → Credentials → New → OpenAI:
- Paste your OpenAI API key

---

### Step 3 — Build the Workflow

Create a new workflow and add the following nodes in order:

1. **Chat Trigger** — Enable "Make Chat Publicly Available", set Response Mode to "Using Response Nodes"
2. **Code Node** (Session Manager) — Paste the session management script below
3. **AI Agent** — Set system message to `"You are a helpful assistant."`
4. **OpenAI Chat Model** (sub-node) — Select `gpt-4o-mini`
5. **Postgres Chat Memory** (sub-node) — Set Session ID to "Define below", Key: `={{ $('Session Manager').item.json.sessionId }}`, Table: `n8n_chat_history`, Context Window: `20`
6. **Postgres Node** (Upsert Conversation) — Operation: Execute Query, paste the upsert SQL
7.  **Chat (Send Message)** — Set Message to `={{ $('AI Agent').item.json.output }}`

#### Session Manager Code
```javascript
const body = $('When chat message received').item.json;
const incoming = body.sessionId || '';
const message = (body.chatInput || '').trim();

function generateSessionId() {
  const random = Math.random().toString(36).slice(2, 8);
  return `session_${Date.now()}_${random}`;
}

let sessionId;
if (message === '__new_session__' || !incoming) {
  sessionId = generateSessionId();
} else {
  sessionId = incoming;
}

return [{ json: { sessionId, chatInput: message } }];
```

#### Chat Node — Message Expression
```Message
{{ $('AI Agent').item.json.output }}
```

---

### Step 4 — Activate & Test

1. Click **Publish** in n8n to activate the workflow
2. Open **Thunder Client** (VSCode) or **Postman**
3. Send a POST request:

**URL:**
```
http://localhost:5678/webhook/chatbot
```

**Body:**
```json
{
  "chatInput": "Hello! What can you help me with?"
}
```

**Expected Response:**
```json
{
  "sessionId": "session_1775326386143_8upwti",
  "response": "Hello! How can I assist you today?"
}
```

#### Continue an existing session:
```json
{
  "chatInput": "What did I just ask you?",
  "sessionId": "session_1775326386143_8upwti"
}
```

#### Start a new session:
```json
{
  "chatInput": "__new_session__"
}
```

---

## 🔍 Verify Data in PostgreSQL

```sql
-- Check rolling memory
SELECT * FROM n8n_chat_history ORDER BY created_at DESC;

-- Check full conversation logs
SELECT session_id, conversation, created_at 
FROM chat_sessions 
ORDER BY created_at DESC;
```

---

## 📁 Project Structure

```
memorymesh/
├── README.md
├── workflow/
│   └── MemoryMesh_n8n_workflow.json     # Exportable n8n workflow
├── sql/
│   ├── create_tables.sql                # Table creation scripts
│   └── sample_queries.sql               # Useful diagnostic queries
└── docs/
    └── architecture.png                 # Architecture diagram
```

---

## ⚙️ Configuration Reference

| Parameter | Default | Description |
|-----------|---------|-------------|
| `contextWindowLength` | 20 | Number of past turns fed to the model |
| `model` | `gpt-4o-mini` | OpenAI model used |
| `systemMessage` | `"You are a helpful assistant."` | Agent persona |
| `sessionIdType` | `Define below` | Session ID source |

---

## 🛡️ Production Considerations

- **Authentication** — Enable n8n webhook authentication for production deployments
- **Rate Limiting** — Add rate limiting middleware if exposing publicly
- **SSL** — Enable SSL on your PostgreSQL connection in production
- **Environment Variables** — Store API keys and DB credentials as n8n environment variables, never hardcoded
- **Backup** — Schedule regular PostgreSQL backups for conversation history

---

## 🧩 Tech Stack

| Layer | Technology |
|-------|------------|
| Workflow Orchestration | [n8n](https://n8n.io) |
| Language Model | OpenAI GPT-4o-mini |
| Memory & Storage | PostgreSQL 18 |
| Agent Framework | LangChain (via n8n) |
| API Interface | n8n Webhook |
| Testing | Thunder Client / Postman |

---

## 🗺️ Roadmap

- [ ] Add RBAC (Role-Based Access Control) per session
- [ ] Integrate Pinecone for vector-based long-term memory
- [ ] Add Telegram / WhatsApp channel support
- [ ] Build a React frontend chat UI
- [ ] Add conversation summarization for older sessions
- [ ] Export conversation history as PDF reports

---

## 👩‍💻 Author

**Swati Rai**
AI Entrepreneur & Applied AI Consultant
🌐 [Black Elephant AI](https://github.com/swati-rai) | Kuwait

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgements

- [n8n.io](https://n8n.io) — for the powerful workflow automation platform
- [OpenAI](https://openai.com) — for GPT-4o-mini
- [BE-Mentors/ Industry Experts] — for the original workflow inspiration

---

*Built with ❤️ as part of the Black Elephant AI Learning Ecosystem*
