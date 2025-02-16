You can configure the `inno_bundle` section within your `pubspec.yaml` file to customize the output installer. Here's an example:

```yaml
inno_bundle:
  id: f887d5f0-4690-1e07-8efc-d16ea7711bfb # <-- Put your app id here
  publisher: Your Name # Optional, but recommended.
  name: Demo App # Also optional, but recommended.
  # ... more fields
```

## All Configuration Options

By default, it requires only a valid `id`, all other fields are optional, keeping the configuration minimal.

#### `id: String` `(Required)`

A valid GUID that serves as an AppId. You **MUST NOT** change `id` after your app has been deployed to users. Doing so would cause the user's machine to treat an app update as an entirely different application, potentially resulting in two separate versions being installed. 
___

#### `name: String`

The display name of your application. If not specified, it defaults to the camel-cased `name` from `pubspec.yaml`. It can also contain spaces (e.g., Enterprise Finance Suite).
___

#### `description: String`

An overview of your application, used by installer to provide users with information about the purpose and features of your app. Defaults to `description` from `pubspec.yaml`.
___

#### `version: String`

Version number is used to track updates and manage application releases. It follows the format major.minor.patch (e.g., 1.0.0). Defaults to `version` from `pubspec.yaml`.

You can also override this through CLI `build` command as follows:
```ps
dart run inno_bundle:build --app-version "x.y.z"
```
___

#### `publisher: String`

The name of the publisher or organization responsible for the application. Defaults to `maintainer` from `pubspec.yaml`. Otherwise, an empty string.
___

#### `url: String`

A URL associated with your application, typically pointing to the application's website or homepage. Defaults to `homepage` from `pubspec.yaml`. Otherwise, an empty string.
___

#### `support_url: String`

The URL where users can find support or help for the application. Defaults to `url`.
___

#### `updates_url: String`

The URL where users can check for updates or download the latest version of the application. Defaults to `url`.
___

#### `installer_icon: String`

A path relative to the project that points to an `.ico` file, the icon size should at least be `256x256` or higher. Defaults to [installer icon](https://raw.githubusercontent.com/hahouari/inno_bundle/dev/example/demo_app/assets/images/installer.ico) provided with the demo.
___

#### `languages: String`

Specify all display languages that the installer should support. Defaults to all available languages.

All supported languages by Inno Setup are:

arabic, armenian, brazilianportuguese, bulgarian, catalan, corsican, czech, danish, dutch, english, finnish, french, german, hebrew, hungarian, icelandic, italian, japanese, norwegian, polish, portuguese, russian, slovak, slovenian, spanish, swedish, tamil, turkish, ukrainian.
___

#### `admin: Boolean | 'auto'`

Defaults to `true`.
  - `true`: **Requires** elevated privileges during installation. If granted the app will install globally on the end user machine, specifically on `C:\Program Files`, if not then the installer will abort and exit.
  - `false`: **Does not require** elevated privileges during installation. App will install into user-specific folder, specifically on `C:\Users\%USERNAME%\AppData\Local\Programs`.
  - `auto`: Installer **asks** user to select an install mode, whether to install for all machine users or only for the logged in user, the prompt looks as follow:
  <img width="400px" src="https://github.com/user-attachments/assets/5b09d0db-fcbd-4d71-819b-f881c5f71d52" alt="admin-auto-example" />

___

#### `license_file: String`

A path relative to the project that points to a license file in `.txt` or `.rtf` (rich text) format, it will be displayed before the user selects the destination directory for the program.

If not provided, `inno_bundle` will look up for `LICENSE` file in your project root folder. Otherwise, no license is included in the installer.

___

#### `sign_tool: String | SignTool`

Digital Signing is an advanced topic so it has a [dedicated Wiki page](https://github.com/hahouari/inno_bundle/wiki/Digital-Signing-Documentation), with in-depth explanation and examples.

___

#### `arch: 'x64' | 'x64_compatible'`

Defaults to `x64_compatible`.

Specifies the target architecture for the installer:
- `x64_compatible`: matches x86 64bit machines, but it is able to run on other architectures as well with emulation such as the new Windows Arm Devices.
- `x64`: **strictly** matches x86 64bit machines and does not work on x64 emulation.

## Examples

```yaml
inno_bundle:
  id: f887d5f0-4690-1e07-8efc-d16ea7711bfb
  publisher: Jane Doe
  installer_icon: assets/images/installer.ico
  languages:
    - english
    - french
    - german
  admin: false
```

```yaml
inno_bundle:
  id: f887d5f0-4690-1e07-8efc-d16ea7711bfb
  name: Google Flutter Framework
  description: Flutter makes it easy and fast to build beautiful apps for mobile and beyond.
  publisher: Google LLC
  url: https://github.com/flutter/flutter
  support_url: https://github.com/flutter/flutter/wiki
  updates_url: https://github.com/flutter/flutter/releases
```

