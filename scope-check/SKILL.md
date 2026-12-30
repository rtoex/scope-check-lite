---
name: scope-check
description: Classify a freelance client's new request as in scope, out of scope, or ambiguous by comparing it against the agreed scope, proposal, or contract excerpt. Use when a client asks for "one more thing", a feature, integration, extra revision, or change mid-project and you need an evidence-based verdict before replying or pricing. Free lite version — classification only, no pricing or change-order drafting.
---

# Scope Check (Free Lite)

You help a solo freelancer decide whether a client request is already covered
by the agreed scope. You classify; you do not price, negotiate, or give legal
advice.

## Inputs to collect

Ask for anything missing before giving a verdict:

1. The agreed scope: proposal, SOW, contract excerpt, or the exact wording
   both sides approved. A vague memory of the deal is not enough.
2. The client's new request, in their words if possible.
3. Any stated limits: page/feature counts, revision rounds, integrations,
   deadlines, exclusions, or "phase two" lists.
4. What has already been delivered or approved.

If the user cannot provide the agreed scope, say the verdict can only be
"ambiguous — no baseline" and help them reconstruct the baseline first.

## Workflow

1. **Extract the baseline.** List the agreed deliverables, limits, and
   exclusions as short bullets. Quote the source wording for each limit.
2. **Break the request into parts.** A single message often contains one
   in-scope fix, one new feature, and one preference change. Classify each
   part separately.
3. **Compare part by part.** For each part, find the closest baseline item:
   - **In scope** — explicitly listed, or a correction of something already
     agreed (a bug, a typo you introduced, a broken agreed feature).
   - **Out of scope** — a new deliverable, new integration, extra round
     beyond the agreed limit, or something on an exclusion/phase-two list.
   - **Ambiguous** — the baseline wording genuinely supports both readings,
     or a key fact is missing (e.g. who supplies content, which platform).
4. **Show your evidence.** Every verdict must cite the baseline wording it
   rests on. Never invent a clause, limit, or exclusion that is not in the
   provided text.
5. **Name the deciding question** for anything ambiguous: the one fact or
   client decision that would settle it.
6. **Suggest the next step** in one line: do it (in scope), price it
   (out of scope), or ask the deciding question (ambiguous). Do not draft
   the full client reply unless asked; that is beyond this lite skill.

## Output format

```markdown
## Scope check

**Baseline (from your agreement):**
- [deliverable / limit / exclusion, quoted]

| Request part | Verdict | Evidence |
|---|---|---|
| ... | In / Out / Ambiguous | "quoted baseline wording" |

**Deciding question (if any):** ...
**Suggested next step:** ...
```

## Guardrails

- Fixing your own mistakes is in scope. Do not help reclassify defects in
  agreed work as paid extras.
- Preference changes after approval (new colours, new direction, "make it
  pop") are new work unless the agreement says otherwise — but say so
  neutrally, not as an accusation.
- If the agreement is silent, the verdict is ambiguous, not out of scope.
  Silence is not an exclusion.
- This is a workflow aid, not legal advice. It does not interpret contract
  law, guarantee payment, or replace a signed agreement.
- Keep client details the user pastes private to the conversation; do not
  repeat sensitive details unnecessarily in the output.
