# PowerShell Developer Shell Agent Skill

![PowerShell Developer Shell agent skill: 5.1 Scripting, Native Processes, MSBuild + MSVC](.github/readme-banner.svg)

Gives Claude Code, Codex and other coding agents 12 focused references for Windows PowerShell 5.1 build scripts and wrappers: 5.1-safe syntax, quoting and native commands, stdout, stderr and exit codes, text encoding and BOMs, loading and verifying the Visual Studio Developer Shell, and calling MSBuild and MSVC. It is guidance for scripting and build wrappers, not a complete PowerShell or Visual Studio reference.

**Status: early draft.** The reference pages are in place; scripts, assets and evaluations will be added over time.

## Install

### Quick install

This needs [Node.js](https://nodejs.org/en/download) 22.20 or newer and [Git](https://git-scm.com/downloads), and uses the open source [skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add LevyBytes/AI-SKILL-powershell-vsdevshell
```

It asks which of your agents should get the skill, and whether to install it for the current project or your whole account. The CLI sends anonymous usage data to [skills.sh](https://www.skills.sh/), such as the repository, the skill and the agents you chose, and asks it for the skill's security audit results. Setting `DISABLE_TELEMETRY=1` turns off both.

### One copy for every agent

These commands make a skills folder, copy this skill into it, and link it into the folders Claude Code and Codex load skills from. Linking saves storage space: every agent and project uses the one copy in the skills folder instead of keeping a duplicate of its own, and an update to that copy reaches all of them. The example keeps the skills folder at `D:\dev\SKILLS` on Windows and `~/dev/SKILLS` on Linux, and names it with an environment variable, `DEVSKILLS`; any folder works. Copying the repository needs [Git](https://git-scm.com/downloads).

<details>
<summary>Windows directions - expand for commands</summary>

These commands run in PowerShell.

[`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py), from the skill-drafting skill, does every step in this section in one run. It needs Python 3.12 or newer and Git. It prints each step as it goes; without `--apply` it prints the plan and changes nothing.

This downloads `install_skill.py` into the current folder:

```powershell
Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py" -OutFile install_skill.py
```

This installs the skill: it saves `DEVSKILLS` as `D:\dev\SKILLS` for your Windows account when it is not saved yet, makes the folders, copies the repository into `SKILLS\powershell-vsdevshell` and links it into `~/.claude/skills` and `~/.agents/skills`. Open a new terminal afterwards so it has `DEVSKILLS`:

```powershell
python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-powershell-vsdevshell --skills-root "D:\dev\SKILLS" --apply
```

To run each step yourself instead:

This saves `DEVSKILLS` for your Windows account, so every terminal opened from now on has it:

```powershell
setx DEVSKILLS "D:\dev\SKILLS"
```

This sets `DEVSKILLS` in the current terminal too, since `setx` reaches only terminals opened afterwards:

```powershell
$env:DEVSKILLS = "D:\dev\SKILLS"
```

This makes the `dev` folder on drive D:, and changes nothing if it already exists:

```powershell
New-Item -ItemType Directory -Force -Path "D:\dev"
```

This makes the `SKILLS` folder inside `dev`, at the path `DEVSKILLS` holds:

```powershell
New-Item -ItemType Directory -Force -Path $env:DEVSKILLS
```

This copies the skill's repository into a folder of the skill's own name, `powershell-vsdevshell`, without the repository's `AI-SKILL-` prefix:

```powershell
git clone https://github.com/LevyBytes/AI-SKILL-powershell-vsdevshell "$env:DEVSKILLS\powershell-vsdevshell"
```

Linking takes four commands, which make the agents' skills folders and link the skill into them. [`link_skills.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/link_skills.py), from the skill-drafting skill, does all four in one run, and these two commands use it instead.

This copies the skill-drafting skill, which holds the script, into `SKILLS` the same way:

```powershell
git clone https://github.com/LevyBytes/AI-skill-drafting "$env:DEVSKILLS\skill-drafting"
```

This links the skill into `~/.claude/skills` and `~/.agents/skills`, making either folder when it is missing. The script reads the skills folder from `DEVSKILLS`, needs Python 3.12 or newer, and links every skill in `SKILLS` when `--skill` is left out:

```powershell
python "$env:DEVSKILLS\skill-drafting\scripts\link_skills.py" --skill powershell-vsdevshell --apply
```

Without the script, these four commands do the same by hand:

This makes Claude Code's personal skills folder, `~/.claude/skills`, and changes nothing if it already exists:

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.claude\skills"
```

This links the skill into it as a directory junction, a Windows folder link that needs no administrator rights, so Claude Code loads the copy in `SKILLS`:

```powershell
New-Item -ItemType Junction -Path "$HOME\.claude\skills\powershell-vsdevshell" -Target "$env:DEVSKILLS\powershell-vsdevshell"
```

This makes Codex's personal skills folder, `~/.agents/skills`, and changes nothing if it already exists:

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills"
```

This links the skill into it the same way, so Codex loads the same copy:

```powershell
New-Item -ItemType Junction -Path "$HOME\.agents\skills\powershell-vsdevshell" -Target "$env:DEVSKILLS\powershell-vsdevshell"
```

</details>

<details>
<summary>Linux directions - expand for commands</summary>

These commands run in bash.

[`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py), from the skill-drafting skill, does every step in this section in one run. It needs Python 3.12 or newer and Git. It prints each step as it goes; without `--apply` it prints the plan and changes nothing.

This downloads `install_skill.py` into the current folder:

```sh
curl -fsSLO https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py
```

This installs the skill: it saves `DEVSKILLS` as `~/dev/SKILLS` in your shell's startup file when it is not saved yet, makes the folders, copies the repository into `SKILLS/powershell-vsdevshell` and links it into `~/.claude/skills` and `~/.agents/skills`. Open a new terminal afterwards so it has `DEVSKILLS`:

```sh
python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-powershell-vsdevshell --skills-root ~/dev/SKILLS --apply
```

To run each step yourself instead:

This saves `DEVSKILLS` in `~/.bashrc`, so every terminal opened from now on has it:

```sh
echo 'export DEVSKILLS="$HOME/dev/SKILLS"' >> ~/.bashrc
```

This sets `DEVSKILLS` in the current terminal too, since bash reads `~/.bashrc` only when a terminal starts:

```sh
export DEVSKILLS="$HOME/dev/SKILLS"
```

This makes the `dev` folder in your home folder, and changes nothing if it already exists:

```sh
mkdir -p ~/dev
```

This makes the `SKILLS` folder inside `dev`, at the path `DEVSKILLS` holds:

```sh
mkdir -p "$DEVSKILLS"
```

This copies the skill's repository into a folder of the skill's own name, `powershell-vsdevshell`, without the repository's `AI-SKILL-` prefix:

```sh
git clone https://github.com/LevyBytes/AI-SKILL-powershell-vsdevshell "$DEVSKILLS/powershell-vsdevshell"
```

Linking takes four commands, which make the agents' skills folders and link the skill into them. [`link_skills.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/link_skills.py), from the skill-drafting skill, does all four in one run, and these two commands use it instead.

This copies the skill-drafting skill, which holds the script, into `SKILLS` the same way:

```sh
git clone https://github.com/LevyBytes/AI-skill-drafting "$DEVSKILLS/skill-drafting"
```

This links the skill into `~/.claude/skills` and `~/.agents/skills`, making either folder when it is missing. The script reads the skills folder from `DEVSKILLS`, needs Python 3.12 or newer, and links every skill in `SKILLS` when `--skill` is left out:

```sh
python3 "$DEVSKILLS/skill-drafting/scripts/link_skills.py" --skill powershell-vsdevshell --apply
```

Without the script, these four commands do the same by hand:

This makes Claude Code's personal skills folder, `~/.claude/skills`, and changes nothing if it already exists:

```sh
mkdir -p ~/.claude/skills
```

This links the skill into it as a symbolic link, so Claude Code loads the copy in `SKILLS`:

```sh
ln -s "$DEVSKILLS/powershell-vsdevshell" ~/.claude/skills/powershell-vsdevshell
```

This makes Codex's personal skills folder, `~/.agents/skills`, and changes nothing if it already exists:

```sh
mkdir -p ~/.agents/skills
```

This links the skill into it the same way, so Codex loads the same copy:

```sh
ln -s "$DEVSKILLS/powershell-vsdevshell" ~/.agents/skills/powershell-vsdevshell
```

</details>

## Supported agents

This is a standard [Agent Skills](https://agentskills.io/) folder. The shared copy above is linked into both folders in this table, so every agent listed can find it.

| Agent | Loads the skill from | Name for `npx skills add --agent` |
| --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills` | `claude-code` |
| [Codex](https://developers.openai.com/codex/skills) | `~/.agents/skills` | `codex` |
| [Google Antigravity](https://antigravity.google/docs/skills) app and CLI | `~/.agents/skills` | `antigravity-cli` |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills) | `~/.agents/skills` | `github-copilot` |
| [Cursor](https://cursor.com/docs/skills) | `~/.agents/skills` | `cursor` |
| [Pi](https://pi.dev/docs/latest/skills) | `~/.agents/skills` | `pi` |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/HEAD/packages/skill/skill-filesystem/README.md) | `~/.agents/skills` | none of its own; installing for `codex` fills the folder it reads |

The standalone Antigravity IDE is not in the table, because the shared copy does not reach it: it loads skills for your whole account from `~/.gemini/config/skills`. To install it there, add `--agent antigravity --global` to the quick install command.

The skill is used with Claude Code and Codex. For the other agents, the folder comes from each agent's own documentation, and the skill has not been tried in them yet.

## Use

Ask your agent about Windows PowerShell scripts and builds as usual; it loads the skill when a task matches. You can also call it by name with `/powershell-vsdevshell` in Claude Code or `$powershell-vsdevshell` in Codex.

- "Why does my script stop with `NativeCommandError` when the tool exits with code 0?"
- "Load the Visual Studio Developer Shell for an x64 build from a script, and check that it loaded."
- "Rewrite this script without `??` and `&&` so it runs in Windows PowerShell 5.1."
- "Why can't Python read the JSON my 5.1 script wrote with `Set-Content -Encoding UTF8`?"

## What's inside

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

Examples use placeholders such as `<VSINSTALLDIR>` and `<WORK_ROOT>`; substitute the repository's paths and check the prerequisites each page lists before running them.

## When agents load this skill

Use when writing, generating, reviewing, or debugging Windows PowerShell 5.1 scripts, setup or build wrappers, native executable invocations, Visual Studio Developer Shell setup, MSBuild or MSVC workflows, Python generation, file paths and encoding, logs, reports, or script validation in a Windows repository.

## The work behind the references

The material has been interpreted and organized into task-focused references with descriptive filenames, explicit loading conditions and linked prerequisites. References keep the distinctions that matter in automation: native exit codes versus PowerShell errors, a child process's environment versus the calling shell's, and file encoding versus console output. Each reference stays within 100 lines, including code and navigation.

## Contributing

Pull requests are accepted from approved contributors only. To propose a fix or a feature, first open an issue that describes the change your pull request would make, such as an example that fails under Windows PowerShell 5.1 or a Developer Shell switch that changed, and the Microsoft documentation it should match. The maintainer reviews the issue and your GitHub account, then approves or declines. New maintainers are approved the same way. See [CONTRIBUTING](.github/CONTRIBUTING.md).

## Sources and license

Skill reference documentation is interpreted content for use in open source projects. Check against [official documentation sources](https://learn.microsoft.com/en-us/powershell/) when dealing with defects or issues that may come up from interpreting this skill's references.

Licensed under **Apache-2.0**; see [LICENSE](LICENSE). Part of the [Agent Kaizen](https://github.com/LevyBytes/agent-kaizen) skill library.
