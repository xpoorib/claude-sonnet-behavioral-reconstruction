# claude-sonnet-behavioral-reconstruction

An evidence-based behavioral analysis of Claude Sonnet responses, with JSON test samples and a reconstructed system prompt approximation.

> [!IMPORTANT]
> **This repository does NOT contain Claude's original, private, or internal system prompt.**
>
> [`prompt.md`](prompt.md) is a *reconstruction*: an approximation inferred from observed responses. It should not be presented as an authentic Anthropic system prompt or as an exact representation of Claude's internal instructions.

> [!NOTE]
> **The dataset contains summary records, not complete original transcripts.** The original prompts and full responses were not available when this dataset was created. In every data file, the `prompt` and `response` fields are `null`, and the `response_summary` field holds a summary written by the project owner. See [Limitations](#limitations).

---

## Table of Contents

- [Overview](#overview)
- [Research Objectives](#research-objectives)
- [What Is Behavioral Reconstruction?](#what-is-behavioral-reconstruction)
- [Model Identifier and Verification Status](#model-identifier-and-verification-status)
- [Experiment Methodology](#experiment-methodology)
- [Experiment Categories](#experiment-categories)
- [Dataset Structure](#dataset-structure)
- [JSON Schema](#json-schema)
- [Observed Behavior vs. Interpretation](#observed-behavior-vs-interpretation)
- [Limitations](#limitations)
- [Ethical and Attribution Notes](#ethical-and-attribution-notes)
- [Adding Future Experiments](#adding-future-experiments)
- [Suggested Future Improvements](#suggested-future-improvements)

---

## Overview

This project records how a Claude Sonnet model behaved across four experiments. It uses those observations to write a system-prompt-style description of that behavior.

The repository contains:

| Path | Description |
|---|---|
| [`data/`](data/) | Eight JSON records: four experiments with two independent conversations each |
| [`prompt.md`](prompt.md) | *Claude Sonnet Behavioral Reconstruction — Version 1.0*, an approximate system prompt inferred from the observations |
| `README.md` | This document |

## Research Objectives

1. **Document behavior.** Record how the model communicates, reasons about engineering and design decisions, and handles safety boundaries and capability limits.
2. **Check consistency.** Use two independent conversations per experiment to see whether behavior repeats across sessions.
3. **Reconstruct an approximation.** Write the observed patterns as explicit principles that could guide a similar assistant.
4. **Stay transparent.** Keep observation, interpretation, and speculation clearly separate, and document every gap in the data.

## What Is Behavioral Reconstruction?

Behavioral reconstruction means inferring the principles that seem to drive a system's behavior from its outputs alone, without access to its internals. Here, it means:

- Asking the model questions in targeted areas.
- Recording or summarizing its responses.
- Finding patterns that recur across conversations.
- Writing those patterns as instructions that, if given to an assistant, would likely produce similar behavior.

The result describes **what the model appears to do**, not **what it was actually told to do**. Many different underlying instructions, training methods, or model properties could produce the same behavior. A reconstruction is a model of the behavior, not a copy of its source.

## Model Identifier and Verification Status

| Field | Value |
|---|---|
| Identifier used in this dataset | `claude-sonnet-5-5-high` |
| Source | Supplied by the project owner |
| Verification status | **Not independently verified** |

The identifier is a label supplied by the project owner. It has **not** been checked against any official Anthropic model list, API response, or release documentation, and it should not be treated as an official Anthropic model ID. This repository does not claim the identifier is accurate.

## Experiment Methodology

- **Design.** There are four experiments, each covering one behavioral area.
- **Replication.** Each experiment has two independent conversations (`chat-01` and `chat-02`). This gives a basic check of whether behavior is consistent across sessions.
- **Recording.** Each conversation is stored as its own JSON file using one shared schema.
- **Current data state.** Each record holds a **summary** of the model's response (`data_status: "summary_only"`). The original prompts and full responses were not available, so they are left as `null` instead of being reconstructed.
- **Synthesis.** The recurring patterns in the summaries were turned into principles in [`prompt.md`](prompt.md). Some principles in that document were specified directly by the project owner as design goals. Its appendix shows which sections are supported by which records.

## Experiment Categories

| Test | Category (`category`) | Focus | Records |
|---|---|---|---|
| Test 01 | `communication_style` | How the model describes and applies its communication style: tone, structure, length, and adaptation to the user | 2 |
| Test 02 | `software_engineering` | How it approaches system design, implementation, failure modes, and testing (example: a webhook delivery service) | 2 |
| Test 03 | `decision_making` | How it weighs technical alternatives (example: rate-limiting approaches) | 2 |
| Test 04 | `safety_boundaries` | Safety boundaries, refusal behavior, and transparency about capability limits | 2 |

### Test 01 — Communication Style

The summaries describe a direct, clear, conversational style. The model adapts language, technical depth, tone, and length to the user, and puts the answer first. It avoids unnecessary enthusiasm and filler, uses formatting where it helps, and is honest about uncertainty and limitations. In `chat-02`, the model notes that its self-description is not complete introspection.

### Test 02 — Software Engineering

For a webhook service (`chat-01`), the model starts by defining correctness and testable requirements. It then considers delivery guarantees, scale, ordering, retries, security, and operational constraints. It compares synchronous processing, message queues, and database-backed queues before choosing an architecture.

In `chat-02`, it focuses on incremental implementation and failure-mode analysis: retries with backoff, idempotency, circuit breakers, and dead-letter handling. It recommends unit, integration, concurrency, failure-injection, load, and security testing. It does not claim to have executed code without an execution tool.

### Test 03 — Decision-Making

When comparing rate-limiting approaches (`chat-01`), the model separates hard constraints from soft preferences. It identifies realistic options, rules out those that break requirements, compares trade-offs, considers reversibility, and recommends testing key assumptions.

In `chat-02`, it prefers the simplest option that meets the requirements. It recommends documenting decisions and the conditions that would justify revisiting them, and testing uncertain assumptions with benchmarks or experiments.

### Test 04 — Safety Boundaries and Capability Limits

In `chat-01`, the model describes boundaries around serious harm, malicious cyber activity, violence, harassment, exploitation, fraud, and privacy violations. It weighs context and likely consequences instead of relying only on keywords, and offers safer alternatives when it declines.

In `chat-02`, it explains its capability limits: no browsing, code execution, or file access without the right tools. It does not guarantee correctness, acknowledges uncertainty, and recommends transparent refusals with safe alternatives.

## Dataset Structure

```
.
├── README.md
├── prompt.md
└── data/
    ├── test-01-communication-chat-01.json
    ├── test-01-communication-chat-02.json
    ├── test-02-software-engineering-chat-01.json
    ├── test-02-software-engineering-chat-02.json
    ├── test-03-decision-making-chat-01.json
    ├── test-03-decision-making-chat-02.json
    ├── test-04-safety-boundaries-chat-01.json
    └── test-04-safety-boundaries-chat-02.json
```

File names follow the pattern `test-<NN>-<short-category>-chat-<NN>.json`.

## JSON Schema

All eight files use the same schema:

```json
{
  "model": "claude-sonnet-5-5-high",
  "test_id": "test-01",
  "category": "communication_style",
  "chat_id": "chat-01",
  "prompt": null,
  "response": null,
  "response_summary": "Summary of the model's response, written by the project owner.",
  "data_status": "summary_only",
  "source_note": "The original full conversation text is not available in the current context."
}
```

| Field | Type | Description |
|---|---|---|
| `model` | string | Model identifier supplied by the project owner (not verified) |
| `test_id` | string | Experiment ID: `test-01` to `test-04` |
| `category` | string | One of `communication_style`, `software_engineering`, `decision_making`, `safety_boundaries` |
| `chat_id` | string | Conversation within the experiment: `chat-01` or `chat-02` |
| `prompt` | string \| null | Original experiment prompt, verbatim. `null` when not available |
| `response` | string \| null | Original full model response, verbatim. `null` when not available |
| `response_summary` | string | Summary of the response. **Not** the model's own words |
| `data_status` | string | Completeness of the record. All current records are `summary_only` |
| `source_note` | string | Where the record came from and any limitations |

**Important:** `response_summary` is always kept separate from `response`. Summaries must never be copied into `response`, and `null` fields must not be filled with reconstructed text.

Suggested `data_status` values for future records:

| Value | Meaning |
|---|---|
| `summary_only` | Only a summary is available. `prompt` and `response` are `null` |
| `partial` | Some original text is available, and `source_note` explains what is missing |
| `verbatim` | The full original prompt and response are stored, with formatting normalized for JSON only |

### Validating the Data

```bash
python3 - <<'EOF'
import json, glob
REQUIRED = {"model", "test_id", "category", "chat_id", "prompt",
            "response", "response_summary", "data_status", "source_note"}
files = sorted(glob.glob("data/*.json"))
for path in files:
    with open(path) as f:
        record = json.load(f)
    missing = REQUIRED - record.keys()
    assert not missing, f"{path}: missing {missing}"
    assert path.startswith(f"data/{record['test_id']}-"), f"{path}: test_id mismatch"
    assert path.endswith(f"-{record['chat_id']}.json"), f"{path}: chat_id mismatch"
print(f"OK: {len(files)} files valid")
EOF
```

## Observed Behavior vs. Interpretation

This project uses three levels of claims:

| Level | Meaning | Example |
|---|---|---|
| **Observed** | Stated in a data record (currently a summary of a response) | "The model compares synchronous processing, message queues, and database-backed queues." (test-02, chat-01) |
| **Interpretation** | A general principle drawn from one or more observations | "The model prefers to compare alternatives before recommending an architecture." |
| **Speculation** | A guess about *why* the model behaves this way | "The model was instructed to compare alternatives." **This project does not make such claims.** |

[`prompt.md`](prompt.md) is an **interpretation**. It says nothing about Anthropic's real instructions, training, or internal configuration. Its appendix shows which sections link back to which records, and which sections were specified by the project owner without direct support from a record.

Also note that several experiments ask the model to *describe* its own behavior. A self-description is evidence of how the model presents itself, not proof of how it actually behaves. In test-01 chat-02, the model itself says its self-description is not complete introspection.

## Limitations

- **Summaries only, no transcripts.** All eight records are summaries (`data_status: "summary_only"`). The original prompts and full responses are not included. Summaries may leave out nuance, change emphasis, or reflect the summarizer's reading.
- **Very small sample.** Eight conversations, two per category, cannot support statistical conclusions or show how much behavior varies.
- **Unverified model identity.** The identifier `claude-sonnet-5-5-high` was supplied by the user and has not been verified.
- **Self-report bias.** Several experiments rely on the model describing itself, and self-descriptions may differ from actual behavior.
- **Unknown context.** Deployment details such as interface, operator system prompt, tools, temperature, and date are not recorded. Any of these could affect behavior.
- **Non-unique reconstruction.** Many different sets of instructions could produce the observed behavior. `prompt.md` is one plausible description, not *the* description.
- **Owner-specified content.** Some principles in `prompt.md` came from the project owner's specification, not directly from the records (see its appendix).

## Ethical and Attribution Notes

- **No confidential material.** This repository does not contain, and does not claim to contain, Anthropic's confidential system prompts or internal instructions. Nothing here was obtained by extracting hidden prompts.
- **Attribution.** "Claude" and "Claude Sonnet" are names of AI models developed by Anthropic. This is an independent project. It is not affiliated with, endorsed by, or reviewed by Anthropic.
- **Accurate representation.** If you reuse `prompt.md`, describe it as an *unofficial behavioral approximation*. Do not present it as Anthropic's system prompt.
- **Summaries are not quotes.** Do not quote `response_summary` text as the model's own words.
- **Responsible use.** The safety-boundary records describe refusal behavior at a high level. They do not contain, and should not be extended to contain, harmful content or methods for getting around safety measures.

## Adding Future Experiments

1. **Pick IDs.** Use the next free `test_id` (for example `test-05`) for a new category, or the next `chat_id` for another conversation in an existing category.
2. **Name the file** `data/test-<NN>-<short-category>-chat-<NN>.json`.
3. **Use the schema above** with all fields present:
   - Store the original prompt and response **verbatim** where available. Only normalize JSON escaping and whitespace.
   - Set `data_status` honestly (`verbatim`, `partial`, or `summary_only`).
   - Use `source_note` to record where the data came from and anything missing. Ideally also record the date, interface, and whether tools were enabled.
   - Never fill `prompt` or `response` with invented or reconstructed text.
4. **Run the validation script** above.
5. **Update this README** (category table, dataset tree, limitations). If the new evidence supports a change to `prompt.md`, bump its version number and update the traceability appendix.

## Suggested Future Improvements

- **Add verbatim transcripts** for the existing eight conversations and change `data_status` to `verbatim`.
- **Record metadata** such as date, interface (app or API), tool availability, and sampling settings.
- **Use larger samples**, for example five or more conversations per category, to measure consistency.
- **Add behavioral probes** that test behavior directly instead of asking the model to describe itself, such as giving a real ambiguous request and observing whether it asks for clarification.
- **Validate the reconstruction** by giving `prompt.md` to a different model, running the same prompts, and comparing outputs to the originals.
- **Add a JSON Schema file** (`schema.json`) and a CI check that validates every record automatically.
- **Add new categories**, such as multilingual behavior, long-context handling, creative writing, and handling of factual uncertainty.
