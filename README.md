
# Elin.InventoryPresets

An Elin mod for saving, restoring, and automatically applying inventory settings.

## Development Status

Work in progress.

## Planned Features

- Save container settings as presets.
- Apply saved presets to containers.
- Share presets across save files.
- Automatically apply presets when starting a new game.
- Integrate preset management into the existing container settings menu.

## Development

### Requirements

- Elin
- .NET SDK 10.0 or later

### Environment

If Elin is installed in a custom location, set the
`ElinGamePath` environment variable to the root directory
of the Elin installation.

### Build

```powershell
dotnet build
```

Build artifacts and the contents of `package/` are copied to:

```text
ElinGamePath/Package/Mod_InventoryPresets/
```

## Credits

This project was initialized using
[ElinPluginTemplate](https://github.com/gottyduke/Elin.Plugins/tree/master/PluginTemplate)
by DK, licensed under the MIT License.

## License

MIT License. See [LICENSE](LICENSE) for details.
