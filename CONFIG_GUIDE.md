# iFlowScope 1.0.1 – Configuration Guide

Step-by-step setup, non-production guardrails and AI Plugin configuration.

**Part A (Steps 1–4) is all most users need** – about 5 minutes, read-only, no keys.
Part B (Steps 5–8) is optional for developers on DEV. Part C (Step 9) is the optional AI Plugin.

## Before you start

| You need | Notes |
|---|---|
| **Google Chrome** 120 or later | v1.0.x supports Chrome only. Edge, Brave and other Chromium browsers are planned. |
| A **non-production** Cloud Integration tenant | DEV, QAS or PRE on `*.hana.ondemand.com` / `*.sapcloud.cn`. Production is blocked. |
| Your normal SAP user | At least `MonitoringDataRead` and `WorkspacePackagesRead`. |
| Optional – two service keys from your BTP admin | Service **SAP Process Integration Runtime**, key type ClientId/Secret: plan **api** (API key, Step 6) and plan **integration-flow** with role `ESBMessaging.send` (runtime key, Step 7). |
| Optional – your organization's approval for AI tools | Only for the AI Plugin (Step 9). |

---

# Part A – Baseline (everyone)

## Step 1 – Add iFlowScope from the Chrome Web Store

1. Open [chromewebstore.google.com](https://chromewebstore.google.com) and search **iFlowScope** – ①.
2. Open **iFlowScope for SAP CPI – Integration Suite Monitor & Debugger**.
3. Click **Add to Chrome**, then **Add extension**.
4. Click the puzzle icon in the toolbar and pin iFlowScope.

![Chrome Web Store: search for iFlowScope](images/cfg-01-webstore.png)

Updates install automatically.

## Step 2 – Open an iFlow on a DEV / QAS / PRE tenant

1. Open an iFlow in Cloud Integration (Design).
2. The mini panel appears at the far right, below **Deploy** – ①, with the tenant badge – ②, the 🔒 read-only lock – ③ and the last runs – ④.
3. Hover a red run for the error card; double-click the blue header for the full panel, and the full panel's blue header to come back.

![Mini panel below Deploy](images/cfg-02-mini-panel.png)

No panel at all? Click the iFlowScope icon in the toolbar → **Enable on this site**, then refresh.

## Step 3 – Understand the non-production guardrail

iFlowScope checks the tenant name before it starts:

| Tenant name | Example | What happens |
|---|---|---|
| Contains `prd` / `prod` (pre-prod excepted), `production` or `live` | `mycorp-prd`, `mycorp-live` | **Blocked.** ⛔ notice, no panel, no override. |
| Recognised as non-production | `mycorp-dev`, `-qas`, `-test`, `-uat`, `-pre`, `-preprod`, `trial` | Runs normally. |
| Anything else | `mycorp-a1b2c3` | **Paused** until you confirm it as non-production. |

![Production tenant blocked](images/cfg-03-guardrail-blocked.png)

**If your DEV / QAS / PRE tenant has an unusual name:**

1. Click **Confirm as non-production…** on the ⏸ notice – ①.
2. Read the dialog and click **OK** only if the tenant is really non-production. iFlowScope starts.

![Unknown tenant paused, with Confirm button](images/cfg-04-guardrail-paused.png)

Confirmed tenants are listed in **Settings → Non-production guardrail** – ①, where you can **Remove** them – ② or add a host name – ③. A production-looking name is always refused.

![Settings: non-production guardrail allow-list](images/cfg-05-guardrail-settings.png)

> Never confirm a production tenant – even if its name does not contain prd or prod.

## Step 4 – Check the tenant tier (each tenant)

The tier decides what iFlowScope may change: **DEV** allows deploy and tests (with Developer features), **QAS** is a transport target, **PRE** is read-only. Setting **PRD** switches iFlowScope off on that tenant.

1. Full panel → **Tenant Landscape** – ① → **Environment** – ②.
2. Click a preset such as **DEV** – ③, or type your own label.
3. Check **Tier** – ④ (Auto shows what was detected), then **Save** – ⑤.

![Tenant Landscape, Environment: preset, tier, save](images/cfg-06-environment.png)

**Baseline done.** Everything you need for monitoring, diagnosis, inline debugging, run comparison, end-to-end hops, specifications, Code Snippets and the certificate radar now works – read-only, with no keys.

---

# Part B – Developer features (optional, DEV)

## Step 5 – Switch on Developer features

1. Click ⚙ (mini panel footer) to open **Settings**.
2. Under **Mode**, tick **Developer features** – ①.
3. Confirm the dialog. The 🔒 lock in the panel disappears.

![Settings: Mode – Developer features](images/cfg-07-developer-features.png)

Switch this on only on a development computer and only if your role allows changes. Production stays blocked either way.

## Step 6 – Connect the API key (DEV)

Needed for deploy on DEV, transport DEV → QAS and saving configuration.

1. Full panel → **Tenant Landscape** → **API self-test** – ①.
2. Click **🔑 Connect** – ②.
3. Paste the whole **API key** JSON (plan *api*) – ③.
4. Click **Save & test** – ④ and wait for *Connected*.

![API self-test with the Connect button](images/cfg-08-api-key.png)
![Connect dialog: paste the key, Save & test](images/cfg-09-api-key-dialog.png)

## Step 7 – Add the runtime key (DEV)

Needed for endpoint tests and the Script Runner.

1. Full panel → **Simulation** – ① → open **Runtime connection** – ②.
2. Paste the whole **runtime key** JSON (plan *integration-flow*) – ③.
3. Click **Read service key** – ④; host, token URL, client ID and secret fill in.
4. Click **Save connection**, then **Test connection** – ⑤ and wait for *Connection OK*.

![Simulation: runtime connection](images/cfg-10-runtime-key.png)

## Step 8 – Install the Script Runner (DEV only)

Runs your Groovy, UDFs and XSLT on the DEV tenant. Never installed on QAS or PRE.

1. Full panel → **Mappings** → **Groovy / UDF tester** – ①.
2. The box lists two prerequisites – ②. If *Runtime connection* says *not set*, do Step 7 first.
3. Click **Install…** – ③ and confirm.
4. Wait for *● Ready to run on the tenant* – ④.

![Groovy / UDF tester: Script Runner prerequisites and Install](images/cfg-11-script-runner.png)

---

# Part C – Optional AI Plugin

Out of the box, iFlowScope runs completely standalone using local rule-based checks. While live tenant metadata is read directly from your active SAP session, any tool-generated code or screen recommendations are rule-based approximations and may vary depending on your SAP release and system version. To unlock higher contextual accuracy for scripts, libraries and root-cause suggestions, enable the optional AI Plugin.

## Step 9 – Enable and configure the AI Plugin

> Enable it **only if your organization permits the use of AI tools.** When on, only your prompt or the snippet you select is sent to the provider you choose – never to iFlowScope.

1. Open **Settings** (⚙) → **✨ AI Plugin**.
2. Tick **Enable the optional AI Plugin** – ① and confirm the dialog.
3. Choose the **Provider** – ② and enter what it needs – ③ (table below).
4. Keep **Redact personal data** ticked; leave **Allow sending message payloads** off unless your policy allows it – ④.
5. Click **Save AI settings**, then **Test connection** – ⑤.

![Settings: AI Plugin](images/cfg-12-ai-plugin.png)

| Provider | Enter | Where data goes |
|---|---|---|
| Gemini Nano (Chrome built-in) | Nothing – click **Prepare on-device model** once | Stays on your computer (needs Chrome 138+ on supported hardware) |
| Google Gemini API | API key | Google |
| Anthropic Claude | API key | Anthropic |
| OpenAI / Azure OpenAI | API key + Base URL (tick *Azure OpenAI* for Azure) | OpenAI / your Azure tenant |
| SAP AI Core | Paste the AI Core service key + Deployment ID | Your SAP AI Core instance |

When the AI Plugin is on, **✦ Explain** on the error card and the AI pages use it. While it is off, Code Snippets, Error Analysis and the Scenario Library show a short link: *Enable the optional AI Plugin in Settings for higher accuracy.*

![Explain with the AI Plugin](images/cfg-13-ai-answer.png)

---

## XSD Studio – no setup needed

XSD Studio (new in 1.0.1) works out of the box and needs no keys or tenant. Open it from **full panel → Build → XSD Studio**, the toolbar popup, or **Alt + Shift + X**; it opens in its own tab. The ✨ AI button appears only when the AI Plugin (Step 9) is on, and rule-based commands work without it. Full walkthrough: [XSD_STUDIO.md](XSD_STUDIO.md).

---

## Done when

- [ ] Mini panel shows below Deploy on your DEV / QAS / PRE tenants
- [ ] Production tenants show the ⛔ notice; unusual non-production names confirmed
- [ ] Tier checked on each tenant
- [ ] DEV (optional): Developer features on, API key connected, runtime key tested, Script Runner ready
- [ ] AI Plugin tested (optional, if permitted)
- [ ] XSD Studio opens (Alt + Shift + X)

## Quick fixes

| Problem | Fix |
|---|---|
| No mini panel | Toolbar icon → **Enable on this site**, refresh. Check the tenant is on `*.hana.ondemand.com` / `*.sapcloud.cn`. |
| ⏸ "paused on this tenant" | The name is not recognised – confirm it as non-production (Step 3) if it really is. |
| ⛔ "off on production" | By design. iFlowScope is not available on production. |
| "iFlowScope is read-only" message | Step 5 – Developer features. |
| Deploy asks for the API | Step 6. |
| Test connection 401 / 403 | Use the runtime (*integration-flow*) key, not the API key. |
| Script Runner install blocked | Only on DEV – check the tier (Step 4). |
| "The optional AI Plugin is off" | Step 9 – only if your organization permits AI tools. |
| AI endpoint "not granted" | v1.0.x supports the standard provider endpoints only; custom AI hosts and proxies are planned. |

## Before you share screenshots

Mask client subaccount IDs, custom host names and e-mail addresses before posting screenshots in GitHub issues, SAP Community or LinkedIn.

## Remove iFlowScope

`chrome://extensions` → iFlowScope → **Remove**. This deletes all settings and keys. The Script Runner iFlow, if installed, stays on your DEV tenant – undeploy and delete it there.

---

Support: [GitHub Issues](https://github.com/smavachee/iflowscope/issues) · s.mavachee@gmail.com · [Terms](TERMS.md) · [Privacy](PRIVACY.md)

<sub>SAP, SAP BTP, SAP Cloud Integration and SAP Integration Suite are trademarks or registered trademarks of SAP SE in Germany and other countries. iFlowScope is not affiliated with or endorsed by SAP SE. Screenshots show a demo tenant with fictional data.</sub>
