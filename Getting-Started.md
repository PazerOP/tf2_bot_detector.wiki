These instructions will give a quick overview of getting started with TF2BD.

### Prerequisites

>A note about 64 bit vs 32 bit: If your computer was made after 2011 it is 64 bit and you should use the 64 bit version.

This program requires [Microsoft Visual C++ Redistributable for Visual Studio 2015, 2017 and 2019][mscr-link] ([32bit version available here][mscr86-link])

### Installation

1. Go to the [releases page][releases-link]
2. Download the zip
   ![zip image][zip-image]
3. Extract the zip in any location outside of your tf directory

#### Video

<!-- ffmpeg -i install.mp4 -vf "fps=10,scale=-1:400:flags=lanczos,drawtext=text='Click for higher quality':fontcolor=white:fontsize=24:box=1:boxcolor=black@0.5:font=Arial:boxborderw=5: x=(w-text_w)/2: y=(h-text_h)*(6/7)" -c:v pam -f image2pipe - | magick convert -delay 10 -loop 0 -monitor -layers optimize - install_400_text.gif -->

[![video](https://user-images.githubusercontent.com/6569500/88974655-d8df4300-d26d-11ea-8258-d4527a327b9f.gif)](https://www.youtube.com/watch?v=MbFDUmsUakQ "How to install TF2 Bot Detector")

### How to use

1. Run tf2_bot_detector.exe before TF2
2. On first run it will ask you if you would like to allow internet connectivity and if you would like to be notified of future updates. Both are highly recommended

>Note: The tool should automatically determine your steamID and tf2 directory. If for whatever reason they are not detected correctly you can override the generated values in the settings menu

### How to update

Currently the program does not self update. You can update the program by extracting the new zip over the existing folder. You could also delete the old version and follow the installation instructions again.

### Help! The tool wont open!

Make sure you have [Microsoft Visual C++ Redistributable for Visual Studio 2015, 2017 and 2019][mscr-link] installed. If you just installed it make to to restart your computer after to finish the installation. For further assistance either open an [issue][issues-link] on github or join our [discord][discord-link] for faster, community based support.

<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->
[releases-link]: https://github.com/PazerOP/tf2_bot_detector/releases
[issues-link]: https://github.com/PazerOP/tf2_bot_detector/issues
[discord-link]: https://discord.gg/W8ZSh3Z
[zip-image]: https://i.imgur.com/ZeCuUul.png
[mscr-link]: https://aka.ms/vs/16/release/vc_redist.x64.exe
[mscr86-link]: https://aka.ms/vs/16/release/vc_redist.x86.exe
[releases-link]: https://github.com/PazerOP/tf2_bot_detector/releases