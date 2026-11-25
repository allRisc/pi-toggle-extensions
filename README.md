# Pi Toggle Extensions

A collection of four useful extensions for [Pi](https://pi.dev) that provide toggle functionality for system prompts, skills, system prompt bits, and custom tools.

## Extensions Included

| Extension | Command | Description |
|-----------|---------|-------------|
| **show-system-prompt** | `/show-system-prompt` | Display the current assembled system prompt in the transcript |
| **skill-toggle** | `/skills` | Enable/disable skills for the current run via an interactive TUI list |
| **sys-prompt-bits** | `/bits` | Toggle system prompt fragments (custom bits + built-in Pi docs block) |
| **tool-toggle** | `/tools` | Enable/disable custom (non built-in) tools for the current run |

## Installation

### From npm (when published)
```bash
pi install npm:pi-toggle-extensions@latest
```

### From GitHub
```bash
pi install git:github.com/YOUR_USERNAME/pi-toggle-extensions@main
```

### Local development
```bash
pi install /path/to/pi-toggle-extensions
```

## Usage

After installing, restart Pi or run `/reload`. Each extension provides a command:

### `/show-system-prompt`
Shows the current system prompt that Pi will send to the model. Useful for debugging what instructions, skills, tools, and context are being included.

### `/skills`
Opens an interactive TUI list of all discovered skills. Toggle skills on/off for the current run.
- `/skills all` — enable all skills
- `/skills none` — disable all skills
- `/skills list` — show current status

**Flag:** `--skills all|none|comma,separated,list` — set initial skill state at startup

### `/bits`
Opens an interactive TUI list of system prompt bits. This includes:
- Custom bits defined in `~/.pi/agent/sys_prompt_bits.json`
- A built-in "Pi self-modification docs" bit that controls the Pi documentation block

- `/bits all` — enable all bits
- `/bits none` — disable all bits
- `/bits list` — show current status

**Flag:** `--bits all|none|comma,separated,list` — set initial bit state at startup

**Custom bits file format** (`~/.pi/agent/sys_prompt_bits.json`):
```json
{
  "bits": [
    {
      "name": "my-bit",
      "description": "Optional description",
      "content": "System prompt text to append when enabled",
      "enabled": false
    }
  ]
}
```

### `/tools`
Opens an interactive TUI list of custom (non built-in) tools. Toggle tools on/off for the current run.
- `/tools all` — enable all custom tools
- `/tools none` — disable all custom tools
- `/tools list` — show current status

**Flag:** `--custom-tools all|none|comma,separated,list` — set initial tool state at startup

## Persistence

All toggle states are saved in the session as custom entries:
- `skill-toggle` — skill selections
- `sys-prompt-bit-toggle` — bit selections  
- `tool-toggle` — tool selections

This means selections survive:
- `/reload`
- Session resume (`/resume`)
- Branch navigation (`/tree`, `/fork`, `/clone`)

## Requirements

- Pi coding agent (installed via the Pi installer or npm)
- Node.js 22.19+

## License

MIT