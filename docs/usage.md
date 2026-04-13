# w-brain Repository Usage Guide

## Overview

w-brain is a reusable orchestrator hub for agentic development. It provides two agent heads that work together:

- **Bankai**: Orchestration bridge with planning gates and delegation (does NOT write product code)
- **Swagg**: Documentation closure + project memory filing (does NOT write product code)

## Quick Start

### Installation

Add this repo as a plugin in `~/.config/opencode/opencode.json`:

```json
{
  "plugin": [
    "/path/to/w-brain"
  ]
}
```

### Invoking Agents

- **@bankai** - Invoke the Bankai orchestrator
- **@swagg** - Invoke the Swagg documentarian

Example: `@bankai help me plan a new feature`

## Agent Definitions

### Bankai (Orchestrator)

Located: `.opencode/agents/bankai.md`

- Applies superpowers-style discipline
- enforces planning gates before delegation
- uses verification-before-completion
- delegates to swagg for documentation after work is approved
- NEVER writes product code

**Skills referenced:**
- `bankai-orchestrator` in `skills/bankai-orchestrator/`
- superpowers skills from `vendor/superpowers/skills/`

### Swagg (Documentarian)

Located: `.opencode/agents/swagg.md`

- handles documentation closure after approved work
- files project memory to Obsidian and MemPalace
- NEVER writes product code
- NEVER stores secrets

**Skills referenced:**
- `swagg-documentarian` in `skills/swagg-documentarian/`
- `excalidraw-diagram` in `skills/excalidraw-diagram/`

## Repository Structure

```
w-brain/
├── .opencode/
│   ├── agents/
│   │   ├── bankai.md      # Bankai agent definition
│   │   └── swagg.md       # Swagg agent definition
│   └── agent/             # (empty, for future use)
├── skills/
│   ├── bankai-orchestrator/  # Bankai skill
│   ├── swagg-documentarian/   # Swagg skill
│   └── excalidraw-diagram/    # Diagram skill
├── vendor/
│   └── superpowers/          # Git submodule
├── docs/
│   ├── tools/
│   │   ├── mempalace.md
│   │   ├── obsidian.md
│   │   └── superpowers.md
│   └── usage.md             # This file
├── templates/               # Project templates
└── package.json
```

## Workflow

1. **User requests work** → @bankai receives request
2. **Planning gate** → Bankai enforces planning (goal, ACs, risks, verification)
3. **Delegation** → Bankai delegates to appropriate agent/role
4. **Implementation** → Other agents implement
5. **Verification** → Verification commands run
6. **Documentation** → Bankai delegates to @swagg for closure
7. **Swagg closure**:
   - Update `/Docs/` with what/why/how
   - Create Obsidian note linking to docs
   - File MemPalace drawer with decisions

## Dependencies

- **MemPalace**: For durable project memory
- **Obsidian**: For working notes and documentation
- **Superpowers** (optional): For additional skills

See `docs/tools/` for setup instructions.

## Verification Commands

To verify this repo is working:

```bash
# From outside w-brain directory
cd /tmp
opencode run "@bankai hello"
# Should respond as "Bankai:"
```

## Importing into New Projects

To use w-brain in a new project:

1. Add as git submodule or copy relevant files
2. Reference agents in project's opencode config
3. Update skill paths if needed

## Security Notes

- Both agents NEVER write product code
- Swagg NEVER stores secrets to Obsidian/MemPalace
- Always verify before documenting approved work only