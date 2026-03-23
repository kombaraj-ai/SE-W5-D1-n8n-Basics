# Week 5 -> Day 1 -> n8n Basics
---

### Automation, AI Automation, and n8n Mastery

---

## Table of Contents

1. [Automation vs AI Automation](#1-automation-vs-ai-automation)
2. [Types of Automation](#2-types-of-automation)
   - [A) ETL – Extract, Transform, Load](#a-extract-transform-load-etl)
   - [B) UI Automation – PyAutoGUI](#b-ui-automation-python-pyautogui)
   - [C) API Automation – FastAPI](#c-api-automation-python-fastapi)
3. [n8n – What & Why?](#3-n8n--what--why)
4. [n8n vs Make vs Zapier](#4-n8n-vs-make-vs-zapier)
5. [n8n Installation Setup Types](#5-n8n-installation-setup-types)
   - [A) Local Installation](#a-local-installation-node--npm--docker)
   - [B) Self-hosted on VPS](#b-self-hosted-vps)
   - [C) n8n Cloud](#c-n8n-cloud-managed-service)
6. [Keyboard Shortcuts in n8n](#6-keyboard-shortcuts-in-n8n)
7. [n8n UI Walkthrough](#7-n8n-ui-walkthrough)

---

## 1. Automation vs AI Automation

### 🔁 Traditional Automation

Traditional automation means **replacing repetitive, rule-based human tasks with software** that follows fixed, pre-defined logic.

**Key characteristics:**
- Follows explicit `IF → THEN` rules
- No decision-making beyond pre-coded conditions
- Deterministic — same input always gives the same output
- Examples: Scheduled reports, form submissions, file transfers, database sync

**Example scenario:**
> Every day at 9 AM → Fetch sales data from MySQL → Send it as an email report → Done.

This is pure logic. No intelligence. No judgment.

---

### 🧠 AI Automation

AI Automation goes beyond fixed rules. It uses **machine learning models, LLMs (Large Language Models), or AI APIs** to handle ambiguity, understand natural language, make decisions, and adapt.

**Key characteristics:**
- Handles unstructured data (text, images, audio)
- Makes probabilistic decisions (not just IF/THEN)
- Can understand intent, sentiment, or context
- Examples: AI email triage, document summarisation, chatbots, smart routing

**Example scenario:**
> Customer sends an email → AI reads and classifies it as "Refund Request" → Extracts order ID → Updates CRM → Sends personalised reply — all without human intervention.

---

### ⚖️ Side-by-Side Comparison

| Feature | Traditional Automation | AI Automation |
|---|---|---|
| Logic | Rule-based (IF/THEN) | Model-based (probabilistic) |
| Input type | Structured data | Structured + Unstructured |
| Adaptability | Fixed | Learns / Adapts |
| Decision making | Binary | Contextual |
| Examples | Cron jobs, ETL pipelines | LLM agents, Vision AI |
| Tools | n8n, Zapier, scripts | n8n + OpenAI, LangChain |

> **Bottom line:** Traditional Automation = predictability. AI Automation = flexibility + intelligence. n8n supports **both**, and even lets you combine them in the same workflow.

---

## 2. Types of Automation

---

### A) Extract, Transform, Load (ETL)

ETL is the backbone of **data engineering and business intelligence**. It moves data from one or more sources, reshapes it, and loads it into a destination system.

```
[Source Systems]  →  EXTRACT  →  TRANSFORM  →  LOAD  →  [Destination]
   (APIs, DBs,                   (Clean, filter,          (Data warehouse,
    Files, CRMs)                  join, enrich)             DB, dashboard)
```

#### Step-by-Step ETL Breakdown

**Step 1 — EXTRACT**
Pull data from the source:
- REST APIs (HTTP GET requests)
- Databases (SQL queries via MySQL, PostgreSQL)
- Files (CSV, JSON, XML)
- Cloud apps (Google Sheets, Salesforce, HubSpot)

**Step 2 — TRANSFORM**
Clean and reshape the data:
- Remove null/duplicate values
- Rename columns
- Convert data types (string → date)
- Enrich data (merge from multiple sources)
- Apply business logic (calculate totals, categorise)

**Step 3 — LOAD**
Push transformed data to the destination:
- Data warehouse (BigQuery, Snowflake, Redshift)
- Another database
- A dashboard tool (Metabase, Grafana)
- Another API or service

#### ETL in n8n

n8n natively supports ETL workflows without writing code:

```
[HTTP Request Node]  →  [Function/Code Node]  →  [MySQL/Postgres Node]
     (Extract)              (Transform)                  (Load)
```

You can use the **Code node** in n8n to run JavaScript transformations between nodes — making complex ETL pipelines fully visual.

---

### B) UI Automation (Python PyAutoGUI)

UI Automation (also called RPA — Robotic Process Automation) **controls the mouse and keyboard** to interact with applications exactly as a human would. It is used when an app has no API.

#### When to use UI Automation
- Legacy desktop software (no API available)
- Web scraping without an API
- Automating desktop apps (Excel, Tally, SAP GUI)
- Filling forms on websites that block API access

#### PyAutoGUI — Python Library

PyAutoGUI lets Python scripts control the mouse, keyboard, and screen.

**Installation:**
```bash
pip install pyautogui pillow
```

#### Step-by-Step: A basic UI Automation example

**Goal:** Open Notepad, type text, save the file.

```python
import pyautogui
import time

# Step 1: Open the Run dialog (Windows)
pyautogui.hotkey('win', 'r')
time.sleep(0.5)

# Step 2: Type 'notepad' and press Enter
pyautogui.write('notepad', interval=0.05)
pyautogui.press('enter')
time.sleep(1)

# Step 3: Type the desired content
pyautogui.write('Hello from PyAutoGUI automation!', interval=0.03)

# Step 4: Save the file with Ctrl+S
pyautogui.hotkey('ctrl', 's')
time.sleep(1)

# Step 5: Type file name in the Save dialog
pyautogui.write('my_automated_file.txt', interval=0.05)
pyautogui.press('enter')

print("UI Automation complete!")
```

#### Common PyAutoGUI Functions

| Function | Purpose |
|---|---|
| `pyautogui.click(x, y)` | Click at screen coordinates |
| `pyautogui.write('text')` | Type text |
| `pyautogui.hotkey('ctrl','c')` | Press key combination |
| `pyautogui.screenshot()` | Take a screenshot |
| `pyautogui.locateOnScreen('img.png')` | Find image on screen |
| `pyautogui.moveTo(x, y, duration=1)` | Move mouse smoothly |
| `pyautogui.scroll(-3)` | Scroll down |

#### Limitations of UI Automation
- Fragile — breaks if the UI layout changes
- Slow compared to API automation
- Requires the display to be active (not headless by default)
- Not ideal for high-volume tasks

> **n8n + UI Automation:** n8n can trigger Python scripts via the **Execute Command node**, enabling you to orchestrate UI bots from your n8n workflow.

---

### C) API Automation (Python FastAPI)

API Automation is the **most reliable and scalable** type. Instead of clicking through a UI, you directly communicate with a service using its API (Application Programming Interface) over HTTP.

#### Why FastAPI?

FastAPI is a modern Python web framework used to **build your own APIs** that can be called by n8n, Zapier, or any other system.

**Installation:**
```bash
pip install fastapi uvicorn
```

#### Step-by-Step: Build a simple automation API

**Goal:** Build an API endpoint that receives customer data and returns a formatted response.

**Step 1 — Create the FastAPI app (`main.py`):**

```python
from fastapi import FastAPI
from pydantic import BaseModel
from datetime import datetime

app = FastAPI(title="Automation API")

# Define the data model
class CustomerData(BaseModel):
    name: str
    email: str
    plan: str

# Step 2 — Create a POST endpoint
@app.post("/process-customer")
def process_customer(data: CustomerData):
    # Transform logic here
    welcome_message = f"Hello {data.name}, welcome to the {data.plan} plan!"
    timestamp = datetime.now().isoformat()
    
    return {
        "status": "success",
        "message": welcome_message,
        "email": data.email,
        "processed_at": timestamp
    }

# Step 3 — Health check endpoint
@app.get("/health")
def health_check():
    return {"status": "running"}
```

**Step 2 — Run the server:**

```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

**Step 3 — Test with curl:**

```bash
curl -X POST "http://localhost:8000/process-customer" \
  -H "Content-Type: application/json" \
  -d '{"name":"Arjun","email":"arjun@example.com","plan":"Pro"}'
```

**Step 4 — Call this from n8n:**

Use n8n's **HTTP Request node** to POST data to your FastAPI endpoint, then pass the response to the next node for further automation.

#### API Automation vs UI Automation

| Aspect | API Automation | UI Automation |
|---|---|---|
| Speed | Very fast | Slow |
| Reliability | High | Fragile |
| Requires display? | No | Yes |
| Scalability | High | Low |
| Setup complexity | Medium | Low |
| When to use | API available | No API available |

---

## 3. n8n – What & Why?

### What is n8n?

**n8n** (pronounced *"n-eight-n"* or *"nodemation"*) is an **open-source, node-based workflow automation platform**. It allows you to connect apps, APIs, databases, and AI models using a visual drag-and-drop interface — without needing to write code for most tasks.

> Official site: [https://n8n.io](https://n8n.io)

Think of it as the **automation engine** that sits in the middle of your tech stack — connecting everything together.

---

### Why n8n? Key Reasons

#### ✅ 1. Open Source & Self-Hostable

n8n's source code is publicly available on GitHub. You can:
- Host it on your own server (no vendor lock-in)
- Keep your sensitive data within your infrastructure
- Modify it to fit your exact needs
- Use it 100% free for self-hosted deployments

```
Your Data → Stays on YOUR server → Full control
```

#### ✅ 2. Drag & Drop Visual Builder

No coding required for most workflows. You:
1. Search for a node (e.g., Gmail, Slack, MySQL)
2. Drag it onto the canvas
3. Configure it with your credentials
4. Connect nodes with wires
5. Click **Execute** — done!

The visual canvas makes it easy to **understand what the workflow does at a glance**, unlike plain Python scripts.

#### ✅ 3. Cost Effective

| Scenario | Cost |
|---|---|
| Self-hosted (own server) | Free (pay only for server ~$5–10/month) |
| n8n Cloud Starter | ~$20/month |
| n8n Cloud Pro | ~$50/month |
| Zapier equivalent | $100–$500+/month |

For teams running hundreds of workflows, self-hosted n8n can save **thousands of dollars per year** compared to Zapier or Make.

#### ✅ 4. Flexible – Code When You Need It

n8n is **low-code, not no-code**. When the built-in nodes aren't enough:

- **Code Node** — Write JavaScript or Python directly inside a node
- **HTTP Request Node** — Call any REST API in the world
- **Execute Command Node** — Run shell scripts or CLI tools
- **Webhook Node** — Accept incoming HTTP calls from any service

This means you're never blocked — you can always drop into code when needed.

#### ✅ 5. 400+ Integrations Built-In

n8n ships with integrations for popular services out of the box:

| Category | Examples |
|---|---|
| Communication | Slack, Gmail, Telegram, WhatsApp |
| CRM | HubSpot, Salesforce, Pipedrive |
| Databases | MySQL, PostgreSQL, MongoDB, Redis |
| Storage | Google Drive, Dropbox, S3 |
| AI | OpenAI, Anthropic, Hugging Face |
| DevOps | GitHub, GitLab, Jira, Jenkins |
| Finance | Stripe, PayPal, QuickBooks |
| Marketing | Mailchimp, Airtable, Notion |

#### ✅ 6. AI-Native (n8n AI Agents)

n8n has first-class AI support:
- **AI Agent Node** — Build LLM-powered agents with tool use
- **LangChain integration** — Chain AI models and memory
- **Vector Store nodes** — Pinecone, Weaviate, Qdrant support
- **OpenAI / Anthropic / Gemini** nodes built-in

You can build complete **RAG (Retrieval Augmented Generation)** pipelines visually in n8n.

---

## 4. n8n vs Make vs Zapier

### Quick Comparison Table

| Feature | n8n | Make (Integromat) | Zapier |
|---|---|---|---|
| **Pricing model** | Free (self-hosted) | Usage-based | Task-based |
| **Open source** | ✅ Yes | ❌ No | ❌ No |
| **Self-hosting** | ✅ Yes | ❌ No | ❌ No |
| **Data privacy** | ✅ Full control | ⚠️ Cloud only | ⚠️ Cloud only |
| **Code support** | ✅ JS + Python | ⚠️ Limited | ❌ Minimal |
| **AI/LLM support** | ✅ Native AI Agents | ⚠️ Basic | ⚠️ Basic |
| **Visual builder** | ✅ Canvas-based | ✅ Canvas-based | ⚠️ Linear |
| **Error handling** | ✅ Advanced | ✅ Good | ⚠️ Basic |
| **Integrations** | 400+ | 1,000+ | 5,000+ |
| **Learning curve** | Medium | Medium | Easy |
| **Best for** | Developers, enterprises, AI | SMBs, visual flows | Simple automations |
| **Community** | Strong (GitHub) | Good | Good |

### When to Choose What?

- **Choose n8n** → When you need self-hosting, data privacy, AI agents, custom code, or cost efficiency at scale.
- **Choose Make** → When you need more third-party integrations and prefer a cloud-only solution.
- **Choose Zapier** → When you are non-technical and need very simple, quick automations without configuration overhead.

> **Rule of thumb:** If you're a developer or working with sensitive data — **n8n is the obvious choice**.

---

## 5. n8n Installation Setup Types

### Overview of Options

```
┌─────────────────────────────────────────────────────┐
│               n8n Deployment Options                │
├─────────────────┬─────────────────┬─────────────────┤
│  Local Install  │   Self-Hosted   │   n8n Cloud     │
│  (Dev/Testing)  │     (VPS)       │  (Managed SaaS) │
│                 │                 │                 │
│  npm / Docker   │ Ubuntu + nginx  │  n8n.io signup  │
│  localhost:5678 │ your-domain.com │ subdomain.n8n   │
└─────────────────┴─────────────────┴─────────────────┘
```

---

### A) Local Installation (Node / npm & Docker)

Best for: **Development, testing, and learning**

#### Option 1: Using npm (Node.js)

**Prerequisites:** Node.js 18+ installed

**Step 1 — Install n8n globally:**
```bash
npm install -g n8n
```

**Step 2 — Start n8n:**
```bash
n8n start
```

**Step 3 — Open in browser:**
```
http://localhost:5678
```

**Step 4 — (Optional) Set environment variables:**
```bash
# On Linux/Mac
export N8N_BASIC_AUTH_ACTIVE=true
export N8N_BASIC_AUTH_USER=admin
export N8N_BASIC_AUTH_PASSWORD=yourpassword
n8n start
```

> Data is stored in `~/.n8n` folder by default.

---

#### Option 2: Using Docker (Recommended for local)

Docker keeps n8n isolated and makes upgrades easy.

**Prerequisites:** Docker Desktop installed

**Step 1 — Pull and run n8n:**
```bash
docker run -d \
  --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

**Step 2 — Or use Docker Compose (recommended):**

Create a file named `docker-compose.yml`:
```yaml
version: "3"

services:
  n8n:
    image: docker.n8n.io/n8nio/n8n
    restart: always
    ports:
      - "5678:5678"
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=admin
      - N8N_BASIC_AUTH_PASSWORD=yourpassword
      - GENERIC_TIMEZONE=Asia/Kolkata
    volumes:
      - n8n_data:/home/node/.n8n

volumes:
  n8n_data:
```

**Step 3 — Start with Docker Compose:**
```bash
docker-compose up -d
```

**Step 4 — Open browser:**
```
http://localhost:5678
```

**Useful Docker commands:**
```bash
docker-compose down        # Stop n8n
docker-compose pull        # Pull latest image
docker-compose up -d       # Restart
docker logs n8n            # View logs
```

---

### B) Self-Hosted (VPS)

Best for: **Production use, teams, privacy-sensitive workflows**

**Recommended VPS providers:** DigitalOcean, Hetzner, AWS Lightsail, Linode

#### Step-by-Step VPS Setup (Ubuntu 22.04)

**Step 1 — Connect to your VPS:**
```bash
ssh root@YOUR_SERVER_IP
```

**Step 2 — Update system and install Docker:**
```bash
apt update && apt upgrade -y
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh
apt install docker-compose -y
```

**Step 3 — Create n8n directory:**
```bash
mkdir -p /opt/n8n && cd /opt/n8n
```

**Step 4 — Create `docker-compose.yml` for production:**
```yaml
version: "3"

services:
  n8n:
    image: docker.n8n.io/n8nio/n8n
    restart: always
    ports:
      - "5678:5678"
    environment:
      - N8N_HOST=your-domain.com
      - N8N_PORT=5678
      - N8N_PROTOCOL=https
      - WEBHOOK_URL=https://your-domain.com/
      - GENERIC_TIMEZONE=Asia/Kolkata
      - DB_TYPE=postgresdb
      - DB_POSTGRESDB_HOST=postgres
      - DB_POSTGRESDB_PORT=5432
      - DB_POSTGRESDB_DATABASE=n8n
      - DB_POSTGRESDB_USER=n8nuser
      - DB_POSTGRESDB_PASSWORD=strongpassword
    volumes:
      - n8n_data:/home/node/.n8n
    depends_on:
      - postgres

  postgres:
    image: postgres:15
    restart: always
    environment:
      - POSTGRES_DB=n8n
      - POSTGRES_USER=n8nuser
      - POSTGRES_PASSWORD=strongpassword
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  n8n_data:
  postgres_data:
```

**Step 5 — Install and configure Nginx as reverse proxy:**
```bash
apt install nginx -y
```

Create Nginx config:
```bash
nano /etc/nginx/sites-available/n8n
```

Paste:
```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://localhost:5678;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

**Step 6 — Enable site and get SSL (HTTPS):**
```bash
ln -s /etc/nginx/sites-available/n8n /etc/nginx/sites-enabled/
nginx -t
systemctl reload nginx

# Install Certbot for free SSL
apt install certbot python3-certbot-nginx -y
certbot --nginx -d your-domain.com
```

**Step 7 — Start n8n:**
```bash
docker-compose up -d
```

**Access:** `https://your-domain.com`

---

### C) n8n Cloud (Managed Service)

Best for: **Non-technical users, teams who want zero maintenance**

#### Step-by-Step Setup

**Step 1 — Go to:** [https://app.n8n.cloud/register](https://app.n8n.cloud/register)

**Step 2 — Create an account** with your email.

**Step 3 — Choose a plan:**
- **Starter** — ~$20/month (5 active workflows, 2,500 executions)
- **Pro** — ~$50/month (15 active workflows, 10,000 executions)
- **Enterprise** — Custom pricing

**Step 4 — Your n8n instance is provisioned automatically at:**
```
https://your-name.app.n8n.cloud
```

**Step 5 — Log in and start building!** No setup, no server management needed.

#### Cloud vs Self-Hosted Comparison

| Aspect | n8n Cloud | Self-Hosted VPS |
|---|---|---|
| Setup time | 2 minutes | 30–60 minutes |
| Maintenance | Zero | You manage |
| Cost | $20–$50/month | $5–$15/month (VPS) |
| Data location | n8n servers | Your server |
| Scaling | Auto | Manual |
| Best for | Beginners, small teams | Developers, enterprises |

---

## 6. Keyboard Shortcuts in n8n

Work faster in n8n's canvas with these essential keyboard shortcuts:

### Canvas Navigation

| Shortcut | Action |
|---|---|
| `Ctrl + Scroll` | Zoom in / Zoom out |
| `Scroll` | Scroll vertically on canvas |
| `Middle mouse button + drag` | Pan the canvas |
| `Ctrl + Shift + H` | Reset view (fit all nodes) |
| `Ctrl + A` | Select all nodes |

### Node Operations

| Shortcut | Action |
|---|---|
| `Tab` | Open node search/add panel |
| `Delete` or `Backspace` | Delete selected node(s) |
| `Ctrl + C` | Copy selected node(s) |
| `Ctrl + V` | Paste node(s) |
| `Ctrl + D` | Duplicate selected node(s) |
| `Ctrl + Z` | Undo |
| `Ctrl + Shift + Z` | Redo |
| `Ctrl + X` | Cut selected node(s) |

### Workflow Execution

| Shortcut | Action |
|---|---|
| `Ctrl + Enter` | Execute workflow |
| `Ctrl + Shift + Enter` | Execute selected node only |
| `Escape` | Close open panel / deselect |

### Workflow Management

| Shortcut | Action |
|---|---|
| `Ctrl + S` | Save workflow |
| `Ctrl + O` | Open workflow list |
| `Ctrl + Alt + N` | New workflow |

> **Pro tip:** Press `Tab` anywhere on the canvas to instantly search and drop a new node — this is the fastest way to build workflows!

---

## 7. n8n UI Walkthrough

Here is a quick tour of the n8n interface. Understanding the layout helps you navigate and build faster.

---

### 🖥️ Main Areas of the n8n Interface

```
┌──────────────────────────────────────────────────────────────────┐
│  [≡ Menu]   Workflow Name         [Execute]  [Save]  [Settings]  │  ← Top Bar
├────────────┬─────────────────────────────────────────────────────┤
│            │                                                      │
│  LEFT      │                CANVAS                               │
│  PANEL     │    ┌─────────┐        ┌──────────┐                  │
│            │    │ Trigger │──────► │  Action  │─────►  ...        │
│  (Node     │    │  Node   │        │   Node   │                  │
│   Panel /  │    └─────────┘        └──────────┘                  │
│   Settings)│                                                      │
│            │                                                      │
├────────────┴─────────────────────────────────────────────────────┤
│  [Executions]  [Credentials]  [Settings]                         │  ← Bottom Nav
└──────────────────────────────────────────────────────────────────┘
```

---

### 1️⃣ Top Bar

| Element | Purpose |
|---|---|
| **Hamburger menu (≡)** | Access workflows list, templates, settings |
| **Workflow name** | Click to rename your current workflow |
| **Execute Workflow button** | Manually run the entire workflow |
| **Save button** | Save the current state |
| **Workflow settings (⚙️)** | Set error handling, timezone, concurrency |
| **Share button** | Share workflow with team members |

---

### 2️⃣ The Canvas (Main Area)

The canvas is where you **build your workflow visually**. Key things to know:

- **Nodes** are the building blocks (each one does one job)
- **Connections (wires)** link nodes to define the data flow
- **Right-click** on the canvas to get a quick menu
- **Press Tab** to search for and add a new node
- **Zoom** using `Ctrl + Scroll` to see more or zoom in on details

**Node anatomy:**
```
   ┌──────────────────────────┐
   │  🔵  Gmail               │
   │  "Send Email"            │
   │                          │
   │  [Input ●]  [● Output]  │  ← Connection points
   └──────────────────────────┘
         ↑
     Click to open
     node settings
```

---

### 3️⃣ Node Panel (Left Side / On Click)

When you click a node, a panel opens on the right side showing:

- **Parameters tab** — Configure what the node does (e.g., recipient email, message body)
- **Settings tab** — Set node-level options (retry on fail, execution notes)
- **Input tab** — See the data coming INTO this node
- **Output tab** — See the data produced BY this node after execution

---

### 4️⃣ Trigger Nodes vs Action Nodes

Every n8n workflow starts with a **Trigger node**:

| Type | Description | Examples |
|---|---|---|
| **Trigger** | Starts the workflow | Webhook, Schedule, Gmail Trigger |
| **Action** | Performs a task | Send Email, Insert DB row, HTTP Request |
| **Logic** | Controls flow | IF, Switch, Merge, Wait |
| **Data** | Transforms data | Set, Code, JSON, XML |

---

### 5️⃣ Executions Panel

Click **"Executions"** from the left sidebar to see:

- History of all workflow runs
- Status: ✅ Success / ❌ Error / ⏳ Running
- The exact data at every node for each run
- Ability to **re-run a failed execution** with original data

This is extremely useful for **debugging** — you can click any past execution and see exactly where and why it failed.

---

### 6️⃣ Credentials

Go to **Settings → Credentials** to manage your API keys and OAuth connections:

1. Click **"Add Credential"**
2. Search for the service (e.g., "OpenAI")
3. Enter your API key or authenticate via OAuth
4. The credential is then **available to all nodes** of that type across all workflows

Credentials are stored encrypted. In self-hosted n8n, they stay on your server.

---

### 7️⃣ Workflow Sidebar (Home)

From the main left sidebar you can access:

| Section | Purpose |
|---|---|
| **Workflows** | View/manage all your workflows |
| **Credentials** | Manage all API keys and auth |
| **Executions** | View all workflow run history |
| **Templates** | Browse 1,000+ pre-built workflows |
| **Variables** | Set global variables usable across workflows |
| **Settings** | Instance-level settings (users, SMTP, etc.) |

---

### 🚀 Building Your First Workflow — Quick Steps

```
Step 1: Click "+ New Workflow"
Step 2: Click "+ Add first step" or press Tab
Step 3: Search for "Schedule" → Add Schedule Trigger (set to every day at 9AM)
Step 4: Press Tab again → Search "HTTP Request" → Add it
Step 5: Enter a URL (e.g., https://jsonplaceholder.typicode.com/posts/1)
Step 6: Connect the nodes (drag from output dot to input dot)
Step 7: Press Ctrl+Enter to execute
Step 8: See the data in the Output panel — your first workflow works!
```

---

## 📝 Summary Cheat Sheet

| Topic | Key Takeaway |
|---|---|
| Automation | Rule-based, deterministic, structured data |
| AI Automation | Intelligent, adaptive, handles unstructured data |
| ETL | Extract → Transform → Load — data pipeline |
| UI Automation | Control mouse/keyboard for apps without APIs |
| API Automation | Fastest, most reliable, call services via HTTP |
| n8n | Open-source, drag-drop, code-flexible, self-hosted |
| vs Make/Zapier | n8n wins on cost + privacy + code flexibility |
| Local install | `npm install -g n8n` or Docker — for dev/testing |
| VPS install | Docker + Nginx + SSL — for production |
| n8n Cloud | Zero-config managed SaaS — for beginners |
| Key shortcut | `Tab` = add node, `Ctrl+Enter` = run workflow |
| UI flow | Trigger → Action → Logic → Monitor in Executions |

---

*Guide prepared for n8n learners. For latest docs, visit [docs.n8n.io](https://docs.n8n.io)*
