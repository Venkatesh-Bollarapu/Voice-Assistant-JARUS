# Specialist reference

Twelve specialists hang off the router. Eleven are n8n sub-workflows invoked through `Call n8n Workflow Tool`; Calendar is an MCP client.

Arguments are filled by the router with `$fromAI(name, description, type)` — the model chooses the values, the schema is fixed.

Actions marked **gated** never execute on the first call. The specialist returns `{ "status": "needs_confirmation", "summary": "..." }`, the router speaks that summary and halts, and only a clear affirmative in the user's next message allows a retry with `confirmed: true`.

---

## Mail (Gmail)

Sub-workflow: `mail agent v2`

| Argument | Type | Notes |
|---|---|---|
| `operation` | string | `send` · `reply` · `get` · `addLabel` |
| `to` | string | Required for `send` |
| `subject` | string | Required for `send` |
| `message` | string | Body for `send`, reply text for `reply` |
| `messageId` | string | Required for `reply`, `get`, `addLabel` |
| `labelIds` | string | Comma-separated, for `addLabel` |
| `confirmed` | boolean | Gate flag |

**Gated:** `send`, `reply` · **Open:** `get`, `addLabel`

> *"Did the Gridlex team reply?"* · *"Reply to that saying Thursday works"*

`get` with a blank `messageId` checks the inbox.

---

## Calendar

MCP client tool → a local n8n MCP server exposing Google Calendar.

Create, update, and read events. Not gated — a wrong calendar entry is annoying but reversible, unlike a sent email.

> *"What's on Friday?"* · *"Book a call Friday at four"* · *"Move tomorrow's standup to ten"*

The router prompt pins the timezone (Asia/Kolkata by default) and forbids altering any timestamp a tool returns.

---

## Local Files

Sub-workflow: `file_manager v2`

| Argument | Type | Notes |
|---|---|---|
| `instruction` | string | Natural language, including full paths and content |

**Gated:** delete

Deliberately instruction-shaped rather than a typed `{ operation, path, content }` triple — file tasks phrased by voice vary too much to fit a fixed schema, so the specialist parses them itself.

> *"Save that summary to ~/notes/interview.md"*

---

## WhatsApp

Sub-workflow: `whatsapp agent v2`

| Argument | Type | Notes |
|---|---|---|
| `recipient` | string | Name or phone number |
| `content` | string | Message text |

**Gated:** send

> *"Message Naresh that I'm running fifteen minutes late"*

---

## Web Research

Sub-workflow: `web research agent`

| Argument | Type | Notes |
|---|---|---|
| `task` | string | The complete research question |

Search plus page scraping. Not gated — read-only.

> *"What's new in the Gemini 3 release?"*

Pass the full question, not keywords. The specialist plans its own searches, and a keyword fragment loses the constraints that make the answer useful.

---

## Current Data

Sub-workflow: `current data agent`

| Argument | Type | Notes |
|---|---|---|
| `query` | string | Place name for weather, topic for news |

Separate from Web Research because live weather and headlines want fixed API endpoints, not a scraping loop — it's both faster and less likely to fabricate.

> *"Weather in Basar"* · *"Any news on the RBI rate decision?"*

---

## Jobs Search

Sub-workflow: `jobs search agent`

| Argument | Type | Notes |
|---|---|---|
| `query` | string | Role, location, keywords |

> *"Backend internships in Hyderabad posted this week"*

---

## GitHub

Sub-workflow: `github agent`

Issues (get, list, create, comment), pull requests (get, create, merge), file contents, branches.

**Gated:** merge PR, delete branch · **Open:** everything read-only, plus creating issues and comments

> *"What's open on the JARVIS repo?"* · *"Merge PR twelve"*

Creating an issue isn't gated — it's public but trivially reversible. Merging is.

---

## LinkedIn

Sub-workflow: `linkedin agent`

| Argument | Type | Notes |
|---|---|---|
| `content` | string | Post text |
| `link` | string | Optional URL to attach |

**Gated:** post

> *"Draft a LinkedIn post about the JARVIS project"* → drafted, read back, and posted only on confirmation.

Pairs with Content Creation: that specialist writes, this one publishes.

---

## X / Twitter

Sub-workflow: `x twitter agent`

| Argument | Type | Notes |
|---|---|---|
| `content` | string | Tweet text |

**Gated:** post

---

## Content Creation

Sub-workflow: `content creator agent`

Blogs, articles, captions, marketing and social copy from a natural-language brief. Not gated — writing produces no side effect.

> *"Write a short cold email to a backend recruiter"*

The router is explicitly barred from drafting content itself, even though it obviously could. Consistency matters more than the saved hop: one place owns tone, one place gets fixed when tone is wrong.

---

## Automation (n8n)

Sub-workflow: `n8n automation agent`

List workflows, check workflow and execution status, activate, deactivate, trigger.

**Gated:** activate, deactivate, trigger · **Open:** list, status

> *"Run my daily digest workflow"* · *"Did the backup run last night?"*

This is the assistant managing its own runtime, which is either elegant or alarming depending on your mood — hence the gate on anything that changes state.

---

## Adding a specialist

1. New workflow with a **When Executed by Another Workflow** trigger and a defined input schema
2. An AI Agent node with a prompt scoped to that domain only
3. For risky operations, branch on `confirmed` before executing
4. Return a plain-text result field
5. In the router, add a **Call n8n Workflow Tool** and map arguments with `$fromAI(...)`
6. **Add one line to the router's `AVAILABLE SPECIALISTS` list**

Step 6 is the one that gets forgotten. Without it, the tool is attached but invisible, and the router will insist it can't help.
