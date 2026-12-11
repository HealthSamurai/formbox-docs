# Release Notes

## November 2026 _`latest, 2611`_

* **Formbox (formerly Aidbox Forms)**
  * Moved the Formbox UI into Aidbox UI: forms, responses, and Liquid print templates are managed in the new [Forms section](aidbox-forms-interface.md#forms-section), and form packages are edited there in the [Package Designer](plan-definition-designer.md).
  * Added Builder tabs for `SDCConfig` and `SDCVoiceAgent` in the Aidbox UI Resource editor, replacing the separate [Configurations](aidbox-forms-interface.md#configurations) and [Voice Agents](voice-agents.md#design-and-test-an-agent) pages.
  * Numbered only answerable questions in the [NHS theme](aidbox-ui-builder-alpha/form-creation/nhs-look-and-feel.md) and showed question numbers on the review page.
  * Removed the experimental speech-to-text widget, the legacy zen-based forms UI and backend, and the legacy `SDCDocument`, `SDCWorkflow`, `SDCWorkflowVersion`, `SDCAddendum`, `SDCFormVersion`, and `SDCFormMetadata` resources.

## October 2026 _`stable, 2610`_

* **Formbox (formerly Aidbox Forms)**
  * Added [confidentiality settings](security-labels-in-forms.md) to the Form Builder: a form or an item can carry a confidentiality security label, responses inherit the form's labels, and masked answers are shown as access restricted in the renderer.
  * Added [choice columns](aidbox-ui-builder-alpha/form-creation/how-to-guides/how-to-display-choice-options-in-columns.md) (`sdc-questionnaire-choiceColumn`): multi-column answer option selects with a column designer in the builder, including reference and ValueSet lookups.
  * Improved [template-based extraction](aidbox-ui-builder-alpha/form-creation/data-extraction.md): merge PATCH support, a new id per repetition for root `allocateId`, and a template picker like the one for Liquid templates.
  * `$populate` now resolves launch context references and reports FHIRPath evaluation failures instead of returning an empty answer.
  * Preserved package identity when sharing [form packages](plan-definitions.md) and validated PlanDefinition conditions and prefills.
  * Formbox uses the FHIR API when the Aidbox format is disabled.
  * Fixed layout and `enableWhen` issues in grid, gtable, htable, and Choice Matrix widgets, and removed extra scrollbars from embedded renderer iframes.
  * Completed locale translations.

## September 2026 _`stable, 2609`_

* **Formbox (formerly Aidbox Forms)**
  * Introduced [AI Scriber](ai-scriber.md) (alpha) to automatically fill forms from conversations, navigate Form Packages, look up terminology codes, and preserve evidence for generated answers.
  * Introduced [Form Packages](plan-definitions.md) to combine multiple forms into a single flow, with forms dynamically linked through enableWhen conditions and cross-form prefill. Packages can be shared via link, email, or embedded, with responses exported as a single PDF.
  * Expanded [Liquid Templates](aidbox-ui-builder-alpha/printing-forms/liquid-templates.md) with template management, form linking, AI-assisted editing, live preview, translations, and PDF export.
  * Introduced the [AI-first Form Builder](aidbox-ui-builder-alpha/ai-first-layout.md) (alpha) to create and modify forms through natural-language instructions, search the Form Gallery and terminology server, import forms from screenshots and PDFs, and interactively build and test forms with AI assistance.
  * Added FHIRPath profiles to validate expressions against the selected FHIRPath engine and guide AI-generated expressions.
  * Expanded the Integrations page in the Formbox UI with guided setup for [embedding](aidbox-ui-builder-alpha/embedding.md) forms and Form Packages and configuring [SMART on FHIR](aidbox-ui-builder-alpha/smart-app-integration.md).
  * Added support for external [DTR](davinci.md) services for `$questionnaire-package` and `$next-question` operations with OAuth2 authentication.
  * Improved the [NHS theme](aidbox-ui-builder-alpha/form-creation/nhs-look-and-feel.md), including checkbox/radio rendering for inline choices and session expiration behavior.
  * Improved AI Settings with automatic model list updates, making newly available models accessible without a Formbox release.

## August 2026 _`stable, 2608`_

* **Formbox (formerly Aidbox Forms)**
  * Introduced [Voice Agents](voice-agents.md) functionality, enabling users to create agents for automated patient voice calls based on questions from existing forms.
  * Enhanced the [new Formbox UI](aidbox-forms-interface.md) and made it the default experience, while preserving the option to switch back to the legacy UI when needed.
  * Improved the textarea experience in long forms by ensuring stable scrolling while users type large amounts of text, making lengthy responses easier and more comfortable to enter.
  * Improved Date field reliability in the renderer when embedded in an iframe, ensuring that entered date values are preserved correctly.
  * Expanded custom attribute support when saving forms, allowing custom attributes with boolean, integer, and decimal data types to be handled correctly.
  * Improved complex PDF form processing and conversion, enabling larger and more resource-intensive PDF forms to be successfully imported and converted into Questionnaire JSON.
  * Added [Liquid print templates](aidbox-ui-builder-alpha/printing-forms/liquid-templates.md): author HTML with FHIRPath in the Form Builder, link a template to a form by purpose, and render HTML or PDF with `$render`.

## July 2026 _`stable, 2607`_

* **Formbox (formerly Aidbox Forms)**
  * Added customizable button labels to the NHS theme (including "continue", final-step "continue", and "submit" buttons).
  * Added a "save and exit" button, displayed by default in the NHS app and in the web version when redirect-on-submit link is configured.
  * Improved validation for time, date, and datetime fields by detecting incomplete values while preserving the user’s partial input.
  * Added validation for 12-hour time entries to prompt users to specify "am" or "pm" without clearing the entered value.
  * Added support for using time items in "enable when" conditions.
  * Improved open choice form submission to support custom values entered through the "specify other" option.
  * Refined the template-based extraction widget layout.
  * Improved subject reference generation in template-based extraction UI.
  * Enhanced allocated id dependency handling in template-based extraction UI.
  * Improved calculated expression error handling so resolved validation errors are cleared in form builder automatically.
  * Improved pagination behavior in the forms grid and added pagination support to the form gallery.

## June 2026 _`stable, 2606`_

* **Formbox (formerly Aidbox Forms)**
  * Added auto-save support to preserve form data when the form is reloaded while being filled out.
  * Improved form submission handling for text fields and date/time/datetime fields, ensuring the latest entered values are submitted even without a prior blur event.
  * Enhanced the signature item to respect the browser locale when displaying the form signing date and time.
  * Updated the Calculated Expression section to open the Advanced Editor by default, helping prevent accidental data loss.
  * Added support for including SDCConfig when sharing a form.
  * Added support for applying themes included in SDCConfig when sharing a form.
  * Improved SDCConfig loading in the embedded form builder via onFetch.

## May 2026 _`stable, 2605`_

* **Formbox (formerly Aidbox Forms)**
  * Improved date validation messaging in NHS forms to provide clearer and more accurate min/max validation feedback.
  * Enhanced the Entry mode layout to ensure required field indicators are displayed consistently.
  * Improved the organization selection experience in multi-organization environments.
  * Enhanced security by restricting AccessPolicy matching to SDC-issued JWT tokens only.
  * Expanded Group item population capabilities with support for FHIR Query configuration and variables.
  * Improved Azure Blob Storage integration for file attachment uploads.
  * Enhanced multilingual form support by automatically loading the default language from the configuration.

## April 2026 _`stable, 2604`_

* **Formbox (formerly Aidbox Forms)**
  * Implemented [EHR integration via SMART on FHIR](aidbox-ui-builder-alpha/smart-app-integration.md), with Formbox acting as a SMART app (read), tested with Cerner.
  * Introduced a new Formbox UI, now available in beta, with a banner on the main Forms page to switch versions.

## March 2026 _`2603`_

* **Formbox (formerly Aidbox Forms)**
  * Supported the ability to run Formbox in [Sandbox mode](getting-started.md).
  * Added the ability to configure a [list of terminology servers](aidbox-ui-builder-alpha/integration-with-external-terminology-servers.md).
  * Implemented a new [Form Builder layout](aidbox-ui-builder-alpha/ui-builder-interface.md#ui-builder-interface-overview), which will become the default in the next release.
  * Added the ability to include a [header](aidbox-ui-builder-alpha/form-creation/widgets.md) and [footer](aidbox-ui-builder-alpha/form-creation/widgets.md) in a form.
  * Implemented workflow automation for [sending forms from UI](aidbox-ui-builder-alpha/form-sending.md) to patients via [email](reference/aidbox-sdc-api.md#notify-a-patient-notify-patient).
  * Added support for [connecting AI agents to Formbox Builder](aidbox-ui-builder-alpha/mcp.md) via MCP.
  * Added the ability to replace the loading spinner with a [custom one](aidbox-ui-builder-alpha/embedding.md#step-4-optional-custom-loading-content).
  * Extended customization options for the embedded Form Builder, including the ability to hide the adaptive form feature and custom renderer selection in [Configuration](aidbox-ui-builder-alpha/configuration.md#configuration-resource-structure).
  * Added full [Form Builder translations](aidbox-ui-builder-alpha/configuration.md#translations), including support for Arabic, and enabled Arabic for [multilingual forms](aidbox-ui-builder-alpha/form-creation/multilingual-forms.md).
  * Supported [form sharing from the root level across tenants](aidbox-ui-builder-alpha/forms-multitenancy.md#form-templates) in multi-tenancy mode.
  * Added the ability to configure a [session timeout parameter](aidbox-ui-builder-alpha/form-sharing.md) for automatic logout in forms.
  * Optimized form loading time for the embedded Form Renderer and Form Builder.
