# DnD Combat MCP Server

A Model Context Protocol (MCP) server for managing Dungeons & Dragons combat encounters.

## Project Status

This project is currently in initial setup phase. The core infrastructure needs to be implemented.

## Intended Features

### Combat Management
- Initiative tracking and turn order management
- Combat round progression
- Encounter setup and management

### Character/Creature Tracking
- HP tracking for players and NPCs
- Condition/status effect management
- Action economy tracking (actions, bonus actions, reactions)

### Dice Rolling
- Standard D&D dice rolling (d4, d6, d8, d10, d12, d20, d100)
- Attack rolls with modifiers
- Damage rolls
- Saving throws
- Ability checks

### Combat Actions
- Attack resolution
- Spell casting support
- Special ability tracking

## Tech Stack

- **Language**: Python 3.11+
- **Package Manager**: uv
- **Protocol**: Model Context Protocol (MCP)

## Development

### Setup

```bash
# Install dependencies
uv sync

# Run the server
uv run main.py
```

### Project Structure

```
DnD-combat-MCP/
├── main.py           # MCP server entry point
├── pyproject.toml    # Project configuration
└── CLAUDE.md         # This file
```

## MCP Tools to Implement

The following MCP tools should be exposed:

- `roll_dice` - Roll specified dice with modifiers
- `start_combat` - Initialize a new combat encounter
- `add_combatant` - Add a character/creature to combat
- `roll_initiative` - Roll initiative for combatants
- `next_turn` - Advance to the next combatant's turn
- `attack` - Resolve an attack action
- `damage` - Apply damage to a target
- `heal` - Apply healing to a target
- `add_condition` - Apply a condition/status effect
- `remove_condition` - Remove a condition/status effect
- `end_combat` - End the current encounter

## Notes for Development

- Use the MCP Python SDK for server implementation
- Store combat state in memory (no persistence required initially)
- Follow D&D 5th Edition rules for combat mechanics
- Provide clear feedback messages for all actions
