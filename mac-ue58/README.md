# mac-ue58 -- Mac engine fixes recovered from UE58.sparseimage (2026-12-23)

Base: UE 5.8.0 release (7deeb413d). Patches are CRLF-insensitive diffs.

## mac-ue58-dirty.patch (uncommitted edits in the image's worktree)
- Engine/Source/Runtime/ApplicationCore/Private/Mac/MacApplication.cpp
  Default Slate.MacUseNewMouseControllerMovement to false; GCMouse handler never fires under CoreGraphics capture, so mouse look was dead. Uses legacy NSEvent delta path.
- Engine/Source/Runtime/ApplicationCore/Private/Mac/MacPlatformApplicationMisc.cpp
  Case-sensitive-volume check in PreInit becomes a stderr warning instead of a modal NSAlert + exit(1) (modal alert hangs headless cook/commandlets).
- Engine/Source/Runtime/Core/Private/HAL/LLM/LLM.cpp
  Do not Clear() LLM bootstrap trackers in ProcessCommandLineInner; fixes intermittent startup SIGSEGV on Mac when the main thread is inside an FLLMScope.
- Engine/Source/Runtime/CoreUObject/Private/UObject/LazyObjectPtr.cpp
  PossiblySerializeObjectGuid: resolve a default lazy-object GUID to null instead of check()-asserting (cross-platform cooked legacy content).
- Engine/Source/Runtime/Engine/Private/GameViewportClient.cpp
  Adds an empty mouse-axis debug block in InputAxis (no functional effect).
- Engine/Build/Build.version
  Local stamp (Changelist 55116800, IsPromotedBuild=1, BranchName ++UE5+Release-5.8). Included in the wip branch only; not in the patch intent.

## mac-ue58-enhancedinput-exit-crash.patch (commit 35e087fad)
- Engine/Plugins/EnhancedInput/.../EnhancedInputSubsystems.cpp
  Guard GetPlayerInput during engine shutdown (exit crash).
