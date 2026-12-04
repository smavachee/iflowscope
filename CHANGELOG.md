# Changelog

All notable changes to iFlowScope are listed here. Versions follow `MAJOR.MINOR.PATCH`; the Chrome Web Store version always increases.

## 1.0.1 – XSD Studio (December 2026)

Google Chrome (Manifest V3) · non-production tenants (DEV / QAS / PRE) · free, proprietary (closed-source)

**New – XSD Studio**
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

**Improved**
- Panel polish: visible keyboard focus rings, tabular numbers in tables, a consistent selection colour, a *NEW* pill on XSD Studio, and support for the reduced-motion setting.
- The popup has an XSD Studio card and a shortcut hint in the footer.
- Changing the log level now sends the Web UI CSRF token, and API error messages are clearer.

**Under the hood**
- New keyboard command `open-xsd-studio` (Alt + Shift + X). **No new permissions or host permissions.**
- The build, lint and test tooling is now consolidated. 382 / 382 end-to-end tests and 14 / 14 unit suites pass, and lint is clean.

**Known limitations** – see [XSD_STUDIO.md](XSD_STUDIO.md#known-limitations-101): .xlsx only (no .xls); WSDL / XSD imports and includes are not fetched; nested choice / all groups are simplified to sequences; one target namespace per schema; XML validation does not check identity constraints.

## 1.0.0 – Initial release (December 2026)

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
