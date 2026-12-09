# IAL Paper Forge

IAL Paper Forge is an Agent Skill for writing, verifying and marking Pearson Edexcel International Advanced Level practice material. It covers all 14 Mathematics units, Physics U1–U6 and the transition between the 2018 and 2027 Physics qualifications.

## Getting started

Install the `ial-paper-forge` directory in an assistant that supports Agent Skills. Keep [SKILL.md](SKILL.md) and the [references](references) directory together. Specify the subject, unit, qualification or exam series, and what you want the assistant to produce. For a past paper, provide the question paper or its paper code and exam series. For marking, also provide the answers to mark and the matching mark scheme.

| Task | What the skill does |
| --- | --- |
| Check a specification | Locate the relevant content statements, paper format and assessment objectives (AOs). |
| Write original questions and papers | Draft individual questions, targeted practice or full papers to a specified scope, question count and mark total. |
| Create a variant paper | Map each part of an authorised source paper to its topic, marks and command word. Change data and selected conditions, then deliver a student paper, mark scheme and separate change log. |
| Write qualitative practice | Draft open-ended written-response questions and their mark scheme. |
| Verify or mark a paper | Solve from the student paper first, then reconcile answers and marks. When marking, explain how the submitted work earned or lost marks. |

## Reference guides

- [Mathematics unit index](references/mathematics.md)
- [Physics unit index and qualification transition](references/physics.md)
- [Official Pearson source index](references/sources.md)
- [Verification, paper design and delivery](references/workflow.md)
- [Qualitative written-response practice](references/written-response.md)

The optional `pearson-sources/` directory is for local reference copies and is excluded from Git. Keep student submissions in a private location.

IAL Paper Forge is an independent project. The project documentation is available under the [MIT License](LICENSE). Linked Pearson materials remain subject to [Pearson's copyright policy](https://qualifications.pearson.com/en/support/support-topics/exams/past-papers/pearson-copyright-policy.html).
