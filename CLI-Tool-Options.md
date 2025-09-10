## List options

You can get full list of CLI options with brief description for each option

This is for `build` command

```ps
dart run inno_bundle:build --help
```

This is for `id` command

```ps
dart run inno_bundle:id --help
```

## Examples

This build is `Release` mode:

```ps
dart run inno_bundle:build # version 0.10.0 or above

# or

dart run inno_bundle:build --release # versions before 0.10.0
```

This is `Release` mode and will skip building the app if it exists:

```ps
dart run inno_bundle:build --no-app
```

This will build app in `Release` mode and skip building the installer, useful if you want to generate
`.iss` script only:

```ps
dart run inno_bundle:build --no-installer --release
```

`.iss` script is generated inside same folder as the installer, mostly `build\windows\x64\installer\Release`.

