# iFlowScope 1.0.4 – Configuration Guide

Step-by-step setup, non-production guardrails and Assistant configuration.

**Part A (Steps 1–4) is all you need** – about 5 minutes, read-only, no keys. Part B (Step 5) is the optional Assistant.

> **New in 1.0.4:** new page names (Specification, Dependencies, Journey, Performance, Inventory, Compare, Health), a **Full window** button in the blue header and a round button you can move. Pictures were taken with 1.0.3, so some show the earlier page names and icons. There is still nothing to set up: everything new is read-only. The one optional change to a tenant is the **Trace switch** (Preferences → Read-only & non-production, off by default), which sets TRACE for 10 minutes on DEV and QAS when you click Trace.
>
> **Since 1.0.2:** iFlowScope is read-only. Developer features, the API key and runtime key connections, the Script Runner, deploy and transport were removed, so there is nothing to set up for them any more. Deploy and transport in Cloud Integration (and SAP Cloud Transport Management); use **Documentation → Compare** to see what differs between tenants. See [Why Deploy and Transport were removed](README.md#why-deploy-and-transport-were-removed).

## Before you start

| You need | Notes |
|---|---|
| **Google Chrome**, **Microsoft Edge**, **Brave** or another Chromium browser, version 120 or later | Install from the Chrome Web Store. In Edge, click *Allow extensions from other stores* once. Firefox and Safari are not supported. |
| A **non-production** Cloud Integration tenant | DEV, QAS or PRE on `*.hana.ondemand.com` / `*.sapcloud.cn`. Production is blocked. |
| Your normal SAP user | At least `MonitoringDataRead` and `WorkspacePackagesRead`. |
| Optional – your organization's approval for AI tools | Only for the Assistant (Step 5). |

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
3. Hover a red run for the error card, or click a run for its steps. Every page under **All Pages** opens in the full window. Closing it brings the mini panel back.
4. The two icons in the blue header open the side panel and the **Full window**. **Restore** brings the side panel back.
5. If the round iFlowScope button is in your way, drag it along the left or right edge. Right-click it to reset it or hide it on the page.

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

Confirmed tenants are listed in **Preferences → Non-production guardrail** – ①, where you can **Remove** them – ② or add a host name – ③. A production-looking name is always refused.

![Preferences: non-production guardrail allow-list](images/cfg-05-guardrail-settings.png)

> Never confirm a production tenant – even if its name does not contain prd or prod.

## Step 4 – Check the tenant tier (each tenant)

The tier labels the tenant (banner color, tab-title prefix, tier pill). iFlowScope is read-only on every tier; setting **PRD** switches it off on that tenant.

1. Full panel → **Tenant → Health** – ① → **Environment** – ②.
2. Click a preset such as **DEV** – ③, or type your own label.
3. Check **Tier** – ④ (Auto shows what was detected), then **Save** – ⑤.

![Health, Environment: preset, tier, save](images/cfg-06-environment.png)

**Baseline done.** Everything now works – messages and error analysis, inline debugging, run comparison, Dependencies and Journey, Specification, Compare, the certificate radar and the Toolbox – read-only, with no keys.

---

# Part B – Optional Assistant

Out of the box, iFlowScope runs completely standalone using local rule-based checks. While live tenant metadata is read directly from your active SAP session, any tool-generated code or screen recommendations are rule-based approximations and may vary depending on your SAP release and system version. To unlock higher contextual accuracy for scripts, libraries and root-cause suggestions, enable the optional Assistant.

## Step 5 – Enable and configure the Assistant

> Enable it **only if your organization permits the use of AI tools.** When on, only your prompt or the snippet you select is sent to the provider you choose – never to iFlowScope.

1. Click **Assistant** at the bottom of the menu (or open **Preferences** → **✨ Assistant**).
2. Tick **Enable the optional Assistant** – ① and confirm the dialog.
3. Choose the **Provider** – ② and enter what it needs – ③ (table below).
4. Keep **Redact personal data** ticked; leave **Allow sending message payloads** off unless your policy allows it – ④.
5. Click **Save AI settings**, then **Test connection** – ⑤.

![Preferences: Assistant](images/cfg-12-ai-plugin.png)

| Provider | Enter | Where data goes |
|---|---|---|
| Gemini Nano (Chrome built-in) | Nothing – click **Prepare on-device model** once | Stays on your computer (needs Chrome 138+ on supported hardware) |
| Google Gemini API | API key | Google |
| Anthropic Claude | API key | Anthropic |
| OpenAI / Azure OpenAI | API key + Base URL (tick *Azure OpenAI* for Azure) | OpenAI / your Azure tenant |
| SAP AI Core | Paste the AI Core service key + Deployment ID | Your SAP AI Core instance |

When the Assistant is on, **✦ Explain** on the error card, Messages, Specification, Landscape and *Explain an error* (Ctrl+K) use it; the Assistant entry in the menu shows *on*. While it is off, those places show a short link: *Enable the optional Assistant in Preferences for higher accuracy.*

![Explain with the Assistant](images/cfg-13-ai-answer.png)

---

## XSD Studio – no setup needed

XSD Studio works out of the box and needs no keys or tenant. Open it from **full panel → Documentation → XSD Studio**, the toolbar popup, or **Alt + Shift + X**; it opens in its own tab. The ✨ AI button appears only when the Assistant (Step 5) is on, and rule-based commands work without it. Full walkthrough: [XSD_STUDIO.md](XSD_STUDIO.md).

---

## Done when

- [ ] Mini panel shows below Deploy on your DEV / QAS / PRE tenants
- [ ] Production tenants show the ⛔ notice; unusual non-production names confirmed
- [ ] Tier checked on each tenant
- [ ] Assistant tested (optional, if permitted)
- [ ] XSD Studio opens (Alt + Shift + X)

## Quick fixes

| Problem | Fix |
|---|---|
| No mini panel | Toolbar icon → **Enable on this site**, refresh. Check the tenant is on `*.hana.ondemand.com` / `*.sapcloud.cn`. |
| ⏸ "paused on this tenant" | The name is not recognized – confirm it as non-production (Step 3) if it really is. |
| ⛔ "off on production" | By design. iFlowScope is not available on production. |
| Where is Deploy / Transport? | Removed in 1.0.2 – iFlowScope is read-only. Use **Deploy / undeploy in Cloud Integration ↗** on Specification → Overview, and compare tenants in Documentation → Compare. |
| A page shows 403 | Your SAP user lacks a role – Tenant → Endpoints → **API self-test** shows which. |
| "The optional Assistant is off" | Step 5 – only if your organization permits AI tools. |
| AI endpoint "not granted" | v1.0.x supports the standard provider endpoints only; custom AI hosts and proxies are planned. |

## Before you share screenshots

Mask client subaccount IDs, custom host names and e-mail addresses before posting screenshots in GitHub issues, SAP Community or LinkedIn.

## Remove iFlowScope

`chrome://extensions` → iFlowScope → **Remove**. This deletes all settings and keys. If you installed the Script Runner helper iFlow with version 1.0.1, it stays on your DEV tenant – undeploy and delete it there.

---

Support: [GitHub Issues](https://github.com/smavachee/iflowscope/issues) · s.mavachee@gmail.com · [Terms](TERMS.md) · [Privacy](PRIVACY.md)

<sub>SAP, SAP BTP, SAP Cloud Integration and SAP Integration Suite are trademarks or registered trademarks of SAP SE in Germany and other countries. iFlowScope is not affiliated with or endorsed by SAP SE. Screenshots show a demo tenant with fictional data.</sub>
