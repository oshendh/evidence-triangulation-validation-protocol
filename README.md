# Evidence Triangulation and Validation Protocol (ETVP)

**Oshen Davidson** | December 2026 | Cambridge Digital Minds × PRISM

For my final project with Cambridge Digital Minds × PRISM, I designed and presented an interdisciplinary framework to help researchers assess the reliability of evidence across digital minds research, identify gaps in existing methodologies and better understand how findings across disciplines can inform and strengthen their own work.

**v1 - Proposed framework.** I applied the protocol to two published studies as a worked example. Its effectiveness hasn’t been empirically evaluated.

## Research question

> How can researchers studying digital minds develop a shared understanding of the evidence for specific model behaviors across disciplines and use that evidence to strengthen and build upon one another's research?

Researchers studying digital minds may use the same term for different capabilities. The ETVP links each claim to its evidence and makes it easier to see which assumptions connect one to the other. A control from one study could change how another team interprets its findings.

## Explore the project

| Resource | Contents |
| --- | --- |
| [Research proposal](PROPOSAL.md) · [PDF](ETVP.pdf) | Motivation, theory of change and proposed pilot |
| [Final presentation](ETVP-slides.pdf) | Cambridge Digital Minds × PRISM project overview |
| [Protocol](PROTOCOL.md) | Five stages and qualitative assessment criteria |
| [Blank evidence record](evidence-record.md) | Reusable Markdown template for an independent audit |
| [Completed records and comparison](001-functional-introspection.md) | Functional introspection and a proposed follow-up |

## How the protocol works

The ETVP proposes a standardized approach to auditing and documenting evidence across digital minds and related research. The framework consists of five stages.

1. **Define the claim.** State the research questions and underlying assumptions. Describe the conditions under which the claim could be challenged.
2. **Identify competing explanations.** Consider alternative interpretations of the observed behavior and what evidence would help distinguish between them. Describe how each relevant theory defines the property in question.
3. **Collect complementary evidence.** Identify related research that investigates the same question through different methodologies or theoretical perspectives.
4. **Audit and triangulate evidence.** Assess the reliability of the evidence, account for dependencies between findings and investigate potential explanations for discrepancies across studies.
5. **Interpret the findings.** Document what the evidence supports and which findings independent tests have confirmed. Explain what remains unresolved and what additional research could improve our understanding.

The proposed output of the ETVP is a standardized evidence record that allows researchers to trace individual claims back to the methods and observations supporting them. These records could help researchers in four ways.

1. Identify when multiple findings rely on the same underlying evidence.
2. Reduce the risk of double-counting evidence across studies.
3. Check whether the methods used to study similar behaviors provide evidence of the same underlying property.
4. Use the documented methods and theoretical assumptions as a shared point of reference when replicating or building on existing work.

## Applying the framework to functional introspection

To demonstrate how the proposed framework could be applied, I compared two published studies investigating functional introspection in language models.

| Study | Assessment of the specific claim |
| --- | --- |
| [Lindsey (2025)](https://transformer-circuits.pub/2025/introspection/index.html) | **Partially supported.** Claude sometimes reported an induced change. Mentioning a related concept alone doesn’t demonstrate detection. |
| [Song et al. (2025)](https://arxiv.org/html/2503.07513v3) | **Challenged.** After accounting for model similarity, the researchers found no clear advantage for a model’s own language probabilities on either task. |

While both studies investigated aspects of introspection, they evaluated different capabilities under different experimental conditions. Applying the ETVP helped distinguish which claims each study supported and where further experimentation would be necessary to assess the relationship between these capabilities.

[Proposed follow-up](001-functional-introspection.md#what-the-comparison-changes)

## Theory of change

Researchers in one discipline may have already tested an assumption that researchers in another are still working from. My goal with the ETVP is to make it easier for those studying digital minds to find that work and assess how it might change the way they approach their own research.

### AI Safety

When several studies rely on the same evaluation, they can all miss the same risks. Even if their findings are consistent, we may still know very little about how a model would behave under different conditions.

Researchers could use the ETVP to compare evaluations of the same capability and identify which findings hold up across different methods and which conditions we’ve yet to test. That could inform how we design future evaluations and where additional safeguards may be necessary.

### AI Welfare

Researchers across disciplines may disagree on what constitutes evidence that an AI system has a particular property, as well as whether that property is relevant to its welfare.

The ETVP would document how each study defines the property and which assumptions connect the findings to a claim about welfare. This could help researchers identify where additional evidence might resolve a disagreement and where the disagreement stems from differences in theory.

Accounting for those differences could reduce the risk of both over- and under-attributing welfare-relevant properties and better inform decisions about moral consideration.

## Limitations & future work

The ETVP hasn’t yet been empirically validated or applied to a large body of research. One question I’d like to explore is how well a shared format can account for differences in how researchers across disciplines define and attribute properties to AI systems.

That comparison depends on how clearly each study documents its methods. To account for differences across disciplines, each record should include a glossary of terms and describe the experimental conditions. It should also explain which theories informed the study design and how they shaped the interpretation of the findings.

However, standardizing how researchers document evidence doesn’t necessarily make their judgments less subjective. I propose comparing records developed independently by researchers reviewing the same body of work and examining where their own assumptions or biases may have influenced their interpretations.

Even if reviewers agree, that alone wouldn’t tell us whether the records are useful. I’d like to evaluate whether researchers using the ETVP are better able to identify unsupported claims and methodological gaps than those given conventional summaries containing the same information. I’d also like to assess how access to these records affects the way researchers design their own studies.

A record that accurately reflects the evidence available today could become misleading as new findings emerge. Researchers would need to revisit earlier claims and document how the new evidence affects their assessments. Ultimately, do the benefits of using these records justify the time and resources required to keep them accurate and up to date?

[Proposed pilot](PROPOSAL.md#proposed-pilot) · [References](REFERENCES.md)

## Citation

If you use or build upon the ETVP in your research, please cite the original work.

> Davidson, O. (2026). *Evidence Triangulation and Validation Protocol (ETVP)* (Version 1.0). GitHub. https://github.com/oshendh/evidence-triangulation-validation-protocol

[Citation metadata](CITATION.cff)

## License

© 2026 Oshen Davidson. The original research materials in this repository are licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE) for the full terms.
