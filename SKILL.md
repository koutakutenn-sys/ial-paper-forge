---
name: ial-paper-forge
description: Use for Pearson Edexcel International Advanced Level Mathematics (P1–P4, FP1–FP3, M1–M3, S1–S3, D1) and Physics (U1–U6) specification checks, original questions, full mock papers, variant papers, qualitative written-response practice, independent verification, mark schemes and marking. Also covers the 2018 to 2027 Physics qualification transition.
license: MIT
---

# IAL Paper Forge

Use the applicable Pearson Edexcel International Advanced Level specification to check scope, verify questions independently with IAL Verify, write questions and practice papers, prepare mark schemes and worked solutions, or mark submitted work against an existing scheme. For individual questions and targeted practice, follow the user's requested question count, marks and duration. For a paper in an official format, check the unit's assessment structure and allocation of marks to assessment objectives (AOs).

## Establish the assessment basis

1. Confirm the Pearson qualification and specification issue first. Match materials by unit code, exam series and paper variant. Pearson's `Mathematics (2018)` and `Physics (2018)` qualifications began teaching in September 2018 and were first assessed in 2019. Use the April 2019 Issue 3 for the [14 Mathematics units](references/mathematics.md), and the July 2021 Issue 3 for [Physics U1–U6](references/physics.md) under the 2018 qualification. Check the transition guidance for Physics 2027. If the version or variant affects the result, check the paper cover, the specification used by the school and Pearson's notices. Give a conditional conclusion when the evidence only supports one.
2. If a local `pearson-sources/manifest.md` is available, consult it for verified Pearson PDFs that match the qualification and issue. Use the [Pearson source index](references/sources.md) if material is missing, the target qualification or series changes, Pearson issues a revision, or the user requests a fresh check. Cite the source ID, qualification, specification issue and date, printed page and item number. Identify AO figures as raw marks or percentages and state the denominator. Check a full paper against every applicable requirement, and flag anything that depends on a missing source.
3. Use the subject guide's unit index to find the paper code, assessment structure and AOs. Then read the unit's content statements and verification notes. For a full paper, check the relevant sample assessment materials or the target series and variant. If the question uses prerequisite knowledge, cite the prerequisite and identify the skill the question actually assesses.
4. Identify each claim's basis. **Official requirements** come from the applicable specification or Pearson rules. **Historical observations** come from named series or sample papers and include past question counts, common question formats and grade boundaries. **Project conventions** cover practice design choices such as intended difficulty, question mix and acceptance criteria. Cite the first two and label the third.

## Qualitative written-response practice

Read the [qualitative written-response guide](references/written-response.md) before writing, verifying or marking a paper in this format. Apply its rules for content, response format, marking and delivery.

## Variant papers

When the user supplies a source paper for adaptation, confirm that its use and intended distribution are permitted. Follow the [variant-paper workflow](references/workflow.md#variant-paper-workflow) and freeze the mapping for every part. Retain the assessed topic, marks and command word. Regenerate numerical values and vary selected conditions while preserving the reasoning being assessed. Update the question text, answer options, figures and mark scheme from the same parameter record.

Independently solve the revised student paper with IAL Verify. After reconciliation, deliver the student Question Paper PDF, a separate Mark Scheme PDF, the LaTeX source files and a separate **Change Log PDF**. Record what changed, which figures or marking points were affected and what verification found.

## IAL Verify

Freeze the draft and independently solve it from the material the student will receive. Consult the supplied answers and mark scheme after recording the independent solution. A separate reviewer can solve from the student paper alone. A single assistant can solve and reconcile in two documented passes. See the [verification workflow](references/workflow.md) for checks, result statuses and mark reconciliation.

- For each part, record the specification item, instruction, marks, evidence for credit and proposed AO. Assign AOs using the actual task and marking evidence. Treat question format, command words and M/A/B labels as insufficient evidence on their own.
- Record evidence, impact and the smallest correction for every finding. Identify whether the result is established by proof, by a mechanical check, by professional judgement or by a teacher review. Mark the item as pending review when pages or key sources are missing, or when an open response has a plausible interpretation that changes the score.
- Mark confirmed errors, out-of-scope requirements, incomplete solution sets, dimensional errors, marking conflicts or significant similarities as needing revision. Solve revised questions again and check affected parts and full-paper totals.

## Writing and marking practice material

1. Make a blueprint for the requested scope. For a full paper, list the specification item, proposed AO, marks, question format and estimated time for each question. For P1, independently solvable parameterised questions are a useful starting point. For Physics U3 and U6, start with the practical skill, instruments and evidence from data, then apply the relevant rules on data processing and uncertainty.
2. Design original contexts, reasoning chains and figures. Follow the [paper design and delivery workflow](references/workflow.md#paper-design-and-delivery), and retain the actual parameters and assumptions used. If the user requests reproducibility, record the seed, generation method, template revision and final parameters. Promise seed-based reproducibility only when sampling is deterministic.
3. Run IAL Verify before delivery. Use English by default for questions, mark schemes, worked solutions and review reports. Deliver the Question Paper, Mark Scheme, Worked Solutions and Verification Report as requested, with student-facing content in its own document. When saving multiple papers, use the user's chosen destination and give each paper its own subdirectory.

   **Compile full papers from LaTeX into PDFs** and supply the `.tex` source. When requested, compile separate PDFs for the mark scheme and worked solutions. Use the [LaTeX and PDF checks](references/workflow.md#latex-and-pdf-checks) before delivery.
4. Mark the answers actually submitted against the paper's mark scheme. Explain each award or deduction, valid alternative methods and common weaknesses. Flag illegible answers. Use demonstrated gaps to write original follow-up practice. Cite official historical grade boundaries only after verifying the unit, series, variant and mark scale. Report raw marks and observed performance for original practice.

Label original papers **Unofficial practice material**. Describe difficulty qualitatively. Claims about official recognition, predicted grades or equivalent difficulty each require independent evidence.
