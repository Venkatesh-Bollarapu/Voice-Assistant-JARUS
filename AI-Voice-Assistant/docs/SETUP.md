# Setup

End to end, roughly 30–45 minutes if the accounts already exist.

---

## Prerequisites

| Requirement | Notes |
|---|---|
| Node.js 18+ | `node --version` |
| n8n | `npx n8n start`, or [self-host](https://docs.n8n.io/hosting/) |
| cloudflared | [Install guide](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/) |
| ElevenLabs account | Agents Platform access |
| OpenRouter key | [openrouter.ai/keys](https://openrouter.ai/keys) — the default router model has a free tier |
| Google Cloud project | Only if you want the Gmail and Calendar specialists |

---

## 1 · Clone and configure

```bash
git clone https://github.com/Venkatesh-Bollarapu/AI-Voice-Assistant---JARVIS.git
cd AI-Voice-Assistant---JARVIS
cp .env.example .env
```

Fill in `.env`. Most specialist credentials live inside n8n's encrypted store rather than in this file — `.env` exists for the values you'll reference from scripts and the client.

---

## 2 · Start n8n

```bash
npx n8n start
```

Open `http://localhost:5678` and create your owner account. Leave it running.

---

## 3 · Import the router

**Workflows → Import from File →** `n8n/jarvis-main-router.json`

The canvas loads with 21 nodes. Several will show warnings — expected, since credentials and sub-workflow references were stripped before commit.

**Attach the router LLM:**

1. Open **OpenRouter Chat Model**
2. Credential → **Create new** → paste your OpenRouter key
3. Confirm the model field reads `nvidia/nemotron-3-ultra-550b-a55b:free` (or pick another; any tool-calling model with a long context works)

**Fix the Calendar node:**

Open **Calendar** and replace the endpoint URL:

```
http://localhost:5678/mcp/YOUR-MCP-SERVER-ID
```

with your own n8n MCP server trigger URL. If you don't want MCP, delete the node and attach a standard Google Calendar tool instead.

**Repoint the specialist tools:**

Each of the eleven `Call n8n Workflow Tool` nodes references a sub-workflow ID from the original instance. Build your own (§4) and select them from the dropdown.

Starting minimal is fine. Delete the specialists you're not building yet and remove their lines from the router's `AVAILABLE SPECIALISTS` list — a tool the router doesn't know about is invisible, and a listed tool that doesn't exist causes it to apologise for failing.

---

## 4 · Build a specialist

The pattern, using a weather-only "Current Data" agent as the example:

1. **New workflow** → add a **When Executed by Another Workflow** trigger
2. Define one input field: `query` (string)
3. Add an **AI Agent** node with a narrow prompt:
   > You handle live weather and news lookups only. Return a single plain sentence suitable for speech. Never invent a figure — if the lookup fails, say so.
4. Attach a chat model and an HTTP Request tool pointing at your weather API
5. Finish with a **Set** node returning `{ result: <text> }`
6. Save as `current data agent`

Back in the router, open **Current Data**, select this workflow, and check the argument mapping uses `$fromAI(...)`.

**For a specialist with irreversible actions**, add the gate before executing:

```
IF  {{ $json.confirmed === true }}
  ├── true  → execute → return { status: "sent", detail: ... }
  └── false → return { status: "needs_confirmation",
                       summary: "Send an email to <to> with subject <subject>?" }
```

Add `confirmed` as a boolean input on the trigger, and map it in the router with a description making clear it's only true when the user has *just* confirmed that exact action.

---

## 5 · Test over HTTP first

Activate the workflow (toggle, top right), then:

```bash
curl -X POST http://localhost:5678/webhook/jarvis-voice \
     -H 'Content-Type: application/json' \
     -d '{"query":"what is the weather in Hyderabad right now"}'
```

Expected:

```json
{ "response": "It's around 31 degrees and mostly clear in Hyderabad right now." }
```

Do not move on until this works. Debugging routing over voice is far harder than over curl.

**If it hangs:** the workflow isn't active, or an execution died before reaching a response node. Check **Executions**.
**If you get 404:** you're hitting the production path while the workflow is inactive. Either activate it, or use `/webhook-test/jarvis-voice` after pressing *Execute workflow*.
**If the router picks the wrong specialist:** open the execution, read the router node's tool call, and tighten that tool's description.

---

## 6 · Open the tunnel

```bash
./scripts/start-tunnel.sh
```

```
Your quick Tunnel has been created! Visit it at:
https://spare-violet-mount-fern.trycloudflare.com
```

Verify from outside:

```bash
curl -X POST https://<your-tunnel>.trycloudflare.com/webhook/jarvis-voice \
     -H 'Content-Type: application/json' \
     -d '{"query":"say hello"}'
```

Keep this terminal open — closing it drops the tunnel.

---

## 7 · Create the voice agent

In the [ElevenLabs dashboard](https://elevenlabs.io) → **Agents** → **Create agent**.

**Prompt:** paste the contents of [`agent/system-prompt.md`](../agent/system-prompt.md).

**Settings** (from `agent/jarvis-agent-config.json`):

| Field | Value |
|---|---|
| LLM | `gemini-2.5-flash` |
| Temperature | `0` |
| ASR | Scribe Realtime, high quality |
| Turn model | `turn_v3`, timeout `7` |
| TTS model | `eleven_v3_conversational` |
| Voice | your pick — expressive mode on |
| Max duration | `600` s |
| Parallel tool calls | off |
| Timezone | your own |

**Add the webhook tool:**

| Field | Value |
|---|---|
| Type | Webhook |
| Name | `jarvis` |
| URL | `https://<your-tunnel>.trycloudflare.com/webhook/jarvis-voice` |
| Method | POST |
| Timeout | 20 s |
| Body | object, required: `query` (string) |

The `query` description matters more than it looks — it's what makes the model resolve pronouns before dispatch:

> The complete user request, question, or command that should be sent to JARVIS for processing. Preserve the user's intended meaning and include all relevant details.

Also enable the `end_call` and `language_detection` system tools.

Test in the dashboard's built-in widget before touching the browser client.

---

## 8 · Run the client

Copy your agent ID from the dashboard into `frontend/index.html`:

```js
const AGENT_ID = "your_agent_id_here";
```

Then serve it:

```bash
cd frontend
python3 -m http.server 8080
```

Open `http://localhost:8080` and tap the orb.

**For the agent to accept browser connections**, either disable authentication on it (fine for a personal demo) or add your origin to the allowlist. Deploying via GitHub Pages? Add `https://<username>.github.io`.

---

## 9 · Deploy the client (optional)

`.github/workflows/deploy-pages.yml` publishes `frontend/` to GitHub Pages on every push to `main`.

**Settings → Pages → Source: GitHub Actions**, then push. Live at `https://<username>.github.io/<repo>/`.

Remember: the hosted page still talks to a tunnel pointing at your laptop. Close the laptop and the demo stops working — worth knowing before you send the link to anyone.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "Microphone blocked" | Insecure origin or denied permission | Use `localhost` or HTTPS; reset the site permission |
| "Connection failed" | Agent auth on, or origin not allowlisted | Disable auth or allowlist the origin |
| Orb connects, nothing happens | Webhook URL stale after a tunnel restart | Update the URL in the dashboard |
| Long silence, then an apology | Specialist exceeded the 20 s tool timeout | Check **Executions**; raise the timeout or cache the slow call |
| "I can't do that" for a built tool | Tool missing from the router's specialist list | Add a line to the router system prompt |
| Reply read aloud with asterisks | A specialist returned markdown | Enforce plain text in that specialist's prompt |
| Action fires without confirmation | `confirmed` mapped without the gate | Add the IF branch inside the specialist, not the router |
