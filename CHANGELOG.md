# Changelog

All notable changes to iFlowScope are listed here. Versions follow `MAJOR.MINOR.PATCH`; the Chrome Web Store version always increases.

## 1.0.4 – Easier to find, easier to read (December 2026)

Google Chrome, Microsoft Edge, Brave and other Chromium browsers (Manifest V3) · free, proprietary (closed-source)

**Navigation**
- The mini panel opens with All Pages. A click on a run folds the list and shows its steps and actions; a second click closes the run. Every page opens in the full window; closing it brings the mini panel back.
- **Full window** and **Restore** stand in the blue header. The round button can be dragged along the left and right edge, reset or hidden on a page.
- A page opened from a message steps in front of the dialog and offers the way back.
- New page names: Specification (Interface Spec), Dependencies (Flow Map), Landscape (Process Landscape), Journey (Follow a Message), Performance (Flow Health), Inventory (Package Inventory), Compare (Environment Diff), Health (Tenant Health), Assistant, Preferences. Favorites move automatically.
- XSD Studio opens with both side windows folded.

**Click a number**
- Tiles on Messages, Landscape, Inventory, Health, Certificates, Specification, Dependencies and Performance filter the list below them or open the matching list. The active filter has a chip that clears it.

**Readable everywhere**
- Tables keep room for long names (two lines, the full name on hover). Columns that do not fit move behind ▸ in the same row.
- Package boxes of the Landscape and cards of the Dependencies map have one size and show long names on two lines.

**Documentation**
- Parameters are shown with their actual value. Channel fields use SAP's names, in the order the message flows. Nothing is cut.

**Also**
- A failed run opens on its root cause. Needs attention lists the most urgent first; log levels only for TRACE and DEBUG.
- Nothing about AI is shown while the Assistant is off. A short "What's new" appears once after the update.

## 1.0.3 – From diagnosis to handover (December 2026)

Google Chrome, Microsoft Edge, Brave and other Chromium browsers (Manifest V3) · free, proprietary (closed-source)

**Menu**
- One menu model: *Start here* (Trace, Messages, Interface Spec, Flow Map) on top, then Flows (Landscape, Follow a Message, Flow Health), Documentation (Package Inventory, Environment Diff, XSD Studio), Tenant and Toolbox. The mini panel uses the same pages.
- "Message Trace" is renamed **Follow a Message**, "Process health" is **Flow Health**. Favorites move automatically.

**Messages – find the failing layer**
- Root cause by layer for a failed run: CPI code · network or Cloud Connector · TLS and trust · authentication · target system. Each layer shows passed, failed or not checked, with the failing channel's host, port, proxy type, Location ID, authentication and alias (deployed or missing).
- **Copy root-cause summary** – plain text for the Basis or network team. For Cloud Connector problems it links to SAP's Connectivity Test (iFlowScope never pings a system).
- **Save as test case** from a traced run (input of the first traced step, output of the last, run status), kept in this browser.
- **Download a run** as one HTML report or a ZIP, with e-mail addresses, phone numbers, IBANs, card numbers, tokens and secret fields masked in the browser.
- The list fits a 14-inch laptop: start time and duration share a column, filters wrap.

**Documentation – hand it over**
- Technical Specification + Mapping Document in four formats: **HTML, Word (.docx), Markdown and Print / PDF**, from one row of buttons. Message mappings get the same row.
- Optional **Document details** (created by, version, title, reference, purpose, business process details) are applied to every format and kept per iFlow.
- **Test cases (n)** on the specification: mark each case positive or negative, see Pass / Fail from the run, **Copy as cURL**, **Export Postman collection** and generate a **Unit Test Document**. Credentials are always placeholders.
- **Alias check**: every credential and key alias of the iFlow against Security Material and the Keystore (deployed, missing, expired, wrong type, set at runtime).
- **Schedules**: timer and polling channels in plain words, with expected versus seen runs in the last 24 hours.

**Flows**
- Follow a Message shows a **hop chain**: one card per iFlow with status and duration, the ProcessDirect or JMS link and the wait between hops, the end-to-end time on top, and **Diagnose this hop** on the failed one.
- Flow Health: the 7-day chart scales to the busiest day, labels every bar and marks today; the trend has its own title.

**Package Inventory and Environment Diff**
- **Package cutover check**: every unique endpoint of a package with resolved parameters, missing aliases, expiring certificates and Location IDs, rated Ready / Warn / Missing, exported as an Excel matrix with a "Live test in SAP" column.
- **Environment Diff live**: compare a package with the same package on another open tenant tab – no export and import. Scripts and mappings are compared by content, aliases by presence; each iFlow shows Match or Drift and the page shows the drift count.

**Tenant**
- **Needs attention** cards on Health: certificates that expire (with the iFlows they break), log level left on TRACE or DEBUG, JMS backlog, deployment errors and failed runs, each with one click to the item.
- Artifacts: **ghosted** iFlows (deployed but in no package) and **possible duplicates** (same name or same steps and channels), from the saved tenant read.

**XSD Studio**
- Opens in **Advanced** mode with the **Grid** canvas; Simple and Tree stay one click away and are remembered.
- Documentation output with Document details and HTML, Word, Markdown and Print / PDF (structure plus mapping sheet).

**Look and feel**
- Softer dark mode (no pure black, gentler borders and header), clearer spacing and hierarchy on smaller screens.
- Diagram labels wrap by their measured width.

**Load on the tenant**
- Everything above reads data iFlowScope already loads or one cached request: Security Material and Keystore names (10 minutes), the log-level check (one request, cached), schedule runs (10 minutes). Environment Diff live reads the other tenant with GET requests only. No new write.

**Earlier 1.0.3 changes**

**Navigation and panels**
- The full panel docks at the right, floats (drag the blue header, resize from the corner) or fills the window (⛶). The mode and position are remembered and kept inside the window.
- The mini panel can be dragged anywhere by its header; ⇥ docks it again below Deploy. Its error card opens on the side with room.
- Compact menu mode for the mini panel (footer toggle, remembered): a short list with Trace first, Messages with the failed count of the latest runs, Spec and Flow Map, then Go to: Search (Ctrl+K), Jump to (Cloud Integration pages) and Recent.
- Theme toggle in the full panel header and the mini panel footer: Auto (follows the system) → Light → Dark.
- The mini panel menu is one "All pages" list with Favorites first; single-page groups open directly.
- Quiet badges on SAP's package Artifacts list, direct links from a message into the Cloud Integration monitor, and first-run tips.

**Optional one-click Trace (the only write)**
- Settings → Read-only & non-production → "Trace switch" (off by default). When on, Trace in the mini panel, Messages and the trace view sets the iFlow's log level to TRACE in Cloud Integration, on DEV and QAS tenants only, after one confirmation per session. The time left (10 minutes) shows on the button.
- Every other write is still refused in the API layer. With the switch off, Trace explains where to turn it on and links to Cloud Integration.

**Messages and trace**
- The list shows Application ID and message type, Sender → Receiver and up to three business keys (IDoc number, order number …) from custom header properties, read in the same request.
- Tenants that answer HTTP 501 for the run step list: iFlowScope retries without $inlinecount and $expand, and explains it plainly with a link to the message when the steps are not served.
- Colour-coded triage label per failed run, marked "may clear" when a retry is likely to help (timeouts, 503 / 429); otherwise it fails until fixed. Step-through on the canvas; what each step changed in the body.

**Interface spec and documentation**
- Endpoints are always shown: from the tenant when it serves them, otherwise derived from the sender channels (with a note). The Endpoints and APIs page falls back the same way instead of a 404.
- Channel addresses show the real value instead of {{parameter}} (tenant configuration first, then the iFlow default), with Authentication and Credential / alias columns.
- Message mappings are part of the specification (new section 4a, HTML and Markdown): one row per target field, Source field (occurrence) → Target field (occurrence), the kind (Direct 1:1, Constant, Function, User-defined function …) and the rule.
- Target fields of the XSD that have no mapping rule are listed under each mapping, required ones in red.
- Diagram: long step and channel names wrap inside their boxes; the full name shows on hover.

**Trends, last traffic and version diff**
- Process health opens with the open iFlow's trend: last 24 hours (messages, failure rate, average and p95 duration) and a 7-day chart, coloured against editable SLA limits. Finished days are cached, so the tenant is asked once per day. "Why does it fail?" groups the latest failed runs (up to 10) by cause.
- Tenant → Idle iFlows shows the last message of each iFlow (small requests, three at a time) and exports it to CSV. The result is kept for the day; Count again reads it fresh.
- Interface spec → Compare: "Version on this tenant" compares the design-time draft with the deployed version (or a saved version).

**Search**
- Ctrl+K: type `#` and text to search the code and content of the last tenant read (scripts, XSLT, mappings, properties, value mappings). It sends no requests to the tenant.
- Paste an endpoint URL or path to find the iFlow that serves it.

**XSD Studio**
- Simple mode (Field · Check · Download · Test) and Advanced mode with every tool.
- New Structure | Value view in Test, in the style of the ESR test tab: the schema (Structure | Occurrence | Type) and the message (Structure | Value) side by side, editable values, problems marked on their rows, the matching schema row highlighted, Tree and XML text tabs.

**Load on the tenant**
- At most 6 requests at a time per tab, Retry-After honoured, error texts and working query variants remembered per tab session.
- "What iFlowScope sent" lists the tenant requests of this tab.

## 1.0.2 – Simpler and read-only (December 2026)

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
