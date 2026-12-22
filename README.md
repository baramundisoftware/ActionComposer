# Action Composer

Action Composer is a community project by baramundi colleagues. It is **not an official
baramundi product**, and baramundi support does not cover it.

It is a visual editor for baramundi deployments: you build the steps of a deployment on a
canvas or in a table, and it writes the script and packages it for baramundi Management
Suite (bMS).

> Status: **preview**. Expect changes between releases.

![The step editor](images/step-editor.png)

## What you see first

A new install starts in **Scripts Only**. The side bar, Home and Export hold only scripts:
you build a script and export it as a `.bds` file, and nothing mentions Software, jobs or
bMS. When you open a `.bdx` container, only the scripts inside it open.

Software, jobs, Remediation and Troubleshooting are still being developed. They carry a
**Preview** tag; hover it and it reads "Still being developed". To try them, open Settings,
go to **Scripts** and turn **Scripts Only** off. Turn it on again the same way. If you
update from an earlier version, the setting stays as you had it.

To tell us what would help, open Settings and choose **Send feedback** at the bottom left of
the window. It opens the project's [issues page](https://github.com/baramundisoftware/ActionComposer/issues)
in your browser. Nothing about you, your project or your settings is added to the address.

## What it does

- **Build a deployment script visually.** Add steps, set conditions, and arrange them as a
  table (Classic) or as a graph (Structured). Both views show the same script.
- **Package it as Software and Job (Preview).** Turn the script into a Software object and a
  Job with sensible defaults, and change only what you need.
- **Export for bMS.** Save a `.bds` script. With Scripts Only off, you can also save a `.bdx`
  container that you import into bMS. Exporting again keeps the same identities, so bMS
  updates the objects instead of creating duplicates.
- **Open existing work.** Import a `.bds` or `.bdx`, edit it, and export it again. With
  Scripts Only on, a `.bdx` opens its scripts and leaves out its Software and Job.

![Software and Job](images/software-and-job.png)

## Install

1. Open the [latest release](../../releases/latest).
2. Download the installer and run it.

## Requirements

- Windows.
- baramundi Management Suite, to import what you export.

What each feature needs, and which hosts to allow in a restricted network: [Requirements](docs/REQUIREMENTS.md).

## Questions

See the [FAQ](docs/FAQ.md). To report a problem or suggest a feature, use **Send feedback** in the app's Settings, or open an issue and use its form; do not paste API keys or server names.

To report a security vulnerability, do not open an issue: follow the [security policy](SECURITY.md).

## Source code

The source code will follow, under the Apache License 2.0.
