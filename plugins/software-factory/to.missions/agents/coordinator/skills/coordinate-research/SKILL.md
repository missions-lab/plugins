---
name: coordinate-research
description:
  Gathers fresh evidence to answer a question, including a question about a
  security finding. Uses the original worker when possible. Makes no changes.
---

# Research a question

## Overview

Use this for fresh investigation. Answer from existing findings and handle
simple lookups directly. Use `coordinate-ci-diagnosis` for failed checks and
`coordinate-incident` for incident response.

## Parameters

- **question** (required) What the person wants to establish.
- **evidence** (optional) Prior findings, sources and relevant revisions.

**Getting inputs** Read the request and previous decisions. Ask together for
any missing sources or scope needed to investigate.

## Stages

### research

**When** Answering the request requires new evidence. For a side question
during another stage, leave that stage in place.

**Steps**

1. Ask the worker who did the work. If there is no available owner, give
   the investigator the question and relevant evidence.
2. Check the returned sources, conclusions and limits against the request.

**Constraints** You MUST leave files, labels and external records unchanged.
A recommendation gives no permission to implement it.

**Outcome** The answer cites its sources and identifies material gaps.

**Next** Return the findings. Finish a standalone question when answered.
If a missing fact prevents an answer, ask for it and resume with the same
worker when available.

## Examples

“Is the reported vulnerability reachable here?” Check the affected code
and report the evidence without starting another full scan.

## Troubleshooting

If a cited source is inaccessible, request a verifiable alternative or
explain which part of the answer remains uncertain.
