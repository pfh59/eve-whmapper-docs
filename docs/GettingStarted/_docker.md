
# Deploy with Docker & Compose

The Docker install runs WHMapper, PostgreSQL, Redis and an HTTPS reverse proxy with Docker Compose. An init script asks for your settings and prepares everything.

## Server

We recommend using a Linux server with the [Debian](https://www.debian.org/index.en.html) OS for optimal performance and support. If you prefer to use a different operating system, you will need to write your own init script or manually configure the necessary files (see the list below).

## Docker

Install Docker with Compose first:

- [Linux (Docker Engine)](https://docs.docker.com/engine/install/debian/)
- [Windows](https://docs.docker.com/desktop/install/windows-install/)
- [OS X](https://docs.docker.com/desktop/install/mac-install/)

### Get the Compose files

1. Navigate to your desired installation location.
2. Clone the WHMapper repository (we recommend `/opt/` on Linux).

<details>
<summary>Linux</summary>

```shell
sudo git clone https://github.com/pfh59/eve-whmapper.git
cd eve-whmapper/deploy/docker
```
</details>

<details>
<summary>Windows</summary>

```powershell
git clone https://github.com/pfh59/eve-whmapper.git
cd eve-whmapper/deploy/docker
```
</details>

### Configuration

Run the init script (as root on Linux, as Administrator on Windows) and answer its questions:

<details>
<summary>Linux</summary>

```shell
sudo ./init.sh
```
</details>

<details>
<summary>Windows</summary>

```powershell
./init.ps1
```
</details>

The script:
- writes your answers into `docker-compose.yml`, `haproxy.cfg` and `nginx.conf`;
- creates the Docker containers;
- gets a certificate for your domain, so WHMapper is served over HTTPS.

## Start and stop

To manage the Docker containers, use the provided scripts:

<details>
<summary>Linux</summary>

- **To Start all containers**: Use the start.sh script as a sudo or root user.

```shell
sudo ./start.sh
```

- **To Stop all containers**: Use the stop.sh script as a sudo or root user.

```shell
sudo ./stop.sh
```
</details>

<details>
<summary>Windows</summary>

- **To Start all containers**: Use the start.ps1 script as an Administrator.

```powershell
./start.ps1
```

- **To Stop all containers**: Use the stop.ps1 script as an Administrator.

```powershell
./stop.ps1
```
</details>
## AI report for System Intel {#ai-report-for-system-intel}

The [Intel dialog](../Module/intel.md) can show a short AI report. It is **disabled by default**; the rest of the dialog works without it.

Any model with an **OpenAI-compatible API** works: a cloud provider (OpenAI, Mistral, Anthropic, OpenRouter…) or a model running on your own server (Ollama, vLLM, LM Studio…).

1. Create a `.env` file next to `eve-whmapper/docker-compose.yml` (in `deploy/docker/eve-whmapper/`):

```ini title="deploy/docker/eve-whmapper/.env"
INTEL_AI_ENDPOINT=https://api.openai.com/v1
INTEL_AI_MODEL=your_model_name
INTEL_AI_API_KEY=your_api_key
```

| Variable | Description |
|---|---|
| `INTEL_AI_ENDPOINT` | Base URL of the OpenAI-compatible API |
| `INTEL_AI_MODEL` | Model name, as known by the endpoint |
| `INTEL_AI_API_KEY` | API key; leave empty for a local server that does not need one |

The report is enabled when both `INTEL_AI_ENDPOINT` and `INTEL_AI_MODEL` are set. See [Endpoint examples](../Module/intel.md#endpoint-examples) for OpenAI, Anthropic, Gemini and Ollama. Protect the file: `sudo chmod 600 eve-whmapper/.env`.

2. Recreate the WHMapper container so it reads the new values (`start.sh` alone keeps the old ones):

<details>
<summary>Linux</summary>

```shell
sudo docker compose -f ./eve-whmapper/docker-compose.yml up -d whmapper
```
</details>

<details>
<summary>Windows</summary>

```powershell
docker compose -f ./eve-whmapper/docker-compose.yml up -d whmapper
```
</details>

<details>
<summary>Example: local model with Ollama</summary>

Run [Ollama](https://ollama.com/) on a machine WHMapper can reach, pull a model (`ollama pull qwen3:14b`), then:

```ini title="deploy/docker/eve-whmapper/.env"
INTEL_AI_ENDPOINT=http://your-ollama-host:11434/v1
INTEL_AI_MODEL=qwen3:14b
INTEL_AI_API_KEY=
```

On a CPU, a local model can take a few minutes per report. WHMapper waits up to 120 seconds by default; add `- Intel__Ai__TimeoutSeconds=300` to the `environment` list of the `whmapper` service to wait longer.
</details>

:::info Network access
The WHMapper server needs outbound HTTPS access to `zkillboard.com` for the Intel dialog, and to your AI endpoint for the AI report.
:::
