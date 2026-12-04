# iFlowScope for SAP CPI – Integration Suite Monitor & Debugger

<img src="images/logo.png" alt="iFlowScope" width="96" align="right">

**Free Chrome extension for SAP Cloud Integration (CPI / SAP Integration Suite) on non-production tenants (DEV / QAS / PRE).**
Version **1.0.1** · Google Chrome (Manifest V3) · free, proprietary (closed-source)

**[Install from the Chrome Web Store](https://chromewebstore.google.com/search/iFlowScope)** · [Configuration guide](CONFIG_GUIDE.md) · [XSD Studio guide](XSD_STUDIO.md) · [Changelog](CHANGELOG.md) · [Privacy policy](PRIVACY.md) · [Terms of use](TERMS.md) · [Report an issue](https://github.com/smavachee/iflowscope/issues)

Open an iFlow in Cloud Integration and iFlowScope is already there: the last runs, the error behind a failed message, the exact step where it broke and the route the message took. No manual needed for day-to-day use; the [configuration guide](CONFIG_GUIDE.md) covers the one-time optional setup.

> This repository holds the **documentation, terms and support channel** for iFlowScope. The extension's source code is private and is not published here.

---

## Four core principles

1. **Read-only by default** – iFlowScope only reads your tenant. Changes (deploy on DEV, transport DEV → QAS, PowerTrace, tests, Script Runner) need **Settings → Mode → Developer features**, a confirmed opt-in.
2. **Your existing SAP authorizations** – it works inside your signed-in SAP session and role collections and sees only what your SAP user may see. No extra credentials by default; service keys are optional and stay in your browser.
3. **Strict zero-data policy** – no analytics, no telemetry, no iFlowScope server, no remote code. Data moves only between your browser and your SAP tenant. See [PRIVACY.md](PRIVACY.md).
4. **Complements standard SAP** – it adds what developers miss day to day (error card, route of a run, inline debugging, run comparison, end-to-end hops) and links back to Cloud Integration for everything SAP already does well. Some overlap with standard screens is natural; iFlowScope does not replace them.

## Non-production only (DEV / QAS / PRE)

iFlowScope is built for development, test and pre-production tenants. The guardrail is part of the extension logic, not just a recommendation:

- A tenant whose name contains **`prd`** or **`prod`** (pre-prod excepted), **`production`** or **`live`**, or that you marked as PRD, is **always blocked**. The panel does not start; there is no override.
- A tenant recognised as DEV / QAS / PRE (`dev`, `sbx`, `sandbox`, `trial`, `qa`, `qas`, `test`, `tst`, `uat`, `stg`, `pre`, `preprod` …) runs normally.
- A tenant with any other name (for example `mycorp-a1b2c3`) stays **paused** until you confirm it as non-production. Confirmed tenants are kept in **Settings → Non-production guardrail** (allow-list) and can be removed there. A production-looking name can never be added.

Never confirm a production tenant. If your production tenant has an unusual name, simply do not confirm it.

## Optional AI Plugin

Out of the box, iFlowScope runs completely standalone using local rule-based checks. While live tenant metadata is read directly from your active SAP session, any tool-generated code or screen recommendations are rule-based approximations and may vary depending on your SAP release and system version.

To unlock higher contextual accuracy for scripts, libraries and root-cause suggestions, you can enable the optional **AI Plugin** in **Settings → ✨ AI Plugin**:

- **Off by default.** Turn it on only if your organization permits the use of AI tools.
- **You choose the provider:** Gemini Nano on your own computer (Chrome built-in, nothing leaves the PC), Google Gemini API, Anthropic Claude, OpenAI / Azure OpenAI or SAP AI Core – with your organization's own key.
- **Only your prompt or the selected snippet is sent** to that provider, with personal data redacted. Message payloads are never sent unless you allow it. Nothing is ever sent to iFlowScope.

## Accuracy disclaimer for generated recommendations

While live tenant data is read directly from your SAP session, any tool-generated code or screen recommendations are rule-based approximations and may vary by SAP release/version. Due to standalone extension limitations, results may not always be 100% accurate – for higher precision, you may enable the optional AI Plugin in Settings (if permitted by your organization). **Always validate in DEV / QAS / PRE before use.**

## What it does

| Area | Highlights |
|---|---|
| **Mini panel** (below Deploy) | Status of the open iFlow, last runs, error card on hover with likely cause and failing step, route of the selected run, one row of actions: Log · Run · Canvas · Compare · Hops |
| **Diagnose** | Error Analysis with a built-in knowledge base, step pop-up (Body / Headers / Properties / Log), compare a failed run with the last successful one, End-to-End trace across ProcessDirect and JMS |
| **Discover** | Process landscape, integration dependencies, connectivity map, impact analysis, interface specifications |
| **Govern** | Tenant tiers and banners, certificate expiry radar, JMS queues with thresholds, data store and variable counts, package inventory |
| **XSD Studio** *(new in 1.0.1)* | Full-page schema workbench in its own tab: generate an XSD from XML, JSON, CSV, Excel, flat file, WSDL, OData or JSON Schema; drag-and-drop restructuring; promote / demote, merge / split, flatten / unflatten; minOccurs / maxOccurs; namespace repair; live validation with one-click fixes and a check before every export; XSD comparison with breaking-change detection; IDoc, CPI mapping and ESR helpers; outputs XSD, JSON Schema, sample XML / JSON, documentation and mapping CSV. See [XSD_STUDIO.md](XSD_STUDIO.md) |
| **Build** | Code Snippets (Groovy, UDFs, XSLT – PO ⇄ CPI cheat sheet), Simple Expressions, Scenario Library; with Developer features: Groovy / UDF / XSLT testers via the Script Runner on DEV, endpoint tests |

## Install

1. Open the [Chrome Web Store](https://chromewebstore.google.com/search/iFlowScope), search **iFlowScope**, click **Add to Chrome**.
2. Pin it to the toolbar.
3. Open an iFlow on your DEV / QAS / PRE tenant – the mini panel appears below **Deploy**.

One-time optional setup (Developer features, service keys, Script Runner, AI Plugin): **[CONFIG_GUIDE.md](CONFIG_GUIDE.md)**.

## What's new in v1.0.1

- **XSD Studio:** a new visual module for schema work. It opens in its own tab from **Build → XSD Studio**, the toolbar popup or **Alt + Shift + X**. You can generate an XSD from XML, JSON, CSV, Excel, flat files, WSDL or OData, reshape it by drag and drop, manage occurrences, namespaces and data types, validate and auto-repair it before export, and compare two versions to spot breaking changes. It runs offline in your browser. Guide: [XSD_STUDIO.md](XSD_STUDIO.md).
- Panel and popup polish: focus rings, tabular numbers, reduced-motion support and an XSD Studio card.
- Changing the log level now sends the CSRF token, and API errors are clearer.
- No new permissions. Full list: [CHANGELOG.md](CHANGELOG.md).

## What's new in v1.0.0

- First public release on the Chrome Web Store.
- Read-only by default, with Developer features as a confirmed opt-in.
- Non-production guardrail: production tenants blocked; unknown tenant names paused until confirmed.
- Optional AI Plugin, off by default.
- Minimal permissions: storage and notifications plus SAP Cloud Integration hosts; optional access only to the standard AI and webhook endpoints you choose.

## Known limitations (v1.0.x scope)

Please don't log these as bugs – they are deliberate v1 boundaries:

- **Google Chrome only.** Microsoft Edge, Brave and other Chromium browsers are planned for upcoming releases.
- **Non-production only.** Production tenants are blocked by design.
- **SAP-hosted addresses only:** `*.hana.ondemand.com` and `*.sapcloud.cn`. Custom domains are not supported yet.
- **AI providers and webhooks:** only the standard endpoints (Gemini, Claude, OpenAI / Azure OpenAI, SAP AI Core; Teams / Power Automate, Slack, Google Chat). Corporate proxies or custom AI hosts are not supported yet.
- **Watch and PowerTrace** run only while a browser tab of the tenant is open and the computer is awake – there is no server component.
- **Log level and PowerTrace** use the same internal command as SAP's monitoring screen; if SAP changes it you get a clear message and everything else keeps working.
- **Generated code and recommendations** are reference patterns – see the accuracy disclaimer above.
- **XSD Studio:** .xlsx only (no .xls); `import` / `include` references are not fetched; nested `xs:choice` / `xs:all` are simplified to sequences; one target namespace per schema; the XML validator does not check identity constraints. Full list in [XSD_STUDIO.md](XSD_STUDIO.md#known-limitations-101).
- **XSLT tester** in the browser depends on the browser still providing an XSLT engine; with Developer features it runs on the DEV tenant through the Script Runner instead.

## Roles you need

iFlowScope shows only what your SAP user may see. Typical role templates: `MonitoringDataRead` (messages, runtime), `WorkspacePackagesRead` (design-time, specs), `ReadSecurityMaterial` (certificates). Changes on DEV with Developer features use your normal edit / deploy roles. **Tenant Landscape → API self-test** shows exactly what is missing.

## Support and feedback

- **Bugs and ideas:** [GitHub Issues](https://github.com/smavachee/iflowscope/issues) – please include the iFlowScope version, tenant type and steps to reproduce. Remove tenant names, subaccount IDs, host names, e-mail addresses and any customer data from text and screenshots.
- **E-mail:** s.mavachee@gmail.com
- **Security issues:** please e-mail rather than opening a public issue.

## Terms, licence and privacy

iFlowScope is **free, proprietary (closed-source) software**, licensed – not sold – under the [Terms of Use](TERMS.md). © 2026 SunilMavachee. All rights reserved. It is provided "as is", without warranty. Privacy: [PRIVACY.md](PRIVACY.md).

## Version history

| Version | Date | Notes |
|---|---|---|
| **1.0.1** | December 2026 | XSD Studio; panel and popup polish; CSRF fix for log-level changes; no new permissions |
| **1.0.0** | December 2026 | Initial release – Google Chrome, non-production tenants (DEV / QAS / PRE), read-only by default, optional AI Plugin |

---

<sub>**Trademarks.** SAP, SAP BTP, SAP Cloud Integration, SAP Integration Suite, SAP AI Core and other SAP products and services mentioned here, as well as their respective logos, are trademarks or registered trademarks of SAP SE (or an SAP affiliate company) in Germany and other countries. iFlowScope is an independent tool and is not affiliated with, sponsored, endorsed or certified by SAP SE. Google Chrome and Gemini are trademarks of Google LLC; other product names are trademarks of their respective owners. All screenshots show a demo tenant with fictional data.</sub>
