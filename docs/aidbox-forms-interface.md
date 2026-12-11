---
description: Manage forms, responses, and print templates in the Forms section of Aidbox UI, and edit Formbox configurations and voice agents in the Resource editor.
---

# Formbox UI

Formbox is managed from the **Forms** section of Aidbox UI (`/u/forms`). Forms are built and filled in the classic Formbox UI (`/ui/sdc`): the Forms section opens the form builder, the renderer, and the Liquid template editor there.

[Configurations](#configurations) and [voice agents](#voice-agents) have no page of their own. They are edited as resources in the Aidbox UI Resource editor.

## Forms section

Open **Forms** in the Aidbox UI sidebar. The section has three tabs: **Forms**, **Responses**, and **Templates**.

### Forms

The **Forms** tab is the default view. It lists questionnaires and [form packages](plan-definitions.md) in a table with Name, Version, Status, Sharing, Type, and Updated columns.

* **Search**: Find a form by name or URL.
* **Filters**: Narrow the list by status and type.
* **Pin**: Keep the forms you are working on at the top of the list.
* **New Form**: Open the form builder with a blank form. The menu next to the button also offers:
  * **Import**: Upload a FHIR `Questionnaire` or `Bundle` as JSON, or generate a `Questionnaire` from a PDF or an openEHR template.
* **New Package**: Combine questionnaires into a form package in the [Package Designer](plan-definition-designer.md). Select questionnaires in the table first to start the package with them.
* **Actions**:
  * **Preview**: Open the form in a popup.
  * **Share**: Generate a shareable link to the form. See [Form sharing](aidbox-ui-builder-alpha/form-sharing.md).
  * **Send**: Send the form to a patient by email. See [Form sending](aidbox-ui-builder-alpha/form-sending.md).
  * **Duplicate**: Create a copy of the form with a unique title and URL.
  * **Open resource**: Open the underlying FHIR resource in the Resource editor.
  * **Delete**: Delete the form. Formbox checks first whether the form is used by other forms or has responses.

Packages appear alongside questionnaires with type **Package**. Expand a package row to see its forms, or use **Edit package** to open it in the Package Designer.

### Responses

The **Responses** tab lists submitted responses in a table with Form, Version, Delivery, Delivery Date, Completion Status, Completion Date, and Subject columns.

* **Search**: Find a response by Response ID, Subject, or Form.
* **Filters**: Narrow the list of responses by additional criteria.
* **Actions**:
  * **JSON**: View the response as a FHIR `QuestionnaireResponse` in JSON format.
  * **PDF**: Download the response as a PDF.
  * **Delivery Details**: View delivery information for the response.
  * **Stop sending**: Cancel a response that has not been delivered yet.
  * **Delete**: Delete the response.

Package runs appear as expandable rows, including runs whose forms have not been opened yet. The parent row shows package status and delivery information; expanding it shows the individual `QuestionnaireResponse` resources. See [reviewing and amending packages](plan-definitions.md#reviewing-and-amending-responses).

### Templates

The **Templates** tab lists [Liquid print templates](aidbox-ui-builder-alpha/printing-forms/liquid-templates.md) with Template, Purpose, Forms, Status, and Updated columns.

* **Search**: Find a template by name or id.
* **New Template**: Open the Liquid template editor with a new template.
* **Delete**: Delete one or more templates.

## Resource editor

Formbox configurations and voice agents are FHIR resources. Open them in the Aidbox UI Resource editor: choose the resource type in **Resource browser**, then open an existing resource or create a new one. For these two types the editor has a **Builder** tab next to the JSON editor.

### Configurations

`SDCConfig` resources hold the [Formbox configuration](aidbox-ui-builder-alpha/configuration.md): language, theme, storage, external services, and the builder and renderer settings.

Open **Resource browser → SDCConfig** (`/u/resource/SDCConfig`). The **Builder** tab groups the settings into **General**, **Storage**, **External services**, **Builder**, and **Renderer** sections, with a search over all fields. Builder and renderer feature flags are in **Builder → Flags** and **Renderer → Flags**.

### Voice agents

`SDCVoiceAgent` resources hold [Voice Agents](voice-agents.md).

Open **Resource browser → SDCVoiceAgent** (`/u/resource/SDCVoiceAgent`). The **Builder** tab is the agent designer with a test console. See [Design and test an agent](voice-agents.md#design-and-test-an-agent).

## Classic UI

The classic Formbox UI is served at `/ui/sdc`. The form builder, the renderer, and the Liquid template editor open there from Aidbox UI. Its Forms page consists of three main sections, accessible through tabs at the left side of the page:

* Form Templates
* Responses
* Form Gallery

### **Form Templates**

The **Form Templates** tab is the default view when you navigate to the Forms page. Initially, this page will be empty. Once you create a form or select one from the form gallery, it will appear in the list of templates.

**Actions Available for Form Templates:**

* **Search**: You can search through the list of form templates to quickly find a specific form.
* **Filter**: You can filter the form templates by category, with the following options:
  * **All**: Displays all available forms and components.
  * **Forms**: Displays forms categorized as questionnaires in FHIR Format.
  * **Components:** Displays custom components that have been created and reused in other forms.
* **Preview**: Click to open a form in a separate popup to view its details.
* **Share**: Generate a shareable link to the form that can be sent to others.

**Additional Actions (Accessible via the Three Dots Menu):**

* **Duplicate Form**: Duplicating a form creates a new form with a unique title and URL.
* **Delete Form or Component**: You can delete a form template or component (sub-form) from Form Templates list. At the same time it will be deleted in the database too.
  * When attempting to delete a form or component, the system checks if the form is in use or if there are any responses associated with it. If applicable, you will be prompted to confirm whether you want to proceed with deletion.

### **Responses**

The **Responses** tab displays user responses to your forms. This tab shows the responses in view mode, allowing you to review completed forms without editing the original submission.

All responses are stored in the database in the QuestionnaireResponse resources.

### **Form Gallery**

The **Form Gallery** allows you to browse through available templates. Once selected, the forms from the gallery will be added to your **Form Templates** tab for use.

There, you will discover over 3000 form templates.

These templates can be:

* viewed in preview mode
* imported into your Aidbox Instance

Once you click the import button, the form is saved to the database and opens in the Form Builder.
