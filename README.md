# Hybrid CamHeight & Unified Camera Systems

Advanced camera customization and related visual/gameplay integrations for **Left 4 Dead 2**.

Hybrid CamHeight is a SourceMod plugin that combines camera positioning, multiple camera modes, viewmodel customization, interaction adjustments, selected visual-effect controls, and compatibility-aware supporting systems.

## Project Links

- **YouTube video:** [Watch the Hybrid CamHeight presentation](https://youtu.be/gIWyexC3MWY)
- **AlliedModders thread:** [View the plugin discussion and download information](https://forums.alliedmods.net/showthread.php?p=2847619#post2847619)

This repository contains the SourcePawn source in both available language builds:

- Spanish source: `scripting/hybrid_camheight_camera_systems_unified_es.sp` (`1.0-es`)
- English source: `scripting/hybrid_camheight_camera_systems_unified_en.sp` (`1.0-en`)

## Main features

- Three camera modes: native first person (CamType 0), bone-follow shoulder camera (CamType 1), and direct `point_viewcontrol` camera (CamType 2).
- CamHeight adjustment for the rendered viewpoint, without directly moving the player's entity origin or collision body.
- Camera scene handling and restoration for selected gameplay transitions.
- Viewmodel position and rotation customization.
- Interaction targeting adjustments and optional visualization.
- Selected ballistic, throwable, casing, laser, flashlight, and first-person visual corrections.
- HideFP controls for selected first-person models and effects.
- Configuration profiles loaded with `!load <name>`.
- Integrity and compatibility diagnostics.

See the command reference in [`docs/Hybrid_CamHeight_Comandos_y_ConVars_1.0-es.txt`](docs/Hybrid_CamHeight_Comandos_y_ConVars_1.0-es.txt) for command names, aliases, arguments, and ConVars (Spanish).

## Important compatibility notes

- The plugin targets **Left 4 Dead 2**.
- Several camera and rendering features depend on the local client renderer and are restricted to the listen-server host. A dedicated server does not provide the complete host-side rendering feature set.
- The client-rendering subsystem validates a specific Windows PE32/x86 `client.dll` profile. Other game builds or modified binaries may fail compatibility checks and prevent client-side hooks from activating.
- CamHeight's main vertical adjustment applies to CamType 0. CamType 1 and CamType 2 use independent positioning controls.
- Bone-follow behavior depends on the character model, skeleton, animation state, and bone selection. Experimental infected-camera behavior is not universal across all models.
- CamType 2 currently has a HUD limitation: the weapon HUD and crosshair disappear while that camera mode is active.
- Interaction adjustments do not bypass map geometry, visibility, or native collision restrictions.
- Not every weapon, projectile, particle, admin action, or spawn path is covered by the correction modules.
- Some advanced integrations are optional and provide reduced functionality or fallback behavior when unavailable.

Consult the complete project description and command documentation before enabling features on a live server.

## Requirements

Required runtime components identified by the source and project documentation:

- SourceMod.
- DHooks.
- SDKTools and SDKHooks functionality.

Optional integrations:

- Left4DHooks for enhanced notifications of selected gameplay events.
- Animation's Little Library for additional bone-position functionality used by selected advanced features.

The plugin's client-side rendering support must not be assumed to be cross-platform solely because some gamedata entries may exist for other platforms.

## Installation

1. Install the required SourceMod runtime components and extensions.
2. Download the appropriate compiled `.smx` binary from the project's GitHub Release assets.
3. Place the `.smx` file in `left4dead2/addons/sourcemod/plugins/`.
4. Restart the server or load the plugin using SourceMod's plugin management commands.
5. Check the plugin's compatibility and subsystem status before using advanced camera features.

The SourcePawn source is provided in [`scripting/`](scripting/). It is not a compiled plugin and must be compiled with a compatible SourceMod compiler and the required include files.

## Documentation

- [Command, alias, and ConVar reference (Spanish)](docs/Hybrid_CamHeight_Comandos_y_ConVars_1.0-es.txt)
- [AlliedModders BBCode description (Spanish)](docs/Hybrid_CamHeight_Descripcion_BBCode_1.0-es.txt)

## Releases

Compiled `.smx` builds should be distributed through GitHub Releases. Each release should identify the plugin version, language, supported client binary profile, required dependencies, and known limitations.

For the initial combined release, attach the two binaries as separate assets and label them clearly:

- `hybrid_camheight_camera_systems_unified_es.smx` — Spanish build (`1.0-es`).
- `hybrid_camheight_camera_systems_unified_en.smx` — English build (`1.0-en`).

Only publish binaries that have been verified against the corresponding source/build. Do not treat the Spanish and English binaries as interchangeable.

## License

This project is released under the **BSD Zero Clause License (0BSD)**. See the [`LICENSE`](LICENSE) file for the complete license text.

The 0BSD license is intentionally unrestricted. Anyone may use, copy, modify, compile, publish, distribute, sell, sublicense, or relicense the project, in source or binary form, for any purpose, with or without charge. There is **no requirement to ask for permission, provide attribution, preserve the original author notice, publish modifications, or use the same license for redistributed or derivative versions**.

You may create a modified version or fork, give it a different name, and distribute it under your own project identity and terms. You are not required to retain the original project's name or author credit.

The software is provided "AS IS", without warranties or guarantees, and the license disclaims liability as stated in `LICENSE`. This license applies to the original Hybrid CamHeight project files in this repository; separately licensed third-party software, extensions, include files, game assets, and other external components remain subject to their respective terms.

SPDX identifier: `0BSD`.

## Support the Project

If you find Hybrid CamHeight useful and would like to support me, you can optionally make a donation through Binance Pay.

Donations are entirely voluntary and are not required to download, use, modify, or redistribute this project. Thank you :^)

![Binance Pay Donation QR Code](docs/images/donation.png)
