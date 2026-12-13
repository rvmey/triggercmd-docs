# TRIGGERcmd MCP Server — User Guide

The TRIGGERcmd MCP server lets AI assistants — Claude, ChatGPT, or any tool that
speaks the [Model Context Protocol](https://modelcontextprotocol.io) — see your
TRIGGERcmd commands and run them on your computers, just by chatting in plain
English. For example, you can ask your assistant "What can you run on my office
computer?" or "Turn off the basement lights," and it will look up the right
TRIGGERcmd command and trigger it for you.

It's already running for every TRIGGERcmd account — there's nothing to install
on your computer to use it.

## Quick reference

| | |
| --- | --- |
| Server URL | `https://www.triggercmd.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.1 (dynamic client registration and PKCE), or `Authorization: Bearer <your TRIGGERcmd token>` |
| Tools | `list_commands`, `run_command`, `get_run_result`, plus one `run_<computer>_<command>` tool per command that has an MCP Tool Description |

---

## Connecting an AI assistant

There are two ways to connect, depending on what your AI tool supports.

### Option 1 — Streamable HTTP (recommended)

Most modern AI products that support "remote MCP servers" or "connectors"
can talk to TRIGGERcmd directly over the internet. When your AI tool asks for
an MCP server URL, give it:

```
https://www.triggercmd.com/mcp
```

The server supports standard OAuth, so when you add it your AI tool will open a
TRIGGERcmd sign-in/authorize page automatically. Approve it once, and the
assistant can then see and run the commands on your TRIGGERcmd account.

#### Claude (claude.ai and Claude Desktop)

TRIGGERcmd is available as a ready-made connector — just add it from
**https://claude.ai/directory/triggercmd** and sign in with your TRIGGERcmd
account. No URL or setup required.

You can also add it yourself: go to **Settings → Connectors → Add custom
connector**, and enter `https://www.triggercmd.com/mcp` as the URL.

#### Claude Code

Run this in a terminal:

```bash
claude mcp add --transport http triggercmd https://www.triggercmd.com/mcp
```

Then start Claude Code, type `/mcp`, choose **triggercmd**, and sign in.
Add `--scope user` to the command above to use TRIGGERcmd in every project
instead of only the current one.

#### ChatGPT

TRIGGERcmd is available as a ready-made app — just install it from
**https://chatgpt.com/apps/triggercmd/asdk_app_694c84d39cb881918c6d181ae69e33fc**
and sign in with your TRIGGERcmd account. No URL or setup required.

#### VS Code

Add this to `.vscode/mcp.json` in your project (or run **MCP: Add Server** from
the Command Palette), then start the server and sign in when asked:

```json
{
  "servers": {
    "triggercmd": {
      "type": "http",
      "url": "https://www.triggercmd.com/mcp"
    }
  }
}
```

#### Cursor

Add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in your project):

```json
{
  "mcpServers": {
    "triggercmd": {
      "url": "https://www.triggercmd.com/mcp"
    }
  }
}
```

#### Other AI tools

Use `https://www.triggercmd.com/mcp` as the server URL, with the "HTTP" or
"Streamable HTTP" transport. The OAuth details are published at
`https://www.triggercmd.com/.well-known/oauth-protected-resource/mcp`, so most
tools find them automatically.

### Using your token instead of signing in

If your AI tool can't sign in with OAuth — for example, a script, a CI job, or
an agent running without a browser — you can send your TRIGGERcmd token in an
`Authorization` header instead. Copy the token from the
[Instructions](https://www.triggercmd.com/user/computer/create) page.

For Claude Code:

```bash
claude mcp add --transport http triggercmd https://www.triggercmd.com/mcp \
  --header "Authorization: Bearer $TRIGGERCMD_TOKEN"
```

For other tools, add the header `Authorization: Bearer <your token>` wherever
the tool lets you set headers for an MCP server.

> **Keep your token secret.** It gives full access to your TRIGGERcmd account,
> including running any of your commands. Don't put it in config files you
> share or commit to source control — use an environment variable instead. If
> it leaks, use **Revoke All Tokens** on the
> [Token Usage](https://www.triggercmd.com/user/tokenusage) page to invalidate
> it (your agents will then need your new token). Signing in with OAuth is
> safer when your tool supports it.

### Option 2 — Local stdio server

If your AI tool only supports locally-run ("stdio") MCP servers, use the
companion project instead:

**https://github.com/rvmey/triggercmd-mcp-stdio**

It runs as a small process on your own computer, signs in with your TRIGGERcmd
account token, and exposes the exact same tools described below.

---

## What the assistant can do once connected

Once connected, the assistant gets access to tools scoped to your TRIGGERcmd account — it can see every computer and command you have, trigger them on your behalf, and read their results. There are four kinds of tools:

### `list_commands`

Asks "what commands do I have?" It returns every command across your
computers, including:

- which computer it lives on
- its name
- its voice trigger phrase (if it has one)
- its MCP tool description (if it has one — see "Dynamic per-command tools" below)

Your assistant typically calls this first when you ask something like "What TRIGGERcmd commands do I have?" or "What can you run on my Office PC?" so it
knows what's available before doing anything.

### `run_command`

The general-purpose "run anything" tool. It works for **any** command on
**any** of your computers, whether or not that command has an MCP tool description set up.

The assistant fills in:

- `computer` — the name of the computer that owns the command
- `command` — the name of the command to run
- `parameters` *(optional)* — extra text to pass along, for commands that accept parameters
- `timeoutSeconds` *(optional)* — how long to wait for the command's output (see "Getting results back" below)

You'll typically see this used when you ask the assistant to run something by name, e.g. "Run 'Good Night' on my Bedroom PC" or "Trigger Roku Play on the Living Room computer."

### Dynamic per-command tools

For any command where you've filled in an **MCP Tool Description**, TRIGGERcmd
automatically creates a dedicated tool just for that command, named
`run_<computer>_<command>`: lower-cased, with spaces and other characters
that aren't letters, digits or underscores turned into underscores.

For example, a command named "Play Music" on a computer named "Office PC" shows up to the assistant as a tool named `run_office_pc_play_music`, described using whatever text you put in its MCP Tool Description — for instance, *"Plays
my work playlist through the office speakers."*

**Why this is useful:** giving a command its own tool with a clear, specific description helps the assistant:

- find and pick the *right* command quickly, instead of guessing from a short or generic command name
- know how to format any command parameters, and when to use them
- explain to you, in plain language, what it's about to do before running it

If the command also has **Allow Params** turned on, its dynamic tool accepts an optional `parameters` value, just like `run_command` does. If Allow Params is off, the dynamic tool takes no parameters — it simply runs the command. Either way, it accepts an optional `timeoutSeconds`, like `run_command`.

### `get_run_result`

Gets the result of a command that was still running when the assistant ran it. The assistant passes the `runId` it got back from running the command, and can add `timeoutSeconds` to wait up to 55 seconds for the result. It tells the assistant whether the command has finished, and if so, its output.

---

## Getting results back

When a command has **Return Output** turned on (or uses {{result}} in its **Voice/MCP Reply**), running it waits for the command to finish and gives the assistant its result:

- what the command printed (stdout)
- what it printed to stderr, if anything, so the assistant can see warnings and errors
- its exit code, if it failed

See [Getting a command's output](./Commands.md) for how to turn on Return Output. This [forum post](https://www.triggercmd.com/forum/topic/3408/ai-mcp-responses-can-include-your-command-s-stdio-and-stdout) shows an example.

By default, the assistant waits up to 15 seconds. It can ask to wait longer with `timeoutSeconds`, up to 55 seconds, or set it to 0 to not wait at all. If the command hasn't finished in time, it keeps running, and the assistant gets a `runId` it can pass to `get_run_result` to check later. That way a long-running command doesn't hold up the conversation.

Other commands don't wait: the assistant is told the command was sent, and gets a `runId` it can use to check whether your computer started it.

---

## Giving one of your commands its own tool

To make a command show up to AI assistants as its own named tool:

1. Open the command in the TRIGGERcmd agent's GUI Command Editor (or edit `commands.json` directly — see below).
2. Fill in **MCP Tool Description** with a short, clear sentence describing what the command does and/or when it should be used — e.g. "Turns off all the lights downstairs" or "Restarts the Plex server."
3. *(Optional)* Turn on **Allow Params** if the command should accept text as a command parameter from the assistant.
4. *(Optional)* Turn on **Return Output** if the assistant should see what the command prints.
5. Save and let the agent sync. Your TRIGGERcmd Commands list will show a 🔧 icon next to any command that has an MCP tool description.

The next time an assistant lists your tools, it will see a dedicated tool for that command, described the way you wrote it.

### Tips for writing good descriptions

- Say *what* happens: "Turns on the basement lights, or adjusts brightness. The parameter can be a brightness percentage like 50," not just "Lights."
- Keep it short — one or two sentences is plenty. The assistant reads it every time it decides whether to use the tool.
- Keep computer and command names short, too. The tool name is built from both, and some AI tools reject tool names longer than 64 characters.

### Editing commands.json directly

Your commands are stored on your computer in `commands.json`, in the
`.TRIGGERcmdData` folder in your home folder. An AI agent with access to your
files can add or edit commands there. Here's an entry with every MCP-related
field filled in:

```json
{
  "trigger": "Basement Lights",
  "command": "python C:\\scripts\\lights.py basement",
  "offCommand": "",
  "ground": "foreground",
  "voice": "basement lights",
  "voiceReply": "",
  "allowParams": "true",
  "quoteParams": "false",
  "returnOutput": "true",
  "mcpToolDescription": "Turns on the basement lights, or sets brightness. The parameter can be a percentage like 50.",
  "icon": "💡"
}
```

- `trigger` is the command's name, and `mcpToolDescription` is the MCP Tool Description.
- True/false fields are strings: `"true"` or `"false"`.
- The file is a JSON array of these entries. Keep it valid JSON — back it up before editing.
- The agent picks up changes and syncs them to your account. See [Commands](./Commands.md) for what every field does.

---

## Notes for AI agents

If you're an AI agent using these tools, here's how they behave:

- **Start with `list_commands`.** It returns one line per command, like
  `**Office PC**: Play Music (voice: "music") 🔧 *Plays my work playlist*`.
  The 🔧 part is the MCP Tool Description, if the command has one.
- **Pass names exactly as listed.** `run_command` takes the computer and command names shown by `list_commands`.
- **Results.** Running a command returns a text result that includes a 24-character `runId`. The result is marked as an error (`isError`) when the command exits with a non-zero exit code.
  - If the command returns output, you get its stdout, its stderr (if any), and its exit code (if it failed).
  - If it doesn't return output, you're told it was sent. Use `get_run_result` to check that the computer started it.
- **Long-running commands.** If the output doesn't arrive within `timeoutSeconds` (default 15, max 55), the command keeps running. Call `get_run_result` with the `runId`; its `timeoutSeconds` defaults to 0, so set it to wait.
- **Offline computers.** If `get_run_result` says the agent hasn't confirmed it started the command, the computer is probably offline or its TRIGGERcmd agent isn't running.
- **These run real programs.** Commands can shut down computers, control devices, or run any script the user wrote. Check with the user before running anything disruptive unless they clearly asked for it.

---

## Troubleshooting

- **Sign-in fails, or you get "401 Unauthorized"** — remove the server from your AI tool and add it again to repeat the sign-in. If you're using a token, check that it's current and sent as `Authorization: Bearer <token>`.
- **Only three tools show up** — that's normal until you give a command an MCP Tool Description. `run_command` still runs any command.
- **The command never runs** — make sure the computer is on and its TRIGGERcmd agent is running and signed in.
- **The assistant doesn't get any output** — turn on **Return Output** for the command (agent version 1.0.65 or newer). See [Getting a command's output](./Commands.md).
- **A new command doesn't show up** — wait for the agent to sync, then reconnect or refresh tools in your AI tool. Some tools only load the tool list when they connect.
