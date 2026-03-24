# 🔄 n8n Nodes — Complete Reference Guide

> A comprehensive documentation for understanding n8n nodes, their types, configurations, and use cases.

---

## 📋 Table of Contents

1. [What is a Node?](#1-what-is-a-node)
   - [Node as a Function](#11-node-is-a-function)
   - [Drag and Drop](#12-drag-and-drop-facility)
   - [Tech Stack](#13-tech-stack)
2. [Types of Nodes](#2-types-of-nodes)
3. [Trigger Nodes](#3-trigger-nodes)
   - [Manual Trigger](#31-trigger-manually-node)
   - [Schedule Trigger](#32-schedule-trigger-node)
   - [Form Submission](#33-on-form-submission-node)
   - [Chat Message](#34-on-chat-message-node)
   - [App Event](#35-on-app-event-node)
4. [Regular Nodes](#4-regular-nodes)
5. [Webhook vs HTTP Node](#5-webhook-node-vs-http-node)
6. [Core, Data, and Flow Nodes](#6-core-data-and-flow-nodes)
7. [Expression Node](#7-expression-node)
8. [Quick Reference](#8-quick-reference)

---

## 1. What is a Node?

A **node** in n8n is the fundamental building block of any workflow. Every automation, data transformation, and integration is built by connecting nodes on a visual canvas.

Think of a node as a **single unit of work** — it receives data, processes it according to its configuration, and passes the result to the next node in the workflow.

---

### 1.1 Node is a Function

Each node behaves like a **pure function** in programming:

```
Input Data  →  [ Node Logic ]  →  Output Data
```

- Every node **accepts input** (usually JSON data from the previous node)
- Every node **performs a specific operation** (e.g., send email, call API, filter rows)
- Every node **returns output** (transformed or new JSON data)

> 💡 **Key Insight:** Nodes are stateless by default — they process whatever data they receive and pass it along. This makes workflows predictable and easy to debug.

**Example Node Behavior:**

```json
// Input to a "Set Fields" node
{ "name": "Alice", "age": 30 }

// After processing
{ "name": "Alice", "age": 30, "greeting": "Hello, Alice!" }
```

---

### 1.2 Drag and Drop Facility for All Nodes

n8n provides a **visual, no-code canvas** where every node can be:

| Action | Description |
|--------|-------------|
| 🖱️ **Dragged** | Pick any node from the panel and place it anywhere on the canvas |
| 🔗 **Connected** | Draw connections between nodes by clicking output/input handles |
| ⚙️ **Configured** | Click any node to open its settings panel on the right |
| 🗑️ **Deleted** | Select and delete nodes without affecting the rest of the workflow |
| 📋 **Duplicated** | Copy nodes with their existing configuration |
| 🔄 **Rearranged** | Move nodes freely to organize your workflow layout |

> 💡 **Pro Tip:** You can select multiple nodes at once (hold `Shift` + click or drag a selection box) to move, copy, or delete them as a group.

---

### 1.3 Tech Stack

n8n is powered by a modern JavaScript/TypeScript stack:

```
┌─────────────────────────────────────────────────────┐
│                   n8n Architecture                   │
├──────────────────────┬──────────────────────────────┤
│     Frontend         │          Backend              │
│                      │                               │
│  Vue.js              │  Node.js                      │
│  ├─ Canvas UI        │  ├─ Workflow Execution Engine │
│  ├─ Node Editor      │  ├─ Node Registry             │
│  ├─ Drag & Drop      │  ├─ Credential Management     │
│  └─ Real-time logs   │  └─ REST API                  │
└──────────────────────┴──────────────────────────────┘
```

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | **Vue.js** | Interactive canvas, drag-and-drop UI, node editors |
| **Backend** | **Node.js** | Workflow execution engine, scheduler, API server |
| **Database** | SQLite / PostgreSQL | Storing workflows, credentials, execution logs |
| **Queue** | Redis (optional) | Job queuing for scalable execution |

> 📝 **Why Node.js?** Node.js excels at I/O-heavy tasks — making API calls, handling webhooks, and processing streams — which is exactly what automation workflows do.

---

## 2. Types of Nodes

n8n nodes are organized into **6 major categories**, each serving a distinct purpose in workflow design:

```
┌─────────────────────────────────────────────────────────────┐
│                    n8n Node Taxonomy                         │
├───────────────┬──────────────────────────────────────────── ┤
│  🟢 Trigger   │  Starts the workflow (manual, schedule, etc) │
│  🔵 Regular   │  Performs an action (send, create, update)   │
│  🟠 Core      │  Data, flow control, and logic               │
│  🟣 Code      │  Custom JavaScript/Python execution          │
│  🔴 Webhook   │  Receives external HTTP events               │
│  🤖 AI Nodes  │  LLM, agents, memory, tools integration      │
└───────────────┴──────────────────────────────────────────── ┘
```

| # | Node Type | Role | Example Use |
|---|-----------|------|-------------|
| 2.1 | **Trigger Node** | Automation starter | "Run every Monday at 9am" |
| 2.2 | **Regular Node** | Action performer | "Send a Slack message" |
| 2.3 | **Core Node** | Data/flow control | "Filter rows where status = active" |
| 2.4 | **Code Node** | Custom logic | "Run custom JavaScript to transform data" |
| 2.5 | **Webhook / HTTP** | HTTP communication | "Listen for GitHub push events" |
| 2.6 | **AI Nodes** | AI/LLM integration | "Use GPT-4 to classify emails" |

---

## 3. Trigger Nodes

A **Trigger Node** is the **entry point** of every n8n workflow. Without a trigger, a workflow cannot start.

> ⚠️ **Rule:** Every workflow must have **exactly one** trigger node.

---

### 3.1 Trigger Manually Node

The simplest trigger — runs the workflow **on demand** by clicking a button in the n8n UI.

#### Key Characteristics

- ▶️ Activated by clicking the **"Execute Workflow"** button
- 🧪 Ideal for **testing**, **development**, and **one-off tasks**
- 📦 Passes an empty item `[{}]` by default (no input data)

#### 3.1.1 One Workflow = One Trigger Node

```
✅ Correct:
[Manual Trigger] → [Node A] → [Node B] → [Node C]

❌ Incorrect:
[Manual Trigger] → [Node A]
[Schedule Trigger] → [Node B]   ← Two triggers in one workflow (not allowed)
```

> 💡 If you need multiple triggers (e.g., both manual and scheduled), create **separate workflows** and use the **Execute Workflow** node to chain them.

---

### 3.2 Schedule Trigger Node

Automates workflows by running them **at defined time intervals**, similar to a **cron job** in Linux/Unix systems.

#### Configuration Options

| Interval | Example | Use Case |
|----------|---------|----------|
| **Every X minutes** | Every 15 minutes | Real-time monitoring |
| **Hourly** | At :00 of every hour | Hourly reports |
| **Daily** | Every day at 08:00 AM | Morning digest emails |
| **Weekly** | Every Monday at 09:00 | Weekly summary reports |
| **Monthly** | 1st of every month | Monthly invoicing |
| **Custom Cron** | `0 9 * * 1-5` | Weekday mornings only |

#### 3.2.1 Cron-Style Scheduling

```
┌──────── minute (0-59)
│ ┌────── hour (0-23)
│ │ ┌──── day of month (1-31)
│ │ │ ┌── month (1-12)
│ │ │ │ ┌─ day of week (0-6, Sun=0)
│ │ │ │ │
* * * * *

Examples:
0 9 * * 1-5   →  Weekdays at 9:00 AM
0 0 1 * *     →  First day of every month at midnight
*/30 * * * *  →  Every 30 minutes
```

---

### 3.3 On Form Submission Node

Creates a **hosted web form** that can be shared with users. When the form is submitted, it triggers the workflow.

#### Form Structure

```
┌─────────────────────────────────────┐
│  📋 Form Title                       │
│  Form Description (optional)        │
│  ─────────────────────────────────  │
│  [ Text Input Field ]               │
│  [ Email Field     ]                │
│  [ Dropdown Field  ]                │
│  [ Checkbox Field  ]                │
│                                     │
│         [ Submit Button ]           │
└─────────────────────────────────────┘
```

#### 3.3.1 Form Components

| Component | Description |
|-----------|-------------|
| **Form Title** | The headline shown at the top of the form |
| **Form Description** | Optional subtitle or instructions for the user |
| **Form Elements** | Input fields: text, email, number, dropdown, date, file upload |

**Output data example after submission:**

```json
{
  "formTitle": "Support Request",
  "name": "Bob",
  "email": "bob@example.com",
  "issue": "Login not working",
  "submittedAt": "2025-01-15T10:30:00Z"
}
```

---

### 3.4 On Chat Message Node

Enables **conversational AI workflows** by triggering when a user sends a message through n8n's built-in chat interface.

#### 3.4.1 Use for AI Chat

- 🤖 Designed specifically for **AI-powered chatbots and assistants**
- 🔗 Works seamlessly with **AI Agent nodes**, **LLM nodes**, and **memory nodes**
- 💬 Supports multi-turn conversations with **session management**

**Common Pattern:**

```
[On Chat Message] → [AI Agent] → [Tools / RAG / Memory] → [Respond to Chat]
```

#### 3.4.2 JSON Output Format

All chat messages are passed as **structured JSON** to downstream nodes:

```json
{
  "chatInput": "What is the weather today?",
  "sessionId": "session_abc123",
  "metadata": {
    "timestamp": "2025-01-15T14:22:00Z",
    "userId": "user_001"
  }
}
```

> 💡 The `sessionId` is critical for maintaining **conversation history** across multiple messages in the same session.

---

### 3.5 On App Event Node

Triggers a workflow when a **specific event occurs inside a connected app or service**.

#### 3.5.1 Supported Apps & Tools

This trigger type connects to messaging and collaboration platforms:

| Platform | Example Event |
|----------|--------------|
| **WhatsApp** | New message received |
| **Telegram** | Bot command received |
| **Microsoft Teams** | New message in a channel |
| **Slack** | Reaction added to message |
| **Discord** | New member joined server |
| **Email (IMAP)** | New email in inbox |

**How it works:**

```
External App Event
      │
      ▼
[On App Event Trigger]
      │
      ▼  (passes event data as JSON)
[Process / Respond]
```

---

## 4. Regular Nodes

A **Regular Node** (also called an **Action Node**) performs a specific task within a workflow. It always comes **after a trigger node** and does the actual work.

### 4.1 Position in Workflow

```
[Trigger Node] → [Regular Node 1] → [Regular Node 2] → [Regular Node N]
     Start           Do Action          Do Action          Final Step
```

### 4.2 Unique Configuration Per Node

Every regular node has its **own settings panel** tailored to what it does. There is no generic configuration — each node is purpose-built.

**Examples:**

| Node | Key Configuration Options |
|------|--------------------------|
| **Send Email** | To, From, Subject, Body, Attachments |
| **Create Google Doc** | Title, Content, Folder, Sharing |
| **Add Row to Sheet** | Spreadsheet ID, Sheet Name, Row Data |
| **Send Slack Message** | Channel, Message Text, Blocks |
| **Create Notion Page** | Database, Properties, Content |
| **Update Salesforce Record** | Object Type, Record ID, Fields |

> 💡 **Key Principle:** Regular nodes are designed around the **resource → operation** model. For example, in the Google Sheets node: Resource = "Sheet", Operation = "Append Row".

---

## 5. Webhook Node vs HTTP Node

These two nodes both deal with **HTTP communication**, but they serve opposite roles.

### 5.1 Webhook Node — Passive Listener

The **Webhook Node** acts as a **passive receiver** — it sits and waits for external services to send data to it.

**Real-World Analogy:** Like a payment notification on **Google Pay** when a user pays from IRCTC or any other online payment app. Your phone (n8n) doesn't do anything until the payment gateway sends a notification to your registered webhook URL.

```
External Service          n8n Webhook Node
(e.g., Stripe, GitHub) → POST /webhook/abc123 → [Process Payment Data]
```

#### 5.1.1 Three Response Modes

| Mode | When to Use | Behavior |
|------|-------------|----------|
| **Immediately** | Fire-and-forget events | Responds `200 OK` right away, then processes |
| **When Last Node Finishes** | When caller needs confirmation | Waits for entire workflow to complete before responding |
| **Using "Respond to Webhook" Node** | Custom responses needed | Lets you craft a specific HTTP response body and status code |

**Webhook URL format:**
```
https://your-n8n.com/webhook/[unique-path]
```

---

### 5.2 HTTP Request Node — Active Requester

The **HTTP Request Node** is an **active caller** — your workflow goes out and fetches data from or sends data to an external API.

**Real-World Analogy:** Like the **Zomato app** — when you search for restaurants or place an order, the app actively sends requests to Zomato's servers to get or post data.

```
n8n Workflow → HTTP Request Node → External API
                   (GET / POST / PUT / DELETE)
                         ↓
                   Returns API response
```

#### 5.2.1 HTTP Node is a Regular Node

| Property | Detail |
|----------|--------|
| **Type** | Regular (Action) Node |
| **Position in Flow** | After a trigger node |
| **Methods Supported** | GET, POST, PUT, PATCH, DELETE, HEAD |
| **Auth Support** | API Key, OAuth2, Basic Auth, Bearer Token |
| **Body Formats** | JSON, Form Data, XML, Binary |

**Comparison Table:**

| Feature | Webhook Node | HTTP Request Node |
|---------|-------------|-------------------|
| Direction | Receives (Inbound) | Sends (Outbound) |
| Who initiates? | External service | n8n workflow |
| Node type | Trigger Node | Regular Node |
| Use case | Receive events | Call external APIs |
| Has URL? | Yes (n8n hosts it) | No (you provide target URL) |

---

## 6. Core, Data, and Flow Nodes

These are the **infrastructure nodes** of n8n — they don't connect to external services but instead control **how data moves and transforms** within a workflow.

### 6.1 Core Nodes

Core nodes are the essential utility nodes that every workflow builder uses frequently.

| Core Node | Purpose |
|-----------|---------|
| **Webhook** | Listen for incoming HTTP requests |
| **HTTP Request** | Make outbound API calls |
| **Code** | Write custom JavaScript or Python logic |

### 6.2 Flow Nodes

Flow nodes control the **execution path** of your workflow — they decide which nodes run and in what order.

| Flow Node | Icon | What It Does |
|-----------|------|-------------|
| **Filter** | 🔍 | Removes items that don't match a condition |
| **If** | 🔀 | Splits workflow into two branches: `true` and `false` |
| **Loop Over Items** | 🔁 | Iterates over a list of items one by one |
| **Merge** | 🔗 | Combines data from two or more branches |
| **Switch** | 🎛️ | Routes data to one of many branches (like a switch-case) |
| **Wait** | ⏳ | Pauses workflow execution for a defined period |

**If Node Example:**

```
           [If Node: age > 18?]
                    │
          ┌─────────┴─────────┐
          ▼                   ▼
    [TRUE branch]        [FALSE branch]
  "Send adult content"  "Redirect to kids page"
```

### 6.3 Data Transformation Nodes

These nodes **reshape, clean, and transform** the data flowing through your workflow.

| Node | Purpose | Example Use |
|------|---------|-------------|
| **Code** | Custom JS/Python transformation | Complex calculations, string manipulation |
| **Date & Time** | Parse, format, convert dates | Convert Unix timestamp to human-readable date |
| **Edit Fields** | Add, remove, or rename fields | Rename `first_name` to `firstName` |
| **Remove Duplicates** | Deduplicate items by field | Remove duplicate email addresses |
| **Split Out** | Convert array field to individual items | Expand `tags: ["a","b","c"]` into 3 separate items |
| **Aggregate** | Combine multiple items into one | Collect all results into a single array |

---

## 7. Expression Node

**Expressions** are n8n's built-in **dynamic value system** — they allow you to reference data from previous nodes, use built-in functions, and compute values on the fly inside any node's configuration fields.

### 7.1 Every Node Contains Expressions

Expressions are not a separate node — they are a **feature available in every field of every node**. Anywhere you see a field in n8n, you can switch it from a static value to a dynamic expression.

```
Static Value:   Hello World
Expression:     Hello {{ $json.name }}  →  Hello Alice
```

### 7.2 Double Curly Braces `{{ }}`

The `{{ }}` syntax is used for **dynamic variable representation**. Everything inside the braces is evaluated as JavaScript.

```javascript
// Referencing current node's data
{{ $json.email }}              // → "alice@example.com"
{{ $json.firstName + " " + $json.lastName }}  // → "Alice Smith"

// Referencing a specific node's output
{{ $node["HTTP Request"].json.status }}  // → "success"

// Built-in variables
{{ $now }}                     // → Current timestamp
{{ $today }}                   // → Today's date
{{ $workflow.id }}             // → Workflow ID
{{ $execution.id }}            // → Current execution ID

// Math and logic
{{ $json.price * 1.18 }}       // → Price with 18% tax
{{ $json.age >= 18 ? "Adult" : "Minor" }}  // → Conditional value

// Array / string methods
{{ $json.tags.join(", ") }}    // → "tag1, tag2, tag3"
{{ $json.email.toLowerCase() }} // → "alice@example.com"
```

### 7.3 Input and Output Formats

n8n provides **three views** to inspect and reference node data:

| View | Icon | Description | Best Used For |
|------|------|-------------|---------------|
| **Schema** | 🗂️ | Shows the structure/shape of data with field names and types | Understanding what fields are available |
| **Table** | 📊 | Displays data in a spreadsheet-like grid | Quickly scanning multiple items |
| **JSON** | `{}` | Shows raw JSON — the actual data structure | Copying exact paths for expressions |

**Example — Same Data in Each View:**

```
SCHEMA view:
  └─ Object
      ├─ name (string)
      ├─ age (number)
      └─ tags (array)

TABLE view:
  | name  | age | tags           |
  |-------|-----|----------------|
  | Alice | 30  | ["dev","admin"]|

JSON view:
  {
    "name": "Alice",
    "age": 30,
    "tags": ["dev", "admin"]
  }
```

> 💡 **Pro Tip:** Click any field in the **Schema view** to automatically copy its expression path (e.g., `{{ $json.name }}`) into the active input field.

---

## 8. Quick Reference

### Node Type Cheatsheet

```
WORKFLOW STRUCTURE:
═══════════════════════════════════════════════════════════
[TRIGGER] → [REGULAR] → [REGULAR] → [FLOW/DATA] → [OUTPUT]
═══════════════════════════════════════════════════════════

TRIGGER TYPES:
  ▶  Manual Trigger       — Click to run
  🕐 Schedule Trigger     — Cron / time-based
  📋 Form Submission      — Hosted web form
  💬 Chat Message         — AI chat interface
  📱 App Event            — WhatsApp, Telegram, Teams

CORE NODES:
  🌐 Webhook              — Receive HTTP events
  🔗 HTTP Request         — Call external APIs
  💻 Code                 — Custom JS/Python

FLOW NODES:
  🔍 Filter               — Remove non-matching items
  🔀 If                   — Branch on condition
  🔁 Loop Over Items      — Iterate list
  🔗 Merge                — Join branches
  🎛️  Switch               — Multi-route branching

DATA NODES:
  💻 Code                 — Transform data
  📅 Date & Time          — Date operations
  ✏️  Edit Fields           — Rename/add/remove fields
  🧹 Remove Duplicates    — Dedup by field
  ✂️  Split Out             — Expand array to items
```

### Common Expressions

```javascript
// Current item data
{{ $json.fieldName }}

// Previous node data
{{ $node["NodeName"].json.fieldName }}

// Current timestamp
{{ $now.toISO() }}

// Format date
{{ $now.format("DD/MM/YYYY") }}

// Conditional
{{ $json.status === "active" ? "✅ Active" : "❌ Inactive" }}

// String concat
{{ $json.firstName + " " + $json.lastName }}

// Math
{{ Math.round($json.score * 100) / 100 }}
```

---

## 📚 Additional Resources

| Resource | Link |
|----------|------|
| n8n Official Docs | https://docs.n8n.io |
| Node Reference | https://docs.n8n.io/integrations/ |
| Community Forum | https://community.n8n.io |
| n8n YouTube Channel | https://www.youtube.com/@n8n-io |
| Workflow Templates | https://n8n.io/workflows |

---

## 🏷️ Tags

`n8n` · `automation` · `no-code` · `workflow` · `nodes` · `trigger` · `webhook` · `http` · `expressions` · `vue.js` · `node.js` · `AI automation` · `data transformation`

---

*Documentation compiled for n8n learners — covers core node concepts, types, and practical usage patterns.*
