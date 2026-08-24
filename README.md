<div align="center">

# JARVIS — AI Voice Assistant

**Talk to it. It figures out which tool the job needs, runs them in order, and tells you what happened.**

A voice assistant built on n8n and ElevenLabs. One AI router decides which of twelve specialist workflows a request needs — Gmail, Calendar, GitHub, LinkedIn, X, WhatsApp, local files, live web — and asks for confirmation before anything gets sent, posted or deleted.

[![n8n](https://img.shields.io/badge/orchestration-n8n-EA4B71?style=flat-square)](https://n8n.io)
[![ElevenLabs](https://img.shields.io/badge/voice-ElevenLabs-000000?style=flat-square)](https://elevenlabs.io)

<img src="docs/images/ui-idle.png" alt="JARVIS voice interface — idle state" width="820" />

</div>

---

## Contents

- [What it does](#what-it-does)
- [How it's built](#how-its-built)
- [Architecture](#architecture)
- [The router](#the-router)
- [Confirmation before irreversible actions](#confirmation-before-irreversible-actions)
- [What it can do](#what-it-can-do)
- [Tech stack](#tech-stack)
- [Repository structure](#repository-structure)
- [Quick start](#quick-start)
- [Problems I ran into](#problems-i-ran-into)
- [The interface](#the-interface)
- [What's next](#whats-next)

---

## What it does

Most voice demos stop at conversation. This one actually does something — an email sent, an event booked, a file written, a PR checked.

You tap the orb and speak. ElevenLabs transcribes it and turns it into a single clear instruction, then sends that to an AI router I built in n8n running on my laptop. The router doesn't answer anything itself. It picks the right specialist workflows, runs them in order, passes each one's output into the next, and speaks back a short confirmation.

```
"Check my calendar for Friday, then email Ravi the interview slot."
```

One sentence → Calendar workflow → Mail workflow (with the calendar result folded in) → a spoken "should I send this?" before the mail actually goes out.

The whole backend runs on a laptop and is reachable from the internet through a Cloudflare Tunnel, so there's no server to pay for.

---

## How it's built

Worth being straight about this: the orchestration is built in **n8n's visual editor** — nodes dragged onto a canvas and wired together — and the voice agent is configured in the **ElevenLabs dashboard**. I didn't write a backend from scratch.

What I did write is the part that decides *behaviour*: the router's system prompt, the confirmation protocol, the tool schemas each specialist accepts, the JSON contract between the two layers, and the frontend client. Most of the work went into making twelve tools coexist without the model calling the wrong one, and into stopping it from confidently claiming it sent an email it never sent.

It's a low-code stack used deliberately — n8n gives real credential management, per-node error routing and an execution log I can actually read, which mattered more here than hand-rolling it.

---

## Architecture

Three layers, joined by two small JSON contracts.

```mermaid
flowchart TB
    U([User voice]) <--> ORB

    subgraph L1["1 · Voice layer"]
        ORB["Orb client<br/><i>@elevenlabs/client</i>"] <-->|WebRTC| EL["ElevenLabs agent<br/>ASR · turn-taking · TTS<br/>Gemini 2.5 Flash · temp 0"]
    end

    EL -->|"POST { query }"| CF["Cloudflare Tunnel"]
    CF --> WH

    subgraph L2["2 · Orchestration · n8n"]
        WH["Webhook<br/>/webhook/jarvis-voice"] --> NORM["Normalize Input"]
        CHAT["Chat trigger<br/><i>dev entry point</i>"] --> NORM
        NORM --> R{"JARVIS Main Router<br/><i>AI Agent</i>"}
        MEM[("Simple Memory<br/>50-turn window")] -.-> R
        LLM["OpenRouter<br/>Nemotron Ultra"] -.-> R
        R -->|success| FMT["Format Response"]
        R -->|error| FB["Fallback Response"]
        FMT --> RESP["Respond to Webhook"]
        FB --> RESP
    end

    R <-->|"$fromAI args"| L3

    subgraph L3["3 · Specialists · 11 sub-workflows + MCP"]
        direction LR
        S1["Mail"]
        S2["Calendar<br/><i>MCP</i>"]
        S3["GitHub"]
        S4["LinkedIn"]
        S5["X"]
        S6["WhatsApp"]
        S7["Files"]
        S8["Research"]
        S9["+4 more"]
    end

    RESP -->|"{ response }"| EL
```

**Voice → router:** `{ "query": "<complete user intent>" }`
**Router → voice:** `{ "response": "<plain spoken text>" }`

That's the entire interface between them. I can rebuild the tool layer without touching the voice agent, or swap voice providers without editing a single n8n node.

---

## The router

<div align="center">
  <img src="docs/images/n8n-workflow.png" alt="n8n canvas: router with its attached tools" width="960" />
  <br/>
  <sub>One router · two triggers · twelve specialists · two exit paths.</sub>
</div>

The router is an n8n AI Agent node, and its system prompt opens with a rule I had to keep reinforcing:

> *You are NOT an expert in any domain. You are ONLY an orchestration engine.*

It's not allowed to draft an email body itself, answer from memory anything a tool could look up, or invent a calendar entry, file path or contact. If a specialist exists for the job, it has to call it. Without that rule the model would happily make up what was in my inbox.

Each specialist is a separate n8n workflow with its own prompt and credentials. The router fills their arguments using `$fromAI(...)` — the model chooses the values, the schema stays fixed.

**Why separate workflows instead of one big agent?** Each specialist gets a short prompt instead of thirteen tool descriptions fighting over one context window, credentials stay scoped to the workflow that needs them, and I can break the LinkedIn agent without taking mail down with it.

Both the success and error paths end at the same `Respond to Webhook` node, so every request returns something. In a voice app, a webhook that never responds just means silence — and the user can't tell a crash from a long pause.

Node-by-node reference: [`n8n/README.md`](n8n/README.md)

---

## Confirmation before irreversible actions

An assistant that can send email and post publicly shouldn't be one bad guess away from embarrassing you. So irreversible actions are gated — and the gate lives **inside the specialist workflow, not in the router**.

```mermaid
sequenceDiagram
    participant U as User
    participant R as Router
    participant M as Mail agent

    U->>R: "Email Ravi the interview slot"
    R->>M: send(to, subject, body, confirmed=false)
    M-->>R: { status: "needs_confirmation", summary: "..." }
    Note over R: Turn halts.<br/>No other tool may be called.
    R->>U: "Send an email to Ravi about the interview slot?"
    U->>R: "Yes, send it"
    R->>M: send(..., confirmed=true)
    M-->>R: { status: "sent", id }
    R->>U: "Sent."
```

When the router sees `status: "needs_confirmation"` it must:

1. Speak the summary as its **entire** response for that turn.
2. Stop — no further tool calls, not even a different tool.
3. Re-call with `confirmed: true` only if the user's **next** message is a clear yes that refers to that pending action.
4. Ask again if the reply is vague, hedged, or changes the subject.

Gated: sending mail, replying, posting to LinkedIn or X, sending WhatsApp, deleting files, merging PRs, deleting branches, triggering workflows.

Because the check sits in the specialist, the router can't fire an irreversible action on its own even if its prompt gets derailed. It's also told never to report success unless the tool result actually says so.

---

## What it can do

| Specialist | Say something like | Needs confirmation |
|---|---|---|
| **Mail (Gmail)** | "Any reply from the hiring team?" · "Send Ravi the report" | send, reply |
| **Calendar** *(MCP)* | "Book a call Friday at 4" · "What's on tomorrow?" | — |
| **Web Research** | "Summarise the latest on Gemini 3" | — |
| **Current Data** | "Weather in Basar" · "News on the RBI rate decision" | — |
| **Jobs Search** | "Backend internships posted this week" | — |
| **GitHub** | "What's open on my JARVIS repo?" · "Merge that PR" | merge, delete branch |
| **LinkedIn** | "Draft a post about this project" | post |
| **X / Twitter** | "Tweet the demo link" | post |
| **WhatsApp** | "Message Naresh that I'm running late" | send |
| **Content Creation** | "Write a cold email to a recruiter" | — |
| **Local Files** | "Save that summary to my notes folder" | delete |
| **Automation (n8n)** | "Run my daily digest workflow" | activate, trigger |

Arguments and schemas per tool: [`docs/TOOLS.md`](docs/TOOLS.md)

---

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| Speech-to-text | ElevenLabs **Scribe Realtime**, PCM 16 kHz | Streaming transcription with `turn_v3` endpointing — knows when you've actually stopped talking |
| Voice reasoning | **Gemini 2.5 Flash**, `temperature: 0` | Fast and cheap, and the voice layer shouldn't improvise |
| Text-to-speech | **eleven_v3_conversational** | Inline tags like `[calm]` shape the delivery |
| Orchestration | **n8n** AI Agent | Visual tool graph with credential management and per-node error routing |
| Router LLM | **Nemotron Ultra** via **OpenRouter** | Handles long multi-step tool chains; swappable without rewiring |
| Memory | Buffer window, 50 turns, keyed by `sessionId` | Enough to resolve "him" and "that one" across a call |
| Ingress | **Cloudflare Tunnel** (`cloudflared`) | Public HTTPS to `localhost:5678` with no open ports |
| Client | Vanilla **HTML + ES modules** | No build step, one static file |

---

## Repository structure

```
.
├── frontend/
│   └── index.html                   # Voice client — one file, no build step
├── agent/
│   ├── jarvis-agent-config.json     # ElevenLabs agent export (keys removed)
│   └── system-prompt.md             # Voice-layer prompt, annotated
├── n8n/
│   ├── jarvis-main-router.json      # Importable workflow (keys removed)
│   ├── router-system-prompt.md      # Orchestration prompt, annotated
│   └── README.md                    # Node-by-node build guide
├── docs/
│   ├── ARCHITECTURE.md              # Design decisions and trade-offs
│   ├── SETUP.md                     # Full installation walkthrough
│   ├── TOOLS.md                     # Per-specialist reference
│   └── images/
└── .env.example
```

No credentials, webhook IDs or tunnel hostnames are committed — the exports ship with placeholders.

---

## Quick start

**You'll need:** Node.js 18+, [n8n](https://docs.n8n.io/hosting/installation/npm/), [`cloudflared`](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/), an [ElevenLabs](https://elevenlabs.io) account, an [OpenRouter](https://openrouter.ai) key, and credentials for whichever specialists you turn on.

```bash
git clone https://github.com/Venkatesh-Bollarapu/AI-Voice-Assistant-JARVIS.git
cd AI-Voice-Assistant-JARVIS
cp .env.example .env          # fill in your keys
```

**1 — Start n8n and import the router**

```bash
npx n8n start                 # http://localhost:5678
```

Import `n8n/jarvis-main-router.json`, attach your OpenRouter credential, point the specialist tool nodes at your own sub-workflows, and activate.

```bash
curl -X POST http://localhost:5678/webhook/jarvis-voice \
     -H 'Content-Type: application/json' \
     -d '{"query":"what is the weather in Hyderabad"}'
# → {"response":"..."}
```

**2 — Open a tunnel**

ElevenLabs runs in the cloud, n8n runs on my laptop, so something has to bridge them. `cloudflared` opens an *outbound* connection to Cloudflare's edge and public HTTPS gets proxied back down it — nothing exposed on the local network, no static IP needed.

```bash
cloudflared tunnel --url http://localhost:5678
# → https://spare-violet-mount-fern.trycloudflare.com
```

Quick tunnels get a **new random hostname every restart**, so the webhook URL has to be updated each time. For something long-lived, use a named tunnel bound to a domain:

```bash
cloudflared tunnel login
cloudflared tunnel create jarvis
cloudflared tunnel route dns jarvis jarvis.yourdomain.com
cloudflared tunnel run --url http://localhost:5678 jarvis
```

**3 — Point the voice agent at it**

Create an ElevenLabs agent from `agent/jarvis-agent-config.json` and set the `jarvis` webhook tool URL to `https://<your-tunnel>/webhook/jarvis-voice`.

**4 — Run the client**

```bash
cd frontend && python3 -m http.server 8080
```

Put your agent ID in `frontend/index.html`, open `http://localhost:8080`, and tap the orb.

> The microphone needs a secure context. `localhost` and any `https://` origin work; a plain `http://` LAN address won't.

Full walkthrough: [`docs/SETUP.md`](docs/SETUP.md)

---

## Problems I ran into

**Turn detection vs. thinking pauses.** Aggressive endpointing cut me off mid-sentence; a long timeout made it feel asleep. Landed on `turn_v3` with a 7-second window plus a filler line on soft timeout, so a pause gets acknowledged instead of sitting in silence.

**Intent kept getting lost between models.** The voice model and the router are different models, so the router would receive "send it to him" with no idea who *him* was. Fixed in the tool schema — `query` has to be the complete request with every reference already resolved.

**Two triggers, one pipeline.** A chat trigger and the voice webhook both feed `Normalize Input`, so I can debug by typing instead of talking. Testing an agent by speaking to it every time is genuinely miserable.

**Sequential tool calls on purpose.** Parallel is faster but the ordering becomes unpredictable, which matters when one request both reads mail and creates an event. Turned it off deliberately.

**No markdown in the router output.** Bullet points read aloud become "asterisk, asterisk, asterisk." The output contract is plain spoken sentences — no headers, lists or emoji.

**Round trip:** about 2–4 s without tools, 4–8 s when Gmail or Calendar is involved.

---

## The interface

A voice assistant with a busy UI is a contradiction — if you're reading the screen, you're not talking to it. So the client is one orb, and it says everything through colour and motion.

| State | Signal |
|---|---|
| Idle | Violet orb, slow 4.5 s breathing cycle |
| Connecting | Same orb, 1 s pulse — visibly faster, no text needed |
| Listening | Shifts to teal, three expanding rings, live mic meter |
| Speaking | Violet returns, tight 0.85 s throb synced to the reply |
| Error | Rings stop, message names the fix |

Type is IBM Plex Mono at 13 px. Motion respects `prefers-reduced-motion`, focus rings work for keyboard users, and error messages say what to do rather than what broke: *"Microphone blocked. Allow access in your browser, then reload."*

---

## What's next

- [ ] Named Cloudflare tunnel with a stable hostname
- [ ] Shared-secret header on the webhook node
- [ ] Wake word, so the orb doesn't need a tap
- [ ] Persistent memory instead of the 50-turn buffer
- [ ] Hosted n8n, to remove the laptop dependency

---

## Author

**Venkatesh Bollarapu**
