**"A picture is worth a thousand words,"** as they say, and this error popup is all too common with Flutter apps:

![image](https://github.com/hahouari/inno_bundle/assets/39862612/a9d258a4-074c-47fc-973e-e307f3af7a9b)

Fortunately, with `inno_bundle`, the DLL files `msvcp140.dll`, `vcruntime140.dll`, and `vcruntime140_1.dll` are bundled (by default) with the app during installer creation if they are detected on your machine. This ensures that end-users won't face missing DLL file errors when running the app after installation. For more details, check out this [Stack Overflow issue](https://stackoverflow.com/questions/74329543/how-to-find-the-vcruntime140-dll-in-flutter-build-windows).

Without `inno_bundle`, users would need to install the [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#latest-microsoft-visual-c-redistributable-version) to resolve the issue, or developers would have to manually include the necessary DLL files with their app executable.

If you need to add more DLL files, check out the [DLLs section in wiki](https://github.com/hahouari/inno_bundle/wiki/Configuration-Options#dlls-liststring--dllentry).
