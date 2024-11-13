## Sign Tool Configuration

#### `sign_tool: String | SignTool`

Allows you to digitally sign your installer and uninstaller. It can be defined either as a simple string referencing a predefined signing tool or as a `SignTool` object for more detailed configuration.

```yaml
# SignTool type
sign_tool:
  name: String
  command: String
  params: String
  retryCount: int
  retryDelay: int
```

### SignTool Type Details:

- **`name`**: The name of the signing tool. Defaults to `InnoBundleTool`.
- **`command`**: The command used to invoke the signing tool. Defaults to an empty string.
- **`params`**: Additional parameters passed to the signing tool. Defaults to an empty string.
- **`retryCount`**: The number of times to retry signing if it fails. Defaults to `2`.
- **`retryDelay`**: The delay between retries, in milliseconds. Defaults to `500`.

### CLI Overrides

You can override Sign Tool attributes via the CLI `build` command with these parameters:

- `--sign-tool-name`
- `--sign-tool-command`
- `--sign-tool-params`

### Special Sequences in Sign Tool Parameters and Commands:

- **`$f`**: Replaced by the quoted file name of the file to be signed **`(required)`**.
- **`$p`**: Replaced by the Sign Tool parameters.
- **`$q`**: Replaced by a quote, useful for defining a Sign Tool that contains quotes in its command line.
- **`$$`**: Replaced by a single `$` character.

These special sequences help customize the signing process, ensuring flexibility and precision when digitally signing the installer and uninstaller.

## Preview

### ❌ Installer without Digital Signing

<img width="420px" alt="Installer without digital signing" src="https://github.com/user-attachments/assets/ec91addf-c5ff-40b1-be70-74962ae70ae3">

### ✅ Installer with Digital Signing

<img width="420px" alt="Installer with digital signing" src="https://github.com/user-attachments/assets/d888bd17-9e07-4ca6-9067-5fa1d5f0936c">

### Differences

|                   | Signed ✅                      | Not Signed ❌         |
| ----------------- | ------------------------------ | --------------------- |
| Header Background | Cyan Blue 🟦                     | Yellow 🟨               |
| Header Text       | Trustworthy ✅                 | Non Trustworthy ❌    |
| Title name        | \<App Name> Setup      | \<installer-filename>.exe     |
| Title Icon        | Yes ✅                         | No ❌                 |
| Publisher         | Verified Publisher: \<Name> ✅ | Publisher: Unknown ❌ |

## Examples

### Predefined Sign Tool

Name a predefined sign tool. The sign tool can be added in Inno Setup IDE on the menubar: `Tools > Configure Sign Tools...`.

```yaml
inno_bundle:
  sign_tool: MySignTool
```

This is equivalent to:

```yaml
inno_bundle:
  sign_tool:
    name: MySignTool
```

### Custom Sign Command

If you have a specific sign command:

```yaml
inno_bundle:
  sign_tool:
    name: MySignTool # Optional if a command is provided.
    command: $p
    params: signtool.exe sign /tr http://timestamp.digicert.com /td sha256 /fd sha256 /a $p $f
```

### Handling Sensitive Data

Some signing commands contain sensitive or user-specific data like file paths:

```yaml
inno_bundle:
  sign_tool:
    command: $p
    params: signtool.exe sign /fd sha256 /f $qC:/certs/innoBundleExampleSPC.pfx$q /p $qpass1234$q /t http://timestamp.digicert.com /v $f # ❌ Bad config
```

The code above is a bad practice, as it exposes the certificate password `pass1234` and uses a user-specific folder to point to the certificate file `C:/certs/innoBundleExampleSPC.pfx`.

Instead, you should have more flexibility, removing the `params` field:

```yaml
inno_bundle:
  sign_tool:
    command: $p
    # params removed ✅ No sensitive or user-specific data here
```

Then, update your build command and add the `--sign-tool-params` parameter:

```sh
dart run inno_bundle:build --sign-tool-params "signtool.exe sign /fd sha256 /f $qC:/certs/innoBundleExampleSPC.pfx$q /p $qpass1234$q /t http://timestamp.digicert.com /v $f"
```

## Self-Signed Certificates

Self-signed certificates can be used not only for testing but also for internal company applications.

### Steps:

1. Follow [this guide](https://archi-lab.net/creating-a-self-signed-code-signing-certificate/) to create a self-signed certificate if you do not already have one.
2. Place the generated `<certificate>.pfx` file in an easy-to-access folder, such as `C:\certs\`. Create the folder if it doesn't exist.
3. Add `signtool.exe` to the `PATH` in your User environment variables. `signtool.exe` can usually be found in `C:\Program Files (x86)\Windows Kits\`, often in a directory like `C:\Program Files (x86)\Windows Kits\10\App Certification Kit\signtool.exe`.
4. Set the `sign_tool` attribute within your `pubspec.yaml`:

```yaml
inno_bundle:
  sign_tool:
    command: $p
```

5. Take this command and update its values to fit your needs:

```sh
dart run inno_bundle:build --sign-tool-params "signtool.exe sign /fd sha256 /f $qC:/certs/innoBundleExampleSPC.pfx$q /p $qpass1234$q /t http://timestamp.digicert.com /v $f"
```

- Update the value `$qC:/certs/innoBundleExampleSPC.pfx$q` with the path of your `.pfx` file, keep `$q...$q` as it serves as quotes in Inno Setup.
- Update the value `$qpass1234$q` with your certificate password.
