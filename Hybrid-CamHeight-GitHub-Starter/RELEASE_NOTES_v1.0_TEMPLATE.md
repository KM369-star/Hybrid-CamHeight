# Hybrid CamHeight & Unified Camera Systems v1.0

Initial public release for Left 4 Dead 2.

## Downloads

- `hybrid_camheight_camera_systems_unified_es.smx` — Spanish build (`1.0-es`).
- `hybrid_camheight_camera_systems_unified_en.smx` — English build (`1.0-en`).

## Included source

Both SourcePawn language versions are available in the repository under `scripting/`.

## Requirements

- SourceMod
- DHooks
- SDKTools and SDKHooks functionality
- Optional integrations: Left4DHooks and Animation's Little Library for selected advanced features

## Compatibility and limitations

- Left 4 Dead 2 only.
- Several client-rendering and camera features are restricted to the listen-server host.
- Client-side rendering hooks validate a specific Windows PE32/x86 `client.dll` profile.
- CamHeight's primary height adjustment applies to CamType 0; other camera modes use separate transforms.
- Bone-follow behavior depends on the model, skeleton, and animation.
- CamType 2 currently hides the weapon HUD and crosshair.
- Interaction and correction modules do not cover every map entity, weapon, projectile, particle, or spawn path.

See `README.md` and `docs/` for further details. Verify the exact supported client.dll build and tested runtime configuration before publication.

## License

This project is released under the BSD Zero Clause License (0BSD). It permits use, modification, and redistribution without attribution or a requirement to preserve the original author notice. See `LICENSE` in the repository.
