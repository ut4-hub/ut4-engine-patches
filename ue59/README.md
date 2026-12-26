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

## Server-only addition: `ut4-ue59-soundwave-server.patch` (2 files, apply after the main patch)

| File | Why |
|---|---|
| `Engine/Private/SoundWave.cpp` | `USoundWave::Serialize`: the reader of cooked data now follows how the asset was cooked. Before, a dedicated server always assumed the non-streaming layout (`!IsRunningDedicatedServer()` gated `bSupportsStreaming`), but our published map paks are cooked by the client target, whose sound waves carry the streaming layout (`CompressedDataGuid`, then streamed platform data). A server loading those read the GUID as the number of formats and crashed (14 of 53 published FR maps). Nothing in the data names the layout, but its first int32 does: `NumFormats` (inline layout, 0 or 1) versus the first int32 of a valid `CompressedDataGuid`. Only a dedicated server loading cooked data peeks, so client reading and existing server-cooked data (inline, 0 formats) are unchanged. |
| `Engine/Private/AudioDerivedData.cpp` | `USoundWave::SerializeCookedPlatformData`: the `check(!IsServerOnly())` is relaxed for loading, so a server can read (and keep, never save) streaming-layout data. |

Known limit: a streaming-layout asset whose `CompressedDataGuid` starts with 0 or 1 (probability about 2e-9 per asset, and a valid GUID is never all zero) would be read as inline. Built into the server image as one binary; no new cook needed.
