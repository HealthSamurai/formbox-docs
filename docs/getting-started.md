---
description: This article outlines the basic steps to get started with Formbox as an Aidbox module.
---

# Getting started (module)

This guide explains how to start using **Formbox as an Aidbox module**. In this deployment model, Formbox runs on top of Aidbox and uses Aidbox as the underlying FHIR server.

Use this guide if you want to:

- explore Formbox in an Aidbox-hosted sandbox;
- run Formbox locally as part of an Aidbox project;
- open the Form Builder and start creating or editing forms.

## Before you start
{% hint style="info" %}
Formbox was previously known as **Aidbox Forms**. Some UI labels, page names, or older documentation may still use the previous name.
{% endhint %}

As a module of Aidbox, Formbox provides access to Aidbox capabilities, including:

- native FHIR storage;
- pre-fill and data extraction workflows, where data is read from and written directly to Aidbox;
- SQL-on-FHIR and advanced queries across FHIR resources;
- full FHIR API support.

## What you should expect

After completing this guide, you should be able to:

- launch and open Formbox in the browser;
- navigate to the Forms section;
- open the Form Builder;

---

## Option 1. Run Formbox in sandbox

This option is useful if you want to explore Formbox without running Aidbox locally. The current documentation describes the sandbox path through the Aidbox Portal. 

### 1. Create a license in Aidbox Portal

1. Go to [Aidbox Portal](https://portal.health-samurai.io).
2. Sign up for a new account or sign in to an existing one. You will be redirected to the **Resources** tab of your organization.
3. Click on **New resource** to create a new license with:
   - **Product**: `Aidbox`
   - **Usage**: `Development`
   - **Hosting**: `Sandbox`
   - **Name**: any name you prefer
4. Select the FHIR version for your sandbox instance:

   **FHIR version**:

   Choose the version your company or organization already uses for storing and exchanging healthcare data.

   If you do not have a required version yet, `4.0.1` (FHIR R4) is a common default choice.

5. Click `Create` to create a new Formbox instance. This may take a few minutes.

### 2. Open Formbox

After the successful initialization of the new Formbox instance, the portal opens its Aidbox web console.

In the Aidbox web console on the left, click `Aidbox Forms` to launch Formbox.

At this point, you can start exploring Formbox and continue to the Form Builder workflow described below.

The next time you log in to the portal, after signing in successfully, follow these steps to access your previously created Formbox instance:
1. Find your instance on the **Resources** tab of your organization.
2. Open the instance.
3. Click **Open**.

---

## Option 2. Run Formbox locally

### Prerequisites

{% hint style="warning" %}
<img src="../assets/docker.avif" alt="Docker logo" width="240">

Please **make sure** that both [Docker & Docker Compose](https://docs.docker.com/engine/install/) are installed (not required if you're planning to use sandbox).
{% endhint %}

Use this option if you want to run Formbox as part of a local Aidbox setup. 

### 1. Create a license in Aidbox Portal

1. Go to [Aidbox Portal](https://portal.health-samurai.io).
2. Sign up for a new account or sign in to an existing one.
3. Click on **New resource** to create a new license with:
   - **Product**: `Aidbox`
   - **Usage**: `Development` or `Production`
   - **Hosting**: `Self-hosted`
   - **Name**: any name you prefer
4. Click `Create`. You will be redirected to the page of the new license.

### 2. Start Aidbox locally

1. On the license page, follow the steps of the **Run Aidbox locally** section: create a directory and run the command. The command downloads a Docker Compose file with your license and starts Aidbox.

   The Aidbox guide describes the same setup in more detail:

- [Run Aidbox locally](https://www.health-samurai.io/docs/aidbox/getting-started/run-aidbox-locally)

2. Open `http://localhost:8080` in your browser and enter the username and password shown on the license page.

{% hint style="info" %}
To find the username and password later, go to the **Resources** tab of your organization in the Aidbox Portal and open the license.
{% endhint %}

### 3. Open Formbox and start designing forms

After Aidbox is running locally and you are signed in:

1. In the Aidbox web console on the left, click `Aidbox Forms` or follow the direct link: `http://localhost:8080/ui/sdc` to open Formbox.
2. Click `Create Template`.
3. Click `Create in UI Builder`.

From there, you have two options:

- **Create a form in UI Builder from scratch**
- **Create a form from an existing FHIR Questionnaire** using import functionality.

 The next steps are described here:
[Design form in Aidbox UI Builder](aidbox-ui-builder-alpha/)

---

## Enable Audit log

Formbox support [Audit logs](https://www.health-samurai.io/docs/aidbox/access-control/audit-and-logging).

To enable Audit logging follow this [guide](https://www.health-samurai.io/docs/aidbox/tutorials/security-access-control-tutorials/how-to-configure-audit-log)

## Disable SDC operations

In case you have conflicts with your own implementation, you can easily disable SDC operations by setting environment variable:

```
AIDBOX_SDC_ENABLED=false
```
