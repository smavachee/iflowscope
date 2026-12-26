# iFlowScope for SAP CPI – Integration Suite Monitor & Debugger

<img src="images/logo.png" alt="iFlowScope" width="96" align="right">

**Free Chrome extension for SAP Cloud Integration (CPI / SAP Integration Suite) on non-production tenants (DEV / QAS / PRE).**
Version **1.0.4** · Google Chrome, Microsoft Edge, Brave and other Chromium browsers (Manifest V3) · free, proprietary (closed-source)

**[Install from the Chrome Web Store](https://chromewebstore.google.com/search/iFlowScope)** · [Configuration guide](CONFIG_GUIDE.md) · [XSD Studio guide](XSD_STUDIO.md) · [Changelog](CHANGELOG.md) · [Privacy policy](PRIVACY.md) · [Terms of use](TERMS.md) · [Report an issue](https://github.com/smavachee/iflowscope/issues)

Open an iFlow in Cloud Integration and iFlowScope is already there: the last runs, the error behind a failed message, the exact step where it broke and the route the message took. No manual needed for day-to-day use; the [configuration guide](CONFIG_GUIDE.md) covers the one-time optional setup.

> This repository holds the **documentation, terms and support channel** for iFlowScope. The extension's source code is private and is not published here.

---

## Four core principles

1. **Read-only by default, with an optional Trace switch on DEV/QAS** – iFlowScope only reads your tenant. The one optional change is the Trace switch (off by default, Preferences), which sets the log level to TRACE on DEV/QAS when you click Trace. It never deploys, saves, deletes or transports anything; for those steps it links you to the right screen in Cloud Integration.
2. **Your existing SAP authorizations** – it works inside your signed-in SAP session and role collections and sees only what your SAP user may see. No extra credentials and no service keys.
3. **Strict zero-data policy** – no analytics, no telemetry, no iFlowScope server, no remote code. Data moves only between your browser and your SAP tenant. See [PRIVACY.md](PRIVACY.md).
4. **Complements standard SAP** – it adds what developers miss day to day (error card, route of a run, inline debugging, run comparison, end-to-end hops) and links back to Cloud Integration for everything SAP already does well. Some overlap with standard screens is natural; iFlowScope does not replace them.

## Non-production only (DEV / QAS / PRE)

iFlowScope is built for development, test and pre-production tenants. The guardrail is part of the extension logic, not just a recommendation:

- A tenant whose name contains **`prd`** or **`prod`** (pre-prod excepted), **`production`** or **`live`**, or that you marked as PRD, is **always blocked**. The panel does not start; there is no override.
- A tenant recognized as DEV / QAS / PRE (`dev`, `sbx`, `sandbox`, `trial`, `qa`, `qas`, `test`, `tst`, `uat`, `stg`, `pre`, `preprod` …) runs normally.
- A tenant with any other name (for example `mycorp-a1b2c3`) stays **paused** until you confirm it as non-production. Confirmed tenants are kept in **Preferences → Non-production guardrail** (allow-list) and can be removed there. A production-looking name can never be added.

Never confirm a production tenant. If your production tenant has an unusual name, simply do not confirm it.

## Optional Assistant

Out of the box, iFlowScope runs completely standalone using local rule-based checks. While live tenant metadata is read directly from your active SAP session, any tool-generated code or screen recommendations are rule-based approximations and may vary depending on your SAP release and system version.

To unlock higher contextual accuracy for scripts, libraries and root-cause suggestions, you can enable the optional **Assistant** in **Preferences → Assistant**:

- **Off by default.** Turn it on only if your organization permits the use of AI tools.
- **You choose the provider:** Gemini Nano on your own computer (Chrome built-in, nothing leaves the PC), Google Gemini API, Anthropic Claude, OpenAI / Azure OpenAI or SAP AI Core – with your organization's own key.
- **Only your prompt or the selected snippet is sent** to that provider, with personal data redacted. Message payloads are never sent unless you allow it. Nothing is ever sent to iFlowScope.

## Accuracy disclaimer for generated recommendations

While live tenant data is read directly from your SAP session, any tool-generated code or screen recommendations are rule-based approximations and may vary by SAP release/version. Due to standalone extension limitations, results may not always be 100% accurate – for higher precision, you may enable the optional Assistant in Preferences (if permitted by your organization). **Always validate in DEV / QAS / PRE before use.**

## What it does

| Area | Highlights |
|---|---|
| **Mini panel** (below Deploy) | Opens with **All Pages**; every page opens in the full window. Status of the open iFlow, last runs (click a run for its steps), error card on hover with likely cause and failing step, route of the selected run, one row of actions: Log · Run · Canvas · Compare · Hops. Quick links: Messages · Dependencies · Spec |
| **Start here** | Trace (optional one-click TRACE on DEV / QAS), Messages, Specification, Dependencies – the four pages used every day, at the top of the menu |
| **Messages** | Recent runs with business keys, a colour-coded cause per failed run, **root cause by layer** (CPI code · network / Cloud Connector · TLS · authentication · target system) with the channel's host, port, proxy type, Location ID and alias, **Copy root-cause summary**, step pop-up (Body / Headers / Properties / Log), compare a failed run with the last good one, **Save as test case**, **redacted run download** (HTML or ZIP) |
| **Flows** | Landscape (systems ↔ packages), **Journey** across iFlows with a **hop chain** (ProcessDirect / JMS link and wait time per hop, *Diagnose this hop*), Performance with a 7-day trend and SLA |
| **Documentation** | Specification: **Technical Specification + Mapping Document as HTML, Word, Markdown or Print / PDF**, optional *Document details* (created by, version, reference, purpose, business process), **test cases and a Unit Test Document**, *Copy as cURL* and *Export Postman collection* (credentials as placeholders), **alias check**, **timer and polling schedules with missed runs**. Inventory with a **package cutover check** (Excel matrix). Compare **live against another open tenant**, scripts and mappings compared by content, alias presence, Match / Drift per iFlow. XSD Studio |
| **Tenant** | Health: **Needs attention** cards (expiring certificates with the iFlows they break, log level left on TRACE / DEBUG, JMS backlog, deployment errors, failed runs), certificate radar, JMS queues, runtime artifacts with idle, **ghosted and duplicate** iFlows. Endpoints with the API self-test |
| **Toolbox** | Format, XPath, XML ⇄ JSON, encode, JWT, Reference (Code Snippets – Groovy, UDFs, XSLT, PO ⇄ CPI – and Simple Expressions), Value mappings (lookup and duplicate check), Partner Directory – all read-only. "Explain an error" is in the Ctrl+K search |
| **XSD Studio** | Full-page schema workbench in its own tab: generate an XSD from XML, JSON, CSV, Excel, flat file, WSDL, OData or JSON Schema; drag-and-drop restructuring; promote / demote, merge / split, flatten / unflatten; minOccurs / maxOccurs; namespace repair; live validation with one-click fixes and a check before every export; XSD comparison with breaking-change detection; IDoc, CPI mapping and ESR helpers; outputs XSD, JSON Schema, sample XML / JSON, documentation and mapping sheet (HTML, Word, Markdown, Print / PDF, CSV). Opens in Advanced mode with the grid canvas. See [XSD_STUDIO.md](XSD_STUDIO.md) |

## Install

1. Open the [Chrome Web Store](https://chromewebstore.google.com/search/iFlowScope), search **iFlowScope**, click **Add to Chrome**. Microsoft Edge, Brave and other Chromium browsers install from the same Chrome Web Store page (Edge: allow extensions from other stores when asked).
2. Pin it to the toolbar.
3. Open an iFlow on your DEV / QAS / PRE tenant – the mini panel appears below **Deploy**.

One-time optional setup (non-production allow-list, Assistant): **[CONFIG_GUIDE.md](CONFIG_GUIDE.md)**.

## What's new in v1.0.4 – easier to find, easier to read

- **One click to more room.** Full window and Restore stand in the blue header, and the small panel opens with all pages. The round button can be dragged out of the way.
- **Shorter page names with icons.** Specification, Dependencies, Journey, Performance, Inventory, Compare and Health.
- **Click a number.** Tiles filter the list below them or open the matching list.
- **Readable on a 14-inch laptop.** Long names stay readable, and columns that do not fit move behind ▸ in the same row.
- **Documents with actual values.** Channel fields use SAP's names, with the parameter name below each value. The steps follow the message flow.
- **A failed run opens on its root cause**, and Needs attention lists the most urgent first.
- **Still light on your tenant.** No new permissions, and nothing new writes to the tenant.

| New name | Name in 1.0.3 |
|---|---|
| Specification | Interface Spec |
| Dependencies | Flow Map |
| Journey | Follow a Message |
| Performance | Flow Health |
| Inventory | Package Inventory |
| Compare | Environment Diff |
| Health | Tenant Health |
| Endpoints | Endpoints & APIs |
| Assistant | AI Plugin |
| Preferences | Settings |

Favorites move to the new names automatically. Pictures were taken with 1.0.3, so some show the earlier page names and icons. The [privacy policy](PRIVACY.md) and [terms](TERMS.md) also use the names AI Plugin and Settings.

## What's new in v1.0.3 – from diagnosis to handover

- **One menu model.** *Start here* (Trace, Messages, Interface Spec, Flow Map), then Flows, Documentation, Tenant and Toolbox. "Message Trace" is now **Follow a Message**; "Process health" is **Flow Health**.
- **Find the failing layer.** A failed run shows which layer broke – CPI code, network or Cloud Connector, TLS, authentication or the target system – with the channel configuration and a one-click summary for the Basis or network team.
- **Documents you can hand over.** Technical Specification + Mapping Document as HTML, Word (.docx), Markdown or Print / PDF, with your own document details. Test cases saved from traced runs become a Unit Test Document, a cURL command or a Postman collection.
- **Get ready for a cutover.** Package cutover check (endpoints, unresolved parameters, missing aliases, expiring certificates, Location IDs) with an Excel matrix; alias check per iFlow; live Environment Diff with Match / Drift per iFlow.
- **Know what needs attention.** Expiring certificates with the iFlows they break, log levels left on TRACE / DEBUG, JMS backlog, timer schedules with missed runs, ghosted and duplicate artifacts.
- **Easier on the eyes.** Softer dark mode, a clearer 7-day chart, Messages that fit a 14-inch laptop, labels in the diagram wrapped by their real width. XSD Studio opens in Advanced mode with the grid canvas.
- **Still light on your tenant.** Everything new reads data iFlowScope already loads, or one cached request (10 minutes to a day). Nothing new writes to the tenant.

| Root cause by layer | Documents to hand over | Follow a Message |
|---|---|---|
| ![Root cause by layer](images/screens/103-root-cause-by-layer.png) | ![Specification as HTML, Word, Markdown or PDF](images/screens/103-documents.png) | ![Hop chain across iFlows](images/screens/103-follow-a-message.png) |

Full list: [CHANGELOG.md](CHANGELOG.md).

## What's new in v1.0.2 – simpler and read-only

- **Read-only.** Developer features, deploy, transport, layout changes, Local sync, PowerTrace, endpoint tests and service keys are gone. iFlowScope never writes to your tenant; it links you to Cloud Integration for changes. [Why Deploy and Transport were removed](#why-deploy-and-transport-were-removed).
- **A shorter menu:** five sections and 12 pages – plus the AI Plugin and Settings.
- **Merged pages:** Interface spec now holds the iFlow overview, quality check, parameters and message mappings; Flow Map combines ProcessDirect chains, ProcessDirect + JMS and where-used; Health adds JMS queues and retrying runs; Toolbox holds the reference, value mappings and Partner Directory; the new Environment diff compares packages, iFlows and parameters across tenants.
- **Removed:** Simulation, Scenario Library and Flow Generator, Event Monitor, Integration Content / Watch (desktop and webhook notices), AI Assistant page, Mock payloads, regex and Groovy lint tools, Data Store / Variables / Locks views, Package Inventory collections, the floating launcher and the canvas log-level bar.
- **Fewer permissions:** storage only, plus SAP Cloud Integration hosts and optional access to the AI provider you choose. The notifications permission and webhook hosts are no longer requested.

Full list: [CHANGELOG.md](CHANGELOG.md).

### Why Deploy and Transport were removed

1.0.1 could deploy on DEV and copy content DEV → QAS when you switched on Developer features. In practice this duplicated what Cloud Integration and SAP Cloud Transport Management already do, and it was the only reason iFlowScope needed write access, service keys and a protected-tenant prompt. Keeping deployment and transport in SAP's own tools keeps one deployment history and one audit trail. iFlowScope still helps around both: the reference check in Specification → Parameters, the deployment error list in Tenant → Health, and Documentation → Compare to see what differs between DEV, QAS and PRE before and after a transport.

## Known limitations (v1.0.x scope)

Please don't log these as bugs – they are deliberate v1 boundaries:

- **Chromium browsers only** (Google Chrome, Microsoft Edge, Brave, Opera, Vivaldi). Firefox and Safari are not supported.
- **Non-production only.** Production tenants are blocked by design.
- **SAP-hosted addresses only:** `*.hana.ondemand.com` and `*.sapcloud.cn`. Custom domains are not supported yet.
- **AI providers:** only the standard endpoints (Gemini, Claude, OpenAI / Azure OpenAI, SAP AI Core). Corporate proxies or custom AI hosts are not supported yet.
- **Log level:** the only change iFlowScope can make is the optional Trace switch (off by default) – TRACE for 10 minutes on DEV / QAS. Other log levels are changed in Cloud Integration (Monitor → Manage Integration Content).
- **Live checks:** iFlowScope never pings a receiver. Root cause, alias and cutover checks use what the tenant already reports; for a live connection test it links to SAP's Connectivity Test.
- **Generated code and recommendations** are reference patterns – see the accuracy disclaimer above.
- **XSD Studio:** .xlsx only (no .xls); `import` / `include` references are not fetched; nested `xs:choice` / `xs:all` are simplified to sequences; one target namespace per schema; the XML validator does not check identity constraints. Full list in [XSD_STUDIO.md](XSD_STUDIO.md#known-limitations-101).

## Roles you need

iFlowScope shows only what your SAP user may see. Typical role templates: `MonitoringDataRead` (messages, runtime), `WorkspacePackagesRead` (design-time, specs), `ReadSecurityMaterial` (certificates). **Tenant → Endpoints → API self-test** shows exactly what is missing.

## Support and feedback

- **Bugs and ideas:** [GitHub Issues](https://github.com/smavachee/iflowscope/issues) – please include the iFlowScope version, tenant type and steps to reproduce. Remove tenant names, subaccount IDs, host names, e-mail addresses and any customer data from text and screenshots.
- **E-mail:** s.mavachee@gmail.com
- **Security issues:** please e-mail rather than opening a public issue.

## Terms, licence and privacy

iFlowScope is **free, proprietary (closed-source) software**, licensed – not sold – under the [Terms of Use](TERMS.md). © 2026 SunilMavachee. All rights reserved. It is provided "as is", without warranty. Privacy: [PRIVACY.md](PRIVACY.md).

## Version history

| Version | Date | Notes |
|---|---|---|
| **1.0.4** | December 2026 | Small panel first with All Pages open, every page in the full window, movable round button, own page names and icons, clickable tiles, readable tables for long names, actual values in the documents |
| **1.0.3** | December 2026 | One menu model, root cause by layer, Word / Markdown / PDF documents, test cases and Unit Test Document, cutover and alias checks, live Environment Diff, Needs attention cards, softer dark mode, Edge and Brave |
| **1.0.2** | December 2026 | Read-only always, 12-page menu, merged pages, removed write and parked features |
| **1.0.1** | December 2026 | First public release – Google Chrome, non-production tenants (DEV / QAS / PRE), read-only by default, XSD Studio, optional AI Plugin |

---

<sub>**Trademarks.** SAP, SAP BTP, SAP Cloud Integration, SAP Integration Suite, SAP AI Core and other SAP products and services mentioned here, as well as their respective logos, are trademarks or registered trademarks of SAP SE (or an SAP affiliate company) in Germany and other countries. iFlowScope is an independent tool and is not affiliated with, sponsored, endorsed or certified by SAP SE. Google Chrome and Gemini are trademarks of Google LLC; other product names are trademarks of their respective owners. All screenshots show a demo tenant with fictional data.</sub>
