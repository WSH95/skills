# Skills

Custom skills for AI coding assistants including [Claude Code](https://claude.ai/claude-code), [Codex CLI](https://github.com/openai/codex), and [OpenCode](https://opencode.ai).

## Installation

Clone this repository to your agent's skills directory:

```bash
# For Claude Code
git clone https://github.com/WSH95/skills.git ~/.claude/skills

# For Codex CLI
git clone https://github.com/WSH95/skills.git ~/.codex/skills

# For OpenCode
git clone https://github.com/WSH95/skills.git ~/.config/opencode/skills
```

## Skills Overview

| Skill | Description | Source |
|-------|-------------|--------|
| [sudo-gnome-terminal](#sudo-gnome-terminal) | Run sudo commands in a separate terminal with password entry support | Custom |
| [skill-transcoder](#skill-transcoder) | Convert skills between different AI coding agents (Codex, Claude Code, OpenCode) | Custom |
| [git-workflow](#git-workflow-not-included) | Git workflow guidance for commits, branches, and pull requests | [SkillsMP](https://skillsmp.com) |

## Skills Details

### sudo-gnome-terminal

**Source:** Custom skill

Run privileged commands that require password entry by opening a separate gnome-terminal on Ubuntu. The helper script captures stdout/stderr and the exit code, then returns them to the calling terminal.

**Features:**
- Opens a separate gnome-terminal window for sudo password entry
- Captures stdout, stderr, and exit code
- Supports both single commands and shell pipelines
- Interactive mode for TUI editors (vim, nano, etc.)

**Usage:**
```bash
# Run a single command
run_sudo_gnome_terminal.sh -- sudo systemctl restart ssh

# Run a shell pipeline
run_sudo_gnome_terminal.sh --cmd "sudo apt-get update && sudo apt-get install -y curl"

# Interactive mode for editors
run_sudo_gnome_terminal.sh --interactive -- sudo vim /etc/hosts
```

### skill-transcoder

**Source:** Custom skill

Convert skills between Codex, Claude Code, and OpenCode by normalizing SKILL.md frontmatter and copying resources. Use when you need a skill to work across different AI coding agents.

**Features:**
- Normalize skill frontmatter to target agent profiles
- Support for `codex`, `claude`, `opencode`, and `universal` targets
- Direct installation to agent's default skill directory
- Optional name normalization and description truncation

**Usage:**
```bash
# Transcode to universal format
python3 scripts/skill_transcode.py \
  --src /path/to/skill \
  --target universal \
  --out /tmp/skill-universal

# Install directly to Claude Code
python3 scripts/skill_transcode.py \
  --src /path/to/skill \
  --target claude \
  --install
```

### git-workflow (Not Included)

**Source:** [SkillsMP](https://skillsmp.com)

This skill provides Git workflow guidance for commits, branches, and pull requests. It is available from the SkillsMP marketplace and is not included in this repository.

To install:
1. Visit [skillsmp.com](https://skillsmp.com)
2. Search for "git-workflow"
3. Follow the installation instructions

## Directory Structure

```
skills/
├── README.md
├── LICENSE
├── .gitignore
├── sudo-gnome-terminal/
│   ├── SKILL.md
│   └── scripts/
│       └── run_sudo_gnome_terminal.sh
└── skill-transcoder/
    ├── SKILL.md
    ├── references/
    │   └── agent-paths.md
    └── scripts/
        └── skill_transcode.py
```

## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
