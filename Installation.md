### Windows 10 Installer
* [Install TF2 Bot Detector][latest-public-appinstaller]
* [Install TF2 Bot Detector (Preview Build)][latest-preview-appinstaller]
* [Install TF2 Bot Detector (Nightly Build)][latest-nightly-appinstaller]

If you do not have access to the Microsoft Store, you can install TF2 Bot Detector by running these PowerShell commands:
#### x64
```ps
Add-AppxPackage -Path "https://tf2bd-util.pazer.us/AppInstaller/Nightly.msixbundle" `
                -ForceApplicationShutdown `
                -DependencyPath "https://tf2bd-util.pazer.us/AppInstaller/latest/vcredist.x64.msix"
```
#### x86
```ps
Add-AppxPackage -Path "https://tf2bd-util.pazer.us/AppInstaller/Nightly.msixbundle" `
                -ForceApplicationShutdown `
                -DependencyPath "https://tf2bd-util.pazer.us/AppInstaller/latest/vcredist.x86.msix"
```

[latest-public-appinstaller]: https://tf2bd-util.pazer.us/Redirect/AppInstaller?source=https://tf2bd-util.pazer.us/AppInstaller/Public.msixbundle
[latest-preview-appinstaller]: https://tf2bd-util.pazer.us/Redirect/AppInstaller?source=https://tf2bd-util.pazer.us/AppInstaller/Preview.msixbundle
[latest-nightly-appinstaller]: https://tf2bd-util.pazer.us/Redirect/AppInstaller?source=https://tf2bd-util.pazer.us/AppInstaller/Nightly.msixbundle