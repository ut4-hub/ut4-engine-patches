# UE 5.8.4 engine patches

Engine-side changes for the UT4 port on top of Epic's `5.8.4-release` tag. The full branch is `ue5.8.4-port` in `ut4-hub/UnrealEngine` (commit bc3a403).

- `ut4-ue584-engine.patch` - `git diff 5.8.4-release ue5.8.4-port`: the complete set (13 files: Build.version, BaseEngine.ini, EnhancedInput, GPULightmass, Swarm/Lightmass, Mac mouse/application input, LazyObjectPtr, Vulkan swapchain, and others).
- `linux-tree.patch` - the Linux-tree subset: BaseEngine.ini, EnhancedInput, GPULightmass, Swarm interface and UnrealLightmass fixes (9 files).
- `ut4-engine-patches-repo.patch` - the earlier engine patch set (6 files): Mac mouse/application fixes, LLM.cpp, LazyObjectPtr, GameViewportClient.

Apply with `git apply <patch>` in an engine checkout of the matching base.
