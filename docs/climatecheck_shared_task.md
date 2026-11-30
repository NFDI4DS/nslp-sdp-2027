---
layout: default
title: ClimateCheck shared task
nav_order: 5
---
<div align="center" style="margin: 0px auto;"> 
<img width="450" height="500" src="../climatecheck_2027_logo.png" alt="climatecheck_logo" />
<br/>
<h1>Shared Task on Cross-Lingual Scientific Fact-Checking of Social Media Claims about Climate Change</h1>
</div>

Social media claims about climate change appear across languages, yet scientific fact-checking resources, including previous ClimateCheck iterations (Abu Ahmad et al., 2025, 2026), have largely paired claims and evidence only within English. 

ClimateCheck 2027 introduces a cross-lingual setting: given a claim in **German** or **Arabic** (general Levantine dialect), systems must retrieve supporting or refuting evidence from **English**-language environmental-science abstracts. The two languages span different language families and scripts, enabling evaluation of cross-lingual retrieval and evidence grounding. The claims are derived from the English ClimateCheck dataset and were validated and post-edited by native speakers. The task extends prior work on cross-lingual claim matching (Huang et al., 2022) and multilingual claim–evidence pairing (Vladika et al., 2024) to scientific-paper evidence retrieval.

The shared task is hosted on Codabench: **[https://www.codabench.org/competitions/18711/](https://www.codabench.org/competitions/18711/)**

## Tasks Definition

**Task 1: Abstract Retrieval.** Given a claim (AR or DE) and a corpus of English publications, retrieve the top 10 most relevant abstracts.

**Task 2: Claim Verification.** Given the claim–abstract pairs retrieved in Task 1, classify each pair as *Supports*, *Refutes*, or *Not Enough Information*.

Participants can take part in Task 1 only, or in both tasks together (an end-to-end fact-checking pipeline), and in Arabic, German, or both.

## Data

* **Claims (Arabic and German, training and test):** [rabuahmad/climatecheck-cl](https://huggingface.co/datasets/rabuahmad/climatecheck-cl)
* **Publications corpus (English, 394,269 abstracts from OpenAlex and S2ORC):** [rabuahmad/climatecheck_publications_corpus](https://huggingface.co/datasets/rabuahmad/climatecheck_publications_corpus)

We machine-translated all 956 claims of the English ClimateCheck dataset (780 training, 176 test) into German and Levantine Arabic, prompting the models to keep the informal register of social media posts. Two native speakers per language then evaluated and post-edited every translation, following the Error Span Annotation (ESA) protocol (Kocmi et al., 2024). A final post-processing step corrected the remaining major errors. The claim–abstract pairs and their gold labels carry over unchanged from the English data (3,023 training pairs and 1,904 test pairs), so results can be compared directly across languages.

The training data contains claims, abstracts, and labels. The test data contains only the claims; the gold labels are used for scoring on Codabench.

## Evaluation

Arabic and German are scored and ranked separately.

* **Task 1:** Recall@K (K = 2, 5, 10) and Binary Preference (B-Pref), computed on the top 10 retrieved abstracts per claim. The ranking is based on the average of the four metrics. Each metric is normalised so that a perfect system scores 1.0.
* **Task 2:** end-to-end macro-F1 over all gold claim–abstract pairs (a gold pair that is not retrieved counts as *Not Enough Information*), which is used for the ranking. Macro- and weighted-F1 over the retrieved, annotated pairs are also reported.

After the submission deadline, retrieved abstracts that have not been annotated yet will be evaluated automatically and added to the gold data, and the final scores will be computed on the extended gold data.

## Rules

* Systems must use only the Arabic or German claims as input. Using the original English claims, or mapping translated claims back to them (e.g. via the public English ClimateCheck dataset), is not allowed.
* Releasing the code of submitted systems is mandatory. Teams must share a link to their code (e.g. a public GitHub repository) by the system submission deadline, so that we can verify compliance with the rules before announcing the final ranking. Submissions without released code, or that do not comply with the rules, will not be included in the final ranking.
* We encourage the use of open-source models, but closed-source models are also allowed. Teams may use additional external resources to train their models.

## Important dates

* Release of datasets: December 01, 2026
* Testing phase begins: December 01, 2026
* Deadline for system submissions: January 04, 2027
* Deadline for paper submissions: January 11, 2027
* Notification of acceptance: February 08, 2027
* Camera-ready papers due: February 16, 2027
* Workshop: May 11, 2027 (TBC)

We encourage and invite participation from junior researchers and students from diverse backgrounds. Participants are also highly encouraged to submit a paper describing their systems to the NSLP-SDP 2027 workshop.

## Shared task organisers:

* <a href="mailto:raia.abu_ahmad@dfki.de">Raia Abu Ahmad (DFKI, Germany)</a>
* <a href="mailto:georg.rehm@dfki.de">Georg Rehm (DFKI, Germany)</a>

For questions, please post in the Codabench forum or contact the organisers by email.

## References and further reading:
* Abu Ahmad, R., Usmanova, A., & Rehm, G. (2025, July). [The ClimateCheck shared task: Scientific fact-checking of social media claims about climate change](https://aclanthology.org/2025.sdp-1.24.pdf). In Proceedings of the Fifth Workshop on Scholarly Document Processing (SDP 2025) (pp. 263-275).
* Abu Ahmad, R., Usmanova, A., & Rehm, G. (2025, July). [The ClimateCheck dataset: Mapping social media claims about climate change to corresponding scholarly articles](https://aclanthology.org/2025.sdp-1.5.pdf). In Proceedings of the Fifth Workshop on Scholarly Document Processing (SDP 2025) (pp. 42-56).
* Abu Ahmad, R., Upravitelev, M., Usmanova, A., Solopova, V., & Rehm, G. (2026, May). [ClimateCheck 2026: Scientific fact-checking and disinformation narrative classification of climate-related claims](https://aclanthology.org/2026.nslp-1.pdf#page=61). In Proceedings of the Workshop on Natural Scientific Language Processing (NSLP 2026) @ LREC 2026 (p. 49).
* Huang, K. H., Zhai, C., & Ji, H. (2022, October). [CONCRETE: Improving cross-lingual fact-checking with cross-lingual retrieval](https://aclanthology.org/2022.coling-1.86.pdf). In Proceedings of the 29th International Conference on Computational Linguistics (COLING 2022) (pp. 1024-1035).
* Kocmi, T., Zouhar, V., Avramidis, E., Grundkiewicz, R., Karpinska, M., Popović, M., Sachan, M., & Shmatova, M. (2024, November). [Error span annotation: A balanced approach for human evaluation of machine translation](https://aclanthology.org/2024.wmt-1.131.pdf). In Proceedings of the Ninth Conference on Machine Translation (WMT 2024) (pp. 1440-1453).
* Vladika, J., Schneider, P., & Matthes, F. (2024, May). [HealthFC: Verifying health claims with evidence-based medical fact-checking](https://aclanthology.org/2024.lrec-main.709.pdf). In Proceedings of the 2024 Joint International Conference on Computational Linguistics, Language Resources and Evaluation (LREC-COLING 2024) (pp. 8095-8107).
