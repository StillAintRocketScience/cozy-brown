---
id: okf://cozys-corner/brand-content-workflow-v0-1
title: Cozy's Corner — Brand, Campaign & Digital Workflow
type: Workflow Spec
status: draft
version: 0.1
source: Amir Mushich reference workflow + Sir's 2026-09-03/04 rulings
relations:
  - {predicate: GOVERNED_BY, target: okf://cozys-corner/design}
  - {predicate: USES, target: okf://cozys-corner/silo-map}
gate_required: true
---

# Cozy's Corner — Brand, Campaign & Digital Workflow

## Status

**DRAFT v0.1 · HOLD ruled by Sir 2026-09-05 · no execution**

Sir placed this workflow on **HOLD** on 2026-09-05. HOLD freezes every proposed pilot and execution
move below. A read-only tabletop audit may inspect the workflow, but it may not upload inputs, create
projects, invoke generation, consume credits, edit a live site, publish, or treat a simulation as an
approval. Resuming execution requires a fresh ruling from Sir.

This workflow adapts Amir Mushich's reference-to-brand-system method for Cozy's Corner Produce
Market. It does not replace or reopen the brand identity. `COZYS_CORNER_DESIGN.md` v0.3 is the
committed source of truth, signed by Sir on 2026-07-24. If this workflow or a tool output conflicts
with that document, the committed design spec wins.

No Pomelli or Stitch project, upload, generation, campaign, website, publication, paid call, or
production deployment is authorized by this Draft.

## 1. Objective and boundary

Create a repeatable, human-directed process for turning Cozy's approved identity into campaigns,
product imagery, website interfaces, and motion assets while keeping facts, logo usage, and visual
language consistent.

The working character is **welcoming neighborhood market**: warm, fresh, honest, neighborly, and
unfussy. This is already consistent with the approved design spec.

### Tool roles

| Role | Tool | Boundary |
|---|---|---|
| Brand context, brand book, campaign ideas, campaign assets, product-photo concepts | Google Pomelli | Receives the approved rules; never becomes the source of truth |
| Website/app UI exploration and design-rule handoff | Google Stitch | Applies the approved system; exported `DESIGN.md` is compared with the committed spec before use |
| Direction, critique, facts, approval | Sir + Codex | Human approval controls every promotion between stages |
| Motion generation and edit | Tool selected later | Selection requires capability, rights, privacy, and cost RECON before any call |

## 2. Authoritative inputs

1. `COZYS_CORNER_DESIGN.md` v0.3 — identity, palette, typography, components, layout, contrast,
   responsive rules, and logo system.
2. `assets/logo-primary.png` — current raster primary lockup. It is not suitable for signage or
   print; the approved spec requires an SVG redraw first.
3. `COZYS_CORNER_SILO_MAP_v0.2.md` — draft site architecture and business-fact context. Draft or
   estimated statements do not become public claims without verification.
4. Sir-approved campaign brief — audience, goal, offer, dates, destination, and call to action.
5. Rights-cleared product/store photos and scene references — provenance recorded per asset.

### Fixed identity rules

- Primary forest `#2F5E30`; deep terracotta CTA `#B4482F`; warm background `#FBF8F1`.
- Fraunces for display and Inter for body/UI.
- Use only contrast pairings permitted by the committed design spec.
- Primary logo lockup stays at or above 120 px / 1.25 in and receives 25% diameter clear space.
- Real produce photography leads; corporate stock styling and unverified business claims are barred.

## 3. Phases and approval gates

| Move | Action | Deliverable | Expected observation | Likely failure and counter | Gate |
|---|---|---|---|---|---|
| 0. Intake RECON | Collect the campaign goal, channel, audience, offer facts, dates, rights, formats, and limits | Verified campaign brief + asset register | Every factual field has a source or is marked unknown | Missing price/date/rights → stop and request the exact missing item | Sir approves brief |
| 1. Reference decode | Extract transferable principles from each reference and state what it may control | Reference-control table | Each reference controls named attributes only | Output imitates reference identity → remove that reference or narrow its role | Sir approves principles |
| 2. Brand anchor validation | Assemble the committed logo, palette, type, photography direction, one campaign sample, and one UI sample | Campaign anchor board | Samples visibly obey the committed spec | Tool invents a new identity → reject; do not update Business DNA/design rules | Sir approves anchor for this campaign |
| 3. Pomelli draft | Enter approved context and permitted assets; request a bounded number of concepts | Pomelli Business DNA comparison + campaign candidates | Candidates use approved identity and supplied facts | Pomelli alters logo, colors, copy, or facts → reject and correct input | Sir selects one candidate |
| 4. Brand Lock | Audit the selected candidate against the fixed rules and source-control table | Pass/fail consistency audit | No unexplained drift; original logo remains intact | Reference styling dominates → regenerate only after revised controls are approved | Sir approves locked campaign master |
| 5. Stitch UI | Provide the locked campaign master and canonical rules; design the required web surface | Responsive UI candidate + exported rules/code | Desktop/mobile layout follows brand, accessibility, and site purpose | Stitch export diverges from canonical tokens → reconcile manually; canonical file wins | Sir approves UI design; build/publish remains separate |
| 6. Format adaptation | Produce only the approved sizes/channels from the locked master | Named asset set + manifest | Message hierarchy survives every size | Crop hides price/logo/CTA → revise that format; do not auto-publish | Sir approves deliverable set |
| 7. Motion | Approve storyboard, duration, copy, sources, cost, and generator before rendering; assemble with editable logo/text overlays | Draft motion asset + run manifest | Brand, facts, readability, pacing, audio, and aspect ratio pass | Generated text/logo/product errors → use editable overlays or reject shot | Separate generation/spend gate, then final approval |
| 8. Publish handoff | Package approved files, claims, alt text, destination, and rollback copy | Publish-ready package | File hashes, destination, schedule, and owner are explicit | Any destination/account ambiguity → stop | Separate publish gate |

## 4. Brand Lock control model

| Source | Allowed control | Must not control |
|---|---|---|
| Committed Cozy's design spec | Identity, colors, type, logo rules, components, layout, accessibility | Campaign facts or inventory availability |
| Original Cozy's logo | Logo artwork | Scene composition or generated product imagery |
| Verified campaign brief | Offer, audience, dates, CTA, channel | Brand identity |
| Actual Cozy's photos | Store/product reality | Type, logo, or UI tokens |
| External scene reference | Named composition, lighting, camera, or pacing principles | Logo, wording, fonts, distinctive artwork, or overall identity |
| Pomelli/Stitch output | Candidate execution | Canonical truth or automatic approval |

## 5. Required verification runs

| ID | Check | PASS observation |
|---|---|---|
| V1 | Canonical identity comparison | Every used color, font, component, and logo treatment resolves to the committed spec |
| V2 | Logo integrity | Original proportions/artwork preserved; minimum size and clear space pass |
| V3 | Claim audit | Price, date, location, service, SNAP/EBT, organic/local, and availability claims have current evidence |
| V4 | Rights audit | Every uploaded or published asset has provenance and allowed use recorded |
| V5 | Accessibility | Text contrast follows measured pairs; body copy is readable; UI targets are at least 44 px |
| V6 | Responsive review | Required desktop and mobile layouts preserve hierarchy without clipping |
| V7 | Brand drift audit | Each variation changes only attributes allowed by the reference-control table |
| V8 | Output manifest | Every approved file records format, dimensions, version, intended destination, and approval |
| V9 | Motion QA, if used | Duration, aspect ratio, logo, text, products, captions, audio, and frame continuity pass |
| V10 | Publish preview | The exact destination preview matches the approved master before publication |

## 6. RECON needed before execution

| Unknown | Exact check |
|---|---|
| Pomelli account limits, generation quotas, export formats, retention, and current terms | Read the signed-in product UI and current Google terms immediately before use |
| Pomelli campaign-loading failure observed 2026-09-03 | Reopen onboarding and confirm campaigns load before planning around the feature |
| Pomelli-to-Stitch direct transfer | Verify in both products; otherwise use an approved manual asset/rule handoff |
| Stitch import/export fidelity | Round-trip a non-production test and compare every canonical token |
| Actual campaign facts and current inventory | Sir or designated store operator supplies dated evidence before Move 0 passes |
| Photo/reference rights | Record source, owner, license/permission, and permitted channels before upload/use |
| Motion tool, price, credits, and data handling | Run current provider RECON and present one bounded call for approval |
| Final publishing destination and account | Sir names the exact channel/account at the publication gate |

## 7. Abort conditions and guardrails

- **A1 — Identity conflict:** stop if any output conflicts with `COZYS_CORNER_DESIGN.md`.
- **A2 — Missing evidence:** stop if a public claim cannot be verified; omit it rather than infer it.
- **A3 — Logo mutation:** reject an output that redraws, misspells, distorts, or embeds the logo in
  generated art. Use the original logo as an editable overlay.
- **A4 — Rights/privacy ambiguity:** do not upload or publish an asset with unknown ownership,
  permission, or identifiable-person consent.
- **A5 — Spend/quota ambiguity:** no paid or credit-consuming call without the exact tool, model,
  count, settings, and estimated cost approved at action time.
- **A6 — Unbounded generation:** every run has a candidate count and retry limit; failures return to
  review rather than looping.
- **A7 — No automatic publication:** generation/export never authorizes posting, deployment, ads,
  emails, or messages.
- **A8 — Print/signage:** do not send the current raster logo to production; SVG tiers remain owed.
- **A9 — Tool failure:** if Pomelli, Stitch, or a generator fails, preserve approved inputs and use a
  manual handoff or stop; do not silently substitute outputs.
- **A10 — Store representation:** synthetic scenes must not be described as photographs of the
  actual store, staff, or inventory.

## 8. What breaks first

1. **Conflicting authority:** an AI tool creates an attractive but off-brand direction. Counter:
   canonical-spec comparison before selection and again before export.
2. **Unverified retail facts:** changing prices, hours, availability, and service claims age quickly.
   Counter: dated evidence at intake and before publication.
3. **Reference drift:** additional references import their own typography and identity. Counter:
   per-reference control assignments and a Brand Lock audit.

## 9. Red-team record

| Attack | Verdict | Response |
|---|---|---|
| Pomelli's Business DNA silently replaces the signed identity | PATCHED | Canonical spec wins; Business DNA is comparison output only |
| An external reference becomes a near-copy with Cozy's logo attached | PATCHED | Reference-control table limits influence and V7 audits drift |
| AI invents price, organic/local status, inventory, hours, or promotion dates | PATCHED | Move 0 evidence gate + A2 + V3 |
| Detailed raster logo becomes unreadable or distorted in small formats | PATCHED | Enforce ≥120 px primary; simplified tiers require the still-owed vector commission |
| Free/beta tools change quota, privacy, or output behavior | OPEN | Current-product RECON is mandatory before execution; long-term stability is not guaranteed |
| Generation retries burn quota or money | PATCHED | Bounded candidate/retry counts and action-time cost approval |
| A correct master fails after cropping into social formats | PATCHED | Per-format review and manifest; no batch auto-publish |
| Synthetic store imagery misleads customers | PATCHED | A10 labeling boundary; favor actual store/product photography |
| Tool export drifts from measured contrast rules | PATCHED | Canonical token reconciliation + V5 before build or publication |

## 10. Self-grade against WARGAME Protocol

| Point | Grade | Evidence |
|---|---|---|
| Expected observation per move | PASS | §3 |
| Failure + counter per move | PASS | §3 |
| Forks have observable triggers | PASS | §3 and §7 |
| RECON NEEDED | PASS | §6 |
| Abort conditions | PASS | §7 |
| Verification runs | PASS | §5 |
| Red-team record | PASS | §9 |
| Executable blind | PARTIAL | Human inputs, current tool terms, asset rights, campaign facts, and every gate are intentionally unresolved |

**Overall: DRAFT / PARTIAL.** Promotion or execution requires Sir's review of this workflow and a
separate approval for the bounded first campaign brief. Live publishing remains its own final gate.

## 11. Proposed first pilot after workflow approval

Run one low-risk, unpublished campaign concept using the existing logo and one rights-cleared produce
photo. Produce at most three Pomelli candidates, select one, audit Brand Lock, and translate the
selected direction into one responsive Stitch homepage hero. No motion and no publication in the
first pilot. This pilot is a proposal, not authorization.

## Sources

- Amir Mushich, “How to design a Brand System from 1 reference image,” X, 2026-09-02:
  https://x.com/AmirMushich/status/2095182776249049456
- Google Labs, Pomelli overview: https://blog.google/innovation-and-ai/models-and-research/google-labs/pomelli/
- Google Labs, Pomelli agent/brand book/website update:
  https://blog.google/innovation-and-ai/models-and-research/google-labs/pomelli-agentic-capabilities/
- Google Labs, Stitch design canvas:
  https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-ai-ui-design/
- Google Labs, Stitch `DESIGN.md`:
  https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-design-md/

---

### Changelog

- HOLD (2026-09-05) — Sir ruled “hold it.” All proposed execution and the first pilot are frozen;
  read-only tabletop testing remains allowed.
- v0.1 (2026-09-04) — Initial Draft assembled from the reference-workflow review, Sir's welcoming
  neighborhood-market ruling, and the pre-existing committed Cozy's design system.
