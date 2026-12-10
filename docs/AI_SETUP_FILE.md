# AI setup file

For administrators. A setup file lets you say where your organisation would like people to start with the AI Assistant. It pre-fills; it never decides.

## What it is

- The file is `%ProgramData%\ActionComposer\ai-setup.json`.
- Action Composer reads it once, when it starts. After a change, people restart the app.
- It fills only the fields a person has not set. Everyone can change all of it, and nothing is locked.
- **It never holds a key.** A field named like a key or a password, or a value that looks like a key, makes the app refuse the whole file. Each person enters their own key in Settings.
- An address in the file is not trusted. The app asks the person to confirm it once, says that the organisation set it up, and sends nothing to it before they do.
- To turn the AI Assistant off, set `STUDIO_AI=off` (see [REQUIREMENTS.md](REQUIREMENTS.md)). The file does not switch it on.

## Fields

The file is plain JSON, at most 64 KB. Every field is optional, except `format`. A field the app does not know refuses the file.

| Field | Meaning |
|---|---|
| `format` | Always `1`. |
| `provider` | The service to show first: `anthropic` (Claude), `openai` (ChatGPT), `foundry` (Microsoft Foundry) or `other` (an OpenAI-compatible service). |
| `anthropic.model` | A Claude model name. |
| `openai.model` | A ChatGPT model name. |
| `foundry.address` | The address of your Foundry resource, for example `https://your-resource.openai.azure.com/`. Claude models on Foundry always use `*.services.ai.azure.com`, while OpenAI models may use either host (`*.services.ai.azure.com` or `*.openai.azure.com`), so allow both hosts of the resource on your network. |
| `foundry.deployments` | Up to 10 deployment names in that resource. |
| `other.address` | The address of an OpenAI-compatible service, for example `https://ai.contoso.example/v1`. `https` only, except `http` for `localhost`. |
| `other.model` | A model name at that service. |
| `instructions.teamFile` | The path of a team instructions file (`.md`), for example on a share. It is offered to the person, who chooses whether to use it. It is never adopted on its own. |

Every value meets the same rules as a value typed in Settings. A value that does not is a reason to refuse the file.

Example:

```json
{
  "format": 1,
  "provider": "foundry",
  "foundry": {
    "address": "https://your-resource.openai.azure.com/",
    "deployments": ["your-deployment"]
  },
  "instructions": { "teamFile": "\\\\fileserver\\share\\team-ai.md" }
}
```

## Who may have written it

Any user can create a folder under `%ProgramData%`, so the app does not trust the path alone. It uses the file only when both the folder and the file:

- are owned by Administrators, SYSTEM or TrustedInstaller;
- cannot be changed, replaced, deleted or given new rights by anyone else (people may read them, and may create other files beside it);
- are plain files and folders, not links.

If it cannot check any of this, it ignores the file. Settings then shows one line, "The setup file from your organisation was not used", with the reason.

## Deploying it

Use baramundi. The sample deploy script is [ai-setup-deploy.bds](ai-setup/ai-setup-deploy.bds). Import it as a script, put your `ai-setup.json` on the DIP at `{DIP}\Apl\ActionComposer\ai-setup\ai-setup.json`, and run it as a job on the PCs. It runs as SYSTEM and does four things, in this order:

1. It removes whatever is at `%ProgramData%\ActionComposer`, in any form, and checks that it is gone. It removes with `rd /s /q` only, which removes a link as a link and never follows it, and it uses no wildcard.
2. It creates the folder in one call with administrator-only rights already on it (Administrators and SYSTEM full control, Users read and run), and checks the owner and the rights before it goes on. The new folder is never open to users, not even for a moment.
3. It copies `ai-setup.json` into the folder.
4. It checks that the folder holds exactly one entry, a plain file named `ai-setup.json`, resets that file's rights and checks again.

Do not copy the file by hand and do not change the rights by hand: the script does it in an order that matters.

The script runs as SYSTEM and step 1 ends in `rd /s /q` on the folder named in its first line. Leave that line as it is: a different path there would be deleted the same way, with everything in it.

If step 1 cannot remove the folder (a user has the file open, or a folder a user made denies access to administrators), the script stops and copies nothing. Sign the user out or restart the PC so that nothing holds the file open, and deploy again. For a folder that denies access to administrators there is no repair on this page: none has been tested, and taking ownership of the folder alone does not give the right to list or delete what is in it.

If a user planted a **file** (not a folder) at `%ProgramData%\ActionComposer`, the app says "its folder is not a folder". The deploy script removes a plain file itself (it never follows a link). In the words of the app:

> Something that is not a folder is at %ProgramData%\ActionComposer: deploy the organisation setup file again; the deployment removes it.

If that file has a second name (a hard link) and is read-only, the script leaves it alone and stops without copying anything: look at what it is, delete it yourself, and deploy again.

## If the file was refused

**Never repair a refused file in place.** If you take ownership of a file a user made, or reset its rights, its content becomes trusted. If that user still held it open, they can change it afterwards and the app would accept it.

The only safe repair is to delete the whole folder and deploy again:

```
rd /s /q "%ProgramData%\ActionComposer"
```

Then run the [deploy script](ai-setup/ai-setup-deploy.bds) again. The folder holds only this file, so nothing else is lost. The message in Settings gives the same advice.

If the reason in Settings names a field or a value, fix it in your copy of the file on the DIP, then delete the folder and deploy as above.
