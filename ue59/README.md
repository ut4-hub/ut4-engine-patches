# UT4 engine patches — UE 5.9.0

`ut4-ue59-engine.patch` = our engine changes on top of Epic's `5.9.0-release` tag (11 files),
produced by the UE 5.9 port on picknode-03 (2026-12-23). Apply with:

```bash
git apply -3 ut4-ue59-engine.patch        # in a 5.9.0-release checkout
```

| File | Why |
|---|---|
| `Engine/Build/Build.version` | Changelist/CompatibleChangelist **59000000** = UT network version for 5.9 (5.8 builds use 55116800, so 5.8 and 5.9 never claim compatibility) |
| `Engine/Config/BaseEngine.ini` | engine config defaults for UT |
| `EnhancedInputSubsystems.cpp` | input fix (incl. shutdown guard) |
| `GPULightmass/LightmapRenderer.cpp`, `SwarmInterfaceLocal.cpp`, `UnrealLightmass.cpp` | headless Lightmass/Swarm on Linux (map rebakes) |
| `Mac/MacApplication.cpp`, `Mac/MacPlatformApplicationMisc.cpp` | macOS FPS mouse-look (legacy AppKit delta path); case-sensitive-volume check warns instead of quitting |
| `LLM.cpp` | startup memory-tracker crash guard |
| `LazyObjectPtr.cpp` | tolerate default lazy-object GUIDs in old cooked content |
| `VulkanSwapChain.cpp` | Linux Vulkan presentation fix |

Dropped vs 5.8.4: `GameViewportClient.cpp` (empty debug block) and `AppleMouseController.cpp` (log line only).
Game-side 5.9 changes live in `ut4-hub/UnrealTournament` branch **`ue5.9-port`**.
