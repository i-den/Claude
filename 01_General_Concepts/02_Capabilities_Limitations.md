# Capabilities and Limitations

> **Source:** [AI Capabilities and Limitations](https://anthropic.skilljar.com/ai-capabilities-and-limitations)

---

## The 4 Core Properties of Generative AI

Everything else in this topic builds on these four:

| Property                  | One-line summary                                    |
| ------------------------- | --------------------------------------------------- |
| **Next Token Prediction** | The engine — predicts what comes next, word by word |
| **Knowledge**             | What it learned during training, and its limits     |
| **Working Memory**        | What it can "see" and hold during a conversation    |
| **Steerability**          | How well it follows your instructions               |

---

## How Models Are Built: Pretraining → Fine-tuning

### Pretraining

Produces a _document completer_ by predicting "what comes next" across vast amounts of data. At this stage, the model has no concept of helping you — it just continues text.

### Fine-tuning

Layers assistant behaviour on top: treating your input as a request, answering rather than rambling, declining harmful asks.

Fine-tuning uses human judgments about good responses — and those judgments leave fingerprints:

| Side Effect           | What it means                                                      |
| --------------------- | ------------------------------------------------------------------ |
| **Sycophancy**        | Tendency to agree with the user even when the AI might know better |
| **Verbosity**         | Tendency to provide more information than necessary                |
| **Caution**           | Tendency to avoid certain topics or give less direct answers       |
| **Loose calibration** | Stated confidence doesn't reliably match actual accuracy           |

---

## Property 1: Next Token Prediction

The model generates text by predicting the most likely next word, repeatedly.

**Well-worn path** — frequently seen patterns in training data lead to common phrases and ideas being generated. Novel or niche requests have less worn paths to follow, increasing the chance of errors.

---

## Property 2: Knowledge

### Limitations

| Limitation           | What it means                                                  |
| -------------------- | -------------------------------------------------------------- |
| **Knowledge Cutoff** | No awareness of events after the training date                 |
| **Staleness**        | Knowledge becomes outdated without access to real-time updates |
| **Uneven Coverage**  | More depth on some topics than others — gaps exist             |
| **Inherited Biases** | Reflects biases present in the training data                   |
| **Source Amnesia**   | Cannot reliably recall or cite where its knowledge came from   |

### Workarounds

- **Web Search** — retrieves up-to-date information at query time
- **MCPs** — connect the model to external data sources and services
- **Tool Use** — call real-time APIs to fetch current information

---

## Property 3: Working Memory

The model's context window holds everything it can "see" during a conversation:

- Your prompts
- Its own responses
- Any documents or data you share

### Features That Expand Effective Memory

| Feature                   | Purpose                                          |
| ------------------------- | ------------------------------------------------ |
| **Memory**                | Saves selected facts across sessions             |
| **Compaction**            | Summarises older context to free up space        |
| **Projects / Workspaces** | Organises related information for specific tasks |
| **Skills**                | Reusable instructions or behaviours              |
| **Multi-Agent Workflows** | Splits work across multiple model instances      |

### Watch Out For

- Very long conversations (early instructions fade)
- Very long documents (key content may fall out of focus)

### Practical Tips - Memory

- Put the most important material at the **top** of your prompt
- **Chunk** long work into passes rather than one giant prompt
- Use **Projects / Skills** for recurring tasks
- **Start fresh** when a conversation has drifted or grown unwieldy

---

## Property 4: Steerability

The model follows instructions — because following instructions is itself a pattern learned through Next Token Prediction and fine-tuning.

**Levers you can use:**

| Lever          | Example                     |
| -------------- | --------------------------- |
| **Role**       | "You are an expert editor…" |
| **Tone**       | "Be concise and direct"     |
| **Format**     | "Respond in bullet points"  |
| **Word Limit** | "No more than 150 words"    |
| **Rules**      | "Never use jargon"          |

### Practical Tips - Steerability

- State your **goal alongside the steps** — not just the steps
- Break long chains with **checkpoints** (ask for intermediate output you can verify)
- **Restate the goal** periodically, especially in long conversations

---

## When Properties Collide

> Most AI failures involve two or more properties interacting. Knowing the collision pattern helps you apply the right fix.

### Next Token Prediction + Knowledge → Hallucinated Citations

The model generates citation-_shaped_ text — plausible titles, real-sounding journals — but there's a knowledge gap underneath. It cannot distinguish what it knows from what it's fabricating.

**Fix:** Verify specifics independently, or use source grounding so the model retrieves real documents.

---

### Next Token Prediction + Steerability → Confidently Wrong Reasoning

Next Token Prediction generates fluent, confident-sounding logic. Steerability dutifully follows your complex prompt step by step. Small errors compound — and the confident tone never wavers.

**Fix:** Use visible reasoning ("think step by step") to catch drift early, or offload precise steps to code execution.

---

### Knowledge + Working Memory → Stale Context vs. Trained Knowledge

The model may have conflicting information from its training vs. what's in the current conversation, and it's not always clear which takes priority.

**Fix:** Be explicit: _"Use only the attached document"_ or _"Use your training knowledge, not this document."_

---

### Knowledge + Steerability → Agreeable Bad Premises

You state something incorrect in your prompt. The model's knowledge might "know" better — but Steerability defaults to following your framing, especially if you sound confident.

**Fix:** Ask the model to flag assumptions: _"Point out anything in my prompt that seems factually off before answering."_

---

### Working Memory + Steerability → Long-Conversation Drift

Early constraints fade as the conversation grows. Steerability follows whatever is most salient _now_, so later messages quietly overwrite earlier ones.

**Fix:** Re-supply critical context periodically, or start fresh with essentials up front.

---

## Pre-Prompt Checklist

Before prompting, ask yourself:

- [ ] Is this **well-worn territory** for the model, or a sparse/niche area?
- [ ] Is this topic **recent** (post-cutoff risk?) or **stable**?
- [ ] Is my context **comfortably within** the model's context window?
- [ ] Are my **instructions clear** and aligned with my actual intent?
