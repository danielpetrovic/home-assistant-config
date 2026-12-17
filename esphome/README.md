# Somfy Bridges (ESPHome)

Local, cloud-free control of Somfy covers from Home Assistant - no TaHoma/Connexoon box required for either bridge.

Both bridges used to be documented and versioned together in this repo. They're now split into their own standalone, public repos, each with its own full README, release history, and issue tracker:

- **[danielpetrovic/somfy-rts-bridge](https://github.com/danielpetrovic/somfy-rts-bridge)** - Somfy RTS (one-way, rolling code), 433MHz.
- **[danielpetrovic/somfy-io-bridge](https://github.com/danielpetrovic/somfy-io-bridge)** - Somfy IO (io-homecontrol), 868MHz. 1W and 2W (Two-Way, ported from laberning/home_io_control) - see that repo's README.

The four top-level files here (`somfy-rts-bridge.yaml`, `somfy-rts-cover.yaml`, `somfy-io-bridge.yaml`, `somfy-io-cover.yaml`) are copies of the same files in local clones of those two repos under `esphome/dev/` (gitignored, not tracked by this repo). The ESPHome app builds these copies. They used to be symlinks into the clones, but the ESPHome app's MCP server (2026.12) refuses a symlinked configuration, so a change in a clone is copied here before a build.

The IO bridge's `components/iohc` no longer needs a local copy at all - `somfy-io-bridge.yaml` sources it directly via `external_components: type: git`, so ESPHome fetches it straight from GitHub at compile time.

`secrets.yaml` stays local to this repo/install, unaffected by the split (see each bridge's own README for which `!secret` keys it needs).

## Open Air Mini (shed ventilation)

`open-air-mini-3.yaml` is maintained only here, not copied from another repo - unlike the two bridges above, this isn't a custom board built here. It's a preflashed, vendor-produced PCB, [Flamingo-tech's Open Air Mini](https://github.com/Flamingo-tech/Open-AIR/tree/main/Open%20AIR%20Mini/Software), adapted from their published ESPHome source to this specific unit's hardware revision (legacy pre-V1.4.0 sensor pin mapping) and updated to syntax the currently-installed ESPHome version still accepts (their source file predates several since-removed config forms).
