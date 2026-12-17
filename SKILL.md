---
name: homeassistant-management
description: Manage Home Assistant configuration, automations, and custom integrations. Use when creating or editing HA automations, deploying custom components, validating YAML config, troubleshooting parsing issues, or working with the HA REST API. Includes bundled validators for YAML syntax and entity reference checking.
version: 1.1.0
author: gwyntel
license: MutuaL-1.2
compatibility: Requires Home Assistant 2024.x+ and Python 3.10+ with PyYAML
metadata:
  hermes:
    tags: [home-assistant, automation, yaml, rest-api, validation, smart-home]
    related_skills: [homeassistant-cli]
---

> **MANAGED:** gwyntel/homeassistant-management-skill is MANAGED and must be pull requested to make changes or updates. Do not edit in place on an agent host; PR this repo so the distro pin bump updates every agent.

# Home Assistant Management

Manage HA config, build reliable automations, deploy custom integrations, validate YAML, and avoid common pitfalls. Bundles working validators you can run immediately after install. Home Assistant is the target-system dependency; the agent following these instructions can be Hermes, Claude Code, Codex, or another agent. Use that agent's native shell and HA integration/API capabilities rather than assuming Hermes tool names.

## When to Use

- Creating or editing HA automations (especially `automations.yaml`)
- Deploying custom components/integrations via SCP
- Troubleshooting automation `unavailable` states or YAML parsing failures
- Validating HA config before pushing
- Working with the HA REST API
- Exploring entity registry

## Available Scripts

- **`scripts/yaml_validator.py`** — Validates YAML syntax, file encoding, HA tag handling (`!include`, `!secret`, etc.), and structure of automations/scripts/configuration files. Run: `python3 scripts/yaml_validator.py [config_dir]`
- **`scripts/reference_validator.py`** — Validates all entity references in config files actually exist in the entity registry. Detects stale/broken references and disabled entities. Run: `python3 scripts/reference_validator.py [config_dir]`
- **`scripts/entity_explorer.py`** — Parse entity registry and display entities organized by domain and area. Supports filtering by domain, area, and search. Run: `python3 scripts/entity_explorer.py --config [config_dir] [--domain X] [--area X] [--search X] [--full]`. Set `--config` to your Home Assistant configuration directory, not the skill installation directory.

Dependency: `pip install pyyaml`

**Installation note**: the install includes the supporting files, not just `SKILL.md`. The Vercel Skills CLI copies `SKILL.md`, `LICENSE.md`, `scripts/`, and `references/`. In my observed Hermes-native install, `hermes skills install <raw SKILL.md URL>` also pulled sibling `scripts/` and `references/` folders; it required the direct `SKILL.md` URL (a bare repository URL was rejected). This observed behavior may change. In either case, resolve the scripts from the installed skill directory (for a global Hermes install, `~/.hermes/skills/homeassistant-management/`) rather than assuming the current working directory.

If you cannot install the skill at all, download individual scripts directly:
- `curl -O https://raw.githubusercontent.com/gwyntel/homeassistant-management-skill/main/scripts/yaml_validator.py`
- `curl -O https://raw.githubusercontent.com/gwyntel/homeassistant-management-skill/main/scripts/reference_validator.py`
- `curl -O https://raw.githubusercontent.com/gwyntel/homeassistant-management-skill/main/scripts/entity_explorer.py`

### Quick Validation

Run these from the installed skill directory (global Hermes install: `cd ~/.hermes/skills/homeassistant-management`):

```bash
# YAML syntax check (fast, no HA required)
python3 scripts/yaml_validator.py config/

# Entity reference check (needs .storage/core.entity_registry)
python3 scripts/reference_validator.py config/

# Both (client-side gate — recommended before any push)
python3 scripts/yaml_validator.py config/ && python3 scripts/reference_validator.py config/
```

## HA REST API Quick Reference

```bash
# Get all states
GET /api/states

# Get specific entity
GET /api/states/{entity_id}

# Call service
POST /api/services/{domain}/{service}
Body: {"entity_id": "switch.charge"}

# Reload automations
POST /api/services/automation/reload

# Restart HA
POST /api/services/homeassistant/restart

# Check config validity
POST /api/config/core/check_config

# Reload integration by entry_id
POST /api/config/config_entries/entry/{entry_id}/reload
```

Auth via `Authorization: Bearer {long_lived_access_token}`.

## Creating Automations — Preferred Workflow

1. Read the current automation configuration from the operator-approved HA config location.
2. Propose the YAML change and obtain authorization before writing it to the target.
3. After authorized edits, reload via the available HA integration or `POST /api/services/automation/reload`.
4. Verify the new automation entity shows state `on` (not `unavailable`).
5. If `unavailable`, check YAML parse with `python3 -c 'import yaml; yaml.safe_load(open("/path/to/automations.yaml"))'` (substitute the actual config path).
6. If still unavailable after fix, explain the restart requirement and obtain authorization before restarting HA.

**Do NOT use the HA REST API `/api/config/automation/config` endpoint** — it returns 404 on most HA versions. Write YAML to the file directly.

## Reloading After Changes

- **Automations**: `POST /api/services/automation/reload`
- **Scenes**: `POST /api/services/scene/reload`
- **Scripts**: `POST /api/services/script/reload`
- **Integration**: `POST /api/config/config_entries/entry/{id}/reload`
- **Full restart**: `POST /api/services/homeassistant/restart`

## Deploying Custom Components

1. SCP the updated Python files to `/config/custom_components/{integration}/`
2. If adding NEW platforms (e.g. switch.py, number.py that didn't exist before), HA restart is required — reload is insufficient
3. If updating existing platforms, integration reload via API may work
4. Verify new entities appear with correct state

## Power-Based Automation Design

Prefer `numeric_state` conditions over device state string matching. Firmware state strings can contain typos, vary across versions, and are unreliable for programmatic matching. Power readings are unambiguous.

```yaml
trigger:
  - platform: numeric_state
    entity_id: sensor.device_power
    below: 100
    for:
      minutes: 15
condition:
  - condition: state
    entity_id: binary_sensor.device_connected
    state: "on"
action:
  - action: switch.turn_off
    data: {}
    metadata: {}
    target:
      entity_id: switch.device
```

## Entity Naming Convention

Format: `domain.location_room_device_sensor`

When creating automations, discover entities first using the available Home Assistant integration/tool, HA UI, REST API, or the entity explorer script. `ha_list_entities` is a Hermes-specific tool name, not a required capability. Never assume entity IDs — verify them.

## Validation Strategies

HA server-side validation (`hass --config check`) can be **stricter than the HA runtime** — it produces false positives on many working automations.

**Recommended approach**:
1. Client-side validation (YAML syntax + entity reference checks) as the push gate
2. If client-side passes and automation shows `on` in HA, it IS working
3. Server-side validation only for full audits — expect false positives

## What's Safe to Edit

- ✅ `automations.yaml`, `scenes.yaml`, `scripts.yaml`, `configuration.yaml`, `secrets.yaml`
- ❌ `.storage/` — managed by HA at runtime, local changes get overwritten on next restart

## HA Automation Pitfalls (Deep Dive)

See `references/ha-automation-pitfalls.md` for 10 production-debugged YAML traps including unquoted time values, missing action keys, yaml.dump() append corruption, numeric state edge cases, and the `.storage/` write hazard.
