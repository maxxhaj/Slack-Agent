# Research Findings: Recorder Phase 2 — Consent-Tiered AI + Institutional Memory

Companion to `.claude/plans/phase2-research-brief.md` (the brief this responds to). This is the "fresh
session doing deep research" the brief asked for. Findings only — no scoping decisions or implementation
plan yet, per the brief's own suggested structure. **Timeline flag: today is 2026-07-10, hackathon
submission closes 2026-07-13 — 3 days out.** Anything below beyond a same-day slice is roadmap, not
build-now, per `PRD.md`'s own cut order (M3 first, then M2 scope, before ever touching M1a/M1b).

---

## Thread 1 — Consent-tiered permission architecture

**Slack's own current model confirms the brief's approach is the right one to imitate, not invent.**
Slack's April 2025 policy update states customer data is never used to train generative models without
affirmative opt-in, AI only ever operates on data a user already has permission to see (permissions are
always enforced), and Slack ships its own admin-level AI Exclusions feature (restrict AI from specific
channels/canvases/lists) on top of the No-one/Specific/Everyone-except/Everyone admin switch. Source:
[Slack Privacy Principles](https://slack.com/trust/data-management/privacy-principles), [Slack AI feature
access](https://slack.com/help/articles/28244420881555-Manage-access-to-AI-features-in-Slack).

**Prior art at Glean** (the closest comparable) leans entirely on *inherited* permissions rather than a
distinct consent layer: real-time enforcement of existing enterprise permissions, role-based access
mirroring org hierarchy, audit logs, and (newer) "active governance" that scans for oversharing and
auto-hides sensitive data before it surfaces in search. Notably, Glean's public material has **no
documented per-user opt-in consent UX** — it treats "you already had access" as sufficient, which is a
materially different posture than Recorder's brief, which wants an *additional* opt-in layer on top of
access. Source: [Glean security](https://www.glean.com/security), [Glean data governance
blog](https://www.glean.com/blog/data-gov-product-blog). No public prior art was found for Guru or Tettra
implementing anything resembling a distinct per-user AI-consent toggle — this genuinely looks like
underserved ground, not a solved problem with an existing pattern to copy wholesale.

**GDPR angle is a real open question, not a solved one.** General guidance is consistent that consent must
be specific, informed, and freely given per distinct processing purpose — but nothing found directly
addresses the workplace-chat case of admin-level consent vs. individual message-author consent carrying
independent legal weight. This is exactly the kind of question the brief flagged as needing "possibly a
real lawyer" — nothing in this research changes that; treat it as unresolved.

**Implication for scoping:** since no clean prior art exists to copy, the brief's own idea of reusing
Slack's exact 4-way admin vocabulary (rather than inventing new language) is the pragmatic move — it's
already a UI users recognize, and it sidesteps having to invent and justify a novel consent taxonomy under
a 3-day clock.

---

## Thread 2 — Graceful-degradation ladder

**The regex-vs-LLM tradeoff is real and well-documented, and it cuts in a specific, useful direction.**
Rule-based/regex classifiers consistently show high precision with capped recall — one study found ~100%
precision at 55% recall for simple regex, rising to 93–95% precision/recall for more sophisticated
rule-sets, while DNN/LLM classifiers showed higher recall but meaningfully lower precision (~53% precision
in the same comparison) — i.e., **regex tends to produce fewer false positives, LLMs catch more true
positives at the cost of more false alarms.** For document-classification tasks specifically, one
comparison found regex-only at 52.7% accuracy vs. 95% for an LLM approach, with the gap concentrated in
unstructured/narrative categories — exactly the shape of "let's go with X" / "we decided to Y" phrasing
Recorder's classifier handles, which is inherently unstructured natural language, not a fixed-format field
like an AWS key or SSN. Source: [regex COVID classification
study](https://arxiv.org/pdf/2102.09507), [Helicone LLM classification
guide](https://www.helicone.ai/blog/text-classification-with-llms).

**Reading for Thread 2's open question:** a zero-LLM regex tier-1 fallback is very likely to be
high-precision-but-low-recall in practice — it will confidently catch verbatim trigger phrases ("we
decided to," "final call") but silently miss paraphrased or implicit decisions, which is arguably the
*safer* failure mode for a trust-sensitive fallback (silence over false accusation), but it will feel
noticeably worse than the Gemini tier and should be framed to users as reduced capability, not equivalent
capability with different infra.

**Small on-device models are a real, current option, not vaporware.** Gemma 3 4B runs in 4-bit quantization
on consumer Apple M-series / Snapdragon hardware at 20–30 tokens/sec and is explicitly positioned for
privacy-sensitive on-device classification/summarization. This gives Thread 2's "tier 1.5" (better than
regex, still zero external-infra) a concrete, shippable-today candidate if it's ever prioritized — but
integrating and validating a local quantized model is realistically a **post-hackathon** effort, not a
3-day one. Source: [DeployBase 2026 small LLM roundup](https://deploybase.ai/articles/best-small-llm),
[on-device LLM state of the union 2026](https://v-chandra.github.io/on-device-llms/).

---

## Thread 3 — Institutional memory: persisted, grounded, contestable reports

**Citation-grounded RAG is a mature, well-trodden pattern** — grounded/cited generation traceable to source
chunks without fine-tuning is standard practice, and "GroundedKG-RAG"-style approaches that explicitly tie
every graph node/edge back to a source sentence are close in spirit to the brief's "claim-level citation as
a structural gate." This validates the brief's mechanism (structured output + per-claim citations, drop
anything uncited) as sound, current practice rather than a novel invention. Source:
[GroundedKG-RAG paper](https://arxiv.org/abs/2604.04359), [Atlan: knowledge graph vs RAG
2026](https://atlan.com/know/knowledge-graphs-vs-rag-for-ai/).

**ADR tooling directly validates the brief's append-only/supersession model.** The established ADR
convention (Nat Pryce's adr-tools, Log4brains, Microsoft/AWS guidance) is unanimous: never edit an accepted
record, write a new one that supersedes it and link forward, and version the whole set in git. This is
exactly `CONSTITUTION.md`'s existing "superseded decisions link forward" rule — Thread 3 isn't proposing
anything structurally new, just applying an existing, well-proven ADR discipline to synthesized reports
instead of individual decisions. Source: [adr.github.io](https://adr.github.io/), [Understand Legacy
Code: ADR esteem](https://understandlegacycode.com/blog/earn-maintainers-esteem-with-adrs/).

**Concrete, previously-undocumented Canvas API constraint found:** `canvases.edit` accepts **exactly one
operation per API call** — attempting to batch multiple section inserts/deletes in a single `changes` array
throws `invalid_arguments` ("no more than 1 items allowed"), a limit not stated in Slack's own official
docs and only documented by a third party who hit it in production. Canvas tables are separately capped at
300 cells per table. **This materially changes Thread 3's feasibility math**: persisting one cited digest
per topic cluster (the brief's own floated M3-repurposing idea) means one Canvas API call *per section
change*, not one call per digest — for N clusters with rich per-claim citations, that's N-plus API calls
with amount-unknown rate-limit exposure, and needs pacing (delays between calls) built in from the start,
not discovered under time pressure later. Source: [canvases.edit
docs](https://docs.slack.dev/reference/methods/canvases.edit/), [production workaround writeup for the
one-change limit](https://www.joshuadanpeterson.me/posts/slack-api-secrets-overcoming-the-canvas-editing-one-change-limit).

---

## Cross-cutting takeaways

1. **Thread 1 has no clean prior art to copy** — Glean's model is "inherited permissions," not "additional
   opt-in," so Recorder's consent-tier idea would be somewhat novel rather than a known pattern. That's a
   scoping risk, not a research gap — more digging won't produce prior art that doesn't exist.
2. **Thread 2's regex/LLM tradeoff is well-quantified**: expect a real capability drop in fallback mode
   (missed paraphrased decisions), which should be disclosed to users rather than presented as equivalent.
3. **Thread 3's mechanisms are all independently validated** (citation-gated RAG, ADR supersession) — the
   real new risk this research surfaced is **operational**: the Canvas one-op-per-call limit means the
   "small demoable slice" the brief floated (cluster + one digest per cluster) is more API-call-heavy than
   it looks on paper, and should be scoped with that limit in mind if it's ever attempted.
4. **Given the 3-day runway to July 13**, none of Threads 1–3 look like same-window build candidates
   without cutting into M1a/M1b — consistent with the brief's own framing of this as roadmap/pitch-narrative
   material, not a pre-deadline build. Recommend treating this findings doc as `PRD.md` Roadmap
   (post-M3) input, not drafting a `.claude/plans/m4-*.md` build plan, unless the hackathon deadline
   changes.

## Sources

- [Slack Privacy Principles](https://slack.com/trust/data-management/privacy-principles)
- [Manage access to AI features in Slack](https://slack.com/help/articles/28244420881555-Manage-access-to-AI-features-in-Slack)
- [Glean security](https://www.glean.com/security)
- [Glean active data and AI governance](https://www.glean.com/blog/data-gov-product-blog)
- [Regular Expressions for Fast-response COVID-19 Text Classification](https://arxiv.org/pdf/2102.09507)
- [Text Classification with LLMs (Helicone)](https://www.helicone.ai/blog/text-classification-with-llms)
- [Best Small LLMs in 2026 (DeployBase)](https://deploybase.ai/articles/best-small-llm)
- [On-Device LLMs: State of the Union, 2026](https://v-chandra.github.io/on-device-llms/)
- [GROUNDEDKG-RAG paper](https://arxiv.org/abs/2604.04359)
- [Knowledge Graph vs RAG 2026 (Atlan)](https://atlan.com/know/knowledge-graphs-vs-rag-for-ai/)
- [Architectural Decision Records](https://adr.github.io/)
- [Earn future maintainers' esteem by writing simple ADRs](https://understandlegacycode.com/blog/earn-maintainers-esteem-with-adrs/)
- [canvases.edit method docs](https://docs.slack.dev/reference/methods/canvases.edit/)
- [Slack API Secrets: Overcoming the Canvas Editing One-Change Limit](https://www.joshuadanpeterson.me/posts/slack-api-secrets-overcoming-the-canvas-editing-one-change-limit)
