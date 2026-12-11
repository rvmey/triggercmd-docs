## Creating commands

The easiest way to add or edit commands is with the GUI Command Editor shown below.

![GUI Editor](./images/windows-command.png)

| Field | commands.json key | Description |
| --- | --- | ----------- |
| Trigger | `trigger` | The name of your trigger |
| Command | `command` | The command that will run when triggered |
| Off Command | `offCommand` | The command that will run when triggered with "off" as the parameter (requires Allow Parameters to be true) |
| Ground | `ground` | foreground or background agent |
| Voice | `voice` | What you'll say to Alexa or Google Assistant |
| Voice/MCP Reply | `voiceReply` | The old conversational Alexa skills say this back to you, and MCP receives the result if you have {{result}} in this field or turn on Return Output |
| Return Output | `returnOutput` | If true, the agent sends the command's output back when it finishes, so AI assistants can read it — see **Getting a command's output** below |
| MCP Tool Description | `mcpToolDescription` | Tells the AI assistant what this command does and how to use its parameters — see [MCP Server](./MCPServer.md) |
| Allow Parameters | `allowParams` | Whether to allow parameters |
| Quote Parameters | `quoteParams` | If true, parameters are wrapped in quotes so they are passed as one string instead of multiple parameters |
| Icon | `icon` | An icon for the command — pick one from the list or paste in your own |

In commands.json, true/false fields are strings: `"true"` or `"false"`.  See [Editing commands.json directly](./MCPServer.md) for an example entry.

## Details

The **Trigger** field is basically a name for your command, but Alexa and Google Assistant don't use that name.  They use the **Voice** field to find your trigger.  

The **Off Command** field is only available when **Allow Parameters** is true because it will only run if the parameter is "off".  

Only set **Ground** to background if you've installed the background agent.  You can install the background agent on Windows and Linux (including Raspberry Pi), but not Mac.  The background agent starts when your computer boots instead of starting when you login, so you could use it to reboot even if you're not logged in.  

The **Voice/MCP Reply** field is used by the old "conversational" Alexa skills and by [MCP](./MCPServer.md). The conversational Alexa skills are:
* [TRIGGERcmd](https://www.amazon.com/gp/product/B06XFN2TZN)
* [TRIGGER command](https://www.amazon.com/gp/product/B074TV61DK) 
* [TC](https://www.amazon.com/gp/product/B0BMGG4SHS).  

The "[TRIGGERcmd Smart Home](https://www.amazon.com/gp/product/B07P1MMFRP)" skill/action does **not** use the **Voice/MCP Reply** field.  

The **Voice/MCP Reply** field can include the {{trigger}}, {{computer}}, and [{{result}}](https://www.triggercmd.com/forum/topic/422/have-alexa-or-google-assistant-say-the-result-of-a-command) placeholders.  The {{result}} placeholder is where Alexa says the result of your command, and where MCP receives the result of your command.  The result comes from **Return Output** or from the SendResult script, both described below.

For added security, your commands are **not** stored in the cloud.  They are only stored on your computer in a file called commands.json.  You can find it in your .TRIGGERcmdData folder in your user's home folder.  You might want to back it up in case your hard drive dies.  

## Getting a command's output

There are two ways to send a command's result back to TRIGGERcmd, so an AI assistant using [MCP](./MCPServer.md) can read it, or Alexa can say it with {{result}}.

### Return Output

Set **Return Output** to true, and the agent sends back what the command prints when it finishes.  You don't need to change your script.  This needs agent version 1.0.65 or newer.

* What the command prints to standard output (stdout) is the result.  If it prints more than 16 KB, the last 16 KB is sent.
* What it prints to standard error (stderr) is sent separately, so the AI assistant can see warnings and errors.  The last 8 KB is sent.  Alexa's {{result}} only uses stdout.
* The command's exit code is sent too.

In commands.json, this is the `"returnOutput": "true"` field.

### The SendResult script

To send a specific value as the result instead, call the SendResult script at the end of your script.  The agent puts it in your .TRIGGERcmdData folder.

Windows:
```
%USERPROFILE%\.TRIGGERcmdData\SendResult.bat "This is the result of my command."
```

Mac and Linux:
```
sh ~/.TRIGGERcmdData/sendresult.sh "This is the result of my command."
```

The agent only copies the SendResult script into your .TRIGGERcmdData folder if it isn't there yet.  If your copy came with an older agent, it still works, but it doesn't send the run ID, so if the same command runs more than once at the same time, a result can go to the wrong run.  To get the new script, delete your copy and restart the agent.

### Environment variables

The agent sets these environment variables for every command it runs:

| Variable | Value |
| --- | ----------- |
| TCMD_COMPUTER_ID | The ID of your computer |
| TCMD_COMMAND_ID | The ID of the command |
| TCMD_RUN_ID | The ID of this run of the command, so its result goes back to the request that ran it |