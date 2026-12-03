---
name: kubernetes-commands-file
description: "Maintain Sanket's K8s commands reference file — every debug/run command in order with description + use"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 20373609-7af5-497a-8222-da8bac2f85f3
---

Alongside the running notes doc ([[kubernetes-running-notes-doc]]) Sanket keeps a **separate commands reference file** at `/Users/sanketwalunj/Desktop/Ecommerce-Spring/Kubernetes Commands.md`. Purpose: a quick, clean lookup of every K8s command he's actually used — so during another project or revision he can find "the command to do X" fast, without digging through the story-notes.

**What to capture:** every command I (Claude) run for debugging AND every command I tell him to run, in the CORRECT ORDER they were used, grouped logically (cluster, pods, debugging/logs, images/kind load, apply, etc.). For EACH command give: the command itself, a one-line description of what it does, and its use / when you'd reach for it. Keep a nice readable flow — this is a cheat-sheet, not a story.

**Two-file workflow (IMPORTANT):**
- `Kubernetese Notes.md` = the zero-to-hero STORY masterclass (voice + narrative, per [[kubernetes-running-notes-doc]]).
- `Kubernetes Commands.md` = the clean command cheat-sheet (this file's job).

**Documentation tickets are MINE to fulfill:** any tracker ticket whose action is "document / write down / write a cheat sheet / explain why X" is completed by ME writing it into the Notes doc (that IS its acceptance) — Sanket does NOT hand-write these. I do all such write-ups at end of day as part of the append below.

**WHEN to write (he was explicit):** do the notes + commands writing **ONLY at the very END of the day's LAST task — never mid-day.** Batch the whole day's content and write it once, so you have the FULL context of everything covered and can arrange/structure it beautifully (decide ordering, group concepts, pull the best logs/errors from across the day's chats). Do NOT append small pieces mid-day. If a genuinely reusable standalone concept comes up mid-day, note it mentally and fold it into the end-of-day write-up. (Exception already honored: only write mid-day if he explicitly says "save this to notes now.")

**Trigger:** after each DAY of tasks is FULLY complete, append that day's useful info + REAL logs/outputs/errors into BOTH files — the masterclass story into the Notes, and the commands (in order, with description + use) into the Commands file. Also append proactively when a chat clearly added several new commands. Never rewrite existing content — only append, keep order and flow. Applies practical-first per [[teach-practical-first-then-explain]] and ties to [[ecommerce-project-devops-learning-vehicle]].
