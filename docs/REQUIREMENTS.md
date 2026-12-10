# Requirements

What Action Composer needs, so you can allow only what you use.

## Everyone

- Windows 10 or 11, 64-bit.
- Administrator rights once, to install.
- Nothing else for building scripts, Software and Jobs and exporting them as `.bds` / `.bdx`. That works offline, without bMS.

## By feature

| Feature | What it needs |
|---|---|
| Build and export scripts, Software, Jobs | Nothing extra |
| Read from bMS (jobs, software, devices, vulnerabilities) | A read-only bConnect API key, and HTTPS to your bMS server |
| Publish to bMS | The Management Center (bMC) installed and signed in on the same PC, and a bMC user allowed to import bDX containers |
| Copy installers to the DIP | Read and write on the DIP share |
| Find installers with winget | HTTPS to `cdn.winget.microsoft.com` and to the installer's download host |
| AI Assistant (optional) | Your own API key for one AI service (Claude, ChatGPT, Microsoft Foundry or any OpenAI-compatible service), and HTTPS to that service's host. See "AI service hosts" below. |
| GUI recorder | One Windows UAC prompt per recording |

## Hosts to allow

All connections are outbound. Web traffic is HTTPS only.

| Host | For |
|---|---|
| Your bMS server (bConnect) | Reading from bMS |
| Your DIP share (SMB) | Copying installers |
| `cdn.winget.microsoft.com` | winget |
| The vendor's download host, for example `github.com` and `release-assets.githubusercontent.com` | winget downloads. Every installer download asks for your approval. |
| The host of the AI service you use | AI Assistant. See "AI service hosts" below. |

If your network uses its own certificate authority, it must be in the Windows Trusted Root store. Allow the bMS server and the host of your AI service directly rather than through a proxy.

## AI service hosts

The AI Assistant is optional, and a person uses one service at a time. Allow only the host of the service you use.

| Service | Host to allow |
|---|---|
| Claude (Anthropic) | `api.anthropic.com` |
| ChatGPT (OpenAI) | `api.openai.com` |
| Microsoft Foundry (Azure) | Your own resource. Claude models on Foundry always use `*.services.ai.azure.com`; OpenAI models may use either `*.services.ai.azure.com` or `*.openai.azure.com`. Allow both hosts of your resource, for example `your-resource.services.ai.azure.com` and `your-resource.openai.azure.com` |
| Any OpenAI-compatible service | The address your administrator or you configure, for example `https://ai.contoso.example/v1`. It must be `https`, except `http` for `localhost` on the same PC. |

An administrator can pre-fill the service, the Foundry address and the model names for everyone on a PC with a setup file. It never holds a key. See [AI_SETUP_FILE.md](AI_SETUP_FILE.md).

## bMS

- Tested with bMS 2026 R1 and 2026 R2.
- **bConnect API key:** read access to Endpoints, Jobs, Software, Variables, Update management and Compliance. Nothing more: the app never writes to bMS through bConnect.
- **Publish:** you approve every publish in the app. It stops in bMC's Import/Export screen, and an administrator imports it. Nothing is assigned to devices.

## Where it keeps things

| What | Where |
|---|---|
| Settings and bConnect sign-ins | `%APPDATA%\Action Composer` (protected by your Windows profile, not encrypted) |
| AI keys | `%APPDATA%\Action Composer` (encrypted with Windows DPAPI, readable only by your Windows user) |
| Publish approvals and log | `%LOCALAPPDATA%\Action Composer\bridge` |
| Installer copies | `<your DIP>\Apl\<Product>\<Version>\` (never overwritten) |

## Switching features off

- **AI:** set `STUDIO_AI=off` in the environment. The app then never contacts an AI service. A setup file does not turn it back on.
- **winget:** block `cdn.winget.microsoft.com`.
