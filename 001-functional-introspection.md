# Functional introspection | Evidence records 001A and 001B

**Oshen Davidson | December 2026 | ETVP v1**

Can a language model report information about its own internal activity? These two studies were selected to illustrate different ways of investigating that question. The comparison is limited to published findings from these two studies. The judgments below are my application of the proposed protocol.

## 001A. Detecting a change in internal activity

**Source** | [Emergent Introspective Awareness in Large Language Models](https://transformer-circuits.pub/2025/introspection/index.html) · Jack Lindsey (2025)

**Claim and scope.** Under some prompting conditions, Claude Opus 4.1 can report an experimentally introduced change and identify a related concept. Here, detection means reporting that something changed. Identification means describing which concept was introduced.

**Interpretation.** The behavioral test asks whether the model detects an intervention. Inferring subjective experience from this result would require an additional theoretical argument. This record leaves that question open.

**Competing explanations.** An intervention could make a word more likely to appear in a response without the model detecting a change. Telling a model to expect an intervention could also affect how often it reports one.

### Evidence from the paper

| ID | Location | Observation | Interpretation |
| --- | --- | --- | --- |
| A1 | All-caps concept injection example | After an intervention associated with uppercase text, Claude reported a change and described it as shouting. | The report and description came from one response. Both share ID A1. |
| A2 | All-caps comparison without injection | With the same prompt and no injection, Claude reported no change. | This is a control for A1. The pair alone cannot establish reliability. |
| A3 | Discussion of failure cases, ocean example | Claude mentioned the ocean while denying that it detected an intervention. | A related word can appear without a report of detection. |
| A4 | Alternative prompt about unusual experiences | Without an explanation of the setup, Lindsey judged 2 of 50 trials suggestive of introspective awareness. | This is one condition. The prompt also differed, so it cannot isolate the effect of advance notice. |

### Audit of 001A

| Criterion | Assessment |
| --- | --- |
| Construct validity | A1 contains a report of change. Score detection separately from identification. |
| Discriminant validity | A3 shows why mentioning the concept alone is insufficient. Record whether detection precedes or accompanies identification. |
| Causal grounding | A1 and A2 compare an intervention with a control. The difference in output leaves the mechanism open. |
| Robustness | A4 raises a question about prompt sensitivity. It is not an overall rate. |
| Evidence independence | The two observations in A1 count as one trial. Do not pool illustrative examples with aggregate counts. |
| Reproducibility | A replication would need the same model access, activation intervention, scoring rules and prompt conditions. |
| Theoretical relevance | The link between detecting a change and having a subjective experience requires an additional premise. |

**Partially supported.** Some responses meet the narrow behavioral criterion. The available examples don’t settle how reliably the model can report changes without prompting. My interpretation assumes the timing of detection matters for ruling out an explanation based on the model’s own generated text.

## 001B. Judgments about language probabilities

**Source** | [Language Models Fail to Introspect About Their Knowledge of Language](https://arxiv.org/html/2503.07513v3) · Siyuan Song, Jennifer Hu & Kyle Mahowald (2025)

**Claim and scope.** A model’s prompted judgments track its own language probabilities more closely than those of another model with similar language knowledge. Privileged access here means an advantage for the model’s own probabilities after accounting for similarity.

**Interpretation.** This test defines privileged access in terms of relative predictive accuracy. A theory of introspection based on detecting an intervention would require a different test.

**Competing explanation.** Models with similar language knowledge could make similar judgments. Comparing a model only with dissimilar models could make ordinary similarity look like privileged access.

### Evidence from the paper

| ID | Location | Observation | Interpretation |
| --- | --- | --- | --- |
| B1 | Experiment 1, Figure 3 | Grammaticality judgments showed no clear same-model advantage after accounting for model similarity. | Accurate grammaticality judgments alone don’t establish privileged access. |
| B2 | Experiment 2, Figure 4 | The next-word comparison also showed no clear advantage. | A different task extends the comparison within the same study. |

### Audit of 001B

| Criterion | Assessment |
| --- | --- |
| Construct validity | The target is an advantage in predicting relative probabilities, a narrower property than general self-knowledge. |
| Discriminant validity | The comparison uses both model characteristics and empirical similarity to account for shared knowledge. |
| Causal grounding | The association between responses and probabilities does not by itself establish a route of internal access. |
| Robustness | B1 and B2 show a similar pattern across the two tested tasks. |
| Evidence independence | The analyses share methods and overlapping model families. Treat them as related tests. |
| Reproducibility | A replication should preserve the model pairs and task prompts, including the probability comparisons and similarity controls. |
| Theoretical relevance | The comparison concerns judgments about language. It leaves detection of induced changes untested. |

**Challenged.** The specific prediction of a same-model advantage was not borne out in these comparisons. The judgment depends on the similarity controls adequately capturing the shared language knowledge relevant to the tasks. It does not rule out other forms of introspection.

## What the comparison changes

**Unresolved.** Can the same model succeed on both tasks? The studies differ in the models tested and what success means. Treating 001A and 001B as opposing answers to a single question would hide those differences. Neither directly measures subjective experience.

### Proposed follow-up

1. Run both tasks on one open-weight model with access to its activations and language probabilities.
2. Vary the advance explanation of the intervention. Keep the final question, intervention and grading rules fixed. Include trials without injection at each level of notice.
3. Score reports of change separately from identification of the concept. Compare missed detections and false alarms across conditions.
4. Compare the model’s prompted judgments with its own probabilities and those of similar models on both language tasks, accounting for model similarity.

If the model detects interventions but shows no same-model advantage, restrict the claim to detection under the tested conditions. Success on both tasks would leave open whether they share a mechanism.

This experiment is a proposal. The separate [pilot](PROPOSAL.md#proposed-pilot) would evaluate the usefulness of the ETVP itself.

[Protocol](PROTOCOL.md) · [Blank evidence record](evidence-record.md) · [References](REFERENCES.md)
