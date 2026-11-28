# Research Brief: Recorder Phase 2 — Consent-Tiered AI + Institutional Memory

Not an implementation plan. This captures reasoning from a 2026-07-08 audit/design session, to be picked up
by a **fresh session doing deep research** before any of it becomes a real `.claude/plans/mX-*.md` build plan.
Read this alongside `PRD.md`, `CONSTITUTION.md`, and `docs/Intitial-research.md` before starting that research.

---

## Why this doc exists

A full repo audit (`Recorder_Full_Audit.md`, in the outputs folder from that session) confirmed M0–M2 are
genuinely implemented, not just claimed. In the same session, three follow-on product questions surfaced that
go beyond the current hackathon MVP scope and deserve dedicated research before being built:

1. Can consent be structured (workspace / channel-type / individual) so richer AI features become available
   wherever it's actually granted, with a legitimate non-AI fallback where it isn't?
2. What does "so much grounded" actually require, engineering-wise, if synthesized reports get **persisted**
   as long-term workspace memory rather than generated fresh per query?
3. Does persisting synthesized, cited, contestable reports turn Recorder into the thing your own
   `docs/Intitial-research.md` calls the unsolved problem — *"a living, connected decision graph"* — and is
   that the real differentiator hiding under the M1a/M1b/M2 MVP?

---

## Grounding facts established this session (verify freshness before relying on them)

- Slack's current policy (updated April 2025): customer data never leaves Slack-controlled infrastructure and
  is never used to train generative models without customer opt-in. Non-generative ML uses de-identified
  aggregate data only. Source: [Slack Privacy Principles](https://slack.com/trust/data-management/privacy-principles),
  [Security for AI features in Slack](https://slack.com/help/articles/28310650165907-Security-for-AI-features-in-Slack).
- Slack had a real 2024 controversy over an earlier, murkier training policy with no self-service opt-out
  (only "email support"). Lesson: disclosure without self-service opt-in still draws backlash even when
  technically compliant. Source: [Salesforce Ben coverage](https://www.salesforceben.com/whats-brewing-at-slack-controversy-over-ai-training-policy/).
- Gemini API **free tier** (what this repo currently uses per `CONSTITUTION.md`'s "generous free tier" choice)
  explicitly permits Google to use submitted prompts/outputs to improve their products, including human
  review in some cases. Paid tier / Vertex AI carries a DPA and no training-use clause. This is a live,
  current gap between this repo's actual Gemini tier and what `security.md` implies is "acceptable for
  hackathon, revisit before production." Source: [Gemini API Free Tier Guide](https://www.aifreeapi.com/en/posts/gemini-api-free-tier-complete-guide).
- Slack's own admin AI-feature control model is a 4-way switch: *No one / Specific people and groups /
  Everyone except specific people and groups / Everyone*. Worth reusing this exact mental model rather than
  inventing a new one. Source: [Manage access to AI features in Slack](https://slack.com/help/articles/28244420881555-Manage-access-to-AI-features-in-Slack).
- Slack's own App Home guidance: put settings behind a button, don't repeat consent/onboarding prompts once
  granted. Source: [AI app best practices](https://api.slack.com/docs/apps/ai-best-practices), [Home tab design guidelines](https://api.slack.com/start/designing/tabs).

---

## Thread 1 — Consent-tiered permission architecture

Core idea: gate what Recorder is allowed to do (not just what it's allowed to read) at three layers —
workspace floor (admin ceiling, per channel type: public/private/DM), individual opt-in (App Home tab,
self-service, one-time), reusing Slack's own No-one/Specific/Everyone-except/Everyone vocabulary so admins
don't have to learn a new mental model. Consent state itself is not message content, so it can be stored as
richly as needed with zero tension against the evidence-only-storage rule.

**Open research questions:**
- How do comparable Slack AI apps (Glean, Guru, existing ADR/knowledge tools) actually implement per-user
  consent UX in practice? Is there real prior art beyond Slack's own admin console pattern?
- What's the minimum viable slice of this that's crediblely demoable, vs. what has to be roadmap-only, given
  the July 13 hackathon deadline?
- Legal/compliance framing: is workspace-admin consent + Slack's own scope grant sufficient for GDPR-style
  jurisdictions, or does individual message-author consent carry independent weight regardless of admin
  sign-off? (Not legal advice — needs real research, possibly a real lawyer if this goes past hackathon.)

## Thread 2 — Graceful-degradation ladder (the "when not allowed" fallback)

Core idea: don't make consent all-or-nothing for product value. Tiered fallback:
1. Zero-consent floor: local regex/keyword classifier (reusing the trigger phrases already in
   `ai/classifier.py`'s system prompt) + template-formatted RTS replies (group/sort, no LLM) — zero external
   calls, zero new consent surface.
2. Slack-native-only tier: lean on `assistant.search.context`'s own ranking (already consented via M0 scopes)
   + template formatting, still no Gemini.
3. Full Gemini tier: current pipeline (classification + NLI + synthesis).
4. "Copy AI Prompt" fallback: assemble evidence into a paste-ready prompt, let the user run it through their
   *own* personal AI account — moves the external-LLM decision into their individual consent relationship,
   outside Recorder's data-processing footprint entirely.

**Open research questions:**
- Is a local (non-LLM) classifier's precision/recall good enough to be worth shipping as tier 1, or does it
  produce so many false positives/negatives that it damages trust more than an honest "AI features off"
  message would?
- Is there a small local/on-device model (distilled classifier, small open-weight model) that could raise
  tier-1 quality without leaving the org's infrastructure boundary? Worth a feasibility pass, not required for
  hackathon timeline.

## Thread 3 — Institutional memory: persisted, grounded, contestable reports

Core idea: evolve the Canvas from "flat evidence pointers" into a living, cited, versioned memory layer —
directly answering `docs/Intitial-research.md`'s own stated gap: *"No tool today maintains a living, connected
decision graph."* Also directly matches that doc's own stated threshold for changing its recommendations:
*"If a genuine knowledge graph layer that auto-connects decisions, code, discussions and incidents and flags
staleness reaches maturity, recommendation #2 shifts from process-discipline to tool adoption."*

Mechanisms discussed to keep this trustworthy (all reuse existing infra, not net-new systems):
- **Claim-level citation as a structural gate**, not a prompt request: structured output where every claim
  carries attached source permalinks (same `with_structured_output` pattern as `ClassificationResult` /
  `NLIVerdict`); claims with zero citation are dropped programmatically before ever reaching storage.
- **Reuse `ai/nli.py`'s entailment check as a pre-write self-check gate** — before persisting a synthesized
  claim, verify it's actually entailed by its cited source, not just plausible. This is the same machinery M2
  already built for commitment verification, pointed at a new target.
- **Append-only, supersession-linked, never silently overwritten** — extends the principle already stated in
  `security.md` ("superseded decisions link forward rather than being rewritten") from pointers to reports.
- **Confirm-to-promote gate** — a synthesized report becomes "workspace truth" only after a human (owner or
  designated reviewer) confirms it, same UX shape as the existing ✓ Log / ✗ Dismiss pattern, one level up.
- **Contradiction requires new evidence, not just an assertion** — mirrors M2's own rule that a user's word
  alone is never sufficient signal; a dispute should trigger the same evidence-gather-and-verify pipeline, not
  a silent edit.
- **Needs its own, stricter consent tier** — persisted derived content is a bigger ask than query-time
  synthesis that's never stored; likely requires workspace-admin sign-off specifically, not just individual
  opt-in, since it affects everyone who later reads it.

**Open research questions:**
- What's prior art for "cited, versioned, contestable" knowledge stores? (RAG-with-citation systems, wiki
  version-control models, ADR tooling, academic literature on knowledge graphs for engineering orgs.)
- What's the smallest demoable slice of this for the hackathon, if any? Working idea floated this session:
  repurpose the M3 slot — cluster pointers by topic via embeddings (LangChain infra already present), auto-draft
  one small cited digest per cluster using the citation-gate + NLI self-check above, human-confirm before
  showing as anything but a draft. Needs real scoping before committing.
- Canvas API limits: how much structure/versioning can `canvases.edit`/`canvases.sections.lookup` actually
  support before you need a real datastore alongside it? Worth checking Slack's Canvas API docs for section
  size/count limits.

---

## Non-negotiables that still apply regardless of what this research concludes

From `CONSTITUTION.md` — unchanged by any of the above:
- Internal app only, no `conversations.history` backfill loops.
- Ack interaction payloads within 3 seconds; heavy work stays async.
- Never commit secrets.
- Any new persisted-content feature must still pass the "no generated sentence without a real source" test —
  the mechanisms above are how to satisfy it with something persisted, not a waiver of it.

---

## Suggested structure for the deep-research session

1. Re-read this brief + `Recorder_Full_Audit.md` + `docs/Intitial-research.md` first.
2. Research Thread 1 and 2 first (consent architecture, degradation ladder) — smaller, more scoped, more
   likely to inform what's feasible before July 13.
3. Research Thread 3 (institutional memory) as the phase-2/roadmap thesis — likely not a pre-deadline build,
   but the strongest pitch narrative if the MVP demo can gesture at it credibly.
4. Output: either an updated `PRD.md` Roadmap entry (post-M3) or a new `.claude/plans/m4-*.md` implementation
   plan, in the same format as `m2-closed-loop-verifier-plan.md` — but only once real scoping decisions have
   been made, not before.
