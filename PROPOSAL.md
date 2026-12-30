# Evidence Triangulation and Validation Protocol (ETVP)

For my final project with Cambridge Digital Minds × PRISM, I designed and presented an interdisciplinary framework to help researchers assess the reliability of evidence across digital minds research, identify gaps in existing methodologies and better understand how findings across disciplines can inform and strengthen their own work.

| Project details | ETVP v1 |
| --- | --- |
| **Research area** | Digital Minds & AI Welfare |
| **Program** | Cambridge Digital Minds × PRISM |
| **Project type** | Research Framework for Evidence Validation |
| **Date** | December 2026 |
| **Status** | v1 - Proposed Framework |

## Research question

> How can researchers studying digital minds develop a shared understanding of the evidence for specific model behaviors across disciplines and use that evidence to strengthen and build upon one another's research?

## The research problem

One of the main challenges I came across in digital minds research was figuring out how to interpret evidence from other disciplines. It’s easy to miss related work when researchers use different terms to describe the same property. Even when they use the same term, it isn’t always clear what assumptions led them to attribute that property to an AI system or whether researchers in another discipline would consider the same observations evidence of it.

Differences in experimental design and how researchers define and measure these properties can make it difficult to determine whether findings support one another or whether the studies are investigating fundamentally different phenomena.

Given the range of theories researchers draw from, I think we can strengthen our collective understanding of these systems by making evidence easier to compare across disciplines. That includes documenting the limitations of each study’s methods and the assumptions behind the interpretation of its findings.

## Proposed framework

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

At Anthropic, [Jack Lindsey](https://transformer-circuits.pub/2025/introspection/index.html) investigated whether language models could detect and report experimentally induced changes to their internal activations.

[Siyuan Song and colleagues](https://arxiv.org/html/2503.07513v3) investigated whether language models showed privileged access to their own language probabilities relative to those of other models.

While both studies investigated aspects of introspection, they evaluated different capabilities under different experimental conditions. Applying the ETVP helped distinguish which claims each study supported and where further experimentation would be necessary to assess the relationship between these capabilities.

One way researchers could build on these records is by using them to design follow-up experiments. In this comparison, I proposed evaluating both capabilities in the same model and investigating the extent to which advance knowledge of an intervention influences the model’s ability to report it.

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

## Proposed pilot

| Comparison | How to evaluate the protocol |
| --- | --- |
| Reviewer agreement | Two reviewers would assess the same claims independently before discussing their decisions. Report exact agreement and Cohen’s kappa for each criterion where the data allow it. Examine disagreements about definitions separately from disagreements about the evidence. |
| Reader comparison | Randomly assign readers to evidence records or conventional summaries matched for length and substantive information. Both groups would have access to the same papers. |
| Interpretation | For claims a separate panel agrees on, compare how often readers flag unsupported claims and mistakenly reject supported ones. Where the panel disagrees, evaluate how well readers explain the uncertainty. |
| Study design | Ask each reader to propose a change to the same study. Reviewers who don’t know which material each reader received would assess how well the proposed change addresses a specific gap. |
| Time and resources | Track preparation, review and maintenance time. If the summaries work as well in less time, simplify the protocol or reconsider its use. |

## Supporting resources

- [ETVP v1 - Research Proposal (PDF)](ETVP.pdf)
- [ETVP v1 - Final Presentation (PDF)](ETVP-slides.pdf)
- [Emergent Introspective Awareness in Large Language Models](https://transformer-circuits.pub/2025/introspection/index.html) · Jack Lindsey (2025)
- [Language Models Fail to Introspect About Their Knowledge of Language](https://arxiv.org/html/2503.07513v3) · Siyuan Song, Jennifer Hu & Kyle Mahowald (2025)
- [Introduction to Digital Minds](https://digitalminds.cam/course/) · Cambridge Digital Minds
- [Research and references](REFERENCES.md)
