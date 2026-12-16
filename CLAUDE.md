# CLAUDE.md

@.claude/MEMORY.md
@.claude/git-workflow.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# Home Assistant Configuration - Context for AI Assistants

This repository contains a Home Assistant configuration for a residential smart home installation.

## System Overview

- **Home Assistant Version:** 2026.12.2
- **Primary Integration:** Zigbee2MQTT (Z2M)
- **Configuration Style:** Package-based with YAML automations
- **Network:** Trusted proxy configuration for reverse proxy access

## Repository Structure

```
config/
├── configuration.yaml             # Core HA config (uses packages)
├── automations.yaml               # 76 automations (7,768 lines)
├── scripts.yaml                   # Music, lighting, alarm & fan scripts (21 scripts, 596 lines)
├── .storage/                      # HA storage (mostly gitignored)
│   ├── lovelace.lovelace          # Home dashboard (committed)
│   ├── lovelace.backup            # Dashboard backup (committed)
│   ├── lovelace.dashboard_map     # Map dashboard (gitignored)
│   ├── lovelace.dashboard_tablet  # Tablet dashboard (committed)
│   ├── lovelace_dashboards        # Dashboard config (committed)
│   └── lovelace_resources         # Custom resources (committed)
├── packages/                      # Modular configuration
│   ├── alarm.yaml                 # Manual alarm panel with keypad
│   ├── buttons.yaml               # Button press state tracking
│   ├── climate.yaml               # Climate control, weather sensors & time-based schedules
│   ├── covers.yaml                # Window covering presets
│   ├── lights.yaml                # Adaptive lighting system & sensors
│   ├── plants.yaml                # Plant status template sensors for the 9 soil sensors (Zigbee2MQTT)
│   └── system.yaml                # System-wide helpers & counters
├── blueprints/automation/         # Custom automation blueprints
│   └── danielpetrovic/            # Author: danielpetrovic (4 blueprints)
└── themes/danielpetrovic/         # 3 UI theme variants
```

## Areas (18 Total - 3 Floors)

The installation is organized across 3 floors:

### Ground Floor (BG) - 10 Areas

| Area | Icon | Devices |
|------|------|---------|
| Dining Table | mdi:table-furniture | Lighting, controls |
| Entrance | mdi:coat-rack | Motion sensors |
| Kitchen | mdi:countertop-outline | Media, sensors |
| Alleyway | mdi:walk | Motion sensors |
| Utility Closet | mdi:server-network | Network equipment |
| Shed | mdi:garage | Outdoor equipment |
| Toilet | mdi:toilet | Door sensors |
| Garden | mdi:flower | Outdoor devices |
| Front Door | mdi:door-closed | Security |
| Living Room | mdi:sofa | Full automation zone |

### First Floor (01) - 5 Areas

| Area | Icon | Devices |
|------|------|---------|
| Bathroom | mdi:shower-head | Climate, lighting |
| Hallway | mdi:stairs | Motion, lighting |
| Office | mdi:desk | Climate, automation |
| Gym | mdi:dumbbell | Climate, media, lighting |
| Bedroom | mdi:bed-king | Climate, dual sensors |

### Second Floor (02) - 3 Areas

| Area | Icon | Devices |
|------|------|---------|
| Roof Terrace | mdi:balcony | Outdoor controls |
| Gameroom | mdi:controller | Climate, media, automation |
| Laundry Room | mdi:washing-machine | Lighting, sensors |

## Naming Conventions

### Standard Pattern

`<location>_<device_type>` (e.g., `light.living_room_above_light`, `climate.office_heating`)

### Device Type Suffixes

**Lights:**
- `_light` - Main room lights
- `_above_light` / `_below_light` - Position-based variants
- `_bed_light` - Bed-specific lights
- `_cabinet` - Cabinet lights

**Covers:**
- `_shade` - Roller shades
- `_shutter` - Window shutters
- `_curtain` - Curtains

**Climate:**
- `_heating` - Heating thermostats and switches
- `_ac` - Air conditioning

**Sensors:**
- `_door_contact` - Door contact sensors
- `_motion_occupancy` - Motion occupancy sensors
- `_temperature` - Temperature sensors
- `_illuminance` - Light level sensors

**Helpers:**
- `_covers` - Cover preset selectors (input_select)
- `_position` - Cover position sliders (input_number)
- `_button_last_pressed` - Button state tracking (input_text)

## Key Integrations

### Zigbee2MQTT (Z2M)
- Primary protocol for switches, sensors, lights (ZHA was tried in October 2026; devices are being moved back to Z2M gradually, battery devices need a button press, so some devices may still be on ZHA)
- OTA firmware updates for Zigbee devices
- Philips Hue Tap Dial switches
- Niko battery switches (552-720X1)

### Music Assistant

7 KEF wireless speakers in 6 areas integrated via Music Assistant:

| Location | Model | Notes |
|----------|-------|-------|
| Bathroom | LSX II LT | Bookshelf |
| Gameroom | LSX II | Bookshelf |
| Kitchen | LSX II | Bookshelf |
| Gym | LSX II | Bookshelf |
| Bedroom | LSX II | Bookshelf |
| Living Room | XIO Soundbar | 5.1.2 soundbar system |
| Living Room Surround | LSX II | Rear surround, connected directly to the XIO soundbar, not used for anything else |

**Features:**
- Playlist management (Classical, Asian, Dance, Europop, Jazz, Metal, Nederpop, Pop, Rock, Soul)
- Coordinated multi-room playback with grouping
- Music Assistant players use fake power control; `automation.media_power` mirrors their on/off to the KEF speakers
- `media_player.group` (MA sync group, dynamic members) is the leader for all joins; rooms join and leave it with `media_player.join` / `unjoin`
- KEF custom integration [homeassistant-kef](https://github.com/EvotecIT/homeassistant-kef), installed from the HA Marketplace; new features are contributed upstream through pull requests from the fork danielpetrovic/homeassistant-kef
- Profile-based EQ management per speaker

### Unifi Protect
- Security camera system integration
- Live camera feeds displayed on Samsung Tab A11+ wall tablet (living room)
- Integrated with alarm system for notifications

### DucoBox Ventilation (custom integration `ducobox`)
- Own custom integration (danielpetrovic/ha-ducobox, linked into `custom_components/`) that polls the box over local HTTP
- 7 sensor nodes (temp, humidity, CO2)
- 6 preset modes: Auto, Away, Manual 1/2/3 (with forced variants)
- Room monitoring: Living Room, Bedroom, Gym, Office, Gameroom, Bathroom

### Climate Control
- **6 Heating Zones:** Bathroom, Gameroom, Office, Gym, Bedroom, Living Room
- **4 AC Units:** Gameroom, Office, Bedroom, Living Room
- **3 Underfloor Heating Circulation Pumps:** Monitored via Niko Zigbee sockets and plugs (all three on ZHA)
- Generic thermostat platform (1h min cycle, 0.5°C step, 16-22°C range)
- Schedule-based activation (weekday/weekend patterns)

**Weather Statistics Sensors:**
- `sensor.outdoor_luminosity` - 5-minute mean of illuminance (source: Ecowitt WS90 Powered by Shelly via Zigbee)
- `sensor.outdoor_temperature_max` - 96-hour maximum outdoor temperature
- `sensor.outdoor_temperature_min` - 120-hour (5-day) minimum outdoor temperature

**WS90 Direct Sensors (via Z2M):**
- `sensor.roof_terrace_sensor_heat_stress` - Heat stress percentage (0-100%)
- `sensor.roof_terrace_sensor_humidex` - Humidex feels-like temperature (°C)
- `sensor.roof_terrace_sensor_apparent_temperature` - Apparent temperature used for heating statistics

**Climate Template Sensors:**
- `sensor.cooling` - Count of AC units actively cooling
- `sensor.heating` - Count of heating zones actively heating
- `sensor.daylight_duration` - Hours between sunrise and sunset
- `sensor.outdoor_brightness` - Categorized outdoor brightness (dark/dim/overcast/bright/sunny) with hysteresis, based on sensor.outdoor_luminosity
- `sensor.climate_mode` - State machine for seasonal climate mode (freezing/cold/mild/warm/hot) with hysteresis. Hot enter: humidex ≥ 27, heat_stress ≥ 70, max4 ≥ 25, daylight > 13h. Hot exit: (humidex ≤ 24 OR temp ≤ 20) during 09:00–21:00, OR humidex ≤ 20 any time, OR temp ≤ 16 any time (cold-snap overrides). Exit checks humidex OR raw temp so either a humid-but-mild day or a hot-but-dry day can release it; heat_stress and max4 were dropped from the exit (both stay solar-biased/sticky and had latched the mode for days after the weather broke), but still gate entry. Warm ↔ mild: enter warm needs max4 > 18 AND min7 > 16 (raised from 8); exit warm to mild at min7 < 13 (raised from 6). Warm mode turns heating off and allows active AC cooling, so the old low threshold left it stuck through ordinary mild-autumn nights. Cold/freezing: mild drops to cold at min7 < 5 AND max4 < 14 and cold returns to mild at max4 > 14 AND min7 > 7 (2 °C hysteresis, anything with a 5-day minimum below 5 °C counts as cold); cold drops to freezing at min7 < 0 AND max4 < 6. Without a previous state (restart, reload) the start mode is derived from the same rules.

### System Sensors

**Entity Counters:**
- `sensor.lights` - Automatic count of all lights currently on (dynamic, no hardcoded list)
- `sensor.switches` - Automatic count of all switches currently on (dynamic, no hardcoded list)
- `sensor.shutters` - Count of shutters (cover entities ending in `_shutter`) that are open or moving
- `sensor.shutter_battery_ground_floor`, `sensor.shutter_battery_first_floor`, `sensor.shutter_battery_second_floor` - Battery summary per floor of the battery shutters: Low if any is Low, Medium if any other is not High (unavailable included), else OK; the attribute `batteries` lists the shutters that are not High

**Configuration Helpers:**
- `input_text.base_url` - Home Assistant base URL for external access

### HomeWizard Energy Monitoring (11 devices)

**P1 Meter (1):**
- Main electricity meter (P1 port)

**Wi-Fi kWh Meters 1-phase (9):**
- Solar panels
- Air conditioning
- Shed
- Quooker (instant hot water tap)
- Sauna
- Dishwasher
- Combination oven
- Steam oven
- Utility closet

**Wi-Fi Watermeter (1):**
- Water meter (Water consumption)

### Niko Zigbee Energy Sockets and Plugs (14)

These replaced the HomeWizard Wi-Fi Energy Sockets. Energy sensors are named `sensor.<device>_energy` (name "Energy").
- All 14 are on ZHA (checked 2026-12-16); a move back to Zigbee2MQTT is planned but not started for the sockets
- ZHA, Connected socket outlet (built-in, uses the local quirk `zha/quirks/niko_sockets.py`): Washing machine, Dryer, Heat recovery ventilation, Office desk, Gameroom desk, Gameroom media, Alex PC, Deni PC, Large freezer (Gym Freezer), Heating pump 0, Heating pump 1
- ZHA, Smart plug Zigbee SE: Living room media, Kitchen media + Fridge + Freezer, Heating pump 2

## Automation Architecture

### 76 Total Automations Organized by Category

The per-category counts below are older estimates and were not re-counted.

1. **Media/Entertainment (5)** - Time-based and on-demand playback
2. **Window Coverings (27 cover entities)** - Somfy RTS (curtains, shades) & Somfy IO (shutters), both through the custom ESPHome bridges
3. **Door Sensors (5)** - Light triggers and state tracking
4. **Motion Detection (9)** - Selected rooms with motion sensors (not all rooms)
5. **Heating Control (3)** - Underfloor heating circulation pump automation
6. **Button Control (17)** - Philips Hue Tap Dial + Niko switches
7. **Energy Monitoring (11 HomeWizard devices, 14 Niko sockets and plugs)** - Power and energy monitoring
8. **Climate Control (6)** - Schedule-based HVAC
9. **Specialized (7+)** - Alarm, vacuum, ventilation, adaptive lighting

### Automation Patterns
- **Mode:** Restart (prevents queuing)
- **Triggers:** State changes, time-based, motion, zone changes
- **Conditions:** Presence (zone.home), door state, time branches
- **Actions:** Scenes, delays, choose/conditions with aliases

## Custom Blueprints

### 1. Adaptive Lighting Scheduler (1,576 lines)
- Author: danielpetrovic
- Calculates brightness/color temp throughout day
- Sunrise/sunset awareness
- Schedule-based with different weekday/weekend patterns
- Stores values in `input_number` helpers
- Used by: `lights_bright` and `lights_dimmed` schedules

### 2. Philips Hue Tap Dial Switch (6,250 lines)
- Author: danielpetrovic
- Z2M and ZHA support
- 4 buttons + rotary dial
- Context-aware modes: Custom, Light, Media
- Schedule integration with auto-adjust
- Requires HA 2024.10.0+

### 3. Alarm System with Keypad (4,328 lines)
- Author: danielpetrovic
- Multi-keypad: Z2M, ZHA, Dashboard
- Multi-user PIN + RFID support
- Two-tier validation (user → master code)
- Auto-arm/disarm with geofencing
- Rich notifications with camera feeds
- Emergency SOS button
- Dashboard keypad scripts with dash separator naming
- Requires HA 2024.8.0+

### 4. Niko Battery Switch (Multi-Button) (4,663 lines)
- Author: danielpetrovic
- Models: 552-720X1 (1-button), 552-720X2 (2-button), 552-720X4 (4-button)
- On/Off, long-press dimming, double-press custom
- Schedule-based automation with auto-adjust
- Z2M and ZHA unified handling via normalization layer
- Loop-based dimming with smooth transitions (universal compatibility)
- No helper requirements (removed in v2026.01.9)
- Auto-detects Z2M elapsed field for improved double-click reliability
- Requires HA 2024.10.0+

## Adaptive Lighting System

Uses the [Adaptive Lighting](https://github.com/basnijholt/adaptive-lighting) integration with two profiles:
- **`lights_bright`** - Higher brightness levels
- **`lights_dimmed`** - Lower brightness levels

**Configuration:**
- Automatic brightness and color temperature adjustment based on time of day
- Color Temperature: 2200K (night) → 4000K (daytime)
- Sunrise/sunset awareness
- Per-light configuration with profiles

**Note:** Legacy schedule helpers still exist in configuration but are no longer actively used.

## Climate Schedules

Implemented via inline `time` triggers + `time` conditions + `homeassistant.start` trigger (no schedule entities). Each automation has two independent `if` blocks: one for heating, one for cooling/AC.

### Heating Windows

| Location | Weekdays | Weekends |
|----------|----------|----------|
| Bathroom/Gym | 06:00–10:00 | 06:00–10:00 |
| Office/Gameroom | 06:00–18:00 | Off |
| Bedroom | 06:00–10:00, 20:00–24:00 | 06:00–10:00, 20:00–24:00 |
| Living Room | 06:00–10:00, 16:00–24:00 | 06:00–24:00 |

### Cooling/AC Windows

All AC zones: off when freezing/cold/mild, off when no presence.
Daikin units cool to ~2°C below setpoint (effective temp = setpoint − 2°C).

| Location | Active cooling trigger | Active setpoint | Passive setpoint | Sleep setpoint |
|----------|----------------------|-----------------|------------------|----------------|
| Bathroom/Gym | — (no AC) | — | — | — |
| Office | desk_power > 40W + presence (any time) | warm→28°C, hot→26°C | warm→30°C, hot→28°C | — |
| Gameroom | desk_power > 40W OR media_power > 20W + presence (any time) | warm→28°C, hot→26°C | warm→30°C, hot→28°C | — |
| Bedroom | 22:00–01:00 or 06:00–08:00 + presence | warm→26°C, hot→24°C | warm→30°C, hot→28°C | warm→27°C, hot→25°C during 01:00–06:00 |
| Living Room | media_power > 50W + presence (any time) | warm→28°C, hot→26°C | warm→30°C, hot→28°C | — |

**Effective temperatures (setpoint − 2°C):** Office/Gameroom/LR: warm active→~26°C, hot active→~24°C. Bedroom: warm active→~24°C, hot active→~22°C, warm sleep→~25°C, hot sleep→~23°C. All rooms: warm passive→~28°C, hot passive→~26°C. Mild is fully off (see "All AC zones" note above), not passive.

**Desk/media power thresholds:** Office & Gameroom desk: 40W (standby spikes to 36W). Gameroom media: 20W. Living Room media: 50W (standby 25–31W, active 100–150W).

**`sensor.climate_mode` hot thresholds:** enter: humidex ≥ 27 AND heat_stress ≥ 70 AND max4 ≥ 25 AND daylight > 13h (was 58 on the old Z2M scale, which always subtracted 3 °C; the ZHA quirk for the WS90 only subtracted it while raining, so dry values were about 12 points higher and 70 entered hot no sooner than 58 did; the station runs Z2M's native code again since 2026-12-08, which keeps the old calculation until Z2M PR 14061 is released, so 70 stays on purpose and should be revisited before days exceed 13 hours, about April); exit: ((humidex ≤ 24 OR temp ≤ 20) AND daytime 09:00–21:00) OR humidex ≤ 20 any time OR temp ≤ 16 any time. Exit checks humidex OR raw temp (Sept 2026: humidex-only exit could itself get stuck on a humid-but-mild day, since high humidity inflates humidex well above actual air temp (e.g. 19.7°C air read as 24.7 humidex at 82% humidity); either signal being clearly non-hot is enough to release it. heat_stress ≤ 50 and max4 < 25 were removed from the exit (Aug 2026: they kept the mode latched on `hot` for ~5 days after a heatwave broke, because the 96h max4 stays ≥ 25 for 4 days after the last warm sample and the roof WS90 heat_stress reads 60+ midday from direct sun even on cool days). heat_stress and max4 still gate entry, so a spurious exit cannot immediately re-enter hot.

**`sensor.climate_mode` warm/mild thresholds:** enter warm (from mild): max4 > 18 AND min7 > 16 (raised Sept 2026 from > 8). exit warm to mild: min7 < 13 (raised from < 6). Reason: warm mode turns heating off entirely (see Living Room/Bedroom/Office/Gameroom Climate automations) and permits active AC cooling on ordinary desk/media power + presence. The old min7 < 6 threshold meant it stayed "warm" (no heat, AC cold bursts on media use) through weeks of genuinely mild autumn nights (11-13°C) before nights got anywhere near freezing.

## Alarm System

- **Control Panel:** Manual alarm panel
- **Users:** Multiple user codes + master code
- **Keypads:** Dashboard implementation (10 digits + backspace/clear)
- **Presence Detection:** zone.home integration
- **Scene Management:** Dynamic snapshot/restore
- **Visual Cues:** 4 breathing effects (Green, Blue, Red, Orange)

## Scripts

### Music Presets (3)
- `music_away` - Turns off the Music Assistant players and the KEF speakers of the six rooms (Bathroom, Gameroom, Kitchen, Gym, Bedroom, Living Room); the Living Room Surround is not included
- `music_night` - Joins the bedroom to the Music Assistant group player (`media_player.group`) and plays the Classical playlist on it, volume 0.25
- `music_home` - Joins bedroom and kitchen to `media_player.group` and plays the home playlists on it (Asian, Dance, Europop, Jazz, Metal, Nederpop, Pop, Rock, Soul), different volumes per room (0.35 kitchen, 0.25 bedroom)

### Lighting Presets (6)
- `lights_preset_000` - Turn off light
- `lights_preset_025` - 25% brightness with adaptive color
- `lights_preset_050` - 50% brightness with adaptive color
- `lights_preset_100` - 100% brightness with adaptive color
- `lights_preset_adaptive` - Full adaptive (brightness + color)
- `lights_preset_adaptive_color` - Adaptive color temp only (keeps current brightness)

### Lighting Effects (4)
- `lights_green` - Breathing animation: Green
- `lights_blue` - Breathing animation: Blue
- `lights_red` - Breathing animation: Red
- `lights_orange` - Breathing animation: Orange

### Alarm Mode Scripts (5)
- `alarm_away` - Armed Away mode actions
- `alarm_home` - Armed Home mode actions (stops siren)
- `alarm_night` - Armed Night mode actions (stops siren)
- `alarm_disarmed` - Disarmed mode actions (stops siren)
- `alarm_pending` - Pending mode actions (triggers siren)

### Ventilation Presets (3)
- `fan_away` - Sets ventilation to Away mode
- `fan_home` - Sets ventilation to Auto mode
- `fan_night` - Sets ventilation to Manual 2 Forced

## Development Patterns

### Configuration Philosophy
- **All helpers in YAML:** Template sensors, statistics sensors, and input helpers are defined in package files, not through the GUI
- **YAML-first approach:** GUI helpers have been migrated to YAML for version control and documentation
- **Preserve unique_id:** When migrating from GUI to YAML, always keep the exact same `unique_id` to maintain historical data

### Editing Automations
- **Prefer MCP** (`ha_config_get_automation` / `ha_config_set_automation`) for targeted single-automation changes — applies immediately without reload, HA validates before saving, `automations.yaml` is updated automatically
- **Use direct YAML file editing** only for bulk changes across multiple automations (e.g. replace_all sweeps, structural refactors) where MCP would require too many individual calls
- Always run `ha_reload_core(target="automations")` after direct YAML file edits

### When Adding Automations
1. Follow naming: `<location>_<function>` (e.g., `Living Room Climate`)
2. Use mode: restart (unless specific queuing needed)
3. Leverage blueprints for common patterns
4. Add aliases to choose actions for clarity

### When Adding Devices
1. Follow naming convention: `<location>_<device_type>`
2. Add to appropriate package file
3. Update relevant schedules if time-based
4. Consider blueprint integration

### When Adding Helpers
1. Define in appropriate package file (not GUI)
2. Use template sensors with `unique_id` for entity registry tracking
3. Add `state_class: measurement` for numeric sensors that need long-term statistics
4. Statistics sensors inherit unit from source sensor (don't specify `unit_of_measurement`)

### When Modifying Schedules
1. Update both `lights_bright` and `lights_dimmed` if adaptive lighting
2. Maintain weekday/weekend patterns
3. Test auto-adjust in blueprints

### Package Organization
- **alarm.yaml** - Security and access control
- **buttons.yaml** - Physical button state tracking
- **climate.yaml** - HVAC thermostats, weather statistics sensors (outdoor luminosity, temperature min/max/mean), climate template sensors (daylight duration, heat stress, humidex, luminosity categories, climate mode), the Roof Terrace weather entity. No schedule entities, climate automations use inline time triggers.
- **covers.yaml** - Window covering presets
- **lights.yaml** - Adaptive lighting helpers and schedules, automatic light counter sensor
- **plants.yaml** - Native template entities per Third Reality soil sensor: `sensor.<plant>_status` (ok / needs water / too wet / too cold / too hot / battery low) and `binary_sensor.<plant>_needs_water`; moisture uses the `_soil_moisture` sensor of each Zigbee2MQTT soil sensor. Limits come from the Xiaomi Flower Care database (khronimo/MiFloraDB), see the file header. No custom components (the built-in `plant:` integration and HACS options were rejected)
- **system.yaml** - System-wide helpers (base URL input_text), automatic entity counters (switches), shutter count and shutter battery summaries per floor

## Git Practices

- **Gitignored:** .storage/ (except dashboards), custom_components/, secrets.yaml, *.db, backups/
- **Committed:** All configuration YAML, packages, blueprints, themes, dashboards
- **Dashboard Files:** Lovelace dashboards stored in .storage/lovelace* are committed for sharing
- **Recent Focus:** Airplay configuration, adaptive lighting, Z2M optimization

## User Profiles

- Multiple users configured with individual alarm codes
- Presence tracking via zone.home for automation
- Geofencing support for auto-arm/disarm

## Control Interfaces

### Samsung Tab A11+ Wall Tablet (Living Room)
- **Location:** Living Room
- **Functions:**
  - Full Home Assistant dashboard access
  - Alarm control panel
  - Live camera feeds from Unifi Protect
  - Central control point for entire home
- **Integration:** Kiosk Satellite app (ESPHome satellite with wake word) showing the Tablet dashboard; `automation.living_room_tablet` presses its reload page button at Home Assistant start and every hour

### Dashboards
- **Storage:** `.storage/lovelace*` files (committed to repo)
- **Types:**
  - Home dashboard (lovelace.lovelace)
  - Tablet dashboard (lovelace.dashboard_tablet)
  - Map dashboard (lovelace.dashboard_map, gitignored)
  - Dashboard configuration (lovelace_dashboards)
  - Custom resources (lovelace_resources, the Home Connect cards)
- **Format:** JSON files written by the Home Assistant dashboard editor (storage mode)

## Common Commands

### Configuration Management

```bash
# Validate configuration before restarting
ha core check

# Restart Home Assistant
ha core restart

# Reload specific components without full restart: there is no `ha core reload`;
# use the ha_reload_core MCP tool or Developer Tools > YAML

# Check Home Assistant version
ha core info

# Update Home Assistant
ha core update
```

### Logs and Debugging

```bash
# View live logs
ha core logs

# Follow logs in real-time
ha core logs -f

# View supervisor logs
ha supervisor logs

# Check specific integration logs (Home Assistant no longer writes home-assistant.log)
ha core logs | grep "zigbee2mqtt"
ha core logs | grep "adaptive_lighting"
```

### Automation Testing

```bash
# Trigger automation manually (via Developer Tools > Services)
# Service: automation.trigger
# Entity: automation.<automation_name>

# Enable/disable automation (Developer Tools > Actions or the ha_call_service MCP tool)
# Action: automation.turn_off / automation.turn_on
# Entity: automation.<automation_name>

# Reload automations after editing automations.yaml directly: ha_reload_core MCP tool

# Test templates (via Developer Tools > Template)
# Navigate to: http://homeassistant.local:8123/developer-tools/template
```

### Backup and Restore

```bash
# Create backup
ha backups new --name "manual_backup_$(date +%Y%m%d)"

# List backups
ha backups

# Restore from backup
ha backups restore <backup_slug>
```

### Add-on Management

```bash
# List installed add-ons
ha addons

# Start/stop add-on
ha addons start <addon_name>
ha addons stop <addon_name>

# Restart specific add-on (e.g., Zigbee2MQTT)
ha addons restart zigbee2mqtt

# View add-on logs
ha addons logs zigbee2mqtt
```

## Remote Access Setup

### SSH Connection Details

```bash
Host: <your-ha-hostname>
User: root
Port: 22
Path: /config
```

### rclone Configuration

The Home Assistant config directory is accessible remotely via rclone with SFTP backend.

**Setup:**

```bash
# Configure rclone (interactive)
rclone config

# Remote name: ha
# Type: sftp
# Host: <your-ha-hostname>
# User: root
# Port: 22
# SSH key: ~/.ssh/id_ed25519
```

**Common Operations:**

```bash
# List files
rclone ls ha:/config

# List directories
rclone lsd ha:/config

# Copy file from remote to local
rclone copy ha:/config/configuration.yaml ~/local_backup/

# Copy file from local to remote
rclone copy ~/local_backup/configuration.yaml ha:/config/

# Sync entire config (use with caution!)
rclone sync ha:/config ~/ha-config-backup/

# View file contents
rclone cat ha:/config/configuration.yaml

# Edit file remotely (download, edit, upload)
rclone copy ha:/config/automations.yaml ~/automations.yaml
# ... edit locally ...
rclone copy ~/automations.yaml ha:/config/automations.yaml
```

### SSH Direct Access

```bash
# Connect to HA server
ssh root@<your-ha-hostname>

# Execute remote command
ssh root@<your-ha-hostname> "ha core info"

# Copy files with scp
scp root@<your-ha-hostname>:/config/configuration.yaml ~/backup/

# Copy files with rsync
rsync -avz root@<your-ha-hostname>:/config/ ~/ha-backup/
```

## Testing & Debugging

### Configuration Validation

**Before any restart:**

```bash
# Always validate configuration first
ha core check

# Expected output: "Configuration valid!"
# If errors are found, they will be listed with line numbers
```

### Blueprint Testing

**Testing Custom Blueprints:**

1. **Syntax Validation:**
   - Check YAML syntax: `ha core check`
   - Errors will reference the blueprint file path

2. **Import Test:**
   - Navigate to: Settings > Automations & Scenes > Blueprints
   - Click "Import Blueprint" and verify it appears

3. **Automation Creation:**
   - Create a test automation using the blueprint
   - Fill in all required inputs
   - Save and trigger manually via Developer Tools

4. **Trace Mode:**
   - Navigate to: Settings > Automations & Scenes
   - Select your test automation
   - Click "Traces" to see execution history
   - Review each step's execution time and output

### Common Troubleshooting

**Automation Not Triggering:**

```bash
# Check if automation is enabled
# Navigate to: Settings > Automations & Scenes
# Look for disabled automations (greyed out)

# Review automation traces
# Click on automation > Traces tab
# Check "Last Triggered" timestamp

# Check condition evaluation
# Traces will show which conditions passed/failed
```

**Integration Issues:**

```bash
# Check logs for specific integration
ha core logs | grep "integration_name"

# Common integrations to monitor:
# - zigbee2mqtt
# - adaptive_lighting
# - music_assistant
# - unifiprotect

# Restart integration (via Developer Tools > Services)
# Service: homeassistant.reload_config_entry
# Entity: config_entry_id (found in .storage/core.config_entries)
```

**Template Errors:**

```bash
# Test templates in Developer Tools > Template
# Navigate to: http://homeassistant.local:8123/developer-tools/template

# Common template debugging:
{{ states('sensor.roof_terrace_sensor_temperature') }}
{{ state_attr('climate.living_room_heating', 'current_temperature') }}
{{ is_state('binary_sensor.kitchen_motion_occupancy', 'on') }}

# Check template sensor logs
ha core logs | grep "template"
```

**Performance Issues:**

```bash
# Check database size
ls -lh /config/home-assistant_v2.db

# If database is large (>1GB), consider:
# - Reducing recorder history (configuration.yaml)
# - Excluding chatty sensors from recorder
# - Running database maintenance

# Check system resources
ha host info

# Check add-on resource usage
ha addons stats
```

**Z2M Device Issues:**

```bash
# Check Zigbee2MQTT logs
ha addons logs zigbee2mqtt

# Common issues:
# - Device not responding: Check battery level
# - Pairing fails: Reset device and try again
# - Firmware updates: Check Z2M dashboard for available updates

# Restart Zigbee2MQTT
ha addons restart zigbee2mqtt
```

### Log File Locations

```
ha core logs                         # Main HA log (no log file on disk)
/config/home-assistant.log.fault     # Fault/crash logs
/addon_configs/*/                    # Add-on specific configs
```

### Debugging Workflow

1. **Reproduce the issue** - Trigger the automation/integration manually
2. **Check logs** - `ha core logs` or grep for specific integration
3. **Review traces** - For automations, check trace timeline
4. **Validate config** - `ha core check` before making changes
5. **Test in isolation** - Disable other automations that might interfere
6. **Incremental changes** - Change one thing at a time, test after each change
7. **Use trace mode** - Enable trace logging for detailed execution flow
