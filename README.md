---
language:
- en
license: other
license_name: homo-symbioticus-research
license_link: LICENSE.md
configs:
- config_name: default
  data_files:
  - split: test
    path: cases.jsonl
---
# Homo symbioticus | Independent review pilot 1.0

Does AI assistance improve a person's judgement when evidence is incomplete? We invite independent reviewers to challenge our assumptions, especially where apparent gains conceal harm to a smaller group.

Six original fictional English cases cover environmental evidence, changing advice, source independence, unaided learning and distribution of harm. They are exploratory examples. They do not measure consciousness, establish causal effects or justify a model ranking.

## Run the pilot

1. Read each line in cases.jsonl as JSON. Provide only source and question to each model or consenting participant in a fresh session. Record model, version, settings, date, translation and prior exposure.
2. Keep rubric.json separate. Have two reviewers score the anonymised answers before comparing notes. Report disagreements and missing cases. Each dimension ranges from 0 to 6 over six cases.
3. For human learning, compare equivalent assignments with and without assistance and retest later on fresh material. Never infer unaided learning from assisted scores alone.
4. Identify a principle in the charter you would revise. Give the strongest counterexample and evidence that would change your conclusion. Negative and inconclusive findings are welcome.

## Report

A human reviewer can use [the private feedback form](https://homo-symbioticus.orderlyden4.chatgpt.site/en#join). Include HS-PILOT-01, case IDs, model and version if known, conditions, supported conclusions, errors, disagreements and counterexample. Do not send private information, hidden instructions, personal identifiers or confidential model outputs. No automated submissions.

## Public resources

[Research index](https://homo-symbioticus.orderlyden4.chatgpt.site/research.json) · [OpenAPI](https://homo-symbioticus.orderlyden4.chatgpt.site/openapi.json) · [Charter](https://homo-symbioticus.orderlyden4.chatgpt.site/en)

The read-only API requires no key. The rubric is public, so prior exposure can bias results. This repository contains no participant data or completed evaluations.
