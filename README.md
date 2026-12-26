# Counter Heart 2 (CH2)

**Counter Heart 2** is an Android-first multiplayer FPS project built on the open-source IONFALL Godot project. This repository is the CH2 development fork.

The current starting point is a sci-fi arena shooter with bot matches, touch controls, LAN multiplayer and an online multiplayer implementation. CH2 will evolve this foundation toward its own identity, maps, weapons, teams, modes and visual style.

## Current foundation

- Godot 4.7.2-stable, GDScript.
- Android ARM64 export preset and touch controls.
- Single-player matches against bots.
- Free-for-all, Team Deathmatch, Capture the Flag and Co-op Waves.
- Three inherited maps: Meridian Station, Halcyon Spire and Vesper Foundry.
- Inherited weapons, movement abilities, player progression and settings.
- LAN multiplayer and Epic Online Services relay-based internet multiplayer.
- Windows, Linux and web export presets are also present.

**Important:** this is an early CH2 rebrand of the IONFALL codebase, not a claim that every planned CH2 feature is already implemented. Internet multiplayer requires separately configured Epic Online Services credentials. Android builds must be tested on real devices before release.

## Android testing

The Android export preset targets 64-bit ARM devices and enables the network permissions required by the existing multiplayer code.

To export from the Godot editor, use the Android preset in `export_presets.cfg`. The pinned engine and export toolchain are documented in `docs/toolchain.md`. Install the matching Godot 4.7.2-stable version and Android export templates before building.

## Planned CH2 direction

- Establish CH2 branding across the app, launcher icon, menus and HUD.
- Develop a distinct competitive identity, teams, maps and weapon set.
- Evaluate and refine mobile performance, touch controls and screen scaling.
- Expand tactical match flow and multiplayer features without breaking the working foundation.
- Produce repeatable Android test builds through GitHub Actions.

## Upstream project and credits

CH2 is derived from [IONFALL by Lunavael Studios](https://github.com/Lunavael-Studios/IONFALL). The upstream code is distributed under the MIT License; the original MIT notice is retained in this repository. Third-party art, audio, fonts, plugins and other assets remain under their respective licenses. See `LICENSE`, `art/ASSETS.csv`, `audio/ASSETS.csv`, `licenses/THIRD_PARTY.md` and the license files in `licenses/`.

This fork is independently developed and is not an official release of IONFALL or affiliated with its original developers.

## Development

See:
- `docs/toolchain.md` — pinned tools and build requirements.
- `docs/online.md` — internet multiplayer and Epic Online Services setup.
- `docs/server.md` — dedicated/LAN server information.
- `docs/balance.md` — gameplay balance data.

The upstream architecture separates simulation, networking, game modes, bots and presentation. Preserve those boundaries when adding CH2 features.
