## List options

You can get full list of CLI options with brief description for each option

This is for `build` (default) command:

```powershell
dart run inno_bundle --help
```

This is for `id` command

```powershell
dart run inno_bundle:id --help
```

## Examples

This build is `Release` mode:

```powershell
dart run inno_bundle # version 0.10.0 or above

# or

dart run inno_bundle --release # versions before 0.10.0
```

This is `Release` mode and will skip building the app if it exists:

```powershell
dart run inno_bundle --no-app
```

This will build app in `Release` mode and skip building the installer, useful if you want to generate
`.iss` script only:

```powershell
dart run inno_bundle --no-installer --release
```

`.iss` script is generated inside same folder as the installer, mostly `build\windows\x64\installer\Release`.

