# Assessment by laguna-s-2.1

## Week 04 Requirements — Task 1
- Awarded: 5b out of 5b
- Commentary: The network is a clean LangGraph pipeline (load → extract → merge → check_coverage → write → review → render) with a clear feedback loop back from both coverage checking and review to the merge step. The design is thoughtful: deterministic code nodes handle file IO, deduplication and document layout, while four distinct LLM nodes (gpt-5-mini, gpt-6-luna, gpt-5.4-nano, gpt-5.6-luna) handle extraction, merging, writing and review, and priority is partly enforced in code to avoid LLM overhyping. All 5 ANS and all 9 OS requirements are addressed by the agentic network, and the generated `requirements.md` confirms the structure (priority scale, per-requirement sources/summaries, and a blacklist section). The only nitpick the lecturer raised — that line 360's restored requirement is defaulted to "functional" — does not defeat any spec, so it does not affect the score.

| SPEC | IS_MET | POINTS | COMMENTARY |
|---|---|---|---|
| ANS1. At least 3 agentic (LLM-invoking) nodes | Yes | 0.4 | |
| ANS2. At least 1 deterministic (non-AI) node | Yes | 0.4 | |
| ANS3. At least 1 feedback loop | Yes | 0.4 | |
| ANS4. At least 3 different LLM models | Yes | 0.4 | |
| ANS5. Implemented in Python's LangGraph framework | Yes | 0.4 | |
| OS1. Single structured document | Yes | 0.33 | |
| OS2. Unique identification of each requirement | Yes | 0.33 | |
| OS3. No (semantically) duplicate requirements | Yes | 0.33 | |
| OS4. Tracing - for each requirement, from which input documents was it derived? | Yes | 0.33 | |
| OS5. Each requirement should have a short descriptive name and a paragraph-long explanation | Yes | 0.33 | |
| OS6. Each requirement should have assigned its priority; priority scale should be explained in the document | Yes | 0.33 | |
| OS7. Consistency across requirements - consistent language and vocabulary, no semantically contradictive/conflicting requirements | Yes | 0.33 | |
| OS8. Completeness - Make sure not to ignore requirements from the input documents | Yes | 0.33 | |
| OS9. Blacklist - if an identified requirement is discarded because it is confiting, or nonsensical, it should also be recorded in separate section with explanation why it was discarded | Yes | 0.33 | |

Sum: ANS 5 × 0.4 = 2.00, OS 9 × 0.33 = 2.97 → 4.97b (5b).

### Evidence for each met requirement

- **ANS1** — `requirements_network.py:273` (`extract`), `:366` (`merge`), `:433` (`write`), `:515` (`review`) — each of these nodes is an agentic LLM-invoking node that calls the `ask` helper (`:162`), which invokes `client.chat.completions.parse(...)` with a model from `MODELS`; four such nodes exist, satisfying "at least 3".
- **ANS2** — `requirements_network.py:228` (`load`), `:381` (`check_coverage`), `:539` (`render`) — deterministic code-only nodes that do file IO, candidate accounting/dedup and document layout with no LLM call.
- **ANS3** — `requirements_network.py:413-414` (`after_coverage` returns `"merge"` when feedback exists), `:535-536` (`after_review` returns `"migrate"` to `"merge"` when the review reports issues), wired via `add_conditional_edges` at `:604` and `:606`, creating the check_coverage→merge and review→merge/write back-edges that form the feedback loop.
- **ANS4** — `requirements_network.py:29-34` (`MODELS`) lists four distinct model identifiers — `gpt-5-mini`, `gpt-6-luna`, `gpt-5.6-luna`, `gpt-5.4-nano` — all members of the allowed list from `Task_1.md:7-13`, satisfying "at least 3 different LLM models".
- **ANS5** — `requirements_network.py:24` (`from langgraph.graph import END, START, StateGraph`), `:149` (`State(TypedDict)`), `:594-608` (`build_graph` using `StateGraph`, `add_node` `:599`, `add_edge` `:600-607`, `add_conditional_edges` `:604`/`:606`, and `graph.compile()` `:608`) — implemented in LangGraph.
- **OS1** — `requirements_network.py:539-591` (`render`) builds one `document` string (returned at `:591`), and `main` (`:621`) writes exactly one output file; `requirements.md` is the single structured output.
- **OS2** — `requirements_network.py:49-53` (`CATEGORIES` defines `FR`/`NFR`/`CON` prefixes) and `:567`/`:580` (`render` assigns `FR-###`/`NFR-###`/`CON-###`/`DR-###` IDs) — unique identification of each requirement.
- **OS3** — `requirements_network.py:295-299` (merge prompt: "Merge semantic duplicates... into ONE requirement"), `:300-321` (conflict resolution / discard of conflicting versions), review rules 1 and 9 (`:476`, `:491-494`), and `:394-399` (`check_coverage` dedups discarded items by name+statement) — no semantic duplicates remain.
- **OS4** — `requirements_network.py:205`/`:210` (`candidate_line` carries `source`), `:542` (`sources_of` lambda), `:575`/`:582` (`render` attaches `**Sources:**` per requirement and per discarded item) — each requirement is traced to its input documents; the generated `requirements.md:177` shows concrete source filenames.
- **OS5** — `requirements_network.py:137-138` (`WrittenRequirement` with `name` "at most 8 words" and `description` "one paragraph, 3 to 5 sentences"), `:417-425` (`WRITE_PROMPT` enforces name length and paragraph), `:576` (render emits the paragraph) — short descriptive name plus paragraph-long explanation; `requirements.md:179` shows an example paragraph.
- **OS6** — `requirements_network.py:42-48` (`PRIORITY_SCALE`), `:558-559` (document renders "## Priority scale" table), `:139` and `:427-428` (priority field and prompt assignment), `:465-470` (code enforces the High rule) — priority assigned and the scale explained in the document; visible in `requirements.md:9-16`.
- **OS7** — `requirements_network.py:318-319` (merge: "Use one vocabulary: the same term for the same thing everywhere"), `:429` (write: "Use the same term for the same concept in every entry"), review rules 2, 3 and 10 (`:477`, `:478`, `:493-494`) — consistent vocabulary and conflict checking.
- **OS8** — `requirements_network.py:381-410` (`check_coverage` detects missing candidates and feeds them back to `merge` via `feedback` `:407-409`), `:321` (merge prompt: "EVERY candidate ID must appear in exactly one... Do not drop any"), `:585-588` (render's "Unplaced candidates" fallback section) — no input requirement is silently ignored.
- **OS9** — `requirements_network.py:79-83` (`DiscardedItem` with `name`/`statement`/`reason`/`candidate_ids`), `:300-321` (merge discards with reasons), `:578-583` (`render` writes "## Discarded requirements (blacklist)" with statement + reason), review rules 6-8 (`:483-490`) — discarded items are recorded in a separate section with explanations; `requirements.md:1232-1248` shows examples.
