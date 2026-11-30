---
id: intel
title: System Intel
sidebar_position: 4.5
description: Check who lives in a system and when they are active, from zKillboard data, before you jump in.
---

The **Intel** dialog shows what happened recently in a system, from [zKillboard](https://zkillboard.com/) data. Use it before you enter a wormhole to know who lives there, when they are active and what they fly.

It shows:

- **An analysis** of up to 200 recent kills: activity profile (PVE or PVP), active timezone, probable residents and likely fleet composition.
- **The 50 most recent kills** in the system.
- **The zKillboard Top 10** characters, corporations and alliances of the system.
- **An AI report** that sums everything up in a few lines, when your administrator has enabled it (see [Enable the AI report](#enable-the-ai-report)).

![Intel dialog with the AI report and the Analysis tab](../assets/img/intel/intel_dialog.png)

---

## Open Intel

Select a system on the map, then click **Intel** at the top of the **System** window (see [System Information](./system_infos.md)).

![Intel link in the System window](../assets/img/intel/intel_link.png)

The dialog title shows the system name. At the bottom of the dialog:

| Button | Action |
|---|---|
| **Close** | Close the dialog |
| **zKillboard** | Open the system page on zKillboard in a new tab |

---

## AI report

When an AI model is configured, a short report appears at the top of the dialog, above the tabs. It is written automatically when the dialog opens; you have nothing to type.

![AI report at the top of the Intel dialog](../assets/img/intel/intel_ai_report.png)

The report has five lines:

| Line | Content |
|---|---|
| **Residents** | Who seems to live in the system |
| **Activity profile** | PVE, PVP or mixed activity |
| **Active timezone** | When the system is most active |
| **Likely fleet composition** | What the locals fly |
| **Threat assessment** | How dangerous the system looks |

- The report is written in the **language of your browser**. Names of ships, corporations, alliances and pilots are kept as in EVE.
- The **AI-generated** badge and the generation time (UTC) are shown next to the title.
- The AI report needs the same data as the [Analysis](#analysis) tab: with fewer than 5 kills, it shows *Not enough data for an AI report*.
- If the AI model does not answer, the report shows *AI report unavailable*. The tabs below still work.

:::caution Check before you trust it
The AI report only rephrases the killboard data shown in the tabs. It can be wrong or overconfident: check the Analysis tab before you take a decision.
:::

---

## Analysis

The **Analysis** tab turns the recent kills into intel. It uses the latest kills returned by zKillboard (up to 200), more than the 50 listed in [Recent kills](#recent-kills); the number of kills analysed is shown next to the activity profile.

The analysis needs **at least 5 kills**; below that, it shows *Not enough data*.

![Analysis tab](../assets/img/intel/intel_analysis.png)

### Activity profile

The profile is based on the share of kills made by NPCs (rats, sleepers, drifters…):

| Profile | NPC kills |
|---|---|
| **PVE** | 50% or more |
| **PVP** | 20% or less |
| **Mixed** | Between 20% and 50% |

Next to the profile: the share of NPC kills, the share of solo kills and the number of kills analysed.

### Active timezone

The timezone is the window, in UTC, with the most kills:

| Timezone | UTC hours |
|---|---|
| **EU** | 14:00 to 22:59 |
| **AU/CN** | 06:00 to 13:59 |
| **US** | 23:00 to 05:59 |

The **Kills per hour (UTC)** chart shows the number of kills at each hour of the day. The highest bars show when the system is most active.

### Probable residents

The five corporations most likely to live in the system. Each corporation gets points for what happened in the system:

| Event | Points |
|---|---|
| Structure lost | 5 |
| Ship lost | 2 |
| Kill (taking part in it) | 1 |
| Day with activity | 1 |

Losing a structure in a system is the strongest sign of living there. NPC corporations are ignored. The alliance of the corporation is shown under its name.

| Column | Description |
|---|---|
| **Corporation** | Corporation name, and its alliance |
| **Structures lost** | Structures the corporation lost in the system |
| **Ships lost** | Ships the corporation lost in the system |
| **Kills** | Kills the corporation took part in |
| **Days** | Different days the corporation was seen |

### Likely fleet composition

The ships the residents fly, from the kills they took part in: up to 8 hulls, with their group and the number of pilots seen in each. Capsules are ignored.

- The title shows **(residents)** when the hulls come from the three first residents that made kills.
- It shows **(all player attackers)** when the residents never attacked: every player attacker is used instead.

**Average gang size** is the average number of these pilots per kill.

---

## Recent kills

The **Recent kills** tab lists the 50 most recent kills in the system, newest first. The number of kills is shown in the tab title.

![Recent kills tab](../assets/img/intel/intel_recent_kills.png)

| Column | Description |
|---|---|
| **Date (UTC)** | Time of the kill |
| **Ship** | Ship lost by the victim |
| **Victim** | Pilot, corporation and alliance of the victim |
| **Attackers** | Number of attackers |
| **Final blow** | Corporation of the pilot who made the final blow |
| **Value** | Estimated value destroyed and dropped, in ISK |

The last column shows the **NPC** and **Solo** badges and a button to open the kill on zKillboard.

---

## Top 10

The **Top 10** tab shows the zKillboard Top 10 of the system: characters, corporations and alliances ranked by kills.

zKillboard computes these rankings over its own recent period, so the numbers can be lower than in the Analysis tab.

![Top 10 tab](../assets/img/intel/intel_top10.png)

---

## Messages

| Message | Meaning |
|---|---|
| *You are not allowed to view the intel of this map.* | You no longer have access to this map (see [Instance → Map Access Control](./instance.md#map-access-control)). |
| *zKillboard is unavailable or rate limited the request. Try again later.* | zKillboard did not answer. Wait a moment and open the dialog again. |
| *No recorded activity on zKillboard.* | No kill was ever recorded in this system. |
| *Not enough data: at least 5 kills are needed for an analysis.* | The Recent kills and Top 10 tabs are filled, but there are too few kills for the Analysis tab and the AI report. |

---

## Good to know

- Intel only uses **public killboard data**. A system can be inhabited without kills on zKillboard.
- Data is cached on the server and shared by every user: the kills for **1 hour**, the Top 10 for **10 minutes** and the AI report for **1 hour** (per system and language). A kill can take up to one hour to show up.
- Intel follows the map access rules: you only see the intel of the maps you are allowed to open.

---

## Enable the AI report

The AI report is **disabled by default**. The rest of the dialog works without it.

An administrator enables it by setting an AI model in the WHMapper configuration. Any model with an **OpenAI-compatible API** works: a cloud provider (OpenAI, Mistral, Anthropic, OpenRouter…) or a model running on your own server (Ollama, vLLM, LM Studio…).

| Setting | Environment variable | Docker variable | Description |
|---|---|---|---|
| `Intel.Ai.Endpoint` | `Intel__Ai__Endpoint` | `INTEL_AI_ENDPOINT` | Base URL of the OpenAI-compatible API |
| `Intel.Ai.Model` | `Intel__Ai__Model` | `INTEL_AI_MODEL` | Model name, as known by the endpoint |
| `Intel.Ai.ApiKey` | `Intel__Ai__ApiKey` | `INTEL_AI_API_KEY` | API key; leave empty for a local server that does not need one |
| `Intel.Ai.TimeoutSeconds` | `Intel__Ai__TimeoutSeconds` | — | Maximum time to wait for the model, in seconds (default `120`) |

The report is enabled when both **Endpoint** and **Model** are set. See the installation guide for the steps: [Docker](../GettingStarted/installation.md#ai-report-for-system-intel) or [Self-Hosted](../GettingStarted/installation.md#configuration-reference).

### Endpoint examples {#endpoint-examples}

| Provider | Endpoint | API key | Model names |
|---|---|---|---|
| OpenAI | `https://api.openai.com/v1` | Required | [OpenAI models](https://platform.openai.com/docs/models) |
| Anthropic | `https://api.anthropic.com/v1` | Required | [Anthropic models](https://docs.anthropic.com/en/docs/about-claude/models), e.g. `claude-haiku-5-5` |
| Google Gemini | `https://generativelanguage.googleapis.com/v1beta/openai` | Required | [Gemini models](https://ai.google.dev/gemini-api/docs/models) |
| Ollama (local) | `http://localhost:11434/v1` | Leave empty | Any model pulled with `ollama pull`, e.g. `qwen3:14b` |

This list is **not exhaustive**: any other provider or server with an OpenAI-compatible chat completions API works the same way. Check your provider's documentation for its endpoint and model names.

- When WHMapper runs in Docker, `localhost` is the WHMapper container itself: point to the host or container running Ollama instead (e.g. `http://your-ollama-host:11434/v1`).
- A local model on a CPU can take minutes per report: raise `Intel.Ai.TimeoutSeconds` if the report shows *AI report unavailable*.

:::note Tested model
The AI report was tested with **Claude Haiku 5.5** (`claude-haiku-5-5`) through the Anthropic endpoint. Other providers and models should work, but the quality and length of the report depend on the model.
:::

:::info What is sent to the AI model
Only the killboard data of the system: its name, the analysis, the hulls, the resident corporations and alliances and the Top 10. Nothing from your maps, signatures, notes or characters is sent.
:::
