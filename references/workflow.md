# Verification and paper design workflow

This guide sets out the IAL Paper Forge workflow. Use the [Pearson source index](sources.md) and unit guides for the specification and official paper format. Use the [qualitative written-response guide](written-response.md) for the corresponding practice format and mark scheme.

## Freeze the question paper and evidence

Keep one record per part and share the fields relevant to the intended use.

| Field | What to record |
| --- | --- |
| Paper | Subject, Pearson qualification, specification issue and revision date, unit code, exam series or original paper version, variant, and whether the paper is complete or an extract |
| Question and marking | Part ID, wording and figure versions, command word, printed marks, required answer form, marking points and dependencies |
| Specification | Item number, brief topic summary, restrictions or prerequisites, source ID and printed page |
| Assessment objectives | Skill demonstrated at each marking point, proposed AO, marks, rationale and review status |
| Independent solution and verification | Independent result, calculation or proof, differences from the supplied mark scheme, omissions and proposed corrections |
| Reproducibility | Where applicable, template version, seed or sampling rules, final parameters, figure data and consequential design choices |

For screenshots and PDFs, check page order, minus signs, superscripts and subscripts, brackets, radicals, angle symbols and paper variant. Inspect axis scales, arrows, open and closed endpoints, units and error bars. Solve from the material available to students. Record and freeze that result before consulting the author's solution. A question paper alone supports a check of solvability and a worked solution. Reviewing the original marking decisions requires the supplied mark scheme.

## Independent verification

| Check | Evidence to record | Type of evidence |
| --- | --- | --- |
| Completeness and mark totals | Every question number matches between the question paper (QP) and mark scheme (MS). Marks are positive integers and totals reconcile for parts, questions, sections and the full paper. Alternative routes earn credit only once. | Determinable |
| Assessment structure | Check cover, duration, raw mark total, question formats, sections, reference material and instructions against the target format. Use applicable Pearson rules for official formats and the user's requirements or the relevant project convention for targeted practice. Treat question counts from samples as observations. | Determinable or needs source |
| Specification coverage | Locate each official statement and restriction. Give a solution using only permitted skills. If a method outside the specification offers a shortcut, also check whether there is a reasonable in-scope route. | Source check and professional judgement |
| AOs | Identify the skill demonstrated by each scoring point before summing. Divide parts that assess multiple AOs by marking point. Where ranges apply, report whether totals meet the ranges and whether the evidence supports the classifications. | Totals are determinable. Classification requires judgement. |
| Mathematical correctness and completeness | Derive independently or use available symbolic tools. Check admissible values, domains, denominators, validity of transformations in both directions, completeness of roots, endpoints, precision and required answer form. | Determinable by proof or counterexample |
| Physical consistency | Form the equations independently. Check vector directions, signs, SI prefixes, conversions, dimensions, significant figures, orders of magnitude and limiting cases. | Dimensions and algebra are determinable. Model suitability requires judgement. |
| Practical skills and open responses | Check feasibility, instrument resolution, whether the data support the conclusion, alternative explanations and marking boundaries. | Heuristic or teacher review |
| Originality | Within the public reference sample authorised for use, compare distinctive wording, contexts, figures, data and combinations of question parts. Record the scope of comparison. | Heuristic |

### Mathematics solutions

- Reconstruct expressions and assumptions from the paper. Solve equations over the original domain and find the **complete solution set**. Pay particular attention to trigonometric periods, angular units and endpoints. After squaring, taking logarithms or dividing by an expression containing an unknown, substitute candidates into the original equation and check for lost branches. Numerical spot checks can find counterexamples. Establish general validity by derivation or symbolic verification with applicable assumptions.
- Compare domains after simplification. For example, `(x²−1)/(x−1)` and `x+1` agree for `x≠1`, and the first expression is undefined at `x=1`. Record which domain restrictions follow from the question and which missing conditions would alter the solution set.
- For indefinite integration, check by differentiation and include an arbitrary constant. Follow the wording where the question requests one antiderivative, supplies an initial condition or asks for a definite integral. For geometric area, split at zeros or intersections so the areas are positive. Check initial conditions, units and bounds by substitution.
- For an exact form, specified method or prescribed answer form, check the value and the reasoning against the full instruction. Look for legitimate equivalent forms and separately creditable steps. Use a checkable hand calculation if tools are unavailable. Record any results the tool could not establish.
- For M1, draw a free-body diagram and check directions, pivot, moment arms, equilibrium equations and contact conditions. Distinguish static from limiting friction and verify that signs of reaction, tension, time and velocity fit each stage of the motion.

### Physics solutions and data

- Keep sufficient precision in intermediate results and use the question or its mark scheme to determine final rounding. Check axis multipliers, unit conversions and answer units independently. Also derive the physical relationship when a formula passes the dimensional check.
- For single-answer multiple-choice questions, test every option. Check equivalent units, rounding, different plausible assumptions and duplicate options for unintended multiple correct answers. For qualitative questions, state the necessary causal links, acceptable equivalent wording and alternative scientific reasoning.
- Check independent, dependent and control variables, instrument range and resolution, zero readings, repeats, safety and the limits of each experimental conclusion. Distinguish random variation, resolution and systematic bias. Select uncertainty methods that fit the readings and model, and state how uncertainties propagate and what units apply.
- Take two well-separated points on the fitted line to find its gradient. Check the intercept, range, error bars, sample size and reasons for treating data as outliers where relevant. Label simulated data and ensure the resolution and noise fit the instruments or model. Refer unresolved experimental designs and borderline answers for teacher review.

## Paper design and delivery

1. **Blueprint.** Assign marks, proposed AOs and content coverage before writing the full paper. Check the official-format blueprint against the unit's structure, mark total and AOs. For targeted practice, follow the user's scope, skills and paper format. Use historical question counts, difficulty order and time allocation only as evidence from the named sample.
2. **Choose parameters.** Start with a solvable question design. To design a cubic with derivative `k(x−r)(x−s)`, choose `k≠0` and distinct real roots `r,s`. To test tangents and normals in P1, choose a point with non-zero gradient and give the expanded cubic to the reviewer to differentiate, substitute and check the lines independently. For stationary points and extrema, use P2.3 §7.1. Check other designs for repeated or out-of-range roots, zero denominators, undefined derivatives and degenerate parameters. Verify the actual values in each variant against the intended skills and constraints.
3. **Mark scheme and worked solutions.** Specify the evidence, marks, dependencies and valid alternatives for each scoring point. For Mathematics, use M/A/B conventions checked against the relevant mark scheme and state exactly when credit applies. For Physics, specify creditable evidence, equivalent wording and any unit or numerical tolerance. For follow-through (FT) or error carried forward (ECF), state the conditions and exceptions. For an official past paper, use the matching series and variant's mark scheme. Give complete worked solutions and explain the assumptions in a separate document.
4. **Delivery checks.** Check the cover, figures and question cross-references. Reconcile mark totals by section and across the full paper. Keep numbering consistent across the question paper, mark scheme, worked solutions and report. Inspect rendered equations, figures and page breaks in the PDF. For local revisions, recheck shared parameters, dependent parts and the total.

Give reproducible evidence for each finding and report individual and overall outcomes. A confirmed material error makes the overall result **Needs revision**. Use **Pending review** if incomplete evidence affects intended use. Report completed checks as passing where appropriate and limit conclusions about an extract to that extract. State how much originality checking was performed. If originality remains pending for a delivery that requires it, report the completed checks, such as those for Mathematics or Physics, and leave originality pending.

| Check and question | Result | Evidence type | Evidence or source | Correction or open item |
| --- | --- | --- | --- | --- |
| QP–MS reconciliation, 2(b) | Needs revision | Determinable | The paper assigns 3 marks and the mark scheme accounts for 2. | Add a valid independent marking point or align the mark total on the paper. |

Use **Pass**, **Needs revision**, **Pending review** or **Not applicable** for each item.

### LaTeX and PDF checks

Apply this workflow to full papers and exercises explicitly requested as PDFs. Deliver individual questions and verification reports in the requested format.

1. Keep separate `.tex` files for the student paper, mark scheme and worked solutions as applicable. Preserve figure assets and relative paths. Check the student paper's numbering, marks and answer space.
2. Compile from the source directory. Use Tectonic if available, for example `tectonic --untrusted --outdir . question-paper.tex`. Compile the mark scheme and solutions from their own files. If Tectonic is unavailable, use an installed compatible LaTeX compiler.
3. Inspect the final PDFs page by page for equations, figures, page breaks and clipping. Compare question numbers and marks across the student and marking materials. Fix and recheck any compilation or layout issues. If compilation remains blocked, provide the completed sources and figures and state the blocker and PDF status.

## Variant-paper workflow

1. **Freeze the source mapping.** Use the student copy to record each part's number, reference page, specification item, command word, marks, required reasoning and figure dependencies. Preserve the underlying skill in multiple-choice questions. Fix the paper and section totals. If the matching mark scheme is available, check the mark structure and requirements for asterisked questions against it.
2. **Choose parameters and conditions.** Set plausible ranges for numerical questions. For selected parts, list alternative conditions that preserve the assessed skill. Define acceptance and rejection conditions before sampling. Check directions, dimensions, significant figures, orders of magnitude, physical constraints, graph resolution and uniqueness of the correct option. Resample if a check fails. For qualitative questions, vary the setting, objects or diagrams. When sampling is deterministic, record the actual seed and parameters.
3. **Generate consistently.** Use one frozen parameter record for the wording, options, labels, figures, marking points and answers. Recalculate all dependencies if a direction, temperature or other condition changes. For example, include the loss in gravitational potential energy when modelling downhill braking, and align the stated displacement and diagram arrows downhill.
4. **Verify independently.** Solve each part from the frozen student paper before consulting the new mark scheme. Check the source mapping against the variant for marks, command words, specification coverage, required reasoning, answers and units, figures and section totals. When an error is found, update the shared parameters or model, regenerate and recheck affected parts and full-paper reconciliation.
5. **Deliver and record changes.** Deliver the student Question Paper PDF, separate Mark Scheme PDF and LaTeX sources. Supply a separate **Change Log PDF** mapping source parts to variant parts and recording changed values or conditions, coordinated figure or marking changes, completed verification and items awaiting review. When applicable, record the actual seed, sampling method and source. Use matching version identifiers across all three PDFs and inspect each rendered page.

## Verification regression examples

Use these original examples and expected outcomes when changing or retesting the workflow. Verify the applicable unit on each run. Start with a valid baseline and vary one factor at a time. Include valid alternatives and properly specified constraints.

| Input or variant | Expected outcome |
| --- | --- |
| Integrate `∫(8x−7) dx`. The mark scheme gives `4x²−7x`. | Needs revision. The arbitrary constant is missing. |
| For the same question, the scheme gives `x(4x−7)+K`, where K is arbitrary. | Pass. This is the complete equivalent family of antiderivatives. |
| Evaluate `∫₀²(8x−7) dx`. The mark scheme gives 2. | Pass for integration. Definite integration is in P2. |
| Solve `2sin x = 1` on `[0°, 360°)`. The scheme gives only 30°. | Needs revision. It omits 150°. This standalone skill is in P2. |
| Replace the interval with an instruction to find all real solutions in radians. The scheme gives both families. | Pass. Giving only the 30° solution needs revision. |
| An interval depends on an unavailable definition or figure, and dropping that condition changes the solution set. | Pending receipt of the material, or needs revision if the source paper itself omits the condition. |
| Simplify `(x²−1)/(x−1)`. The answer is `x+1, x≠1`. | Pass. The answer retains the original domain. If the question explicitly requires the domain and the scheme omits it, revise the scheme. |
| A part is worth 4 marks, and the scheme gives only three 1-mark points. | Needs revision even if the answer is correct. |
| A U1 item uses `F=mv` as a force equation. | Needs revision. The right-hand side has units of momentum. |
| A single-answer question offers both `1.5 m` and `150 cm`, and both meet the conditions. | Needs revision. Two options are correct. |

Evaluate the workflow on papers and annotations held out from development. Split by full paper or underlying question design to keep variants of the same original together. Report counts for flawed cases, valid cases, incorrect passes, incorrect rejections and cases pending review. Use flawed cases as the denominator for incorrect passes and valid cases for incorrect rejections. Report pending cases separately and say whether they prevented release. If no evaluation dataset is available, report only the examples actually run and their outcomes.
