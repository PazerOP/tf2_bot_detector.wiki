These instructions will give a quick overview of getting started with TF2BD. There is also a (very slightly out of date, but still useable) video by CrazyGunman#6724 [here][install-video].

### Installation

#### "One-Click" Installation

If you are using Windows 10 1809 or newer, just click this link: [Install][msix-install-link]

#### Manual/Portable Install

1. Download and install the [Microsoft Visual C++ Redistributable for Visual Studio 2015, 2017 and 2019][mscr-link]
2. Download the [latest release][latest-64] ([32bit version][latest-86])
3. Extract the zip in any location inside of your user folder (e.g. Downloads, Documents)

#### Advanced Installation

If you would like more information about installation or the above options are not quite what you need, visit the more detailed and technical [installation wiki][installation-wiki]

### How to use

1. Run tf2_bot_detector.exe before TF2
2. On first run it will ask you if you would like to allow internet connectivity and if you would like to be notified of future updates. Both are highly recommended
3. It is strongly recommended to set up your Steam Web API key. More information can be found [here][api-wiki]

>Note: The tool should automatically determine your steamID and tf2 directory. If for whatever reason they are not detected correctly you can override the generated values in the settings menu

### How to update

The installed version can self update, however you can also just click the install link again to manually update if something goes wrong.

Currently the portable version does not self update. You can update the program by extracting the new zip over the existing folder. You could also delete the old version and follow the installation instructions again.

>Note: Player lists and rule sets are updated separately from the tool itself. As long as internet connectivity is allowed those lists will be updated

<!-- MARKDOWN LINKS & IMAGES -->
[mscr-link]: https://aka.ms/vs/16/release/vc_redist.x64.exe
[mscr86-link]: https://aka.ms/vs/16/release/vc_redist.x86.exe
[msix-install-link]: https://tf2bd-util.pazer.us/Redirect/AppInstaller?source=https://tf2bd-util.pazer.us/AppInstaller/Public.msixbundle
[install-video]: https://www.youtube.com/watch?v=MbFDUmsUakQ
[api-wiki]: https://github.com/PazerOP/tf2_bot_detector/wiki/Integrations:-Steam-API
[installation-wiki]: https://github.com/PazerOP/tf2_bot_detector/wiki/Installation