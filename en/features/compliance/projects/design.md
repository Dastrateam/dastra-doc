---
description: >-
  Add the frameworks of a compliance project and choose the controls, tests and
  risks to import.
---

# Project design

The **Design** phase is where you add the frameworks of the project and choose the controls, tests and risks to import. For an overview of the phases, see [Projects](README.md).

The scope and the users of the project are defined when it is created: see [Create a project](README.md#create-a-project).

<figure><img src="../../../.gitbook/assets/image-433.png" alt="The phases of the compliance project, with the Design phase" width="500"><figcaption></figcaption></figure>

## Add a framework

A compliance project is based on one or more frameworks: standards, or internal or custom frameworks. Adding a framework imports its requirements and, depending on your choices, its controls, tests and risks. You can add several frameworks one after the other to the same project.

1. On the project **Overview**, click **Add a framework to project**.
2. At the **Framework selection** step, click **Add** on the card of the framework. **Preview** shows its content.
3. At the **Controls selection** step, choose **Import all controls from the framework** or **Do not import any controls, I want to implement the framework myself**, then click **Next**.
4. At the **Risks selection** step, choose **Import all risks from the framework** or **Import no risks, I want to implement the framework myself**, then click **Next**.
5. At the **Preview** step, check the elements that will be added to your project: controls, tests, risks and threats, each with its state. Click **Validate**.

<figure><img src="../../../.gitbook/assets/image-434.png" alt="Selection of a framework to add to the project"><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/compliance-design-1.png" alt="Controls selection step with the options to import the controls of the framework"><figcaption></figcaption></figure>

Only the published versions of a framework are offered. When several published versions exist, choose the version in the **Version to install** list displayed at the **Controls selection** step, next to the framework name; the current version is preselected.

The project remains attached to the installed version. When it is no longer the current version, the framework card in the project overview displays the **Update available** badge. Moving to another version is done manually with the **Update the framework version** action, which is not possible while an audit is in progress in the project (see [Framework versions](../library/frameworks/versions.md)).

## Share controls across frameworks

When several frameworks are added to the project, Dastra detects the common controls. A control already in the project is not imported a second time: implementing it also covers the requirements of the new framework. On the card of a framework at the **Framework selection** step, the percentage shows the share of its controls already in the project.

## Initialization of controls and tests

The imported controls are added to the project with the **Not implemented** status: you still have to put them in place, then move their status to **Implemented** (see [Control status and exclusion](implement.md#control-status-and-exclusion)). Their tests are attached to the controls with the **Missing Evidence** result: no evidence has been collected yet.

<figure><img src="../../../.gitbook/assets/image-438.png" alt="Project overview with the imported frameworks" width="551"><figcaption></figcaption></figure>

## Preparation of the risk analysis

The risks imported with a framework are the basis of the initial risk assessment and the reference point for calculating the residual risk after the controls are applied. To assess them, see [Project implementation](implement.md#link-and-assess-risks).

<figure><img src="../../../.gitbook/assets/image-439.png" alt="Risk matrix of the project" width="508"><figcaption></figcaption></figure>

## Remove a framework from the project

On the project **Overview**, the **⋯** menu of a framework card offers **Detach framework**. Dastra then removes from the project the controls, tests, risks and threats attached only to that framework. A control that the project still applies through another framework is kept. The archived audits of that framework are deleted with it, assessments included.

Removal is not possible while an audit of that framework is not archived (see [Audits](audits.md)).

Then move on to the **Implementation** phase (see [Project implementation](implement.md)).
