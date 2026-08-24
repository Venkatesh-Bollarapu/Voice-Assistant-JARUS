# Contributing

This started as a personal build, but issues and pull requests are welcome — particularly new specialist agents.

## Getting set up

Follow [`docs/SETUP.md`](docs/SETUP.md). You need a running n8n instance; there's no way around it.

## Adding a specialist

The highest-value contribution. The pattern is in [`docs/TOOLS.md#adding-a-specialist`](docs/TOOLS.md#adding-a-specialist). Please include:

- The sub-workflow export, with credentials stripped
- A row in `docs/TOOLS.md` listing arguments and any gated actions
- The line to add to the router's `AVAILABLE SPECIALISTS` list

## House rules

**Anything irreversible must be gated.** If your specialist can send, post, delete, merge, or trigger, it returns `{ "status": "needs_confirmation", "summary": "..." }` unless `confirmed` is true. The check goes inside the specialist, never in the router. PRs without this won't be merged.

**Output is spoken.** Plain sentences. No markdown, no bullets, no emoji, no code blocks — it all gets read aloud.

**Never claim unverified success.** Return what the API actually confirmed. "Sent" when nothing was sent is the worst failure mode this system has.

**Strip secrets from exports.** Credential IDs, webhook IDs, instance IDs, real hostnames. Compare against the committed exports for the expected shape.

## Testing

Test over curl before voice:

```bash
curl -X POST http://localhost:5678/webhook/jarvis-voice \
     -H 'Content-Type: application/json' \
     -d '{"query":"<your test phrase>"}'
```

For a gated action, verify both turns: the first returns a confirmation prompt with no side effect, the second executes only after an explicit affirmative.

## Commits

Conventional commits, roughly: `feat(mail): add label search`, `fix(router): tighten calendar tool description`, `docs(setup): clarify tunnel step`.

Keep pull requests focused on one thing.
