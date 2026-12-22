# FAQ

## Is Action Composer an official baramundi product?
No. It is a community project by baramundi colleagues. baramundi does not support it.

## What does it cost? What is the licence?
Free. Apache-2.0.

## What does it do?
It builds baramundi deployment scripts (`.bds`) visually. It packages them as Software and Job `.bdx` containers for baramundi Management Suite (bMS). The desktop app can also publish to bMS, find installers with winget, copy them to the DIP, record GUI actions, explain jobs and read vulnerabilities. A new install starts in Scripts Only, which shows scripts only; Software, jobs, Remediation and Troubleshooting are Preview. See "What is Scripts Only?" below.

## What is Scripts Only?
A mode in which the app holds only scripts. The side bar and Home show scripts, Export writes a `.bds` script, opening a `.bdx` container opens the scripts inside it and leaves out its Software and Job, and nothing mentions Software, jobs or bMS. Settings leaves out its Software and Jobs pages, and they come back when you turn it off.

A new install starts with Scripts Only on. If you update from an earlier version, the setting stays as you had it. To change it, open Settings, go to **Scripts** and use the **Scripts Only** switch.

## What does the Preview tag mean?
That the place is still being developed. Hover the tag and it reads "Still being developed". Software, Job, Remediation and Troubleshooting carry it in the side bar, on Home and, for Software and Job, in the New menu. Finding an installer with winget has its own Preview tag. These places show only while Scripts Only is off. Tell us what would help: see "How do I send feedback?" below.

## How do I send feedback?
Open Settings and choose **Send feedback** at the bottom left of the window, beside the version and Release notes. It opens the project's issues page, `https://github.com/baramundisoftware/ActionComposer/issues`, in your browser. The address carries nothing about you, your project or your settings. Do not paste API keys or server names.

## Does it need internet?
Not for the core work. Building and exporting scripts, Publish and the recorder work offline. Internet is needed only for winget downloads and the AI Assistant. See [REQUIREMENTS.md](REQUIREMENTS.md) for the hosts.

## Does it change anything in bMS without my approval?
No. Publish needs your approval first, and your Windows user name is recorded. By default it stops in the Management Center's Import/Export screen, and an administrator clicks Import. A checkbox can import and open the job for you. It is off by default. Nothing is assigned to devices. The desktop app does not write to bMS through bConnect.

## Which bMS versions work?
Tested on bMS 2026R1 (26.1) and 2026R2 (26.2). Older versions: not yet tested.

## What bMS rights does it need?
A read-only bConnect API key for reads. For Publish, the bMC user must be allowed to import. See [REQUIREMENTS.md](REQUIREMENTS.md).

## Where are my credentials stored? Are they sent anywhere else?
Your AI keys are encrypted with Windows (DPAPI), so only your own Windows user can read them. The bConnect credentials are kept in plain files in `%APPDATA%\Action Composer`, protected by your Windows profile and not encrypted. The bConnect key and the AI key go only to the address you configured, and the AI key only to the host of the service it belongs to. They are write-only: the app never shows them again. They are never sent over plain `http`, except to your own PC.

## Does Action Composer write a password into my script?
Not one typed into Create user or Connect share. Text in braces is read as a variable name and is written as it is, so never put a password in braces. Action Composer does not write a typed password into a script, a package, a project file or a Publish. In Create user, use a bMS variable such as `{NewUserPassword}` with "Substitute bMS variables in password" turned on. Passwords that come protected with an imported job are kept as they are.

If you exported a script with a Create user password, or with a Connect share account you typed, from version 0.25.13 or earlier, it is readable in the exported file. Change the password where it is in use, and delete old copies of the file.

A password you type anywhere else, such as a command line or a script body, is written as you typed it and is part of what the Assistant sends to your AI service. Use a bMS variable there too.

## Why do Export, Save or Publish refuse my script because of a password?
The script or job holds a password that would be written readable. The message names the step, and Problems names it too. Nothing is written until it is fixed. The message says one of these:
- **A step holds a typed password** (Create user), or a typed account (Connect share). Use a bMS variable such as `{NewUserPassword}` with "Substitute bMS variables in password" turned on, or set it in baramundi's own editor. The Connect share account is set only in baramundi's own editor.
- **"Substitute bMS variables in password" is off.** The text in the box is then sent as the password itself. Turn the switch on to use a bMS variable.
- **A step has no password.** The file you opened held one typed in clear text, and the app does not keep one, or it was left out when the session was saved. Set a bMS variable, or set the password in baramundi's own editor and import the job again.
- **A job's script holds a password typed in clear text.** It travels as it came, so Export, Save and Publish do not write it. Open the job in the Management Center, set the password with a bMS variable or in baramundi's own editor, change the password where it is in use, and import the job again.
- **An account is not one baramundi's editor wrote** and may hold a readable password. Remove it, or enter it again in baramundi's own editor.

## Do I need an AI key?
No. The AI Assistant is optional. You bring your own key for one service: Claude (Anthropic), ChatGPT (OpenAI), Microsoft Foundry (Azure) or any OpenAI-compatible service. Without a key, everything else works. An administrator can turn AI off completely.

## Which hosts does the AI Assistant contact?
Only the one of the service you chose: `api.anthropic.com` (Claude), `api.openai.com` (ChatGPT), your own resource at `*.services.ai.azure.com` or `*.openai.azure.com` (Microsoft Foundry: Claude models always use `*.services.ai.azure.com`, OpenAI models may use either), or the address you configured (an OpenAI-compatible service). See [REQUIREMENTS.md](REQUIREMENTS.md).

## Is web search different with Microsoft Foundry?
With research on, Foundry's web search goes through Microsoft Web IQ. Web IQ can reach outside your Azure compliance boundary, and it reads cached copies of pages rather than live ones, so results can be a little out of date and data can leave the boundary. If that matters to you, switch off "Search the web" in the Assistant.

## Can an administrator set up the AI service for everyone on a PC?
Yes, as a starting point. A setup file in `%ProgramData%\ActionComposer` can pre-fill the service, the Foundry address and the model names. It never holds a key, and each person can change everything. See [AI_SETUP_FILE.md](AI_SETUP_FILE.md).

## What is sent to the AI service?
The request the app builds for the question you ask, with the items shown in the Assistant. A protected password that baramundi's editor saved in a script is replaced by "[a saved value, not shown]" before anything is sent. The model does not write the output files. Nothing is sent until you use an AI feature.

## How are winget downloads verified?
The app reads the winget package list itself and never runs the winget program. The list must be signed by Microsoft and match its own hashes. Each manifest, and then the installer, is checked against a SHA-256 named by the step before. A file that does not match is thrown away. Only HTTPS is used. Every installer download asks for your approval. The installer's digital signature is shown to you before you use the file.

## Which screen sizes does the Set Display Mode step accept?
Seven: 640x480, 800x600, 1024x768, 1152x864, 1280x1024, 1400x1050 and 1600x1200. Other sizes, such as 1920x1080, are not supported by the step, and Problems warns about them. baramundi's documentation says a different mode has to be defined per Unattended entry instead.

## Does Lock Keyboard & Mouse work in a compiled script?
No. When the script runs as a compiled `.exe`, the step does nothing, and it does not say so. Where it does work, the lock can outlast the step and ends no later than the end of the job. Do not rely on it as a safety measure.

## Can a script embedded in a step set a baramundi variable?
No. A script in a Run Embedded Script step (PowerShell or VBScript, for example) cannot set a BDS variable directly. To pass a result out, end a PowerShell script with `exit <code>` and enter a variable in "Return code in variable"; it then holds the exit code. To pass out text, have the script write a file or a registry value and read it back with a Determine Variable step.

## Why is the installer unsigned? Why does SmartScreen warn?
The project has no code-signing certificate yet. Windows warns about unsigned installers on first run. Choose More info, then Run anyway, if your policy allows it. Some organisations block unsigned installers.

## Why does the recorder show a UAC prompt?
The recorder must run with higher rights than the installer it records. There is one UAC prompt per recording. Press F10 to stop.

## Where are settings and logs?
Settings: `%APPDATA%\Action Composer`. Publish approvals and audit log: `%LOCALAPPDATA%\Action Composer\bridge`. Recorded sessions: the `captures` folder in the install folder.

## How do I uninstall?
Windows Settings, Apps, Action Composer. This removes the program and the `captures` folder. Delete `%APPDATA%\Action Composer` and `%LOCALAPPDATA%\Action Composer` if you also want your settings and sign-ins gone.

## Can I use a proxy or an internal certificate authority?
Put the CA in the Windows Trusted Root store. winget downloads use the Windows proxy settings. For bConnect and the AI Assistant, allow those hosts directly.

## How do I report an issue?
Use **Send feedback** in the app's Settings (see "How do I send feedback?" above), or open an issue in the project's GitHub repository. Do not paste API keys or server names.
