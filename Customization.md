Certain aspects of TF2BD can be customized either in the tool or by editing the configuration files. All config files are JSON and have schemas (allows autocomplete/validation). I personally recommend [Visual Studio Code](https://code.visualstudio.com/) for editing JSON.

## Third-party Player Lists and Rules

**Third party player lists may have false positives. Since I do not maintain the lists, I cannot personally vouch for them. However, in my experience they are generally accurate.**

In addition to the local `playerlist.json` and the official `playerlist.official.json`, some users maintain their own playerlists. These lists will automatically update every time the tool is started (assuming you have "Allow Internet Connectivity" enabled in the settings). You can "install" these lists by saving them under `cfg/playerlist.<somename>.json`. This folder can be opened by going to File → Open Config Folder


* [wgetJane's biglist](https://gist.githubusercontent.com/wgetJane/0bc01bd46d7695362253c5a2fa49f2e9/raw/playerlist.biglist.json) - List of bot accounts maintained by wget#0242 on discord.
* [Moeb rules](https://raw.githubusercontent.com/moebkun/lists/main/rules.beta.json) - Rule set maintained by moeb#9250 on discord.
* [Milenko's cathook list](https://raw.githubusercontent.com/incontestableness/milenko/master/playerlist.milenko-list.json) - List of players who have broadcasted their usage of cathook to the rest of the server.
* [TF2BD "Trusted" list](https://tf2bdd.pazer.us/v1/steamids) - List of cheaters contributed to by those with the "Trusted" role in the TF2 Bot Detector discord.

## Local settings
Settings such as your SteamID and tf directory are stored in `cfg/settings.json`. Most of these settings can be configured from within the tool by opening "Settings" from the top left.

![image](https://user-images.githubusercontent.com/6569500/83920663-91d34680-a731-11ea-8964-1348406c29e8.png)

Scoreboard colors can be modified by clicking on the squares above the scoreboard.

![image](https://user-images.githubusercontent.com/6569500/83920577-63556b80-a731-11ea-8c27-5b0e5023052b.png)

## Marked Players List

Inside the tool, you can right click on players on the scoreboard to manually (un)mark them with the various tags.

The list of cheaters is stored in `cfg/playerlist.json`. The tool also loads any files matching the wildcard `cfg/playerlist.*.json`. The official list of cheaters (aka the list maintained by me) is stored in `cfg/playerlist.official.json`. It is recommended that you do not modify the offcial list, since your changes will be overwritten when you next start the tool.

## Auto detection rules

Most cheater bots are extremely low-effort and can be easily automatically detected. The rules for detection are in `cfg/rules.json`. Like `cfg/playerlist.json`, rules are also loaded from all files matching the wildcard `cfg/rules.*.json`. It is also not recommended to modify the official list in `rules.official.json` since your changes will be overwritten when you next start the tool.