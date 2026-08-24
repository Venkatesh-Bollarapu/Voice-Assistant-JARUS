# The n8n layer

Everything that actually *does* something lives here. `jarvis-main-router.json` is the importable export of the router; the eleven specialist agents it calls are separate workflows in the same n8n instance.

<div align="center">
  <img src="../docs/images/n8n-workflow.png" alt="Jarvis Main Router canvas" width="900" />
</div>

---

## Shape of the graph

```
When chat message received ─┐
                            ├─> Normalize Input ─> Jarvis Main Router ─┬─ success ─> Format Response ──┐
Webhook  POST /jarvis-voice ┘                            │             └─ error ───> Fallback Error ───┤
                                                         │                                             ▼
                              OpenRouter Chat Model ──────┤                                   Respond to Webhook
                              Simple Memory (50 turns) ───┤
                              11 sub-agent tools + Calendar (MCP)
```

**Two entry points, one pipeline.** The `Webhook` node serves the voice client; `When chat message received` gives you n8n's built-in chat window. Both converge on `Normalize Input`, so text testing exercises exactly the same code path as voice — which is the only reason debugging this thing is tractable.

---

## Node reference

| Node | Type | What it does |
|---|---|---|
| **Webhook** | `webhook` v2.1 | `POST /webhook/jarvis-voice`, `responseMode: responseNode` so the reply is held until the router finishes |
| **When chat message received** | `chatTrigger` v1.4 | Text entry point for development |
| **Normalize Input** | `set` v3.5 | Coerces either trigger into `{ sessionId, message }` |
| **Jarvis Main Router** | `agent` v3.1 | The orchestrator. `onError: continueErrorOutput` |
| **OpenRouter Chat Model** | `lmChatOpenRouter` v1 | Router LLM — `nvidia/nemotron-3-ultra-550b-a55b:free` |
| **Simple Memory** | `memoryBufferWindow` v1.4 | 50-turn window, keyed by `sessionId` |
| **Format Response** | `set` v3.5 | `response = {{ $json.output }}` |
| **Fallback Error Response** | `set` v3.5 | Fixed apology string on the error branch |
| **Respond to Webhook** | `respondToWebhook` v1.5 | Returns `{ "response": ... }` |
| **Calendar** | `mcpClientTool` v1.4 | Google Calendar over a local MCP server |
| 11 × specialist | `toolWorkflow` v2.2 | Each delegates to its own sub-workflow |

### Input normalization

```js
sessionId = {{ $json.body?.sessionId ?? $json.body?.session_id ?? 'default' }}
message   = {{ $json.body?.message   ?? $json.body?.text ?? $json.body?.query ?? '' }}
```

Three accepted names for the message field because three different clients were being pointed at this endpoint during development — the ElevenLabs tool sends `query`, the chat trigger sends `message`, and curl tests sent `text`. Normalizing at the edge beat editing every caller.

### Error handling

`continueErrorOutput` on the router means a failing tool routes to the second output instead of killing the execution. Both branches merge at `Respond to Webhook`, so **every** request gets a JSON body back. In a voice product this is not a nicety: an unanswered webhook means the assistant simply goes silent, and the user has no way to tell a crash from a long pause.

---

## The specialist sub-agents

Each tool is a full n8n workflow with its own prompt, credentials, and error handling. The router passes structured arguments filled by `$fromAI(...)`, so the LLM decides the values but the *schema* is fixed.

| Tool | Sub-workflow | Arguments | Gated actions |
|---|---|---|---|
| Mail (Gmail) | `mail agent v2` | `operation`, `to`, `subject`, `message`, `messageId`, `labelIds`, `confirmed` | send, reply |
| Content Creation | `content creator agent` | brief | — |
| Local Files | `file_manager v2` | `instruction` | delete |
| WhatsApp | `whatsapp agent v2` | `recipient`, `content` | send |
| Web Research | `web research agent` | `task` | — |
| Current Data | `current data agent` | `query` | — |
| Jobs Search | `jobs search agent` | `query` | — |
| Automation n8n | `n8n automation agent` | natural-language command | activate, deactivate, trigger |
| GitHub | `github agent` | operation + params | merge PR, delete branch |
| LinkedIn | `linkedin agent` | `content`, `link` | post |
| X / Twitter | `x twitter agent` | `content` | post |
| Calendar | MCP server | MCP tool schema | — |

**Why sub-workflows instead of one giant agent?** Three reasons. Each specialist keeps its own compact prompt instead of competing for room in one context window. Credentials stay scoped to the workflow that needs them. And a specialist can be tested, versioned, and broken independently — a bug in the LinkedIn agent cannot take down mail.

---

## The confirmation gate

The single most important safety property of this system, and the hardest part to get right.

Irreversible actions are gated *inside* the specialist, not in the router. When a specialist receives a send/post/delete request without `confirmed: true`, it does not act — it returns:

```json
{ "status": "needs_confirmation", "summary": "Send an email to ravi@example.com with subject 'Interview'?" }
```

The router is instructed to speak that summary as its entire turn and stop. It may only re-call the same tool with `confirmed: true` after the user's *next* message contains an unambiguous affirmative that clearly refers to that pending action. Anything hedged, ambiguous, or off-topic forces a clarifying question instead.

Putting the gate in the specialist rather than the router means a prompt-injected or misbehaving router still cannot fire an irreversible action on its own.

Full prompt: [`router-system-prompt.md`](router-system-prompt.md)

---

## Importing this workflow

1. In n8n: **Workflows → Import from File →** `jarvis-main-router.json`.
2. Attach an **OpenRouter** credential to the chat model node.
3. Repoint every `toolWorkflow` node at your own sub-workflows — the IDs in the export refer to workflows on the original instance and will not resolve on yours.
4. Replace `YOUR-MCP-SERVER-ID` in the **Calendar** node with your MCP server endpoint.
5. **Activate** the workflow, then confirm the production URL:
   ```bash
   curl -X POST http://localhost:5678/webhook/jarvis-voice \
        -H 'Content-Type: application/json' \
        -d '{"query":"what is the weather in Hyderabad right now"}'
   ```
   Expected: `{"response":"..."}`

> While testing in the editor, use the **test** URL (`/webhook-test/...`) and press *Execute workflow* first. The `/webhook/...` path only responds once the workflow is active.

## Building the specialists

Not included in this export, since each carries its own credentials. The pattern for a new one:

1. New workflow → **When Executed by Another Workflow** trigger with a defined input schema.
2. Add an AI Agent node with a narrow prompt covering only that domain.
3. For risky operations, branch on `confirmed`: if false, return `{ status: "needs_confirmation", summary }` and stop.
4. Back in the router, add a **Call n8n Workflow Tool**, point it at the new workflow, and map arguments with `$fromAI(...)`.
5. Add one line to the router's `AVAILABLE SPECIALISTS` list.

Step 5 is the one that's easy to forget — the tool is invisible to the router without it.
