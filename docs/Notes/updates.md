---
id: updates
title: Release Notes
sidebar_position: 1
description: All notable releases and changes to EVE Wormhole Mapper.
---

All notable changes to EVE Wormhole Mapper are listed here. Full details are available on the [GitHub releases page](https://github.com/pfh59/eve-whmapper/releases).



## EVE Wormhole Mapper v3.5.0 <span class="badge badge--success">Latest</span>
*Nov 30, 2026* · Read [**What's new in EVE-WHMAPPER v3.5.0**](https://github.com/pfh59/eve-whmapper/releases/tag/v3.5.0)

- **System Intel**: a new **Intel** link in the System window opens a dialog built from zKillboard data. It shows who probably lives in the system, its activity profile (PVE or PVP), active timezone and likely fleet composition, plus the 50 most recent kills and the zKillboard Top 10. See [System Intel](../Module/intel.md).
- **AI report (optional)**: a short summary written in your browser language, with any OpenAI-compatible model (OpenAI, Anthropic, Gemini, a local Ollama…). Disabled by default; tested with Claude Haiku 5.5.
- **Map**: a system added with right-click → *Add System* is placed at the right-click position.
- **UI**: uniform dialog buttons (red Cancel/Close, green confirmations).

:::info Upgrade notes
No database migration. The server needs outbound HTTPS access to `zkillboard.com`. The AI report stays disabled until you set `Intel__Ai__Endpoint` and `Intel__Ai__Model` (and `Intel__Ai__ApiKey` for a cloud provider): see [Installation → AI report for System Intel](../GettingStarted/installation.md#ai-report-for-system-intel).
:::

## EVE Wormhole Mapper v3.4.1
*Nov 14, 2026* · Read [**What's new in EVE-WHMAPPER v3.4.1**](https://github.com/pfh59/eve-whmapper/releases/tag/v3.4.1)

- **Instance**: name and description edits are now saved.
- **Map**: a fresh install no longer creates an orphan "Default Maps" map or shows "Mapper Initialization error". New systems are no longer placed under the panel dock.
- **Connection window**: size, mass and EOL status changes show right away, and links without jumps are shown too.
- **UI**: full Thera badge, full-width Import Scan rows, fixed lock and autosave wording.

:::info Upgrade notes
No migration or configuration change — a drop-in upgrade from v3.4.0. An orphan "Default Maps" map (`WHInstanceId` is `NULL`) left by an earlier version is not removed automatically; you can delete it manually.
:::

## EVE Wormhole Mapper v3.4.0
*Oct 12, 2026* · Read [**What's new in EVE-WHMAPPER v3.4.0**](https://github.com/pfh59/eve-whmapper/releases/tag/v3.4.0)

- **Statistics module**: a new *Statistics* entry in the account menu shows the Top 10 Probers and Top 10 Explorers over the last 7 days, the last 30 days and all time, filtered by instance and map.
- **Map panels**: the System, Notes, Signatures, Routes and Connection panels are now windows over the map. You can move, collapse, close and show them again from the dock, and resize the Signatures window. The layout is saved per map in your browser.

:::info Upgrade notes
A database migration (new `ActivityLogs` table) is applied automatically at startup. Back up your database before upgrading. No configuration change is required. Leaderboards start empty: past activity is not backfilled.
:::

## EVE Wormhole Mapper v3.3.2
*Sep 1, 2026* · Read [**What's new in EVE-WHMAPPER v3.3.2**](https://github.com/pfh59/eve-whmapper/releases/tag/v3.3.2)

:::info Drop-in upgrade
This release hardens the CI/CD supply chain (GitHub Actions pinned to commit SHAs, minimal workflow token permissions, build credentials no longer persisted on the runner) and updates dependencies. No application or database changes — a drop-in upgrade from v3.3.1.
:::

## EVE Wormhole Mapper v3.3.1
*Jul 27, 2026* · Read [**What's new in EVE-WHMAPPER v3.3.1**](https://github.com/pfh59/eve-whmapper/releases/tag/v3.3.1)

:::warning Security fix — upgrade recommended
This release fixes a missing per-map authorization check in the SignalR hub (allowing cross-corp/alliance intel leakage) and a cookie-fixation privilege escalation issue. All self-hosted instances should upgrade.
:::

## EVE Wormhole Mapper v3.3.0
*Jun 12, 2026* · Read [**What's new in EVE-WHMAPPER v3.3.0**](https://github.com/pfh59/eve-whmapper/releases/tag/v3.3.0)

## EVE Wormhole Mapper v3.2.2
*May 13, 2026* · Read [**What's new in EVE-WHMAPPER v3.2.2**](https://github.com/pfh59/eve-whmapper/releases/tag/v3.2.2)

## EVE Wormhole Mapper v3.2.1
*May 6, 2026* · Read [**What's new in EVE-WHMAPPER v3.2.1**](https://github.com/pfh59/eve-whmapper/releases/tag/v3.2.1)

## EVE Wormhole Mapper v3.2.0
*Apr 12, 2026* · Read [**What's new in EVE-WHMAPPER v3.2.0**](https://github.com/pfh59/eve-whmapper/releases/tag/v3.2.0)

## EVE Wormhole Mapper v3.1.1
*Mar 11, 2026* · Read [**What's new in EVE-WHMAPPER v3.1.1**](https://github.com/pfh59/eve-whmapper/releases/tag/v3.1.1)

## EVE Wormhole Mapper v3.1.0
*Mar 10, 2026* · Read [**What's new in EVE-WHMAPPER v3.1.0**](https://github.com/pfh59/eve-whmapper/releases/tag/v3.1.0)

## EVE Wormhole Mapper v3.0.2
*Feb 27, 2026* · Read [**What's new in EVE-WHMAPPER v3.0.2**](https://github.com/pfh59/eve-whmapper/releases/tag/v3.0.2)

## EVE Wormhole Mapper v3.0.1
*Feb 15, 2026* · Read [**What's new in EVE-WHMAPPER v3.0.1**](https://github.com/pfh59/eve-whmapper/releases/tag/v3.0.1)

## EVE Wormhole Mapper v3.0.0 <span class="badge badge--danger">Major</span>
*Jan 30, 2026*

:::warning Migration required
This is a major release with **breaking changes**. Upgrading from v2 requires a full database backup and a PostgreSQL version upgrade. See the [migration instructions](https://github.com/pfh59/eve-whmapper/releases/tag/v3.0.0) before upgrading.
:::

Read [**What's new in EVE-WHMAPPER v3.0.0**](https://github.com/pfh59/eve-whmapper/releases/tag/v3.0.0)

---

<details>
<summary>📦 Archived releases — v2.x and v1.x (26 versions)</summary>

**EVE Wormhole Mapper v2.5.0**  
*Dec 22, 2025* · Read [**What's new in EVE-WHMAPPER v2.5.0**](https://github.com/pfh59/eve-whmapper/releases/tag/v2.5.0)

**EVE Wormhole Mapper v2.4.1**  
*Dec 12, 2025* · Read [**What's new in EVE-WHMAPPER v2.4.1**](https://github.com/pfh59/eve-whmapper/releases/tag/v2.4.1)

**EVE Wormhole Mapper v2.4.0**  
*Nov 27, 2025* · Read [**What's new in EVE-WHMAPPER v2.4.0**](https://github.com/pfh59/eve-whmapper/releases/tag/v2.4.0)

**EVE Wormhole Mapper v2.3.2**  
*Nov 7, 2025* · Read [**What's new in EVE-WHMAPPER v2.3.2**](https://github.com/pfh59/eve-whmapper/releases/tag/v2.3.2)

**EVE Wormhole Mapper v2.3.1**  
*Nov 1, 2025* · Read [**What's new in EVE-WHMAPPER v2.3.1**](https://github.com/pfh59/eve-whmapper/releases/tag/v2.3.1)

**EVE Wormhole Mapper v2.3.0**  
*Sep 28, 2025* · Read [**What's new in EVE-WHMAPPER v2.3.0**](https://github.com/pfh59/eve-whmapper/releases/tag/v2.3.0)

**EVE Wormhole Mapper v2.2.4**  
*Sep 4, 2025* · Read [**What's new in EVE-WHMAPPER v2.2.4**](https://github.com/pfh59/eve-whmapper/releases/tag/v2.2.4)

**EVE Wormhole Mapper v2.2.3**  
*Jul 12, 2025* · Read [**What's new in EVE-WHMAPPER v2.2.3**](https://github.com/pfh59/eve-whmapper/releases/tag/v2.2.3)

**EVE Wormhole Mapper v2.2.2**  
*Jul 5, 2025* · Read [**What's new in EVE-WHMAPPER v2.2.2**](https://github.com/pfh59/eve-whmapper/releases/tag/v2.2.2)

**EVE Wormhole Mapper v2.2.1**  
*Jun 11, 2025* · Read [**What's new in EVE-WHMAPPER v2.2.1**](https://github.com/pfh59/eve-whmapper/releases/tag/v2.2.1)

**EVE Wormhole Mapper v2.2.0**  
*Jun 5, 2025* · Read [**What's new in EVE-WHMAPPER v2.2.0**](https://github.com/pfh59/eve-whmapper/releases/tag/v2.2.0)

**EVE Wormhole Mapper v2.1.0**  
*May 11, 2025* · Read [**What's new in EVE-WHMAPPER v2.1.0**](https://github.com/pfh59/eve-whmapper/releases/tag/v2.1.0)

**EVE Wormhole Mapper v2.0.1**  
*May 2, 2025* · Read [**What's new in EVE-WHMAPPER v2.0.1**](https://github.com/pfh59/eve-whmapper/releases/tag/v2.0.1)

**EVE Wormhole Mapper v2.0.0**  
*Apr 20, 2025* · Read [**What's new in EVE-WHMAPPER v2.0.0**](https://github.com/pfh59/eve-whmapper/releases/tag/v2.0.0)

**EVE Wormhole Mapper v1.1.4**  
*Dec 19, 2024* · Read [**What's new in EVE-WHMAPPER v1.1.4**](https://github.com/pfh59/eve-whmapper/releases/tag/v1.1.4)

**EVE Wormhole Mapper v1.1.3**  
*Dec 4, 2024* · Read [**What's new in EVE-WHMAPPER v1.1.3**](https://github.com/pfh59/eve-whmapper/releases/tag/v1.1.3)

**EVE Wormhole Mapper v1.1.2**  
*Nov 30, 2024* · Read [**What's new in EVE-WHMAPPER v1.1.2**](https://github.com/pfh59/eve-whmapper/releases/tag/v1.1.2)

**EVE Wormhole Mapper v1.1.1**  
*Oct 17, 2024* · Read [**What's new in EVE-WHMAPPER v1.1.1**](https://github.com/pfh59/eve-whmapper/releases/tag/v1.1.1)

**EVE Wormhole Mapper v1.1.0**  
*Oct 17, 2024* · Read [**What's new in EVE-WHMAPPER v1.1.0**](https://github.com/pfh59/eve-whmapper/releases/tag/v1.1.0)

**EVE Wormhole Mapper v1.0.7**  
*Jun 13, 2024* · Read [**What's new in EVE-WHMAPPER v1.0.7**](https://github.com/pfh59/eve-whmapper/releases/tag/v1.0.7)

**EVE Wormhole Mapper v1.0.6**  
*Mar 24, 2024* · Read [**What's new in EVE-WHMAPPER v1.0.6**](https://github.com/pfh59/eve-whmapper/releases/tag/v1.0.6)

**EVE Wormhole Mapper v1.0.5**  
*Feb 5, 2024* · Read [**What's new in EVE-WHMAPPER v1.0.5**](https://github.com/pfh59/eve-whmapper/releases/tag/v1.0.5)

**EVE Wormhole Mapper v1.0.4**  
*Jan 26, 2024* · Read [**What's new in EVE-WHMAPPER v1.0.4**](https://github.com/pfh59/eve-whmapper/releases/tag/v1.0.4)

**EVE Wormhole Mapper v1.0.3**  
Read [**What’s new in EVE-WHMAPPER v1.0.3**](https://github.com/pfh59/eve-whmapper/releases/tag/v1.0.3)

**EVE Wormhole Mapper v1.0.2**  
Read [**What’s new in EVE-WHMAPPER v1.0.2**](https://github.com/pfh59/eve-whmapper/releases/tag/v1.0.2)

**EVE Wormhole Mapper v1.0.1**  
Read [**What’s new in EVE-WHMAPPER v1.0.1**](https://github.com/pfh59/eve-whmapper/releases/tag/v1.0.1)

**EVE Wormhole Mapper v1.0.0**  
Read [**What’s new in EVE-WHMAPPER v1.0.0**](https://github.com/pfh59/eve-whmapper/releases/tag/v1.0.0)

</details>
