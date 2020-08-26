TODO

<!--If you are running Windows 10 1809 or newer, all you need to install TF2 Bot Detector is click this link: Install TF2 Bot Detector-->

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