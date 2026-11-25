# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2025-01-XX

### Added
- **show-system-prompt** extension: `/show-system-prompt` command to display the current assembled system prompt
- **skill-toggle** extension: `/skills` command with interactive TUI for enabling/disabling skills
- **sys-prompt-bits** extension: `/bits` command with interactive TUI for toggling system prompt fragments
- **tool-toggle** extension: `/tools` command with interactive TUI for enabling/disabling custom tools

### Features
- All toggle states persist across `/reload`, session resume, and branch navigation
- Startup flags for initial state: `--skills`, `--bits`, `--custom-tools`
- Interactive TUI lists with search, keyboard shortcuts (Ctrl+A all, Ctrl+N none)
- Unknown skill/bit/tool warnings in transcript
- Status bar indicators showing disabled counts
- Custom bits defined in `~/.pi/agent/sys_prompt_bits.json`
- Built-in "Pi self-modification docs" bit to control Pi documentation block