These instructions will give a quick overview of getting started with TF2BD. There is also a (out of date, but useable) video by CrazyGunman#6724 [here][install-video].

## Installation

### "One-Click" Installation (recommended)

If you are on Windows 10 1809 or newer, just click this link: [Install][msix-install-link]

### Manual/Portable Install

1. Download and install the [Microsoft Visual C++ Redistributable for Visual Studio 2015, 2017 and 2019][mscr-link]
2. Download the [latest release][latest-64]
3. Extract the zip in any location inside of your user folder (e.g. Downloads, Documents)

### Advanced Installation

If you would like more information about installation or the above options are not quite what you need, visit the more detailed and technical [installation wiki][installation-wiki]

## General Usage

### How to run the tool
If you are using the installed version simply launch the app from the shortcut found in your start menu.

If you are using the portable version double click `tf2_bot_detector.exe` in the folder you downloaded from the installation section.

### First run
When you first run the tool it will ask if you would like to allow internet connectivity and which update channel you would like. These can be changed later in the settings menu. The recommended options are automatically selected and you may just click next.

![first-launch]

It is **strongly** recommended to set up your Steam Web API key. More information can be found [here][api-wiki].

> Note: If TF2BD is unable to find your Steam folder, your TF2's tf folder, or your Steam ID, it will ask you for it before anything else

### Using the tool

You can right click any entry in the TF2BD scoreboard to mark or unmark them. If they are on your team, you can also vote kick them from here without having to mark them.

![right-click]

If you have set up your Steam Web API (instructions [here][api-wiki]) you can hover over entries in the TF2BD you will be presented with a window showing Steam Community information about that account.

![hover]

You can quickly pause all functionality (chat warnings, vote-kicks, auto-marks, etc) by checking the "Pause" box.

![pause-box]

There are several of these check boxes, hover over them for more information.
![chat-warning]

### How to update

With default settings TF2BD can self update. When the tool opens it will check for updates, if there is an update in your release channel you will be prompted to either update or continue without updating.

![update-image]

This behavior is disabled on first run to prevent the tool from connecting to the internet before the user allows it to.

>Note: Player lists and rule sets are updated separately from the tool itself. As long as internet connectivity is allowed those lists will be updated

<!-- MARKDOWN LINKS & IMAGES -->
[mscr-link]: https://aka.ms/vs/16/release/vc_redist.x64.exe
[mscr86-link]: https://aka.ms/vs/16/release/vc_redist.x86.exe
[msix-install-link]: https://tf2bd-util.pazer.us/Redirect/AppInstaller?source=https://tf2bd-util.pazer.us/AppInstaller/Public.msixbundle
[install-video]: https://www.youtube.com/watch?v=MbFDUmsUakQ
[api-wiki]: https://github.com/PazerOP/tf2_bot_detector/wiki/Integrations:-Steam-API
[installation-wiki]: https://github.com/PazerOP/tf2_bot_detector/wiki/Installation
[latest-64]: https://pazerop.github.io/tf2_bot_detector/releases_redirect/?cpu=x64
[right-click]: https://i.imgur.com/dOFnkNL.png
[hover]: https://user-images.githubusercontent.com/6569500/90000207-b8878f00-dc44-11ea-938a-8f802630703d.png
[pause-box]: https://i.imgur.com/oxTCNH2.png
[chat-warning]: https://i.imgur.com/5AJvZJG.png
[first-launch]: https://i.imgur.com/oic9NbS.png
[update-image]: https://i.imgur.com/q95NMVy.png