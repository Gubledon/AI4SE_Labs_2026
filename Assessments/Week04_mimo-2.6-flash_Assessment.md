# Assessment by mimo-2.6-flash

## Week 04 Requirements — Task 1
- Awarded: 5b out of 5b
- Commentary: The network (`requirements_network.py`) is a seven-node LangGraph pipeline (load → extract → merge → check_coverage → write → review → render) with two genuine feedback loops and four distinct LLM models, plus three deterministic nodes. Tracing and ID assignment are done in code so the model cannot invent sources, and the checklist-driven review node systematically addresses the OS specs (duplicates, conflicts, vocabulary, blacklist, priority scale). All 5 ANS and all 9 OS requirements are met; the main blemishes (a few near-duplicate discarded entries such as DR-016/DR-017, and one nonsense detail the report itself flags in FR-008) do not violate any spec, since each spec is addressed by a dedicated element of the network.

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

### Evidence for each met requirement

**ANS1** - `Week_04_Requirements/Task_1/requirements_network.py:273,366,433,515` — `extract()`, `merge()`, `write()`, `review()` — four separate nodes each call `ask()` which invokes the OpenAI API via `client.chat.completions.parse`, exceeding the minimum of three agentic nodes.

**ANS2** - `Week_04_Requirements/Task_1/requirements_network.py:228,381,539` — `load()`, `check_coverage()`, `render()` — three nodes contain only deterministic code (file reading/chunking, candidate-ID set arithmetic, document assembly) with no LLM call.

**ANS3** - `Week_04_Requirements/Task_1/requirements_network.py:604,606` — `add_conditional_edges("check_coverage", after_coverage, ["merge", "write"])` and `add_conditional_edges("review", after_review, ["merge", "render"])` — `check_coverage` sends unplaced candidates back to `merge` as feedback (lines 405-409) and `review` routes its issues back to `merge`/`write` (lines 524-531), i.e. two feedback loops where one node checks another's output.

**ANS4** - `Week_04_Requirements/Task_1/requirements_network.py:29-34` — `MODELS = {"extract": "gpt-5-mini", "merge": "gpt-6-luna", "review": "gpt-5.6-luna", "write": "gpt-5.4-nano"}` — four distinct models (all from the allowed list), with the reviewer deliberately a different model from the one it checks.

**ANS5** - `Week_04_Requirements/Task_1/requirements_network.py:594-608` — `build_graph()` — builds a `StateGraph(State)` with `add_node`, `add_edge`/`add_conditional_edges`, then `graph.compile()` invoked at line 620; `langgraph==1.2.16` is pinned in `requirements.txt:1`.

**OS1** - `Week_04_Requirements/Task_1/requirements_network.py:539-591` — `render()` — produces one Markdown document (`requirements.md`) containing header, priority scale, summary table, FR/NFR/CON sections, and blacklist; `main()` writes it as a single file (line 621).

**OS2** - `Week_04_Requirements/Task_1/requirements_network.py:564-567` — `f"{prefix}-{number:03d}"` in `render()` — IDs are assigned deterministically in code per category (`FR-001…FR-130`, `NFR-001…NFR-011`, `CON-001…CON-009`, `DR-001…DR-027` in `requirements.md`), unique across the document.

**OS3** - `Week_04_Requirements/Task_1/requirements_network.py:295-299` — `MERGE_PROMPT` "Merge semantic duplicates (same need, different words or sources) into ONE requirement" — plus review rule 1 (line 476), rule 9 (lines 491-492), and the `combine` patch operation (lines 344-348) give three explicit mechanisms against semantic duplicates, and the output shows no duplicate requirement pairs.

**OS4** - `Week_04_Requirements/Task_1/requirements_network.py:283,542,575` — `candidates.append({"source": chunk["source"], ...})`, `sources_of = lambda ids: ...`, `f"**Sources:** {', '.join(...)}"` — each extracted candidate carries its source file in code, merge only moves candidate IDs, and `render` resolves IDs to file paths, so every requirement in `requirements.md` (e.g. FR-001's four sources, line 177) lists the input documents it derives from without model involvement.

**OS5** - `Week_04_Requirements/Task_1/requirements_network.py:137-138,419-425` — `WrittenRequirement.name`/`description` and `WRITE_PROMPT` — the prompt requires a name "at most 8 words" and "one paragraph of 2 to 4 sentences", and the output entries (e.g. FR-016, requirements.md lines 279-284) each have a short Title Case name and a multi-sentence paragraph.

**OS6** - `Week_04_Requirements/Task_1/requirements_network.py:42-48,558-559` — `PRIORITY_SCALE` and its rendering — every requirement gets High/Medium/Low (High enforced in code at lines 459-470), and the document prints the full scale table ("## Priority scale", requirements.md lines 9-15) explaining each level.

**OS7** - `Week_04_Requirements/Task_1/requirements_network.py:318-319,477-479` — `MERGE_PROMPT` "Use one vocabulary: the same term for the same thing everywhere" and `REVIEW_PROMPT` rules 2 and 3 (conflicts, consistent language) — the merge prompt resolves conflicting values by authority and unifies terms, the reviewer re-checks conflicts and vocabulary, and the output consistently phrases every statement as "The system shall ..." with the null-inclusion conflict settled in FR-015 and its losing variant recorded in DR-003.

**OS8** - `Week_04_Requirements/Task_1/requirements_network.py:259,321,381-410,585-588` — `EXTRACT_PROMPT` "Completeness matters more than brevity", `MERGE_PROMPT` "EVERY candidate ID must appear in exactly one requirement or one discarded item", `check_coverage()`, and the "Unplaced candidates" fallback section — the deterministic coverage loop returns unplaced candidates to merge (max 2 rounds) and any leftovers would still be printed, so input material cannot silently disappear; no unplaced section was needed in the final run.

**OS9** - `Week_04_Requirements/Task_1/requirements_network.py:79-88,300-317,483-490,578-583` — `DiscardedItem` schema, merge discard rules, review rules 6-8, and the `## Discarded requirements (blacklist)` section in `render()` — the output contains a separate blacklist of 27 entries (requirements.md lines 1228-1393), each with sources, statement, and an explicit reason (e.g. DR-003 conflicting decision, DR-004 project-process items, DR-018 existing canned reports).
