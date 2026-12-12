# Analytical Quality Assurance
Analytical Quality Assurance (AQA) ensures that the analysis is correctly implemented, methodologically appropriate and fit for purpose. This should be planned ahead and incorporated throughout the analytical or development lifecycle, maintaining evidence for the QA activities.

AQA aims to prevent creating incorrect or misleading analytical outputs even when the code or pipeline runs successfully. It starts during requirements and methodology design, continue through development and testing, and be reviewed before release. 

To meet this expectation the project should include:
- **Assurance plan**: Document analytical requirements, methodology, key assumptions, risks and planned QA activities (e.g. docs/qa_plan.md).
- **Automated checks**: This can include appropriate data quality checks in the pipeline and unit tests and integration tests.
- **Validation**: Document why the selected methods are appropriate, document the assumptions and assess if they are satisfied in the data.
- **Peer reviews**: Use merge requests to review code correctness and analytical decisions, recording findings and resolutions.
- **Quality Assurance (QA) evidence**: Keep a QA log, assumptions log and decision log documenting checks performed, outcomes and outstanding limitations.
- **Review before release**: Ensure planned QA activities are completed, significant issues are addressed and appropriate approval is recorded. 

For the AQA is vital to take into account proportionality and increase the QA activities as the project becomes more complex and/or has more risk. The [AQUA book](https://www.gov.uk/guidance/the-aqua-book#roles), which is Government guidance about how to produce robust, fit for purpose analysis, identifies 4 roles `Commissioner`, `Analyst`, `Analytical assurer` and `Approver`. For a less complicated project, the roles do not necessarily mean four separate project team members. However for more complex projects responsibilities should be clearly defined and establish appropriate independence between developing and assuring the analysis.

| AQuA Book role | Responsibility | Practical application in a RAP repository |
|---|---|---|
| **Commissioner** | Defines the analytical need and ensures the analysis addresses the intended purpose. | Reviews requirements, acceptance criteria and whether outputs meet user needs. |
| **Analyst** | Develops the analysis and ensures appropriate methods and quality checks are applied. | Maintains analytical code, automated tests, methodology documentation and QA evidence. |
| **Analytical assurer** | Provides independent challenge and assurance of the analysis, methods and results. | Reviews analytical decisions, assumptions, test evidence and outputs. Records findings through merge requests or QA logs. |
| **Approver** | Determines whether the analysis has sufficient assurance for its intended use. | Reviews completed QA evidence, outstanding risks and limitations, and records approval before release. |