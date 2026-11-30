---
id: installation
title: Installation
sidebar_position: 1
description: Step-by-step installation guide for EVE Wormhole Mapper using Docker or the pre-built binaries.
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import Docker from "./_docker.md";
import SelfHosted from "./_selfhosted.md";

## Built with

WHMapper is written in C# with ASP.NET Core Blazor Server, EF Core and SignalR, and uses these components:

- [Blazor.DIAGRAMS](https://blazor-diagrams.zhaytam.com)
- [MudBlazor](https://mudblazor.com)

## Requirements

### Domain

We recommend using a domain name (your.domain.com) with public DNS for easy and consistent access.

### Register your app with CCP

WHMapper logs pilots in with CCP's SSO and reads their location through the [ESI API](https://esi.evetech.net/ui/). Register an application at [developers.eveonline.com](https://developers.eveonline.com):

1. Click the **"MANAGE APPLICATIONS"** button.
2. Click the **"CREATE NEW APPLICATION"** button.
3. Choose a name for your installation (e.g., prod eve-whmapper).
4. Enter a description for this installation (e.g., WHMapper production).
5. Change **"CONNECTION TYPE"** to **"Authentication & API Access"**.
6. Add the minimum required **"PERMISSIONS"** (scopes):
   - `esi-location.read_location.v1`
   - `esi-location.read_ship_type.v1`
   - `esi-ui.open_window.v1`
   - `esi-ui.write_waypoint.v1`
   - `esi-search.search_structures.v1`
7. Set your **"CALLBACK URL"** (e.g., https://your.domain.com/sso/callback).
8. Click the **"CREATE APPLICATION"** button.
9. Copy the Client ID, Secret Key, and Callback URL for use in the next configuration step.

## Installation

Install WHMapper with Docker (recommended), or directly on Linux or Windows with the pre-built binaries.

<Tabs>
<TabItem value="docker" label="Docker" default>
<Docker/>
</TabItem>
<TabItem value="selfhosted" label="Self-Hosted (Binary) ⚠️ Beta">
<SelfHosted/>
</TabItem>
</Tabs>

## AI report for System Intel (optional) {#ai-report-for-system-intel}

The [System Intel](../Module/intel.md) dialog can show a short AI report. It is **disabled by default**; the rest of the dialog works without it.

To enable it, set an endpoint and a model in the WHMapper configuration: in `docker-compose.yml` for [Docker](#docker-ai-report), or in the environment file / `appsettings.Production.json` for a [self-hosted](#selfhosted-ai-report) install. Any model with an **OpenAI-compatible API** works.

| Provider | `Intel__Ai__Endpoint` | `Intel__Ai__Model` |
|---|---|---|
| OpenAI | `https://api.openai.com/v1` | [Model list](https://platform.openai.com/docs/models) |
| Anthropic | `https://api.anthropic.com/v1` | [Model list](https://docs.anthropic.com/en/docs/about-claude/models), e.g. `claude-haiku-5-5` |
| Google Gemini | `https://generativelanguage.googleapis.com/v1beta/openai` | [Model list](https://ai.google.dev/gemini-api/docs/models) |
| Ollama (local) | `http://your-ollama-host:11434/v1` | Any model pulled with `ollama pull`, e.g. `qwen3:14b` |

`Intel__Ai__ApiKey` is required by cloud providers (create a key in your provider's console); leave it empty for Ollama.

This list is **not exhaustive**: any other provider or server with an OpenAI-compatible chat completions API works the same way (Mistral, OpenRouter, vLLM, LM Studio…). Check your provider's documentation for its endpoint and model names.

- With Docker, `localhost` is the WHMapper container itself: use the address of the host or container running Ollama.
- A local model on a CPU can take minutes per report: raise `Intel__Ai__TimeoutSeconds` (default `120`) if the report shows *AI report unavailable*.

:::note Tested model
The AI report was tested with **Claude Haiku 5.5** (`claude-haiku-5-5`) through the Anthropic endpoint. Other providers and models should work, but the quality and length of the report depend on the model.
:::

:::info Network access
The WHMapper server needs outbound HTTPS access to `zkillboard.com` for the Intel dialog, and to your AI endpoint for the AI report.
:::

## Need help?

Ask on the [GitHub repository](https://github.com/pfh59/eve-whmapper/issues) or on the [EVE Online forum thread](https://forums.eveonline.com/t/whmapper/421061).

---

**Next step →** [First Start](./first_start.md)