# Research project-management toolkit

A practical set of governance and delivery templates for applied research and evaluation projects. The toolkit connects the analytic plan to scope, roles, risks, decisions, data responsibilities, and acceptance criteria so that project controls support the research rather than becoming separate administrative work.

The example project is fictional. The templates are original and can be adapted to education, public-health, nonprofit, or product-evaluation settings.

## What is included

### Initiation and planning

- project charter
- evaluation plan
- data-management plan
- stakeholder register
- work plan
- requirements traceability matrix

### Monitoring and control

- risk and issue register
- decision log
- status report
- change request
- stage-gate criteria
- definition of done

### GitHub collaboration

- change-request issue form
- risk/issue form
- pull-request template
- automated structural validation for CSV templates

## How the pieces connect

The charter defines why the project exists and what success means. The evaluation plan turns that purpose into questions, measures, methods, and deliverables. The requirements matrix traces each commitment to evidence and acceptance criteria. Risks, decisions, and changes remain visible throughout delivery, while stage gates prevent the team from advancing before prerequisites are met.

## Suggested workflow

1. Approve the charter and decision rights.
2. Complete the stakeholder and requirements registers.
3. Align evaluation questions with measures, sources, methods, and deliverables.
4. Approve data access and the data-management plan.
5. Baseline the work plan.
6. Review risks, issues, decisions, and changes on a regular cadence.
7. Use stage gates before data collection, analysis, interpretation, and release.
8. Close with acceptance, handoff, lessons learned, and an archive inventory.

## Repository structure

~~~text
templates/
  project-charter.md
  evaluation-plan.md
  data-management-plan.md
  work-plan.csv
  stakeholder-register.csv
  risk-register.csv
  decision-log.csv
  requirements-traceability-matrix.csv
  change-request.md
  status-report.md
governance/
  stage-gates.md
  definition-of-done.md
examples/education-evaluation/
  charter.md
  work-plan.csv
  risk-register.csv
.github/ISSUE_TEMPLATE/
scripts/
  validate_templates.py
~~~

## Example scenario

**Leadership work sample:** [Two sites are missing second dietary recalls. What should the sponsor do?](examples/nutrition-evaluation/second-recall-decision.md) A one-page fictional decision memo separates a data-delivery problem from a scheduling problem and names who acts, when, and how the decision will be revisited.

[See the sponsor's decision and closeout log](examples/nutrition-evaluation/decision-log.md): one site clears the threshold, the other does not. The log tracks staff time, cost and the next owner.

The [nutrition-evaluation example](examples/nutrition-evaluation/charter.md) adds a fictional planning/readiness case with dietary-assessment questions, governance gates, a dated work plan, risk ownership, and requirement-to-deliverable traceability. It explicitly separates planning from a completed study and descriptive findings from program-effect claims.

The completed example shows a 16-week evaluation of a fictional literacy-support pilot across twelve sites. It demonstrates realistic sequencing, dependencies, risk ownership, contingency triggers, and deliverable acceptance without using proprietary information.

## Tailoring guidance

Run `python scripts/validate_templates.py`, `python scripts/validate_examples.py`, and `python -m unittest discover -s tests -v`. Worked examples validate dates, predecessor references/cycles, completion status, risk ownership, and traceability. The illustrative risk matrix scores Low/Medium/High as 1/2/3: product 1–2 is Low, 3–4 Medium, and 6–9 High. This is a planning convention, not a quantitative probability model.

Keep only the controls that change a decision or reduce meaningful risk. A short analysis may need a one-page charter and a decision log; a multisite evaluation involving protected data may require all of the templates plus organization-specific privacy, security, and review procedures.

These resources draw on standard project-management and research-governance concepts. They are not a substitute for an organization's policies, IRB requirements, data-use agreements, or legal review.

## Skills demonstrated

Research operations · project planning · scope management · risk management · stakeholder engagement · requirements traceability · change control · evaluation governance · GitHub collaboration

## License

[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/legalcode.en), as stated in [LICENSE](LICENSE). Copyright 2026 Matthew Jeans. The existing license is unchanged; when adapting the templates, retain attribution, identify changes, and link the license. Example validation scripts remain under this repository's existing license too.
