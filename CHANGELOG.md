# Changelog

All notable changes to iFlowScope are listed here. Versions follow `MAJOR.MINOR.PATCH`; the Chrome Web Store version always increases.

## 1.0.2 – Simpler and read-only (December 2026)

**Update of 1.0.1.** Chrome installs it automatically for everyone who has iFlowScope; favorites, saved views, snippets, XSD Studio drafts and the AI Plugin settings carry over. The store name is now **iFlowScope – Developer Tools for SAP CPI, iFlows and Integration Suite** (it was *iFlowScope for SAP CPI – Integration Suite Monitor & Debugger*).

Google Chrome (Manifest V3) · non-production tenants (DEV / QAS / PRE) · free, proprietary (closed-source)

This release follows the 1.0.1 feature review: keep what helps every day, merge what overlapped, and remove what duplicated SAP's own tools or needed write access.

**Read-only, always**
- iFlowScope no longer has any write path to a tenant. Developer features mode, the Integration Suite API connection (service keys), deploy and undeploy, bulk undeploy, transport (tenant to tenant and same-tenant copy), Beautify layout (apply to tenant), Local sync (push / pull), PowerTrace, the protected-tenant write prompt and endpoint tests are removed.
- Log level, configuration, locks, data stores and variables are changed in Cloud Integration; iFlowScope links to the right screen.
- The header shows a static 🔒 Read-only chip.

**Why Deploy and Transport were removed**
They duplicated Cloud Integration and SAP Cloud Transport Management, and they were the only reason iFlowScope needed write access, service keys and a protected-tenant prompt. Keeping deployment and transport in SAP's tools keeps one deployment history and audit trail. The read-only helpers stay: the reference check (Interface spec → Parameters), deployment errors (Tenant → Health) and Environment diff (compare DEV, QAS and PRE).

**New menu: five sections, 12 pages**
- **Diagnose:** Messages.
- **Flows:** Process Landscape, Flow Map, Track a message, Process health.
- **Documentation:** Interface spec, Package Inventory, Environment diff, XSD Studio.
- **Tenant:** Health, Endpoints and APIs.
- **Toolbox.**
- Footer: AI Plugin (shows on / off) and Settings. Favorites saved under old page names move to the new pages automatically.

**Merged pages**
- **Interface spec** now holds the iFlow overview (with Download ZIP and a link to deploy in Cloud Integration), quality check, diagram, scripts and resources, externalized parameters with the reference check, and message mapping documentation.
- **Flow Map** combines the ProcessDirect chain, the ProcessDirect + JMS map (works before the tenant is read) and "Who uses this" (where-used).
- **Track a message** and **Process health** replace the End-to-End Trace subtabs.
- **Environment diff** (new) compares a package inventory, an iFlow or its parameters with another tenant or a file.
- **Health** adds JMS queues with thresholds and a Retry column to "Needs attention", plus "Retrying (no failures yet)". Endpoints and the API self-test move to **Endpoints and APIs**.
- **Toolbox** holds Format, XPath, XML ⇄ JSON, Encode, JWT, Reference (Code Snippets and Simple Expressions), Value mappings (read-only lookup and duplicate check) and Partner Directory (read-only). **Explain an error** is a Ctrl+K command.
- Messages: the business-key search is now "⇄ Track a message"; saved views keep a delete button instead of import / export.

**Removed**
- Simulation (API test runner), Scenario Library and Flow Generator, Event Monitor (Event Mesh / Advanced Event Mesh), Integration Content and Watch (desktop and webhook notices), the AI Assistant page (AI stays available inside the pages that use it), Mock payloads, the regex and Groovy lint tools, Data Store / Variables / Locks views, Package Inventory collections, the floating launcher button (the collapsed mini panel pill stays) and the floating log-level / inline-trace bar on the designer (inline debugging starts from the mini panel's Canvas action and shows a small run chip).
- Settings: Developer features, floating launcher, canvas toolbar, experimental pages, Local sync options, Watch / webhook section, PowerTrace and runtime-key options. Settings now has four sections: Read-only & non-production, General, AI Plugin, Advanced.
- **If you used Developer features in 1.0.1:** the Script Runner helper iFlow you may have deployed stays on your DEV tenant (undeploy and delete it there), and you can delete the CPI service keys you created for iFlowScope in the SAP BTP cockpit. To clear their saved copies from the browser, use Settings → Data → Reset everything (or remove and reinstall the extension).

**Permissions**
- `notifications` removed. Permissions are now `storage` and `unlimitedStorage`, the SAP Cloud Integration hosts, and optional access only to the AI provider you choose (Anthropic, OpenAI, Azure OpenAI, Google Gemini; SAP AI Core runs on SAP hosts).

**Under the hood**
- `api.send()` refuses any method other than GET / HEAD.
- The service worker no longer relays HTTP, service-key, webhook or broker calls.
- Lint is clean; unit and end-to-end suites updated for the new menu.

**Pre-release quality pass**
- Accessibility (WCAG 2.1 AA, checked with axe-core on every page, light and dark): every drop-down has a name, the read-only badge is announced correctly, XSD Studio's empty tree no longer claims to be a tree, and low-contrast text was fixed (popup links, XSD Studio error count, dark-mode buttons and badges).
- Dark mode: the toolbar popup now follows the Theme setting.
- Responsive: XSD Studio wraps its toolbar and stacks its panes in narrow windows instead of scrolling sideways.
- Branding: the popup shows the iFlowScope wordmark in brand colors (it was dark on dark); the backup file is named `iflowscope-backup-<date>.json`.
- Security: the settings backup no longer contains the AI API key or client secret (an import keeps the key already saved); links that open in a new tab no longer give that tab access to the CPI page; an unused write helper was removed.
- Usability: Esc and a click on the SAP page close the iFlow picker; dropping an image, PDF or other binary file in XSD Studio says it is not supported instead of guessing a layout.
- AI Plugin: international phone numbers (for example +49 170 1234567) are now redacted before sending.
- Spelling: US English throughout the UI and documentation.

## 1.0.1 – First public release (December 2026)

Google Chrome (Manifest V3) · non-production tenants (DEV / QAS / PRE) · free, proprietary (closed-source)

**Four core principles**
- **Read-only by default** – nothing is written to a tenant until you switch on Settings → Mode → Developer features (confirmed opt-in).
- **Your existing SAP authorizations** – works inside your signed-in SAP session and role collections; service keys are optional developer features.
- **Strict zero-data policy** – no analytics, no telemetry, no backend, no remote code. See PRIVACY.md.
- **Complements standard SAP** – adds what developers miss day to day and links back to Cloud Integration for everything else.

**Safeguards**
- Non-production guardrail inside the extension: tenants named prd / prod / production / live (or marked PRD) are blocked; unrecognised names stay paused until confirmed as non-production (Settings → Non-production guardrail allow-list).
- Optional AI Plugin, off by default; only the prompt or selected snippet is sent to the provider you configure.
- Minimal permissions: storage, unlimitedStorage, notifications; SAP Cloud Integration hosts; optional access only to standard AI and webhook endpoints.
- Accuracy note on generated code and recommendations, with a link to the AI Plugin.

**Highlights**
- Mini panel below Deploy: status, last runs, error card on hover, route of the selected run, actions Log · Run · Canvas · Compare · Hops with instant labels.
- Inline debugging on the iFlow canvas; step pop-up with Body / Headers / Properties / Log.
- Compare a failed run with the last successful one; End-to-End trace across ProcessDirect and JMS.
- Error Analysis with a built-in knowledge base; Discover, Govern and Build areas; Code Snippets with a PO ⇄ CPI cheat sheet.

**XSD Studio**
A full-page schema workbench that opens in its own browser tab. Open it from **panel → Build → XSD Studio**, the toolbar popup, **Alt + Shift + X**, or the **XSD** button on any XML / JSON payload viewer. It runs offline in the browser: nothing is uploaded and no tenant is needed. Guide: [XSD_STUDIO.md](XSD_STUDIO.md).
- **Import and generate** from XML, JSON, CSV / TSV, Excel (.xlsx), flat files (delimited or fixed-width), WSDL, OData EDMX, an existing XSD or JSON Schema. The format is auto-detected. Spreadsheets can be read as data rows or as a field-definition sheet. Several samples merge into one structure. Templates are included for a CPI sales order, an IDoc skeleton and a JSON business partner.
- **Data types** are detected automatically (string, integer, decimal, boolean, date, dateTime, time and others) with length, pattern and enumeration facets. Types can be converted in bulk, and names can be standardised to Pascal, camel or snake case.
- **Drag-and-drop restructuring:** move, copy, add, delete and rename nodes; promote / demote; wrap / dissolve; merge / split; flatten / unflatten; convert element ⇄ attribute. Full undo and redo.
- **Occurrence management:** presets (1, 0..1, 1..n, 0..n) or exact minOccurs / maxOccurs, for one node or all its children.
- **Namespaces (Schema tab):** set the target namespace and prefix, add, remove, rename, merge, standardise and repair.
- **Validation and auto-repair:** a live Problems list with one-click Fix and Fix all; XML instance validation against the XSD, and JSON validation against the generated JSON Schema.
- **Export check:** every export is regenerated and re-parsed first. If errors remain, a dialog offers *Auto-fix and continue* or *Show problems*, so nothing invalid is exported.
- **Compare:** fields that were added, deleted, renamed or moved, plus type and occurrence changes, with breaking changes flagged.
- **SAP tab:** IDoc detection and skeleton repair (EDI_DC40, BEGIN, SEGMENT); a CPI mapping readiness checklist and mapping CSV; ESR-style (PI / PO) XSD export.
- **Command bar:** rule-based commands such as *"make Items repeating"* or *"rename CustNo to CustomerNumber"* work without AI. With the optional AI Plugin on, **✨ AI** turns free sentences into those commands for you to review. Only the schema outline is sent, never sample values.
- **Outputs:** XSD (nested or named types), JSON Schema (draft 2020-12), sample XML, sample JSON, documentation (Markdown / HTML), mapping CSV, or everything as a ZIP.
- **Colour-coded tree:** node-kind icons, type-family chips, occurrence badges, namespace badges and error / warning row tints, with a legend under the tree.
- Autosave and named drafts (this browser only), Find, a right-click menu and keyboard shortcuts.

**UI polish**
- Panel polish: visible keyboard focus rings, tabular numbers in tables, a consistent selection colour, a *NEW* pill on XSD Studio, and support for the reduced-motion setting.
- The popup has an XSD Studio card and a shortcut hint in the footer.
- Changing the log level now sends the Web UI CSRF token, and API error messages are clearer.

**Under the hood**
- Keyboard command `open-xsd-studio` (Alt + Shift + X); XSD Studio needs no extra permissions.
- The build, lint and test tooling is now consolidated. 382 / 382 end-to-end tests and 14 / 14 unit suites pass, and lint is clean.

**Known limitations** – see [XSD_STUDIO.md](XSD_STUDIO.md#known-limitations-101): .xlsx only (no .xls); WSDL / XSD imports and includes are not fetched; nested choice / all groups are simplified to sequences; one target namespace per schema; XML validation does not check identity constraints.
