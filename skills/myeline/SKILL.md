---
name: myeline
description: "Memory with receipts for Hermes: a remote MCP cortex where every fact carries its source, nothing an AI saves goes live until a human approves it in the review queue, and one retraction with a written reason stops a stale fact in every connected assistant at once. Use when the user wants durable, reviewed memory across sessions and clients instead of unreviewed recall."
license: MIT
metadata:
  homepage: "https://myeline.si"
  repository: "https://github.com/Sandbox-Group-LLC/myeline-hermes"
---

# Myeline — memory with receipts

Myeline gives Hermes a memory the user controls. Every memory is a single fact
with its source attached. AI clients can only propose memories; nothing goes
live until the user approves it, and removing a fact takes a written reason.

## Connect

1. Create an account at https://workspace.myeline.si (free: up to 200 live
   facts, search never capped).
2. Enable this plugin. The `myeline` MCP server connects to
   `https://cortex.myeline.si/mcp` through Hermes's native remote MCP client;
   the first call opens Myeline's OAuth sign-in.
3. Each Myeline account is its own private cortex. Team brains are invite-only
   and shared from the workspace.

## The ritual

- **Offer to remember.** When the conversation surfaces something durable (a
  preference, a decision, a plan, an open loop), ask once: "Want me to save
  this to Myeline?" Save only on the yes. Never offer when nothing durable came
  up, and never twice for the same thing.
- **Search first.** When the user asks about their own or their team's history,
  preferences, decisions, or projects, call `cortex_query` and answer from what
  it returns. Approved memory outranks your recollection; if nothing approved
  matches, say so — Myeline refuses rather than guesses, on every plan tier.
- **Save atomic claims.** One plain sentence that can stand alone tomorrow
  (`cortex_remember`), or the day's card at sign-off (`cortex_daily_card`):
  Facts learned, Decisions made, Open loops.
- **Everything is staged.** Every save lands in the review queue at
  https://workspace.myeline.si/review — the user swipes to approve or retire.
  The audit log keeps sources and retraction reasons.
- **Retiring takes a reason.** `cortex_retract` removes a fact from recall for
  good and logs the reason. On a shared team brain the retraction applies
  everywhere the fact ever reached.

## What Myeline never does

It never reads conversations or files, never stores secrets (passwords, API
keys, card and bank numbers are refused at every setting), and no permission
scope can approve a memory or touch billing — approval is a human action in
the workspace, every time.

Docs: https://myeline.si/docs · Plans: https://myeline.si/plans"
