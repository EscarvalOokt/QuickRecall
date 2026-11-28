# Quick Recall development guide

## Prerequisites

- A .NET SDK with a C# 12 or later compiler, such as .NET SDK 8, and the .NET Framework 4.8 development tools for building the `net48` solution on Windows.
- A local installation of [Terraria and TerrariaModder Core](../README.md#requirements). The project references `Terraria.exe`, `TerrariaModder.Core.dll`, and the `0Harmony.dll` distributed with Core.
- The game's `Microsoft.Xna.Framework.Content.Pipeline.dll` and the XNA 4.0 `Microsoft.Xna.Framework.Game.dll` assembly.

## Local configuration

Copy [QuickRecall.Local.props.example](QuickRecall.Local.props.example) to `src/QuickRecall.Local.props` and set the paths for your installation. Git ignores the local file.

| Property | Purpose |
| --- | --- |
| `TerrariaDirectory` | Path to the folder containing `Terraria.exe`, `Microsoft.Xna.Framework.Content.Pipeline.dll`, and `TerrariaModder`. |
| `CoreDllPath` | Path to `TerrariaModder.Core.dll`. Defaults to `TerrariaModder/core/TerrariaModder.Core.dll` under `TerrariaDirectory`. |
| `HarmonyDllPath` | Optional override for `0Harmony.dll`. Defaults to `deps/0Harmony.dll` relative to the directory containing the Core DLL. |
| `XnaFrameworkGameDll` | Path to `Microsoft.Xna.Framework.Game.dll` for compiling against Terraria. |
| `DeployToGame` | Set to `true` to copy the mod into the game after a successful build. Defaults to `false`. |
| `TerrariaModDirectory` | Deployment destination. Defaults to `TerrariaModder/mods/quick-recall` under `TerrariaDirectory`. |

## Build

From the repository root, build the solution in Release configuration with deployment disabled.

```powershell
dotnet build src/QuickRecall.sln -c Release -p:DeployToGame=false
```

The solution builds the mod and the test project. The production output is `src/bin/Release/QuickRecall.dll`. Use `-c Debug` for a Debug build.

To deploy to your local game, close Terraria and run the same command with `-p:DeployToGame=true`. After a successful build, the project copies `QuickRecall.dll` and `mod/manifest.json` to `TerrariaModDirectory`.

## Tests

From the repository root, run the NUnit test project.

```powershell
dotnet test tests/QuickRecall.Tests/QuickRecall.Tests.csproj -c Release
```

This command builds only the test project and runs a single smoke test for NUnit discovery and execution. The project is independent of the mod and runs without a game installation or local properties file.

The [testing policy](testing.md) describes what the NUnit suite covers and what to check in game.