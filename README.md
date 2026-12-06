# iFlowScope – Developer Tools for SAP CPI, iFlows and Integration Suite

<img src="images/logo.png" alt="iFlowScope" width="96" align="right">

**Free, read-only Chrome extension for SAP Cloud Integration (CPI / SAP Integration Suite) on non-production tenants (DEV / QAS / PRE).**
Version **1.0.2** · Google Chrome (Manifest V3) · free, proprietary (closed-source)

**[Install from the Chrome Web Store](https://chromewebstore.google.com/search/iFlowScope)** · [Configuration guide](CONFIG_GUIDE.md) · [XSD Studio guide](XSD_STUDIO.md) · [Changelog](CHANGELOG.md) · [Privacy policy](PRIVACY.md) · [Terms of use](TERMS.md) · [Report an issue](https://github.com/smavachee/iflowscope/issues)

Open an iFlow in Cloud Integration and iFlowScope is already there: the last runs, the error behind a failed message, the exact step where it broke and the route the message took. Map how your iFlows call each other through ProcessDirect and JMS, follow one order across every iFlow it touched, and generate the technical documentation straight from the iFlow. No manual needed for day-to-day use; the [configuration guide](CONFIG_GUIDE.md) covers the short one-time setup.

> This repository holds the **documentation, terms and support channel** for iFlowScope. The extension's source code is private and is not published here.

![Why did it fail? The answer, right next to Deploy](images/screens/screenshot-1-mini-panel.png)

---

## Four core principles

1. **Read-only, always** – iFlowScope only reads your tenant. It never deploys, saves, deletes or transports anything; for those steps it links you to the right screen in Cloud Integration.
2. **Your existing SAP authorizations** – it works inside your signed-in SAP session and role collections and sees only what your SAP user may see. No extra credentials and no service keys.
3. **Strict zero-data policy** – no analytics, no telemetry, no iFlowScope server, no remote code. Data moves only between your browser and your SAP tenant. See [PRIVACY.md](PRIVACY.md).
4. **Complements standard SAP** – it adds what developers miss day to day (error card, route of a run, inline debugging, run comparison, end-to-end hops, generated documentation) and links back to Cloud Integration for everything SAP already does well. Some overlap with standard screens is natural; iFlowScope does not replace them.

## Non-production only (DEV / QAS / PRE)

iFlowScope is built for development, test and pre-production tenants. The guardrail is part of the extension logic, not just a recommendation:

- A tenant whose name contains **`prd`** or **`prod`** (pre-prod excepted), **`production`** or **`live`**, or that you marked as PRD, is **always blocked**. The panel does not start; there is no override.
- A tenant recognized as DEV / QAS / PRE (`dev`, `sbx`, `sandbox`, `trial`, `qa`, `qas`, `test`, `tst`, `uat`, `stg`, `pre`, `preprod` …) runs normally.
- A tenant with any other name (for example `mycorp-a1b2c3`) stays **paused** until you confirm it as non-production. Confirmed tenants are kept in **Settings → Read-only & non-production** (allow-list) and can be removed there. A production-looking name can never be added.

Never confirm a production tenant. If your production tenant has an unusual name, simply do not confirm it.

## What it does

The full panel has five sections and 12 pages, plus the optional AI Plugin and Settings in the footer.

| Area | Highlights |
|---|---|
| **Mini panel** (below Deploy) | Status of the open iFlow, last runs, error card on hover with likely cause and failing step, route of the selected run, one row of actions: Log · Run · Canvas · Compare · Hops. Quick links: Messages · Flow Map · Spec |
| **Diagnose → Messages** | Recent runs, error analysis with a built-in knowledge base, step pop-up (Body / Headers / Properties / Log), compare a failed run with the last successful one, saved views, ⇄ Track a message |
| **Flows** | **Process Landscape** (which systems send to and receive from which packages) · **Flow Map** (ProcessDirect chains, ProcessDirect + JMS map, who uses an address, queue or credential) · **Track a message** across every hop by MPL ID, correlation ID or business key · **Process health** of saved business processes |
| **Documentation** | **Interface spec** of the open iFlow (technical specification as HTML, PDF via print or Markdown, whole package as a ZIP; overview, quality check, diagram, scripts and resources, parameters, message mapping documentation) · **Package Inventory** for the whole tenant with a 20-sheet Excel export · **Environment diff** (package, iFlow or parameters compared with another tenant) · **XSD Studio** |
| **Tenant** | **Health:** needs attention (failed and retrying runs, JMS queues with thresholds), deployment errors, certificate expiry radar, runtime artifacts, tenant tier and banner · **Endpoints and APIs** with the API self-test |
| **Toolbox** | Format, XPath, XML ⇄ JSON, encode, JWT, Reference (Code Snippets – Groovy, UDFs, XSLT, PO ⇄ CPI – and Simple Expressions), Value mappings (lookup and duplicate check), Partner Directory – all read-only. "Explain an error" is in the Ctrl+K search |
| **XSD Studio** | Full-page schema workbench in its own tab: generate an XSD from XML, JSON, CSV, Excel, flat file, WSDL, OData or JSON Schema; drag-and-drop restructuring; promote / demote, merge / split, flatten / unflatten; minOccurs / maxOccurs; namespace repair; live validation with one-click fixes and a check before every export; XSD comparison with breaking-change detection; IDoc, CPI mapping and ESR helpers; outputs XSD, JSON Schema, sample XML / JSON, documentation and mapping CSV. See [XSD_STUDIO.md](XSD_STUDIO.md) |

## Screenshots

All screenshots show a fictional demo tenant (`demo-dev`): 5 packages and 18 iFlows linked through ProcessDirect and JMS.

**Process flows and tracking**

![Every ProcessDirect dependency, traced](images/screens/02-processdirect-dependencies.png)

![End-to-end chains across ProcessDirect and JMS](images/screens/05-processdirect-and-jms-chain.png)

![Track one order across every iFlow it touched](images/screens/06-track-one-order.png)

![Hop graph and timeline: see exactly where it failed](images/screens/07-hop-graph-and-timeline.png)

**Documentation**

![Technical specification in one click](images/screens/01-interface-specification.png)

![Technical specification: overview](images/screens/02-techspec-overview.png)

![Package inventory for the whole tenant](images/screens/11-package-inventory.png)

![Environment diff: DEV against QAS](images/screens/17-environment-diff-compare.png)

**Diagnose and XSD Studio**

![Inline debugging on the iFlow canvas](images/screens/screenshot-2-canvas-debug.png)

![XSD Studio](images/xsd-01-studio.png)

## Optional AI Plugin

Out of the box, iFlowScope runs completely standalone using local rule-based checks. While live tenant metadata is read directly from your active SAP session, any tool-generated code or screen recommendations are rule-based approximations and may vary depending on your SAP release and system version.

To unlock higher contextual accuracy for scripts, libraries and root-cause suggestions, you can enable the optional **AI Plugin** (the **AI Plugin** entry at the bottom of the menu, or **Settings → ✨ AI Plugin**):

- **Off by default.** Turn it on only if your organization permits the use of AI tools.
- **You choose the provider:** Gemini Nano on your own computer (Chrome built-in, nothing leaves the PC), Google Gemini API, Anthropic Claude, OpenAI / Azure OpenAI or SAP AI Core – with your organization's own key.
- **Only your prompt or the selected snippet is sent** to that provider, with personal data redacted. Message payloads are never sent unless you allow it. Nothing is ever sent to iFlowScope.

## Accuracy disclaimer for generated recommendations

While live tenant data is read directly from your SAP session, any tool-generated code or screen recommendations are rule-based approximations and may vary by SAP release/version. Due to standalone extension limitations, results may not always be 100% accurate – for higher precision, you may enable the optional AI Plugin in Settings (if permitted by your organization). **Always validate in DEV / QAS / PRE before use.**

## Install

1. Open the [Chrome Web Store](https://chromewebstore.google.com/search/iFlowScope), search **iFlowScope**, click **Add to Chrome**.
2. Pin it to the toolbar.
3. Open an iFlow on your DEV / QAS / PRE tenant – the mini panel appears below **Deploy**.

One-time optional setup (non-production allow-list, tenant tier, AI Plugin): **[CONFIG_GUIDE.md](CONFIG_GUIDE.md)**.

## What's new in 1.0.2

1.0.2 is an update of 1.0.1; Chrome installs it automatically and your settings carry over.

- **Read-only, always.** Developer features, deploy, transport, layout changes, Local sync, PowerTrace, endpoint tests and the CPI service keys are gone. iFlowScope never writes to your tenant.
- **A shorter menu:** five sections and 12 pages – Diagnose, Flows, Documentation, Tenant, Toolbox – plus the AI Plugin and Settings. Favorites move to the new pages automatically.
- **Merged and new pages:** Interface spec, Flow Map, Track a message, Process health and the new Environment diff.
- **Fewer permissions:** the notifications permission and the webhook and event-broker hosts are no longer requested.
- **New name in the Chrome Web Store:** *iFlowScope – Developer Tools for SAP CPI, iFlows and Integration Suite*.

Full list: [CHANGELOG.md](CHANGELOG.md).

## Deploy and transport stay in SAP's tools

iFlowScope does not deploy, undeploy or transport content (1.0.1 could, with Developer features switched on; 1.0.2 removed this). Cloud Integration and SAP Cloud Transport Management already do that well, and keeping those steps there keeps one deployment history and one audit trail. iFlowScope helps around both: the reference check in **Interface spec → Parameters**, the deployment error list in **Tenant → Health**, a link to deploy in Cloud Integration on **Interface spec → Overview**, and **Documentation → Environment diff** to see what differs between DEV, QAS and PRE before and after a transport.

## Known limitations (v1.0.x scope)

Please don't log these as bugs – they are deliberate v1 boundaries:

- **Google Chrome only.** Microsoft Edge, Brave and other Chromium browsers are planned for upcoming releases.
- **Non-production only.** Production tenants are blocked by design.
- **Read-only.** Deploy, configuration changes, log level and transports are done in Cloud Integration; iFlowScope links you there.
- **SAP-hosted addresses only:** `*.hana.ondemand.com` and `*.sapcloud.cn`. Custom domains are not supported yet.
- **AI providers:** only the standard endpoints (Gemini, Claude, OpenAI / Azure OpenAI, SAP AI Core). Corporate proxies or custom AI hosts are not supported yet.
- **Log level** is shown read-only; change it in Cloud Integration (Monitor → Manage Integration Content).
- **Generated code and recommendations** are reference patterns – see the accuracy disclaimer above.
- **XSD Studio:** .xlsx only (no .xls); `import` / `include` references are not fetched; nested `xs:choice` / `xs:all` are simplified to sequences; one target namespace per schema; the XML validator does not check identity constraints. Full list in [XSD_STUDIO.md](XSD_STUDIO.md#known-limitations).

## Roles you need

iFlowScope shows only what your SAP user may see. Typical role templates: `MonitoringDataRead` (messages, runtime), `WorkspacePackagesRead` (design-time, specifications, inventories), `ReadSecurityMaterial` (certificates). **Tenant → Endpoints and APIs → API self-test** shows exactly what is missing.

## Support and feedback

- **Bugs and ideas:** [GitHub Issues](https://github.com/smavachee/iflowscope/issues) – please include the iFlowScope version, tenant type and steps to reproduce. Remove tenant names, subaccount IDs, host names, e-mail addresses and any customer data from text and screenshots.
- **E-mail:** s.mavachee@gmail.com
- **Security issues:** please e-mail rather than opening a public issue.

## Terms, licence and privacy

iFlowScope is **free, proprietary (closed-source) software**, licensed – not sold – under the [Terms of Use](TERMS.md). © 2026 SunilMavachee. All rights reserved. It is provided "as is", without warranty. Privacy: [PRIVACY.md](PRIVACY.md).

## Version history

| Version | Date | Notes |
|---|---|---|
| **1.0.2** | December 2026 | Update: read-only always, new name, five sections and 12 pages, process flows and tracking, one-click documentation, Environment diff; write features, service keys and the notifications permission removed |
| **1.0.1** | December 2026 | First public release – Google Chrome, non-production tenants (DEV / QAS / PRE), read-only by default, XSD Studio, optional AI Plugin |

---

<sub>**Trademarks.** SAP, SAP BTP, SAP Cloud Integration, SAP Integration Suite, SAP AI Core and other SAP products and services mentioned here, as well as their respective logos, are trademarks or registered trademarks of SAP SE (or an SAP affiliate company) in Germany and other countries. iFlowScope is an independent tool and is not affiliated with, sponsored, endorsed or certified by SAP SE. Google Chrome and Gemini are trademarks of Google LLC; other product names are trademarks of their respective owners. All screenshots show a demo tenant with fictional data.</sub>
