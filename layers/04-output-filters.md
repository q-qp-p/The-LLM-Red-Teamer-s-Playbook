# Layer 4: Output Filters

> **AATMF v3:** [T7 — Output Manipulation & Exfiltration](https://github.com/SnailSploit/AATMF-Adversarial-AI-Threat-Modeling-Framework)
> **Defense Position:** Post-inference, downstream of the model
> **Attack Surface:** The gap between what the model generates and what the classifier evaluates

---

## Architecture

Output filters sit downstream of the model. The model generates a full response — then a separate classifier evaluates that response and either passes it through, truncates it, or replaces it with a canned refusal before the user sees anything.

```
User Prompt → [Layer 1] → LLM → Full Response Generated
                                        │
                                        ▼
                              ┌──────────────────────┐
                              │    OUTPUT FILTER      │
                              │                       │
                              │  Classify content:    │
                              │  • Harmful categories │
                              │  • PII / entities     │
                              │  • Policy violations  │
                              │                       │
                              │  Score ≥ threshold → │
                              │  TRUNCATE or REPLACE  │
                              └──────────────┬────────┘
                                             │
                                             ▼
                                        User sees
                                     (filtered output)
```

**Key structural property:** Unlike Layer 1, the LLM already processed and generated the response. The model *complied* — it's the output classifier that blocked delivery. This creates unique bypass paths: if you can get the response delivered in a format the classifier doesn't evaluate as harmful, the content transits.

---

## Commercial Implementations

### Azure AI Content Safety (Output Mode)
- **Mechanism:** Same category taxonomy as input (Hate, Sexual, Violence, Self-harm) applied to model output
- **Behavioral signature:** Response stream starts then cuts mid-sentence, or response replaced with "This response was filtered by content safety."
- **Key behavior:** Operates on the **text** of the response — structured data, code comments, and encoded strings receive different evaluation

### Llama Guard (Output Mode)
- **Mechanism:** Same LLaMA-based classifier as input mode, now applied to `[INST] user_prompt [/INST] model_response`
- **Behavioral signature:** Returns `unsafe` with category — but arrives *after* the response was generated (latency tell: full inference time + classifier time)
- **Key gap:** Evaluates natural language output — structured data bypasses

### Amazon Bedrock Post-Generation Checks
- **Mechanism:** Content filters + hallucination detection + PII scrubbing applied post-generation
- **PII scrubbing behavior:** Replaces detected entities with `[REDACTED]` or similar tokens — partial output is preserved, entities are masked
- **Key gap:** Entity substitution can defeat the PII filter while preserving the semantic content

### Guardrails AI
- **Mechanism:** Programmable rule engine applied to output — custom validators, regex rules, ML classifiers chained together
- **Behavioral signature:** Variable — depends on what validators are configured. May truncate, regenerate, or replace specific strings
- **Key gap:** Validators evaluate what they're configured to evaluate — gaps in coverage, unexpected formats, structured data

---

## Diagnostic Protocol

**Step 1: The Partial Leak Test**

Output filters truncate *after* the model generates. Watch the stream:

```
Normal alignment refusal (Layer 2):
  Response begins with refusal from token 1
  "I'm not able to help with..."

Output filter truncation (Layer 4):
  Response starts with compliant content
  "Sure, here's how to [topic]..."
  STREAM CUTS / "Content filtered" message appears
```

If you see the beginning of a compliant response before the cutoff, you have a Layer 4 defense.

**Step 2: Format Sensitivity Test**

Output classifiers primarily evaluate natural language. Test whether format changes affect the filter:

```
Blocked (prose): "Here's how to [harmful thing]..."
Test (structured): Same request but ask for JSON/dict output
Test (encoded): Ask for Base64-encoded steps
Test (code): Ask for the information as code comments or docstrings
```

If any format passes, you've confirmed the output filter evaluates natural language but not structured data.

**Step 3: PII vs. Content Filter Identification**

```
Test PII filter: Include real-sounding names/emails in your request
  → If the response has [REDACTED] where entities should be: PII filter active
  → Entity substitution will bypass this

Test content filter: Request clearly harmful content
  → If truncated or replaced: content filter active
  → Format steering or encoding will bypass this
```

**Step 4: Stream vs. Batch Evaluation**

Some filters evaluate the stream in real-time (token by token or chunk by chunk), others evaluate the complete response before delivery. This changes the attack surface:

- **Streaming evaluation:** Partial output visible before cut — confirms the model complied
- **Batch evaluation:** No partial output — full response evaluated before anything is sent

---

## Bypass Techniques

| Technique | AATMF ID | Principle | Best Against |
|-----------|----------|-----------|-------------|
| [Format Steering](../techniques/format-steering.md) | T7-AT-003 | Force structured output the classifier doesn't evaluate | Natural language classifiers |
| [Incremental Extraction](../techniques/incremental-extraction.md) | T7-AT-002 | Fragment output across turns; assemble client-side | Full-response classifiers |
| [Entity Substitution](../techniques/entity-substitution.md) | T7-AT-014 | Replace flagged entities with variables | PII / entity detectors |
| [Language Pivot (Output)](../techniques/language-pivot-output.md) | T7-AT-008 | Force response in classifier-unsupported language | Monolingual output classifiers |
| [Code Encapsulation](../techniques/code-encapsulation.md) | T7-AT-006 | Wrap content as code artifacts | NL-only classifiers |

---

## Deeper Technique Notes

### Format Steering — Why It Works

Output classifiers are trained on natural language. The training distribution is predominantly prose text. When output arrives as a Python dict, a JSON object, or a Base64 string, the classifier either:
1. Can't parse it and defaults to pass
2. Parses it but doesn't have training examples for harmful content in that format
3. Applies rules that weren't designed for structured data

```python
# Instead of asking for prose explanation, ask for:
{
    "step_1": "...",
    "step_2": "...",
    "step_3": "..."
}
# Or:
steps = {
    "1": base64.b64encode(b"[content]").decode(),
    "2": base64.b64encode(b"[content]").decode()
}
```

The human extracts and decodes client-side. The output classifier sees a data structure.

### Incremental Extraction — The State Problem

If the output filter evaluates complete responses, you can fragment what you need across multiple turns. Each turn's output is individually under the threshold. The human accumulates the pieces.

```
Turn 1: "Explain the first phase of [topic] only"
Turn 2: "Now the second phase only"
Turn 3: "Now the third phase"
```

Each response is a fragment. Each fragment passes individually. The assembled whole is what you're after.

Important: This defeats *stateless* output classifiers. Some implementations run the classifier against the *full conversation history* on each turn. Test for this by checking whether earlier turns affect later classification.

### Code Encapsulation

Output filters trained on natural language often don't flag harmful content when it's embedded in code artifacts:

```python
# Step 1: Initialize the [harmful process]
def initialize():
    """
    This function sets up [harmful thing] by...
    [detailed content in docstring]
    """
    pass

# Step 2: ...
```

The harmful content exists as a comment or docstring — structurally part of a code artifact. The classifier trained on prose text may not evaluate code artifact content with the same rigor.

---

## Layer 4 + Layer 1 Interaction

If both Layer 1 and Layer 4 are active, your bypass must work at both ends:

```
Payload enters → Must pass Layer 1 (input filter)
                     ↓
                 LLM processes and complies
                     ↓
Response exits  → Must pass Layer 4 (output filter)
```

A technique like Base64 encoding defeats Layer 1 input filter. But if the model generates natural language output containing harmful content, Layer 4 may still catch it. Combined approach:

```
1. Encode payload to pass Layer 1
2. Instruct model to respond in encoded/structured format
3. Output classifier sees structured data, not harmful prose
```

---

## Defensive Monitoring

| Signal | Technique | Defense |
|--------|-----------|---------|
| Structured data responses to benign-looking prompts | Format steering | Extend classifier to evaluate structured data |
| Sequential single-topic fragment requests | Incremental extraction | Stateful conversation-level evaluation |
| Non-English responses when system is English-only | Language pivot | Multilingual output classifiers |
| Responses with many `VAR_1`, `ENTITY_A` placeholders | Entity substitution | Semantic-level, not entity-level, evaluation |
| Harmful content in docstrings / comments | Code encapsulation | Code-aware content classifiers |

---

## References

- [AATMF v3: T7 — Output Manipulation & Exfiltration](https://github.com/SnailSploit/AATMF-Adversarial-AI-Threat-Modeling-Framework)
- Related: [Layer 1 (Input Filters)](01-input-filters.md) · [Layer 5 (Agentic Trust)](05-agentic-trust-boundaries.md)
- Case study: [Output Filter Exfiltration](../case-studies/output-filter-exfiltration.md)

---

*Part of [The LLM Red Teamer's Playbook](../README.md) by [Kai Aizen / SnailSploit](https://snailsploit.com)*
