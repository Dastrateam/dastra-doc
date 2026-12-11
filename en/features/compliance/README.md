---
description: Manage your compliance with the various frameworks in Dastra.
---

# Compliance

The **Compliance** module organizes your frameworks, controls, tests and audits to demonstrate your regulatory compliance. In the menu, **Compliance** gives access to four entries.

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Projects</strong></td><td>Compliance projects, their phases, their audits and your tasks.</td><td><a href="projects/README.md">README.md</a></td></tr><tr><td><strong>Library</strong></td><td>Reusable frameworks, controls, tests, risks and threats.</td><td><a href="library/README.md">README.md</a></td></tr><tr><td><strong>Scopes</strong></td><td>The organizational units covered by a project.</td><td><a href="scopes.md">scopes.md</a></td></tr></tbody></table>

The fourth entry, **Statistics**, opens the compliance dashboard of the workspace (see [Statistics](#statistics)).

***

## The objects of the module

The module relies on a chain of objects, from regulatory frameworks to compliance evidence.

<figure><img src="../../.gitbook/assets/compliance-object-chain.svg" alt="Chain of objects of the module: framework, requirements, controls, risk scenarios, tests, evidence and audits"><figcaption></figcaption></figure>

| Object | Role | Examples | Links with the other objects |
| --- | --- | --- | --- |
| Framework | Gathers the requirements of a regulatory or standards framework. It also carries a [scoring method](library/frameworks/scoring.md). | GDPR, ISO 27701, ISO 27001, AI Act | It contains several requirements (1 to N). |
| Requirement | An obligation taken from a framework, assessed during audits. It can be flagged as a key measure. | Access control, authorization management, logging | It is implemented by one or more controls (N to N). |
| Control | Describes how a requirement is applied in practice. | Periodic access review, authorization procedure | It answers several requirements, including from different frameworks. It is linked to one or more risks (N to N) and verified by tests (N to N). |
| Risk | A feared event that may have a negative impact on the organization. It appears as **Risks** in the app. | Unauthorized access to sensitive data | Controls prevent or reduce the risk and show the remediation measures in place. |
| Test | Verifies the effectiveness of controls and produces measurable results. | Recurring access review, validation delegation | It verifies one or more controls and relies on several pieces of evidence (1 to N). |
| Test campaign | Organizes tests at scale: sending to teams or customers, central collection of the answers, progress tracking. | | It groups tests. |
| Evidence | Demonstrates compliance. | Policies, procedures, access review reports | It is attached to a test and used during audits. |
| Audit | Assesses the level of compliance: internal audit, self-assessment, preparation of an external audit. | | It relies on requirements, controls, tests and their evidence. |

## A control shared across several frameworks

A control can answer requirements of several frameworks. Tests and evidence are shared, which avoids duplicates and lets you steer compliance across frameworks.

For example, the periodic access review control satisfies a GDPR requirement and an ISO 27001 requirement. It is verified by a test backed by evidence, and it reduces two risks.

<figure><img src="../../.gitbook/assets/compliance-shared-control-example.svg" alt="Example of a control shared by GDPR and ISO 27001, with its test, its evidence and the two risks it reduces"><figcaption></figcaption></figure>

***

## Statistics

**Compliance** > **Statistics** opens the **Compliance Dashboard**, which consolidates all the projects of the workspace. Filter it by **Status** (project phase), **Organizational units** and **Scopes**.

The dashboard contains:

* global indicators, grouped as follows:
  * **Controls**: **Total Controls**, **Passing Controls**, **Not Implemented** and **Orphan Controls** (with no associated requirement);
  * **Tests**: **Total Tests**, **Passing Tests**, **Failing Tests** and **Missing Evidence**;
  * **Audits**: **Total Audits**, **Completed Audits** and **Average Readiness**, with the distribution of requirements between **Compliant**, **Partially Compliant**, **Not Compliant** and **Not Applicable**;
* **Framework Progression**: for each framework, the number of projects and the progress of controls, tests, requirements and risks;
* **Projects by Status**: the distribution of projects by phase;
* **Compliance by Scope**: the compliance level of each scope.

**Average Readiness** is the average of the projects that are not archived and match the filters, each project counting equally. In a project, a compliant requirement counts 1, a partially compliant requirement 0.5 and a scored requirement its score divided by the scale of its method (a 3 out of 5 in CyFun counts 60%). The total is divided by the applicable requirements of all the frameworks of the project, so a framework that has not been audited yet lowers the figure. Only the active audit of each framework is taken into account.

The breakdown between **Compliant**, **Partially Compliant**, **Not Compliant** and **Not Applicable** next to this indicator counts the audits that use compliance statuses. In a scored audit, only the not applicable requirements are counted there: scored requirements appear in none of these counters.

<figure><img src="../../.gitbook/assets/compliance-statistics-1.png" alt="Compliance dashboard with the global indicators, the framework progression and the compliance by scope"><figcaption></figcaption></figure>
