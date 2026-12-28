# PowerShell Developer Shell Agent Skill

![PowerShell Developer Shell agent skill: 5.1 Scripting, Native Processes, MSBuild + MSVC](.github/readme-banner.svg)

Windows PowerShell 5.1 and Visual Studio Developer Shell guidance, structured as 12 reference pages for AI coding agents. Scripts will be added as they are developed or contributed.

## Scope

This skill covers Windows PowerShell 5.1 build scripts and wrappers: 5.1-safe syntax, quoting and native commands, stdout, stderr and exit codes, text encoding, the Visual Studio Developer Shell, MSBuild and MSVC. It also covers Python run from PowerShell, script validation and VS Code tasks.

## Skill Contents

| Reference | Covers |
| --- | --- |
| [Windows PowerShell 5.1 compatibility](references/powershell-5-1-compatibility.md) | PowerShell 7 syntax missing from 5.1 and the 5.1-safe alternative for each, `#Requires`, behavior differences, parser checks |
| [Quoting and native commands](references/quoting-and-native-commands.md) | Calling executables with `&`, argument arrays, 5.1 argument limits, the `--%` stop-parsing token, `$LASTEXITCODE` |
| [Native process output capture](references/native-process-output-capture.md) | Capturing stdout, stderr and the exit code with a process object instead of redirection that raises `NativeCommandError` |
| [Arrays, hashtables and functions](references/arrays-hashtables-functions.md) | Arrays, lists, ordered hashtables, function output, joins, splits, null comparisons |
| [Errors, exit codes and logging](references/errors-exit-codes-and-logging.md) | Terminating errors, native exit codes, stderr, logging phases, final status |
| [Files, paths and encoding](references/files-paths-and-encoding.md) | Literal paths, long paths, explicit `-Encoding`, the 5.1 UTF-8 BOM, BOM-less writes, line endings |
| [Visual Studio Developer Shell](references/visual-studio-devshell.md) | Finding an installation with vswhere, `Launch-VsDevShell.ps1`, `VsDevCmd.bat` and `vcvarsall.bat` architectures, `VSCMD_VER`, what to verify after loading |
| [MSBuild and MSVC build tools](references/msbuild-msvc-build-tools.md) | MSBuild with explicit target, configuration and platform, compiler checks, reporting and recovery |
| [Embedded Python in PowerShell](references/embedded-python-in-powershell.md) | Generating and running Python from PowerShell, passing values through arguments, environment or JSON, encoding, `py_compile` |
| [Validation and AST checks](references/validation-and-ast-checks.md) | Parsing scripts with the intended engine, generated scripts, JSON and JSONL checks, smoke tests, output files |
| [VS Code PowerShell sessions and tasks](references/vscode-powershell-tasks.md) | Choosing the PowerShell engine in VS Code, task arguments, working directories |
| [PowerShell 5.1 pitfalls checklist](references/ps51-pitfalls-checklist.md) | A pre-change checklist for syntax, native commands, Visual Studio tools, files, generated scripts and reporting |

Examples use placeholders such as `<VSINSTALLDIR>` and `<WORK_ROOT>` for your own paths, and each page lists its prerequisites.

## Example Queries

- "Why does my script stop with `NativeCommandError` when the tool exits with code 0?"
- "Load the Visual Studio Developer Shell for an x64 build from a script, and check that it loaded."
- "Rewrite this script without `??` and `&&` so it runs in Windows PowerShell 5.1."
- "Why can't Python read the JSON my 5.1 script wrote with `Set-Content -Encoding UTF8`?"

The skill loads automatically when a request matches its scope. It can also be called by name: `/powershell-vsdevshell` in Claude Code, `$powershell-vsdevshell` in Codex.

## Installation

### Installation with npx

**Requirements:** [Node.js](https://nodejs.org/en/download) 22.20 or later, and [Git](https://git-scm.com/downloads).

```sh
npx skills add LevyBytes/AI-SKILL-powershell-vsdevshell
```

The [skills CLI](https://github.com/vercel-labs/skills) prompts for the agents and for project or account installation. It sends anonymous usage data to [skills.sh](https://www.skills.sh/). Set `DISABLE_TELEMETRY=1` to disable this.

### Shared Installation

One copy of the skill is stored in a central folder and linked into each agent's skills folder, so all agents and projects use the same copy.

Links also enable and disable skills on demand, so context is optimized for each task. Agents load the name and description of every linked skill into context; linking the skills a task needs keeps that context focused.

- **Enable:** link the skill into an agent's skills folder. In Claude Code and Codex, a link in a project's `.claude/skills` or `.agents/skills` folder enables it for that project.
- **Disable:** remove the link. The skill stays in the central folder, ready to be linked again.

The examples use `D:\SKILLS` on Windows and `~/SKILLS` on Linux, stored in the environment variable `$env:SKILLS` (`$SKILLS` on Linux). Any folder and variable name can be used.

A scripted installation is available from my [skill-drafting](https://github.com/LevyBytes/AI-skill-drafting) skill, which holds agent skills to a higher standard than the [Agent Skills specification](https://agentskills.io/specification) and links one copy to all your agents to save storage space and share improvements. One command saves the variable, creates the folders, clones the skill and links it into `~/.claude/skills` and `~/.agents/skills`. A second command links it for Google Antigravity. `--skills-root` sets the folder and `--variable` sets the variable name.

<details>
<summary>Windows directions - expand for commands</summary>

#### Scripted Installation

**Requirements:** Python 3.12 or later, and Git.

1. Download [`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py):

   ```powershell
   Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py" -OutFile install_skill.py
   ```

2. Preview the plan:

   ```powershell
   python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-powershell-vsdevshell --skills-root "D:\SKILLS" --variable SKILLS
   ```

3. Install the skill:

   ```powershell
   python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-powershell-vsdevshell --skills-root "D:\SKILLS" --variable SKILLS --apply
   ```

4. Link the skill for Google Antigravity:

   ```powershell
   python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-powershell-vsdevshell --skills-root "D:\SKILLS" --variable SKILLS --into "$HOME\.gemini\config\skills" --apply
   ```

5. Open a new terminal to load `SKILLS`.

#### Manual Installation

**Requirements:** Git.

1. Save `SKILLS` for the Windows account:

   ```powershell
   setx SKILLS "D:\SKILLS"
   ```

2. Set `SKILLS` in the current terminal:

   ```powershell
   $env:SKILLS = "D:\SKILLS"
   ```

3. Create the `SKILLS` folder:

   ```powershell
   New-Item -ItemType Directory -Force -Path $env:SKILLS
   ```

4. Clone the skill:

   ```powershell
   git clone https://github.com/LevyBytes/AI-SKILL-powershell-vsdevshell "$env:SKILLS\powershell-vsdevshell"
   ```

5. Create the Claude Code skills folder:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.claude\skills"
   ```

6. Link the skill for Claude Code:

   ```powershell
   New-Item -ItemType Junction -Path "$HOME\.claude\skills\powershell-vsdevshell" -Target "$env:SKILLS\powershell-vsdevshell"
   ```

7. Create the skills folder shared by the other agents:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills"
   ```

8. Link the skill for the other agents:

   ```powershell
   New-Item -ItemType Junction -Path "$HOME\.agents\skills\powershell-vsdevshell" -Target "$env:SKILLS\powershell-vsdevshell"
   ```

9. Create the Google Antigravity skills folder:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.gemini\config\skills"
   ```

10. Link the skill for Google Antigravity:

    ```powershell
    New-Item -ItemType Junction -Path "$HOME\.gemini\config\skills\powershell-vsdevshell" -Target "$env:SKILLS\powershell-vsdevshell"
    ```

#### Enabling and Disabling the Skill

- Disable the skill in Claude Code:

  ```powershell
  (Get-Item "$HOME\.claude\skills\powershell-vsdevshell").Delete()
  ```

- Disable the skill in the other agents:

  ```powershell
  (Get-Item "$HOME\.agents\skills\powershell-vsdevshell").Delete()
  ```

- Disable the skill in Google Antigravity:

  ```powershell
  (Get-Item "$HOME\.gemini\config\skills\powershell-vsdevshell").Delete()
  ```

- Enable the skill again with the link commands in steps 6, 8 and 10 of Manual Installation.

</details>

<details>
<summary>Linux directions - expand for commands</summary>

#### Scripted Installation

**Requirements:** Python 3.12 or later, and Git.

1. Download [`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py):

   ```sh
   curl -fsSLO https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py
   ```

2. Preview the plan:

   ```sh
   python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-powershell-vsdevshell --skills-root ~/SKILLS --variable SKILLS
   ```

3. Install the skill:

   ```sh
   python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-powershell-vsdevshell --skills-root ~/SKILLS --variable SKILLS --apply
   ```

4. Link the skill for Google Antigravity:

   ```sh
   python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-powershell-vsdevshell --skills-root ~/SKILLS --variable SKILLS --into ~/.gemini/config/skills --apply
   ```

5. Open a new terminal to load `SKILLS`.

#### Manual Installation

**Requirements:** Git.

1. Save `SKILLS` in `~/.bashrc`:

   ```sh
   echo 'export SKILLS="$HOME/SKILLS"' >> ~/.bashrc
   ```

2. Set `SKILLS` in the current terminal:

   ```sh
   export SKILLS="$HOME/SKILLS"
   ```

3. Create the `SKILLS` folder:

   ```sh
   mkdir -p "$SKILLS"
   ```

4. Clone the skill:

   ```sh
   git clone https://github.com/LevyBytes/AI-SKILL-powershell-vsdevshell "$SKILLS/powershell-vsdevshell"
   ```

5. Create the Claude Code skills folder:

   ```sh
   mkdir -p ~/.claude/skills
   ```

6. Link the skill for Claude Code:

   ```sh
   ln -s "$SKILLS/powershell-vsdevshell" ~/.claude/skills/powershell-vsdevshell
   ```

7. Create the skills folder shared by the other agents:

   ```sh
   mkdir -p ~/.agents/skills
   ```

8. Link the skill for the other agents:

   ```sh
   ln -s "$SKILLS/powershell-vsdevshell" ~/.agents/skills/powershell-vsdevshell
   ```

9. Create the Google Antigravity skills folder:

   ```sh
   mkdir -p ~/.gemini/config/skills
   ```

10. Link the skill for Google Antigravity:

    ```sh
    ln -s "$SKILLS/powershell-vsdevshell" ~/.gemini/config/skills/powershell-vsdevshell
    ```

#### Enabling and Disabling the Skill

- Disable the skill in Claude Code:

  ```sh
  rm ~/.claude/skills/powershell-vsdevshell
  ```

- Disable the skill in the other agents:

  ```sh
  rm ~/.agents/skills/powershell-vsdevshell
  ```

- Disable the skill in Google Antigravity:

  ```sh
  rm ~/.gemini/config/skills/powershell-vsdevshell
  ```

- Enable the skill again with the link commands in steps 6, 8 and 10 of Manual Installation.

</details>

## Supported Agents

| Agent | Skills folder |
| --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills` |
| [Codex](https://developers.openai.com/codex/skills) | `~/.agents/skills` |
| [Google Antigravity](https://antigravity.google/docs/skills) | `~/.gemini/config/skills` |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills) | `~/.agents/skills` |
| [Grok Build](https://docs.grok.com/build/agents-window/skills) (formerly Cursor) | `~/.agents/skills` |
| [Pi](https://pi.dev/docs/latest/skills) | `~/.agents/skills` |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/HEAD/packages/skill/skill-filesystem/README.md) | `~/.agents/skills` |

## Skill Conformance

This skill meets the [Agent Skills specification](https://agentskills.io/specification), the open standard originally developed by Anthropic, and exceeds its format requirements.

## Contributing

Pull requests are accepted from approved contributors. Open an issue that describes the proposed change; the maintainer reviews the issue and the GitHub account before approval. See [CONTRIBUTING](.github/CONTRIBUTING.md). This is to deal with the unsolicited advertisements and bot spam that now permeate the GitHub community.

## Sources and License

The reference pages are interpreted from the [official documentation](https://learn.microsoft.com/en-us/powershell/). Report errors by opening an issue.

PowerShell Developer Shell Agent Skill is dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
Copyright (c) 2026 David Levy (LevyBytes) and the PowerShell Developer Shell Agent Skill contributors. Required notices are in [NOTICE](NOTICE).

This skill is part of my [Agent Kaizen](https://github.com/LevyBytes/agent-kaizen) skill library, which supports my [SAVMI](https://github.com/LevyBytes/agent-kaizen/blob/HEAD/docs/KAIZEN_SYSTEM.md) framework.
