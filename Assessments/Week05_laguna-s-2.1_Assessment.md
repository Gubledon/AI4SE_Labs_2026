# Assessment by laguna-s-2.1

## Week 05 Designing — Task 1
- Awarded: 1.5b out of 1.5b
- The discussion notes cover three genuinely distinct architectures for the CDC shop (hardware-store e-shop): a modular monolith, three services behind an API gateway, and an event-driven design with CQRS on a RabbitMQ broker. The session opens with a structured read of the 25 user stories and an upfront gap analysis — no traffic/size numbers, no named provider or carrier, no stock story, and the "distributed system" label explicitly challenged as unjustified by any story. Each architecture follows the same disciplined pattern: a short outline, one round of design decisions captured as alternating "Me:" / "Assistant:" turns, a failure-scenario quiz, and a carry-forward of earlier choices. The core checkout-and-payment flow is walked step by step through all three, and the low-level pain points are concrete: webhook idempotency via a unique event ID, committing before replying 200, signature verification on the raw body, the cart-lock checkout race and double-click guard, price snapshots copied into order items, outbox-and-dead-letter-queue discipline, and competing consumers reordering events.

Praise: the notes are unusually thorough — each architecture includes a failure-scenario quiz, the checkout flow is threaded through all three, and the user's earlier decisions are consistently carried forward (e.g. "webhook only" becomes an outbox the moment payment and order split into separate services). The explicit "did I actually understand the architecture" checks and the reference to low-level pitfalls show real depth rather than surface listing.

Weakness hint: the notes are dense (139 lines) and blend the student's decisions with the assistant's narration, which makes it harder for a skimmer to separate what the user decided from what the assistant explained. The format also predates the skill and lacks the timed, structured headers the later rerun uses.

Improvement suggestion: add a lightweight summary table (architecture × key trade-offs × painful parts) near the top for quick orientation, and adopt the timed, sectioned notes format from the skill so later readers can skim the decisions without parsing the full prose.

## Week 05 Designing — Task 2
- Awarded: 1.5b out of 1.5b
- The ADR discussion notes show four drafts, each driven by a specific user request and a concise assistant adjustment, and the final `ADR-001-cdc-architecture.md` is a complete MADR: context, decision drivers, considered options, a drivers × options comparison table, the chosen outcome with a Mermaid diagram, per-decision bullets, good/bad consequences, assumptions, not-decided-here, revisit triggers, and pros/cons per option. The iteration is visible and sensible — the user asks for a comparison table and diagram in draft 2, refines the double-click guard and the "uncrossed cart" provider check in draft 3, and adjusts the expiry-before-cancel ordering and the "treated as paid" semantics in draft 4. The conversation was recorded in the same notes format as Task 1 and kept in sync with the ADR.

Praise: the ADR is genuinely complete and not boilerplate — it includes a "Bad" consequence that a reviewer may read "distributed" literally, assumptions for screens no story asks for (merchant shipment view, order-refund/reinstate view), and revisit triggers that map concrete conditions to the other options.

Weakness hint: beyond the Mermaid diagram of the chosen monolith, the two rejected alternatives are described only in prose, which makes the trade-off comparison less immediate than it could be.

Improvement suggestion: add a small component view for the alternatives (or extend the comparison table with a "complexity" or "pain points" row) and link each design decision back to a section/turn in the discussion notes for traceability.

## Week 05 Designing — Task 3
- Awarded: 2b out of 2b
- The skill is created in `architecture-decision/` as three files: `SKILL.md` (the two-phase workflow — architecture discussion then ADR — with explicit rules for the notes format, the AskUserQuestion protocol, one question round per step, and conflict checks), `adr-template.md` (a filled MADR template), and `pitfalls.md` (a reusable catalogue of low-level problems and fixes organized by payments/webhooks, data/checkout, services, and events/CQRS). The skill was then used in a new session: `with_skill/` contains fresh Task 1 and Task 2 notes, a regenerated ADR, and a `comparison_report.md` that tabulates turns, question rounds, ADR drafts, and quiz accuracy, and explains what changed (right-format notes from the first line, table and diagram present in draft 1, fewer process corrections).

Praise: the skill is unusually well-structured for a student submission — it doesn't just restate "write an ADR" but encodes the interaction protocol (two-to-four options with a "(Recommended)" pick, one exchange per question, no reasoning backfilled into "Me:" turns) and the failure-mode knowledge from Task 1 into `pitfalls.md`. The conflict checks (double-click guard, slow external calls under locks, late payments on cancelled orders) are exactly the kind of hardening that prevents the assistant from quietly introducing regressions during iteration.

Weakness hint: the comparison report honestly acknowledges that it can't fully isolate the skill's benefit — it was the student's second time on CDC, `pitfalls.md` already carried first-run conclusions, and the recommended option was taken in all twenty design questions. The first run's timing is also not recorded.

Improvement suggestion: to strengthen the before/after comparison, run a third trial on a new project (not CDC) with randomized skill order and recorded timings for both runs, so the skill's effect can be separated from second-time familiarity.

| Task | IS_MET | POINTS | COMMENTARY |
|---|---|---|---|
| Task 1 — Architecture discussion with ≥3 different architectures, trade-offs, and low-level implementation pain points | Yes | 1.5b |  |
| Task 2 — ADR created, iterated, and inspected, with conversation record | Yes | 1.5b |  |
| Task 3 — Skill created and used to reproduce tasks, with a comparison report | Yes | 2b |  |

### Evidence for each met requirement

**Task 1** — `Task_1/discussion_notes.md:13,51,81` — Three architectures (modular monolith, three services behind a gateway, event-driven with CQRS) discussed in dedicated sections with outlines, design decisions, quizzes, and a checkout walkthrough — each with explicit trade-offs and low-level pain points (e.g. line 49 "commit first, reply 200 last", line 115 "version number on each event", line 45 webhook-during-outage scenario).

**Task 2** — `Task_2/ADR-001-cdc-architecture.md:29,43` — A complete MADR-format ADR with a drivers × options comparison table and a Mermaid diagram of the chosen architecture, derived from four iterated drafts recorded in `Task_2/discussion_notes.md:17-36`.

**Task 3** — `Task_3/architecture-decision/SKILL.md:1-113` — A skill that captures the two-phase workflow (architecture discussion + ADR), the notes protocol, and the question/conflict rules; used in a new session as shown in `Task_3/with_skill/task1_discussion_notes.md` and `task2_discussion_notes.md`, with results compared in `Task_3/comparison_report.md`.
