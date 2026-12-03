# raw-chat-archive — the literal conversation logs

These `.jsonl` files are the **raw, verbatim chat transcripts** from the Claude Code sessions (one
JSON object per line = one message/tool-call/tool-result). They are the full source-of-truth if you
ever need the exact wording of an explanation or the exact command output from a past lab.

| File | What it is |
|---|---|
| `session-1-foundation.jsonl` | The big early session — foundations (why K8s, kind, pods, the whole app on K8s). ~8 MB. |
| `session-2-prev.jsonl` | The previous session (Jul 9–10 work: probes, resources, HPA, scheduling, quotas). ~5.5 MB. |
| `session-3-current.jsonl` | The most recent session (Jul 10–11: rolling-update recovery, and the Jul 11 break-it labs). |

**How to use them:** you normally do NOT need these — the distilled context in
`../START-HERE-CODEX.md`, `../WHERE-WE-ARE.md`, `../TEACHING-RULES.md`, and `../memory-snapshot/`
plus his running `Kubernetese Notes/` docs cover everything. Only parse a JSONL if you need the
precise detail of a specific past moment. Each line has a `role`/`type` and `content`; the
human turns (`"role":"user"`) show Sanket's actual questions and pasted terminal output.

**Privacy note:** these are Sanket's own conversation logs on his own machine. Keep them local.
