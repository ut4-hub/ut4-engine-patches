# UT4 → UE5.8 engine-side patches

Local engine-source modifications the UT4 (UE5.8) port needs, extracted from the Mac
build tree because they live in the **engine** tree (`EpicGames/UnrealEngine`), which
can't receive our pushes. Apply on top of the matching UE5.8 engine checkout.

- **Engine base commit:** `35e087fadeec298982e9018241f1c3d3dfb49c1e`
- **Apply:** `cd <UnrealEngine> && git apply /path/to/ut4-ue58-engine.patch`

## What each patch does
- `ApplicationCore/Private/Apple/AppleMouseController.cpp`, `Mac/MacApplication.cpp`,
  `Mac/MacPlatformApplicationMisc.cpp` — macOS mouse-capture / input fixes for the client.
- `Core/Private/HAL/LLM/LLM.cpp` — low-level memory tracking adjustment.
- `CoreUObject/Private/UObject/LazyObjectPtr.cpp` — async-load safety.
- `Engine/Private/GameViewportClient.cpp` — viewport/input handling.

Generated 2026-08-08. Game-side code lives in `itpick/UnrealTournament`;
map tooling in `itpick/ut4-map-converter`.
