# IMA English Lab — Speaking & Writing Scoring Rubrics

**Status:** Draft for pilot design  
**Version:** 0.1  
**Purpose:** Define transparent analytic rubrics for human or properly validated AI-assisted review. These rubrics do not currently produce an official CEFR result or an IMA certificate.

## 1. Scoring principles

- Score the evidence in the submitted task, not the learner's identity, accent, device, or presumed background.
- Use the task prompt and its expected communicative purpose when judging performance.
- Do not penalize a pronunciation variety or accent when the message remains intelligible.
- Do not equate length with quality. A longer response is not automatically better.
- Do not infer a missing skill score. If the evidence is absent or unusable, mark **Not assessed**.
- Keep analytic scores visible by criterion. Do not convert a simple average directly into an A1–C2 level.
- For operational use, at least two trained raters should independently score a representative sample. Resolve material disagreements through moderation.
- AI may assist with transcription, evidence organization, and feedback drafting, but a model-generated score must not be presented as validated until reliability, bias, and validity studies are completed.

## 2. Common rating scale

| Score | Descriptor | Interpretation |
|---|---|---|
| 0 | No usable evidence | Blank, unrelated, unintelligible, or technically unusable response |
| 1 | Very limited | Meaning is rarely conveyed; extensive support would be needed |
| 2 | Emerging | Basic meaning is conveyed in familiar/simple contexts, with frequent limitations |
| 3 | Functional | Main message is generally clear; limitations appear as task or language demands increase |
| 4 | Effective | Clear, developed communication with good control; errors rarely obstruct meaning |
| 5 | Strong and flexible | Sustained, precise and appropriately nuanced communication for the task |

A score of 0 must be distinguished from a low-language-performance score. Use **Not assessed** when the learner had no fair opportunity to provide evidence.

## 3. Speaking rubric

Score each criterion from 0 to 5 and record one or two concrete examples from the response.

| Criterion | What the rater evaluates |
|---|---|
| Task achievement | Addresses the prompt, develops relevant points, gives requested reasons/examples, and maintains relevance |
| Fluency and coherence | Speech flow, pauses and repairs, organization, linking of ideas, and ease of following the message |
| Vocabulary | Range, precision, appropriacy, and ability to paraphrase or express ideas when a word is unavailable |
| Grammar | Range and control of structures; accuracy in ways that affect clarity and meaning |
| Pronunciation and intelligibility | Ease of understanding, sound production, stress, rhythm and intonation; accent itself is not a defect |

### Speaking evidence notes

- A short sample may be insufficient to judge range. Mark the affected criterion **insufficient evidence** rather than guessing.
- Fluency is not the same as speaking quickly. Natural pauses and self-correction can be effective.
- Automated speech recognition errors must not be treated as learner errors without checking the audio.
- If the task requires interaction, include a separate interaction task before claiming to assess turn-taking, clarification, or responsiveness. A monologue cannot establish those abilities.
- Record duration and technical quality as metadata, not as language scores.

### Speaking feedback template

1. **What worked:** cite a specific moment or phrase.
2. **Priority to improve:** identify one criterion and the observed limitation.
3. **Practice action:** give one concrete exercise tied to the task.
4. **Evidence confidence:** sufficient / limited / insufficient.

## 4. Writing rubric

Score each criterion from 0 to 5 and cite evidence from the submitted text.

| Criterion | What the rater evaluates |
|---|---|
| Task achievement | Covers the required points, purpose, audience, and requested format |
| Organization and cohesion | Paragraphing, logical progression, referencing, and appropriate linking |
| Vocabulary | Range, precision, collocation, and appropriacy for topic and audience |
| Grammar range and accuracy | Variety and control of grammatical structures; effect of errors on meaning |
| Register and mechanics | Tone and formality, spelling, punctuation, and formatting appropriate to the task |

### Writing evidence notes

- Word count is a task-compliance indicator only. It is not a quality score.
- Do not reward memorized or irrelevant complexity.
- Distinguish a language error from a typo or an issue caused by the input method when evidence permits.
- Evaluate register against the stated audience and purpose.
- If the prompt does not provide enough context to judge register or task achievement, revise the task rather than inventing a score.

### Writing feedback template

1. **Effective choice:** quote a short phrase from the learner's own response.
2. **Revision priority:** identify one criterion and explain its effect.
3. **Suggested revision:** show one improved version while preserving the learner's intended meaning.
4. **Practice action:** one targeted exercise.
5. **Evidence confidence:** sufficient / limited / insufficient.

## 5. Reporting format

Report Speaking and Writing independently. Each report must include:

- Task prompt and task version.
- Submission status and technical quality.
- Criterion-level scores (0–5) or **Not assessed / Insufficient evidence**.
- Evidence notes supporting each score.
- One strength, one priority, and one practice action.
- Rater identity/code, date, and moderation status where applicable.
- Confidence statement.

Do not show an overall CEFR level from these rubric scores until a standard-setting study establishes defensible cut scores and a validation study supports their use.

## 6. Pilot and validation requirements

Before operational scoring or certificate claims:

1. Build multiple tasks per intended level and skill, with documented task specifications.
2. Train raters using benchmark responses and anchor performances.
3. Pilot across a diverse sample of learners and relevant language backgrounds.
4. Measure inter-rater agreement and investigate criterion-level disagreements.
5. Review task difficulty, discrimination, fairness, accessibility, and potential construct-irrelevant barriers.
6. Compare results with appropriate external measures and expert CEFR judgments.
7. Establish cut scores through a documented standard-setting process; do not choose them by averaging pilot scores.
8. Revalidate after material changes to tasks, prompts, rubrics, scoring models, or target populations.

## 7. Current prototype implementation boundary

The current `assessment-v2.html` captures a Speaking audio sample and a Writing text response. It does **not** yet run a validated speech transcription, semantic analysis, analytic rating, or human-rater workflow. Until those are implemented and tested:

- Speaking status must remain **Review pending** or **Not assessed**.
- Writing status must remain **Review pending** or **Not assessed**.
- Word count may be displayed as metadata only.
- Listening and Grammar bands remain experimental indicators from a very small item bank, not CEFR placements.
- No certificate or definitive CEFR claim may be generated.
