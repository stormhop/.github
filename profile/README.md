<div align="center">

<img src="https://raw.githubusercontent.com/stormhop/.github/main/profile/assets/stormhop-mark.png" alt="Stormhop" width="88" height="88">

# Stormhop

**Local-first developer tools with an agent inside.**

Desktop apps that run on your machine, keep your work in Git and let the agent you already use do the busywork. No account, no telemetry.

<br>

<table>
<tr>
<td align="center" width="260">
<a href="#kurlo"><img src="https://raw.githubusercontent.com/stormhop/.github/main/profile/assets/profile-logo-light.png" alt="" width="48" height="48"></a><br>
<a href="#kurlo"><b>Kurlo</b></a><br>
<sub>API client</sub>
</td>
</tr>
</table>

</div>

<br>

---

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/stormhop/.github/main/profile/assets/profile-logo-dark.png">
  <img src="https://raw.githubusercontent.com/stormhop/.github/main/profile/assets/profile-logo-light.png" alt="Kurlo" width="104" height="104">
</picture>

## Kurlo

**The open-source API client with an agent inside.**

Bring any model, Claude Code or Codex. HTTP, GraphQL, gRPC streams, Kafka, MQTT, WebSocket, SSE and MCP in one app, with secrets from your own vault. No account, no paid plan, no telemetry. Collections live as YAML in your Git repo.

<br>

[![Download](https://img.shields.io/badge/Download-5865F2?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/stormhop/kurlo/releases/latest)
&nbsp;
[![Agent mode](https://img.shields.io/badge/Agent%20mode-2b2d31?style=for-the-badge)](https://kurlo.dev/agent/)
&nbsp;
[![MCP server](https://img.shields.io/badge/MCP%20server-2b2d31?style=for-the-badge&logo=modelcontextprotocol&logoColor=white)](https://kurlo.dev/mcp/)
&nbsp;
[![Docs](https://img.shields.io/badge/Docs-2b2d31?style=for-the-badge&logo=readthedocs&logoColor=white)](https://kurlo.dev/docs/getting-started/installation/)

[![Release](https://img.shields.io/github/v/release/stormhop/kurlo?style=flat-square&color=5865F2&label=release)](https://github.com/stormhop/kurlo/releases/latest)
&nbsp;
[![Stars](https://img.shields.io/github/stars/stormhop/kurlo?style=flat-square&color=2b2d31)](https://github.com/stormhop/kurlo/stargazers)
&nbsp;
[![npm](https://img.shields.io/npm/v/@kurlo/cli?style=flat-square&color=2b2d31&label=%40kurlo%2Fcli)](https://www.npmjs.com/package/@kurlo/cli)
&nbsp;
[![License: MIT](https://img.shields.io/badge/license-MIT-2b2d31?style=flat-square)](https://github.com/stormhop/kurlo/blob/main/LICENSE)

<br>

<img src="https://raw.githubusercontent.com/stormhop/.github/main/profile/assets/agent-mode.gif" alt="The Kurlo agent reads a collection, runs the requests, and asks before adding tests to four of them" width="860">

</div>

<br>

<table>
<tr>
<td width="50%" valign="top">

#### ✨ An agent that asks first
Ask in plain words and the agent runs requests, explains failures and writes tests, right inside Kurlo. Every change waits for your approval, and the model never sees your secrets.

</td>
<td width="50%" valign="top">

#### 🤖 Any model, or the agent you already use
Use your own model through OpenRouter, an API key, Ollama or LM Studio. Or connect Claude Code, Cursor and Codex over `kurlo mcp`.

</td>
</tr>
<tr>
<td valign="top">

#### 🧬 Lives in your repo
Every request is a readable YAML file, reviewed in the same pull request as the API change. Secrets stay encrypted on your machine.

</td>
<td valign="top">

#### 👥 Free for a team of any size
No paid plan to grow into and no account to create. A team shares a workspace through any Git host.

</td>
</tr>
<tr>
<td valign="top">

#### 🔌 Every protocol your services speak
Produce and consume Kafka records, publish and subscribe over MQTT, send each message of a gRPC stream by hand and watch GraphQL subscriptions. AsyncAPI and WSDL imports turn into ready requests.

</td>
<td valign="top">

#### 🔐 Secrets stay in your vault
Link variables to Vault or OpenBao, 1Password, AWS, Google Cloud, Azure, Bitwarden, Doppler, Infisical or KeePassXC. Git keeps only the reference, and every teammate signs in with their own credentials.

</td>
</tr>
<tr>
<td valign="top">

#### 📜 Postman scripts, unchanged
Import Postman, Insomnia, Bruno, OpenAPI or HAR. `pm.test`, chai, `pm.sendRequest` and `require('lodash')` run as they were written, and requests can run under a browser's CORS and CSP rules.

</td>
<td valign="top">

#### 🧪 Mock it, test it, run it in CI
Saved examples become a local mock server. `kurlo run` runs the same tests in CI with JSON and JUnit reports.

</td>
</tr>
<tr>
<td colspan="2" valign="top">

#### ⚡ Small and native
Go and the system WebView instead of Electron: about 30 MB on macOS, 18 MB on Windows and 16 MB on Linux.

</td>
</tr>
</table>

### Get started

Download the app for macOS, Windows or Linux from the [latest release](https://github.com/stormhop/kurlo/releases/latest) and open the Agent tab, or connect the agent you already use with one command:

```bash
npx -y @kurlo/cli mcp install
```

### Contributing

Bug reports, ideas and pull requests are welcome in [stormhop/kurlo](https://github.com/stormhop/kurlo) — start with [CONTRIBUTING.md](https://github.com/stormhop/kurlo/blob/main/CONTRIBUTING.md) or open a [Discussion](https://github.com/stormhop/kurlo/discussions). Security issues go through [SECURITY.md](https://github.com/stormhop/kurlo/blob/main/SECURITY.md).

<br>

<div align="center">
<sub>If Kurlo saves you time, a <a href="https://github.com/stormhop/kurlo">⭐ on the repo</a> helps other people find it.</sub>
</div>
