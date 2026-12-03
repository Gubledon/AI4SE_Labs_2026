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
