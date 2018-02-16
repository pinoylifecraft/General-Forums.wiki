> ### Table of Contents
1. [Getting Started](#Getting-Started)<br>
&nbsp;1.1 [Register](#Register)<br>
&nbsp;1.2 [Login](#Login)<br>
&nbsp;1.3 [Hub](#Hub)<br>
2. [Factions](#Faction-Commands)<br>
&nbsp;2.1 [Faction Help Command](#Faction-Help-Command)<br>
&nbsp;2.2 [Faction List](#Faction-List)<br>
&nbsp;2.3 [Faction Info](#Faction-Info)<br>
&nbsp;2.4 [Faction Player](#Faction-Player)<br>
&nbsp;2.5 [Faction Join](#Faction-Join)<br>
&nbsp;2.6 [Faction Leave](#Faction-Leave)<br>
&nbsp;2.7 [Faction Home](#Faction-Home)<br>
&nbsp;2.8 [Faction Map](#Faction-Map)<br>
&nbsp;2.9 [Faction Create](#Faction-Create)<br>
&nbsp;2.10 [Faction Name](#Faction-Name)<br>
&nbsp;2.11 [Faction Description](#Faction-Description)<br>
&nbsp;2.12 [Faction MOTD](#Faction-Message-of-the-Day)<br>
&nbsp;2.13 [Faction Sethome](#Faction-Sethome)<br>
&nbsp;2.14 [Faction Unsethome](#Faction-Unsethome)<br>
&nbsp;2.15 [Faction Invite](#Faction-Invite)<br>
&nbsp;2.16 [Faction Kick](#Faction-Kick)<br>
&nbsp;2.17 [Faction Title](#Faction-Title)<br>
&nbsp;2.18 [Faction Rank](#Faction-Rank)<br>

***
# **<a name="Getting-Started"></a>1. Getting Started**
## **`Warning: The commands listed are not meant to replace the official written guides made by the plugin creators or by such similar standing.`**<br>
Required commands for starting and joining in the server.

### <a name="Register"></a>1.1 Register
*Usage:* `/register <password> <confirmpassword>`<br>
*Example:* `/register Sample Sample`

Registers an unregistered/unused player name or account, making it available for use. Be careful and create your password wisely as this command as well as `/login` are sensitive to uppercase letters.

### <a name="Login"></a>1.2 Login
*Usage:* `/login <password>`<br>
*Example:* `/login Sample`

Logins a registered/used player name or account, accessing the account and making it available for use, exclusive to the person that managed to get through the login session.

### <a name="Hub"></a>1.3 Hub
*Usage:* `/hub`

Puts the player in the hub/lobby regardless the multiverse/server position.<br>

# **<a name=Faction-Commands></a>2. Faction Commands**
Commands available in PLC Factions and only exclusive to PLC Factions itself. Some of these commands might help you in factions generally or help you setup your factions easier and faster.

### <a name="Faction-Help-Command"></a>2.1 Faction Help Command
*Usage:* `/f ? <page>`, `/f h <page>`, `/f help <page>`<br>
*Example:* `/f ? 2`, `/f h 2`, `/f help 2`<br>
*Permissions:* `Everyone`

This command shows and lists available faction commands.

### <a name="Faction-List"></a>2.2 Faction List
*Usage:* `/f list <page>`<br>
*Example:* `/f list 2`<br>
*Permissions:* `Everyone`

This command lists all factions active in the faction server.

### <a name="Faction-Info"></a>2.3 Faction Info
*Usage:* `/f f <faction.name/player.name>`, `/f faction <faction.name/player.name>`<br>
*Example:* `/f f Dycoex`, `/f faction Dycoex`<br>
*Permissions:* `Everyone`

This command will displays the information of a certain faction or a player's faction on chat, only visible to you.

### <a name="Faction-Player"></a>2.4 Faction Player
*Usage:* `/f player <player.name>`<br>
*Example:* `/f player Steve`<br>
*Permissions:* `Everyone`

This command shows you the power and information of a player on chat, only visible to you.

### <a name="Faction-Join"></a>2.5 Faction Join
*Usage:* `/f join <faction.name>`<br>
*Example:* `/f join Dycoex`<br>
*Permissions:* `Unaffiliated Players`, `Invited Players`

Lets you join a faction as long as the faction you are planning to join in sent you an invitation. Any other way won't be possible as the only way is for a faction to give you an invitation to join their faction.

### <a name="Faction-Leave"></a>2.6 Faction Leave
*Usage:* `/f leave`<br>
*Permissions:* `Affiliated Players`

This command will make you leave your faction. Executing this command will instantly make you leave your faction, if you're the only member left in your faction, it will be automatically disbanded.

### <a name="Faction-Home"></a>2.7 Faction Home
*Usage:* `/f home`, `/f home <faction.name>`<br>
*Example:* `/f home`, `/f home Dycoex`<br>
*Permissions:* `Affiliated Players`

Executing this command will teleport you to your faction home with a timer. However, to teleport into someone's faction home, their faction has to be your faction's ally.

### <a name="Faction-Map"></a>2.8 Faction Map<br>
**Show Faction Map once** = *`[Primary Function]`*<br>
*Usage:* `/f map`<br>
*Permissions:* `Everyone`

**Auto Updating Faction Map** = *`[Secondary Function]`*<br>
*Usage:* `/f map <on/off>`<br>
*Example:* `/f map on`, `/f map off`<br>
*Permissions:* `Everyone`

This command shows you a map that represents 49x17 chunks, you being in the middle and and a direction compass on the top left corner of the map. In the given radius, it also shows which factions have claimed the nearby chunks. Certain symbols are represented by the map as a counterpart for the faction names below.

### <a name="Faction-Create"></a>2.9 Faction Create<br>
*Usage:* `/f create <faction.name>`, `/f new <faction.name>`<br>
*Example:* `/f create Dycoex`, `/f new Dycoex`<br>
*Permissions:* `Unaffiliated Players`

Creates a faction when executed by a player.

### <a name="Faction-Name"></a>2.10 Faction Name<br>
*Usage:* `/f name <new name>`<br>
*Example:* `/f name Dycoex2`<br>
*Permissions:* `Leader`

Changes and renames your faction's name.<br>

These characters are not accepted by the plugin in a faction name:
`~ ! @ # $ % ^ & * ( ) - _ = + [ { ] } ; : ' | , < . > / ?`<br>
For unknown reasons, it counts `"` and `\` as blank spaces/characters and they are completely available for faction name uses.

### <a name="Faction-Description"></a>2.11 Faction Description<br>
*Usage:* `/f description <description>`, `/f desc <description>`<br>
*Example:* `/f description A bad faction`, `/f desc A bad faction`<br>
*Permissions:* `Leader`, `Officers`

Sets whatever the description you have executed with the command.

### <a name="Faction-Message-of-the-Day"></a>2.12 Faction Message of the Day<br>
*Usage:* `/f motd <motd.set>`<br>
*Example:* `/f motd It is Christmas! Free 200 PHP for members`<br>
*Permissions:* `Leader`, `Officers`

This command is used for setting your Message of the Day in your faction for everyone to see. If you have already your Message of the Day in your faction, executing this command will replace your current motd.

### <a name="Faction-Sethome"></a>2.13 Faction Sethome<br>
*Usage:* `/f sethome`<br>
*Permissions:*  `Leader`, `Officers`

Sets your faction home when executed, the home will be put in place where you executed that command. You can only set your faction home at your territories, setting your faction home outside your territories are not possible.

### <a name="Faction-Unsethome"></a>2.14 Faction Unsethome<br>
*Usage:* `/f unsethome`<br>
*Permissions:* `Leader`, `Officers`

Removes the current faction home of the faction you are in.

### <a name="Faction-Invite"></a>2.15 Faction Invite<br>
*Usage:* `/f invite <player.name>`<br>
*Example:* `/f invite whosyourdaddy`<br>
*Permissions:* `Leader`, `Officer`

Gives invitation to a player, they have their choice to accept the invitation or not.

### <a name="Faction-Kick"></a>2.16 Faction Kick<br>
*Usage:* `/f kick <player.name>`<br>
*Example:* `/f kick whosyourdaddy`<br>
*Permissions:* `Leader`, `Officer`

Kicks a player that is in your faction, kicking someone on the same footing/level or higher ranking is not possible. Leader has the choice to kick someone regardless of ranking meanwhile Officers can only kick Members.

### <a name="Faction-Title"></a>2.17 Faction Title<br>
*Usage:* `/f title <player.name> <title>`<br>
*Example:* `/f title whosyourdaddy Democrat`<br>
*Permissions:* `Leader, `Officer`

Changes a player's title, a feature that lets you specify which player you want to give a title.

### <a name="Faction-Rank"></a>2.18 Faction Rank<br>
*Usage:* `/f rank <player.name>` = *`[Primary Function]`*<br>
*Example:* `/f rank whosyourdaddy`

The primary function of the command allows you to check the rank of a certain player written on the command executed.

*Usage:* `/f rank <player.name> <rank>` = *`[Secondary Function]`*<br>
*Example:* `/f rank whosyourdaddy officer`

The secondary function of the command allows you to change the rank of a person inside your faction. Leaders have full control and access to this command but uncertain for Officers rank. As, it may or may not work with other Officers.

