# ALLPLAN PythonParts agent plugins

![GitHub License](https://img.shields.io/github/license/NemetschekAllplan/pythonparts-vibe-coding)
![Release](https://img.shields.io/github/v/release/NemetschekAllplan/pythonparts-vibe-coding)
![ALLPLAN](https://img.shields.io/badge/ALLPLAN-2027-blue)
![Clients](https://img.shields.io/badge/clients-Claude_Code%20%7C%20Copilot%20%7C%20Codex-lightgrey)

Agent plugins for developing ALLPLAN PythonParts with AI coding assistants. They work with Claude Code, Claude Desktop, GitHub Copilot (VS Code, CLI, and app), and OpenAI Codex.

The marketplace `allplan-pythonparts` provides one plugin per ALLPLAN major version. Currently, it includes the plugin for ALLPLAN 2027.

The ALLPLAN 2027 plugin includes:

## Agents

| Agent | Purpose |
|---|---|
| `pythonparts-planner` | Plans a PythonPart before any code is written. Never edits code. |
| `pythonparts-coder` | Implements PythonParts. |
| `pythonparts-researcher` | Answers framework questions for the planner and coder with a short, source-cited briefing. Does not edit files. |

## MCP Servers

| Server name | Purpose |
|---|---|
| `pythonparts-local-mcp` | Runs locally with your ALLPLAN installation. Type checks code, runs snippets, and inspects the PythonParts API. |
| `pythonparts-knowledge-mcp` | Hosted PythonParts knowledge base. Requires sign-in with ALLPLAN Connect. |

## Skills

| Skill name | Purpose |
|---|---|
| `pythonparts-mcp-setup` | Sets the ALLPLAN Std and Usr paths for `pythonparts-local-mcp`. |
| `plan-pythonpart` | Clarifies the requirements of a new PythonPart and produces an implementation plan. Works with any agent, not only `pythonparts-planner`. |
| `implement-pythonpart` | Implements an accepted plan or a clearly specified change to a PythonPart and type checks the code. Works with any agent, not only `pythonparts-coder`. |

## Quickstart

### 1. Install uv

`pythonparts-local-mcp` runs with `uvx`. Install [uv](https://docs.astral.sh/uv/getting-started/installation/). On Windows, you can use [winget](https://learn.microsoft.com/en-us/windows/package-manager/winget/):

```sh
winget install astral-sh.uv
```

Check that `uvx` is available in a new terminal:

```sh
uvx -V
```

### 2. Find your ALLPLAN Std and Usr paths

In ALLPLAN, open **Allmenu > Service > File Explorer**:

| Path | Allmenu entry | Example |
|---|---|---|
| Std | Office standard (STD) | `C:\Data\Allplan\Allplan 2027\Std` |
| Usr | My own CAD documents (USR) | `C:\Users\<you>\Documents\Nemetschek\Allplan\2027\Usr\Local` |

### 3. Install and configure the plugin

Choose your AI coding assistant:

<details>
<summary>VS Code with GitHub Copilot</summary>

1. Install [Git](https://git-scm.com/install/) if it is not already installed. On Windows, you can use winget:

   ```sh
   winget install --id Git.Git -e
   ```

2. Paste this link in your browser:

   ```txt
   vscode://chat-plugin/install?source=NemetschekAllplan%2Fpythonparts-vibe-coding&plugin=pythonparts-2027
   ```

3. Confirm the installation of the plugin.
4. In the chat, run `/pythonparts-mcp-setup` and enter your Std and Usr paths.

**Alternatively, after installing Git:**

1. In the VS Code command input (**Ctrl+Shift+P** or **Cmd+Shift+P** on macOS), type **Chat: Manage Plugin Marketplaces**
2. Select **Add Marketplace...**
3. Paste `NemetschekAllplan/pythonparts-vibe-coding`
4. Select the newly added `allplan-pythonparts` marketplace an then **Browse**.
5. Install the `pythonparts-2027` plugin.
6. In the chat, run `/pythonparts-mcp-setup` and enter your Std and Usr paths.


</details>

<details>
<summary>VS Code with Claude Code</summary>

1. Click the button to install the plugin:

   [![Install in Claude Code](https://img.shields.io/badge/Claude_Code-Install_PythonParts_2027-D97757?style=flat-square&logo=claude&logoColor=white)](https://vscode.dev/redirect?url=vscode%3A%2F%2Fanthropic.claude-code%2Finstall-plugin%3Fplugin%3Dpythonparts-2027%26marketplace%3DNemetschekAllplan%2Fpythonparts-vibe-coding)

2. In the chat, run `/pythonparts-2027:pythonparts-mcp-setup` and follow the instructions to enter your Std and Usr paths.

</details>

<details>
<summary>Claude Code CLI</summary>

1. In your terminal, run:

   ```sh
   claude plugin marketplace add NemetschekAllplan/pythonparts-vibe-coding
   claude plugin install pythonparts-2027@allplan-pythonparts
   ```

2. In Claude Code, run `/plugin configure pythonparts-2027@allplan-pythonparts` and enter your Std and Usr paths.

To skip step 2, pass the paths during installation:

```sh
claude plugin install pythonparts-2027@allplan-pythonparts --config "std_path=C:\Data\Allplan\Allplan 2027\Std" --config "usr_path=C:\Users\<you>\Documents\Nemetschek\Allplan\2027\Usr\Local"
```

</details>

<details>
<summary>Claude Desktop</summary>

Follow the steps for **Claude Code CLI** above.

</details>

<details>
<summary>GitHub Copilot CLI</summary>

1. In your terminal, run:

   ```sh
   copilot plugin marketplace add NemetschekAllplan/pythonparts-vibe-coding
   copilot plugin install pythonparts-2027@allplan-pythonparts
   ```

2. In a Copilot CLI session, run `/pythonparts-2027:pythonparts-mcp-setup` and enter your Std and Usr paths.

</details>

<details>
<summary>GitHub Copilot app</summary>

1. Click the button to add the marketplace:

   [![Add marketplace to the GitHub Copilot app](https://img.shields.io/badge/Copilot_app-Add_marketplace-24292F?style=flat-square&logo=github&logoColor=white)](ghapp://plugins/marketplace/add?source=NemetschekAllplan%2Fpythonparts-vibe-coding)

   Alternatively, go to **Customize > Plugins**, click the marketplace settings icon next to the marketplace dropdown, and add `NemetschekAllplan/pythonparts-vibe-coding`.

2. In **Customize > Plugins**, find `pythonparts-2027` and click **Install**.
3. In a session, run `/pythonparts-2027:pythonparts-mcp-setup` and enter your Std and Usr paths.

</details>

<details>
<summary>OpenAI Codex</summary>

1. In your terminal, run:

   ```sh
   codex plugin marketplace add NemetschekAllplan/pythonparts-vibe-coding
   codex plugin add pythonparts-2027@allplan-pythonparts
   ```

2. Start a new Codex session, run `$pythonparts-mcp-setup`, and enter your Std and Usr paths.

Codex doesn't load the plugin's agents. To plan a PythonPart, run `$plan-pythonpart` or ask Codex to plan one. To implement an accepted plan, run `$implement-pythonpart` or ask Codex to implement it.

</details>

### 4. Sign in to ALLPLAN Connect

`pythonparts-knowledge-mcp` requires sign-in with your ALLPLAN Connect account. Your client prompts you when it first connects to the server. In Claude Code, run `/mcp` and authenticate the server.
