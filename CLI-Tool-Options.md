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

This will skip building the app if it exists:

```ps
dart run inno_bundle:build --no-app
```

This will skip building the installer, useful if you want to generate
`.iss` script only:

```ps
dart run inno_bundle:build --no-installer
```

`.iss` script is generated inside same folder for within same directory as the installer.

This build is `release` mode:

```ps
dart run inno_bundle:build --release
```
