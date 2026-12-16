# Assessment by human lecturer

# Week 03 Prompting
- Awarded: 5b out of 5b
- Commentary: Breakdown below

## Task 1
- Awarded: 1b
- Commentary: I like the framework choice (as ROSES, ICIO, STAR...) are all very similar, you went in different directions instead; note that few-shot can easily be combined with any other framework (you just append examples to the end)

## Task 2
- Awarded: 1b
- Commentary: great report; I like the boxplot visualisation for inference times (look up violin plot - it adds extra detail to boxplot); accuracy by question type is a very nice touch

## Task 3
- Awarded: 1b
- Commentary: very good metric choice and reasoning, exactly on point for the domain of the dataset

## Task 4
- Awarded: 2b
- Commentary: nice test choice; have you tried testing normality first and then deciding on parametric vs. non-parametric test for difference significance?

# Week 04 Requirements
- Awarded: 5b out of 5b
- Commentary: Breakdown below

## Task 1
- Awarded: 5b
- Commentary: batching documents into character-count chunks is great idea how to deal with long documents; some cool features in the report - classification to functional, non-functional, constraints, and summary table, and honesty about LLMs; deterministic High priority is a cool feature to prevent LLM from overhyping some features; your feedback loop only focuses on affected items - great for budget-aware workflows; cool that you differentiate existing features; careful about line 360 in your .py file - would every restored requirement be functional?; check_coverage nicely guards against hallucinated IDs (or bullshitted, if you read on 'ChatGPT is bullshit')
- Breakdown:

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

# Week 05 Designing
- Awarded: 5b out of 5b
- Commentary: Breakdown below

## Task 1
- Awarded: 1.5b
- Commentary: the discussion has an interesting pattern of involving you by asking tricky clarifying questions - you assumed the role of someone who knows exactly what they want, well played; be careful not to be maneuvered into position of 'idiot boss' by this approach -> the boss asks you to create new MongoDB database, you suspect he just googled the name and does not really understand why it should be MongoDB, so you try to uncover him by asking "what colour should the database schema be?", and if he answers a concrete colour like "blue", you know he's just full of bullsh*t and you should ignore his decisions on the matter; I am not implying that you are the idiot boss, I am just warning that LLM might maneuver you to making decisions you actually do not need to make sometimes

## Task 2
- Awarded: 1.5b
- Commentary: I would add pross and cons of options right after the table with options, positioning them at the bottom of document feels out of place; great that ADR justifies the decision; cool that the ADR also suggests architecture inside the monolith

## Task 3
- Awarded: 2b
- Commentary: explicit requirement for iterating in the skill is great; some quality checks might also be explicitly there, as the rest of the skill is nicely detailed and structured; separate file with pitfalls is interesting - my only concern is whether they are applicable across different styles and patterns, or if the LLM will be able to think of specific pitfalls to the system in development; pity that you did not observe much improvement with the skill (at least that is the tone I picked from your report); in general, it should enable you to reproduce your results with much less effort; of course if the point is discussion, you will spend the time discussing with LLM anyway, but maybe you'll need not to explain as many things to it; the habit of storing completed (complex) tasks/sessions as skills and reusing them can help you create your own personal toolbox you can rely on

# Week 06 Implementation
- Awarded: 5b out of 5b
- Commentary: Breakdown below

## Task 1
- Awarded: 0.5b
- Commentary: CLI commands are the most reasonable option here, so nice; nice touch about deleting .git to avoid git history cluttering

## Task 2
- Awarded: 0.75b
- Commentary: great that you employ code-unit-aware file processing - AST; however, you completely discard non-code files, how to chunk those?; also, what about huge methods - would they be further chunked or is it okay to keep big chunks

## Task 3
- Awarded: 1.25b
- Commentary: TF-IDF is an okay choice for embedding, but it would be better to employ an embedding model (even if a small one, just for the sake of it); npy is certainly better choice than plain JSON, however, a vector database would have been even better

## Task 4
- Awarded: 0.5b
- Commentary: cosine for vector similarity is the default, but usually also the best, so nice; it is okay to retrieve chunks that are seemingly irrelevant - that may be useful for enforcing repository level consistency (perhaps intentionally including a few low-score matches might explicitly enforce this?)

## Task 5
- Awarded: 1b
- Commentary: nice that the pipeline worked for most cases; great that you investigate failure causes

## Bonus 1
- Awarded: 1b
- Commentary: deterministic dependancy (relevant) code + vector-based similarity code + deterministic tests retrieval combo is great for this kind of tasks; careful - e.g. 'main' method might expand into the whole repository - this would require some constraint enforcements; the feedback loop is also nice; great touch about switching vector retrieval based on repository size 

# Week 08 Dissecting
- Awarded: 5b out of 5b
- Commentary: your approach works, it appends to system prompt, note that for claude code, system prompt can also be modified (claude --append-system-prompt) or fully replaced (claude --system-prompt) via CLI; task 2 - the slash command is okay - did you also try running it?; task4 - I also found https://github.com/anthropics/claude-code/issues/27359 but perhaps overkill for this lab

## Task 1 - System prompt
- Awarded: 0.5b

## Task 2 - Slash command
- Awarded: 0.5b

## Task 3 - AGENTS.md
- Awarded: 0.5b

## Task 4 - Profile / mode
- Awarded: 0.5b

## Task 5 - Skill
- Awarded: 0.5b

## Task 6 - Subagents
- Awarded: 0.5b

## Task 7 - MCP tools
- Awarded: 0.5b

## Task 8 - Rules
- Awarded: 0.5b

## Task 9 - Stored configuration
- Awarded: 1b

## Task 10 - Bonus: typical LLM workflow
- Awarded: 0b
