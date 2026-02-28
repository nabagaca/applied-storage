# Applied Storage

Standalone repository for the `StorageHub` TerrariaModder mod.

## Build

```powershell
dotnet build src/StorageHub/StorageHub.csproj -c Release
```

The project is configured to deploy directly into:

`C:\Program Files (x86)\Steam\steamapps\common\Terraria\TerrariaModder`

Override the default paths with MSBuild properties if needed:

```powershell
dotnet build src/StorageHub/StorageHub.csproj -c Release `
  /p:TerrariaInstallDir="D:\Games\Terraria" `
  /p:TerrariaModderDeployRoot="D:\Games\Terraria\TerrariaModder"
```

## Requirements

- upstream `TerrariaModder.Core` installed under `TerrariaModder/core/`
- `tile-runtime` installed under `TerrariaModder/mods/tile-runtime/`

## Notes

- this repo keeps the same deploy flow as the monorepo project
- `manifest.json` and `assets/` are copied into the deployed mod folder automatically
