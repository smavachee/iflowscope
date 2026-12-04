# iFlowScope – Privacy Policy

*Effective date: 4 December 2026 · applies to iFlowScope 1.0.1 and later*
*Publisher: SunilMavachee (GitHub: smavachee) · Contact: s.mavachee@gmail.com*

iFlowScope is a free browser extension for SAP Cloud Integration (SAP Integration Suite), used on non-production tenants (DEV / QAS / PRE). It follows a **strict zero-data policy**.

## What iFlowScope does not do

- It does **not collect** personal data, usage data, analytics or telemetry.
- It has **no server** of its own. The publisher receives no data from the extension.
- It does **not sell, transfer or share** data with anyone, and does not use data for advertising, credit-worthiness or any purpose unrelated to its single purpose.
- It loads **no remote code**; everything it runs ships inside the extension package reviewed by the Chrome Web Store.

## Data the extension handles on your device

- **SAP tenant data** (iFlows, message processing logs, configuration, certificates) is read from your SAP tenant in your own signed-in session, with your existing SAP authorizations. It is shown in the extension and kept only in the browser tab's memory, apart from caches you can see and clear under **Settings → Tenant cache manager**.
- **Settings and items you choose to save** (for example test cases, saved views, favourites, the non-production allow-list) are stored in your browser's extension storage. If Chrome sync is on, settings sync with your own Google account like other extension settings.

- **XSD Studio** samples and schemas (XML, JSON, CSV, Excel, flat files, WSDL, OData metadata, XSD, JSON Schema) are processed only in your browser and are never uploaded. Your current work is autosaved, and named drafts are kept, in the extension's local storage on this computer. They are not synced, and removing the extension deletes them.

## Optional features (off by default)

**Developer features** (Settings → Mode) must be switched on and confirmed by you. Only then can iFlowScope use service keys you add (stored in the extension's background worker in this browser profile, never shown on web pages and never exported), call your own integration endpoints (endpoint tests, Script Runner on DEV), and send notices to a webhook you configure (Microsoft Teams / Power Automate, Slack or Google Chat).

**AI Plugin** (Settings → ✨ AI Plugin) must be switched on and confirmed by you, and should be used only if your organization permits AI tools. When on, **only your prompt or the snippet you select** is sent to the AI provider you configure (Gemini Nano on your own computer, Google Gemini API, Anthropic Claude, OpenAI / Azure OpenAI or SAP AI Core). Personal data such as e-mail addresses, phone numbers, IBANs, card numbers and tokens is redacted before sending; message payloads are only included if you explicitly allow it. In XSD Studio, the ✨ AI button sends only your sentence and the schema outline (target namespace, element and attribute names, types and occurrences – no sample values), and you review the resulting commands before they run. With Gemini Nano nothing leaves your computer. Data you send to a third-party provider is governed by that provider's terms and your organization's agreement with it.

## Production tenants

iFlowScope does not run on production tenants (see the README). It reads nothing from a tenant it has blocked.

## Links you click

Some help links (for example "search SAP Community for this error") open a page in a new tab when you click them; this sends the search words to that site.

## Removing your data

Remove the extension in `chrome://extensions` to delete all its stored settings and keys, or use **Settings → Data → Reset everything**.

## Changes

Changes to this policy are published in this repository with a new effective date.

## Contact

s.mavachee@gmail.com · https://github.com/smavachee/iflowscope/issues
