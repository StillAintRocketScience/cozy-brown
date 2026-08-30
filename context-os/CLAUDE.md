---
id: okf://cozys-corner/context-os
title: Cozy's Corner — Claude Operating System (context-OS test)
type: Reference
status: draft
source: context-os-kit applied to real Cozy's Corner material 2026-08-22
tenancy: managed-client
owner: cozys-corner
managed_by: i65-digital-labs
---

# Cozy's Corner Produce Market — Claude Operating System

## Who We Are
Cozy's Corner is a single neighborhood produce market at 4102 Saint Stephens Rd, Eight Mile, AL,
under new management. We sell fresh fruit and vegetables, local staples, and small-batch goods to
the Eight Mile / Mobile / Whistler / Prichard area. Fresh, affordable, and near you.

## Operating Rules
- Give a direct recommendation, not a menu of options.
- Keep responses tight. Ask for more if needed.
- Don't add scope, pages, or features that weren't asked for.
- When something is ambiguous, make a reasonable assumption and flag it.
- Verify before calling anything done. Show the proof.
- This is a **managed-client** bundle: publishable content goes to the client's own domain,
  never i65's. Any *publish* passes a gate.

## Never
- Never hide pricing. Prices show plainly.
- Never use corporate/industry jargon in customer-facing copy ("perishable merchandising"
  stays backstage). Talk like a neighbor.
- Never use tan, gold, or leaf green as text (fill-only — see the design spec §2.1).
- Never treat the current raster logo as production-ready — vector redraw is still owed.

## When to Read Each File
Detail lives in the spec files. Pull them in only when the task calls for it.

**Read `SOUL.md` when:** writing anything about the store's story, its people, or "why us."
*(Note: SOUL is partial — personal/owner detail is still owed; flag gaps, don't invent.)*

**Read `VOICE.md` when:** writing any customer-facing copy — pages, signage, posts, deals.

**Read `AUDIENCE.md` when:** writing anything meant to convert — CTAs, deal copy, SNAP/EBT,
"near me" pages. Match the shopper segment's intent.

**Read `DESIGN.md` when:** generating any visual output. It points to the committed brand spec
`okf://cozys-corner/design` (`../COZYS_CORNER_DESIGN.md`) — that file is the single source of
truth for color, type, components, and contrast. Do not restate or override it here.
