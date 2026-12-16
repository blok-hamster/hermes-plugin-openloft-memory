---
name: memory-hygiene
description: How to curate the OpenLoft memory store via the loft_* tools — when to remember, how to forget, and what decay means.
---

# Caring for your long-term memory

Your memory lives in OpenLoft Memory. Every turn is ingested automatically
server-side; recall is injected before your turns. Use the tools to curate.

## When to use `loft_remember`

- The user states a durable preference, constraint, or identity fact
  ("always answer in German", "our staging port is 8123").
- You are told to remember something explicitly.
- Don't stockpile trivia: every remembered fact costs one extraction call and
  occupies the store. Automatic ingestion already covers conversation content.

## When to use `loft_forget`

- A fact is wrong, superseded, or the user asks you to stop using it.
- By default (`hard_delete=false`), `loft_forget` performs **temporal
  invalidation** — the record stops being retrieved, while archive history is
  retained. Never claim data was erased when using the default mode.
- When the user explicitly asks to **permanently erase or delete** a fact
  (for example, removing sensitive data or fulfilling a deletion request),
  call `loft_forget` with `hard_delete=true`. This physically deletes matching
  records across Hot RAM, Cold ROM (including verbatim source turns), and the
  EventLog and purges deleted bytes from disk.

## When to use `loft_erase_conversation`

- Use only when the user explicitly asks to wipe all memory of the current
  conversation.
- Requires `confirm=true` and permanently destroys every memory, verbatim
  source turn, and event of the current conversation.
- Only works with `conversation_scope: session`. In `agent` and `shared` scope
  all conversations share one pool and the call is refused: say so, and offer
  `loft_forget` with `hard_delete=true` for individual facts.

## Fading is a feature

Facts decay on a curve unless reinforced. When the user asks why something is
"forgotten", explain decay honestly, then re-run `loft_remember` if they want
it back.

## Adversarial questions

On questions whose answer is not in the store, say "I don't have that in
memory" — do not invent. If recall returns nothing useful, say so; the store
may simply not contain it.
