## Tags/Keys Used
1. *`Usage`* - Procedure of executing the command.<br>
2. *`Example`* - The most practical model or sample of the command, partnered with the *`Usage`* tag.<br>
3. *`Permissions`* - Individuals and Ranks that has access to the command listed.<br>
&nbsp;3.1 *`Everyone`* - Available for everyone, affiliated or unaffiliated.<br>
&nbsp;3.2 *`Affiliated`* - Available for players that are in a faction, regardless of rank.<br>
&nbsp;3.3 *`Unaffiliated`* - Only exclusive to players without a faction.<br>
&nbsp;3.4 *`Leader`* - This rank has access to the command.<br>
&nbsp;3.5 *`Officers`* - This rank has access to the command.
4. *`Functions`*<br>
&nbsp;4.1 *`Primary Function`* - The first use for the command, assuming there's another one.<br>
&nbsp;4.2 *`Secondary Function`* - The second use for the command, different way to execute the command, implying there's 
a another way of using it.<br>
&nbsp;4.3 *`<on/off>`* - The assumed command has an on and off feature.

***

> ### Table of Contents
1. [Starting Commands](#Starting-Commands)<br>
&nbsp;1.1 [Register Command](#Register-Command)<br>
&nbsp;1.2 [Login Command](#Login-Command)<br>
&nbsp;1.3 [Change Password Command](#Change-Password-Command)<br>
&nbsp;1.4 [Hub Command](#Hub-Command)<br>
2. [Factions](#Faction-Commands)<br>
&nbsp;2.1 [Faction Help Command](#Faction-Help-Command)<br>
&nbsp;2.2 [Faction List Command](#Faction-List)<br>
&nbsp;2.3 [Faction Info Command](#Faction-Info)<br>
&nbsp;2.4 [Faction Player Command](#Faction-Player)<br>
&nbsp;2.5 [Faction Join Command](#Faction-Join)<br>
&nbsp;2.6 [Faction Leave Command](#Faction-Leave)<br>
&nbsp;2.7 [Faction Home Command](#Faction-Home)<br>
&nbsp;2.8 [Faction Map Command](#Faction-Map)<br>
&nbsp;2.9 [Faction Create Command](#Faction-Create)<br>
&nbsp;2.10 [Faction Name Command](#Faction-Name)<br>
&nbsp;2.11 [Faction Description Command](#Faction-Description)<br>
&nbsp;2.12 [Faction MOTD Command](#Faction-Message-of-the-Day)<br>
&nbsp;2.13 [Faction Sethome Command](#Faction-Sethome)<br>
&nbsp;2.14 [Faction Unsethome Command](#Faction-Unsethome)<br>
&nbsp;2.15 [Faction Invite Command](#Faction-Invite)<br>
&nbsp;2.16 [Faction Kick Command](#Faction-Kick)<br>
&nbsp;2.17 [Faction Title Command](#Faction-Title)<br>
&nbsp;2.18 [Faction Rank Command](#Faction-Rank)<br>
&nbsp;2.19 [Faction Money Commands](#Faction-Money-Commands)<br>
&nbsp; **·** 2.19.1 [Faction Balance](#Faction-Balance)<br>
&nbsp; **·** 2.19.2 [Faction Deposit](#Faction-Deposit)<br>
&nbsp; **·** 2.19.3 [Faction Withdraw](#Faction-Withdraw)<br>
&nbsp; **·** 2.19.4 [Faction Money: Faction to Faction](#Faction-Money:-Faction-to-Faction)<br>
&nbsp; **·** 2.19.5 [Faction Money: Faction to Player](#Faction-Money:-Faction-to-Player)<br>
&nbsp; **·** 2.19.6 [Faction Money: Player to Faction](#Faction-Money:-Player-to-Faction)<br>
&nbsp;2.20 [Faction See Chunks](#Faction-See-Chunks)<br>
&nbsp;2.21 [Faction Territory Titles](#Faction-Territory-Titles)<br>
&nbsp;2.22 [Faction Status](#Faction-Status)<br>
&nbsp;2.23 [Faction Claim](#Faction-Claim)<br>
&nbsp; **·** 2.23.1 [Faction Claim One](#Faction-Claim-One)<br>
&nbsp; **·** 2.23.2 [Faction Claim Auto](#Faction-Claim-Auto)<br>
&nbsp; **·** 2.23.3 [Faction Claim Fill](#Faction-Claim-Fill)<br>
&nbsp; **·** 2.23.4 [Faction Claim Square](#Faction-Claim-Square)<br>
&nbsp; **·** 2.23.5 [Faction Claim Circle](#Faction-Claim-Circle)<br>
&nbsp;2.24 [Faction Unclaim](#Faction-Unclaim)<br>
&nbsp; **·** 2.24.1 [Faction Unclaim One](#Faction-Unclaim-One)<br>
&nbsp; **·** 2.24.2 [Faction Unclaim Auto](#Faction-Unclaim-Auto)<br>
&nbsp; **·** 2.24.3 [Faction Unclaim Fill](#Faction-Unclaim-Fill)<br>
&nbsp; **·** 2.24.4 [Faction Unclaim Square](#Faction-Unclaim-Square)<br>
&nbsp; **·** 2.24.5 [Faction Unclaim Circle](#Faction-Unclaim-Circle)<br>
&nbsp;2.25 [Faction Access](#Faction-Access)<br>
&nbsp; **·** 2.25.1 [Faction Access View](#Faction-Access-View)<br>
&nbsp; **·** 2.25.2 [Faction Access Player](#Faction-Access-Player)<br>
&nbsp; **.** 2.25.3 [Faction Access Faction](#Faction-Access-Faction)<br>

***
# **<a name="Starting-Commands"></a>1. Starting Commands**
## **`Warning: The commands listed are not meant to replace the official written guides made by the plugin creators or by such similar standing.`**<br>
Required commands for starting and joining in the server.

### <a name="Register-Command"></a>1.1 Register Command
*Usage:* `/register <password> <confirmpassword>`<br>
*Example:* `/register Sample Sample`

Registers an unregistered/unused player name or account, making it available for use. Be careful and create your password wisely as this command as well as `/login` are sensitive to uppercase letters.

### <a name="Login-Command"></a>1.2 Login Command
*Usage:* `/login <password>`<br>
*Example:* `/login Sample`

Logins a registered/used player name or account, accessing the account and making it available for use, exclusive to the person that managed to get through the login session.

### <a name="Change-Password-Command"></a>1.3 Change Password Command
*Usage:* `/changepassword <currentpassword> <newpassword>`<br>
*Example:* `/changepassword Sample1 Sample2`

Changes a user's password, the performer of this action must know the current password of the account before changing it into a new one.

### <a name="Hub-Command"></a>1.4 Hub Command
*Usage:* `/hub`

Puts the player in the hub/lobby regardless the multiverse/server position.<br>

# **<a name=Faction-Commands></a>2. Faction Commands**
Commands available in PLC Factions and only exclusive to PLC Factions itself. These commands listed below are very important to the faction server.

### <a name="Faction-Help-Command"></a>2.1 Faction Help Command
*Usage:* `/f ? <page>`, `/f h <page>`, `/f help <page>`<br>
*Example:* `/f ? 2`, `/f h 2`, `/f help 2`<br>
*Permissions:* `Everyone`

This command shows and lists available faction commands.

### <a name="Faction-List-Command"></a>2.2 Faction List Command
*Usage:* `/f list <page>`<br>
*Example:* `/f list 2`<br>
*Permissions:* `Everyone`

This command lists all factions active in the faction server.

### <a name="Faction-Info-Command"></a>2.3 Faction Info Command
*Usage:* `/f f <faction.name/player.name>`, `/f faction <faction.name/player.name>`<br>
*Example:* `/f f Dycoex`, `/f faction Dycoex`<br>
*Permissions:* `Everyone`

This command will displays the information of a certain faction or a player's faction on chat, only visible to you.

### <a name="Faction-Player-Command"></a>2.4 Faction Player Command
*Usage:* `/f player <player.name>`<br>
*Example:* `/f player Steve`<br>
*Permissions:* `Everyone`

This command shows you the power and information of a player on chat, only visible to you.

### <a name="Faction-Join-Command"></a>2.5 Faction Join Command
*Usage:* `/f join <faction.name>`<br>
*Example:* `/f join Dycoex`<br>
*Permissions:* `Unaffiliated Players`, `Invited Players`

Lets you join a faction as long as the faction you are planning to join in sent you an invitation. Any other way won't be possible as the only way is for a faction to give you an invitation to join their faction.

### <a name="Faction-Leave-Command"></a>2.6 Faction Leave Command
*Usage:* `/f leave`<br>
*Permissions:* `Affiliated Players`

This command will make you leave your faction. Executing this command will instantly make you leave your faction, if you're the only member left in your faction, it will be automatically disbanded.

### <a name="Faction-Home-Command"></a>2.7 Faction Home Command
*Usage:* `/f home`, `/f home <faction.name>`<br>
*Example:* `/f home`, `/f home Dycoex`<br>
*Permissions:* `Affiliated Players`

Executing this command will teleport you to your faction home with a timer. However, to teleport into someone's faction home, their faction has to be your faction's ally.

### <a name="Faction-Map-Command"></a>2.8 Faction Map Command
**Show Faction Map once** = *`[Primary Function]`*<br>
*Usage:* `/f map`<br>
*Permissions:* `Everyone`

**Auto Updating Faction Map** = *`[Secondary Function]`*<br>
*Usage:* `/f map <on/off>`<br>
*Example:* `/f map on`, `/f map off`<br>
*Permissions:* `Everyone`

This command shows you a map that represents 49x17 chunks, you being in the middle and and a direction compass on the top left corner of the map. In the given radius, it also shows which factions have claimed the nearby chunks. Certain symbols are represented by the map as a counterpart for the faction names below.

<br>![replace](https://image.ibb.co/mFcUy7/Faction_Map.png)

### <a name="Faction-Create-Command"></a>2.9 Faction Create Command
*Usage:* `/f create <faction.name>`, `/f new <faction.name>`<br>
*Example:* `/f create Dycoex`, `/f new Dycoex`<br>
*Permissions:* `Unaffiliated Players`

Creates a faction when executed by a player.

### <a name="Faction-Name-Command"></a>2.10 Faction Name Command
*Usage:* `/f name <new name>`<br>
*Example:* `/f name Dycoex2`<br>
*Permissions:* `Leader`

Changes and renames your faction's name.<br>

These characters are not accepted by the plugin in a faction name:
`~ ! @ # $ % ^ & * ( ) - _ = + [ { ] } ; : ' | , < . > / ?`<br>
For unknown reasons, it counts `"` and `\` as blank spaces/characters and they are completely available for faction name uses.

### <a name="Faction-Description-Command"></a>2.11 Faction Description Command<br>
*Usage:* `/f description <description>`, `/f desc <description>`<br>
*Example:* `/f description A bad faction`, `/f desc A bad faction`<br>
*Permissions:* `Leader`, `Officers`

Sets whatever the description you have executed with the command.

### <a name="Faction-Message-of-the-Day-Command"></a>2.12 Faction Message of the Day Comamand<br>
*Usage:* `/f motd <motd.set>`<br>
*Example:* `/f motd It is Christmas! Free 200 PHP for members`<br>
*Permissions:* `Leader`, `Officers`

This command is used for setting your Message of the Day in your faction for everyone to see. If you have already your Message of the Day in your faction, executing this command will replace your current motd.

### <a name="Faction-Sethome-Command"></a>2.13 Faction Sethome Command<br>
*Usage:* `/f sethome`<br>
*Permissions:*  `Leader`, `Officers`

Sets your faction home when executed, the home will be put in place where you executed that command. You can only set your faction home at your territories, setting your faction home outside your territories are not possible.

### <a name="Faction-Unsethome-Command"></a>2.14 Faction Unsethome Command<br>
*Usage:* `/f unsethome`<br>
*Permissions:* `Leader`, `Officers`

Removes the current faction home of the faction you are in.

### <a name="Faction-Invite-Command"></a>2.15 Faction Invite Command<br>
*Usage:* `/f invite <player.name>`<br>
*Example:* `/f invite whosyourdaddy`<br>
*Permissions:* `Leader`, `Officer`

Gives invitation to a player, they have their choice to accept the invitation or not.

### <a name="Faction-Kick-Command"></a>2.16 Faction Kick Command<br>
*Usage:* `/f kick <player.name>`<br>
*Example:* `/f kick whosyourdaddy`<br>
*Permissions:* `Leader`, `Officer`

Kicks a player that is in your faction, kicking someone on the same footing/level or higher ranking is not possible. Leader has the choice to kick someone regardless of ranking meanwhile Officers can only kick Members.

### <a name="Faction-Title-Command"></a>2.17 Faction Title Command<br>
*Usage:* `/f title <player.name> <title>`<br>
*Example:* `/f title whosyourdaddy Democrat`<br>
*Permissions:* `Leader, `Officer`

Changes a player's title, a feature that lets you specify which player you want to give a title.

### <a name="Faction-Rank-Command"></a>2.18 Faction Rank Command<br>
*Usage:* `/f rank <player.name>` = *`[Primary Function]`*<br>
*Example:* `/f rank whosyourdaddy`

The primary function of the command allows you to check the rank of a certain player written on the command executed.

*Usage:* `/f rank <player.name> <rank>` = *`[Secondary Function]`*<br>
*Example:* `/f rank whosyourdaddy officer`<br>
*Permissions:* `Leader`

The secondary function of the command allows you to change the rank of a person inside your faction. Leaders have full control and access to this command but uncertain for Officers rank. As, it may or may not work with other Officers.

### <a name="Faction-Money-Commands"></a>2.19 Faction Money Commands<br>
Commands listed below are for managing your faction money.

**<a name="Faction-Balance"></a>Check Faction Balance/Money**<br>
*Usage:* `/f money balance`, `/f money bal`<Br>
*Permissions:* `Everyone`

This command is used for checking your faction balance or someone else's faction.

**Check Other Faction's Balance/Money**<br>
*Usage:* `/f money balance <faction.name>`, `/f money bal <faction.name>`<br>
*Example:* `/f money balance Dycoex`, `/f money bal Dycoex`<br>
*Permissions:* `Everyone`

***

**<a name="Faction-Deposit"></a>Deposit Money to your faction**<br>
*Usage:* `/f money deposit <amount>`<br>
*Example:* `/f money deposit 100`<br>
*Permissions:* `Everyone`

This lets you deposit some of your balance in your faction. Be careful on depositing as a member, you wouldn't be able to withdraw the money you've given as you have no permission.

**Deposit Money to other factions**<br>
*Usage:* `/f money deposit <amount> <faction.name>`<br>
*Example:* `/f money deposit 100 Astrum`<br>
*Permissions:* `Everyone`

This command lets you deposit some of your balance in a other factions.

***

**<a name="Faction-Withdraw"></a>Withdraw Money from faction**<br>
*Usage:* `/f money withdraw <amount>`<br>
*Example:* `/f money withdraw 100`<br>
*Permissions:* `Leader`, `Officer`

This command lets you take some balance in your faction.

***
> **Other Faction Money-Related Commands**

**<a name="Faction-Money:-Faction-to-Faction"></a>Faction Money: Faction to Faction**<br>
*Usage:* `/f money ff <amount> <your.faction.name> <recipient-faction>`<br>
*Example:* `/f money ff 100 Dycoex Astrum`<br>
*Permissions:* `Leader`, `Officers`

**`Note: This command has no other use than donating your faction balance to another faction. Which means, faction deposit command is a much more suited for the action. As this command is more compatible for Staff Members or Opped Staff Members`**

**<a name="Faction-Money:-Faction-to-Player"></a>Faction Money: Faction to Player**<br>
*Usage:* `/f money fp <amount> <your.faction.name> <recipient-player>`<br>
*Example:* `/f money fp 100 Dycoex LUMERIA`<br>
*Permissions:* `Leader`, `Officers`

Gives the player directly some of your faction money or balance. This command is much easier and faster to use rather than withdrawing your faction money and then trading it to the player to give the money to the desired player.

**<a name="Faction-Money:-Player-to-Faction"></a>Faction Money: Player to Faction**<br>
*Usage:* `/f money pf <amount> <your.username> <recipient-faction>`<br>
*Example:* `/f money pf 100 whosyourdaddy Astrum`<br>
*Permissions:* `Everyone`

Gives money to a faction. Faction Money Deposit (/f money deposit) is a better command to use as the command has a lesser complex structuring. 

***

### <a name="Faction-See-Chunks"></a>2.20 Faction See Chunks<br>
**Toggle See Chunk**<br>
*Usage:* `/f seechunk`<br>
*Permissions:* `Everyone`

You will be able to see the chunks, based through the smoke particles and can be toggled on and off by executing the command.

**Toggle See Chunk (Old)**<br>
*Usage:* `/f seechunkold`<br>
*Permissions:* `Everyone`

You will be able to see the chunks, based through glass and glowstones and will disappear for few seconds. This command is harder to use as it freezes for a short period of time and the time you needed to look at the glass/glowstone towers are wasted.

### <a name="Faction-Territory-Tiles"></a>2.21 Faction Territory Titles<br>

**Toggle Territory Titles `(On)`**<br>
*Usage:* `/f territorytitles on`, `/f tt on`<br>
*Permissions:* `Everyone`

Toggling Territory Titles "on" enables you to see faction titles in the middle of the screen everytime you go to a unique faction territory.

**Toggle Territory Titles `(Off)`**<br>
*Usage:* `/f territorytitles off`, `/f tt of`<br>
*Permissions:* `Everyone`

Toggling Territory Titles "off" prevents you to see faction titles in the middle of the screen everytime you go to a unique faction territory but instead it puts the title and descriptions on the chat.

### <a name="Faction-Status"></a>2.22 Faction Status<br>
*Usage:* `/f status <page> <faction.name>`, `/f status <page> <player.name>`<br>
*Example:* `/f status 1 <Dycoex>`, `/f status 1 whosyourdaddy`<br>
*Permissions:* `Everyone`

Shows the status of the faction you executed with the command.

### <a name="Faction-Claim"></a>2.23 Faction Claim<br>
**<a name="Faction-Claim-One"></a>2.23.1 Faction Claim One**<br>
*Usage:* `/f claim one`<br>
*Permissions:* `Leader`, `Officer`

Claims one chunk of wilderness.

**<a name="Faction-Claim-Auto"></a>2.23.2 Faction Claim Auto**<br>
*Usage:* `/f claim auto`<br>
*Permissions:* `Leader`, `Officers`

Auto claims a chunk of wilderness.

**<a name="Faction-Claim-Fill"></a>2.23.3 Faction Claim Fill**<br>
*Usage:* `/f claim fill`<br>
*Permissions:* `Leader`, `Officers`

Claims a hollow territory, converting all Wilderness in the middle of the base into yours.

**<a name="Faction-Claim-Square"></a>2.23.4 Faction Claim Square**<br>
*Usage:* `/f claim square <radius=1>`<br>
*Permissions:* `Leader`, `Officers`

Claim by squares and the size of claims varies from the radius chosen.

**<a name="Faction-Claim-Circle"></a>2.23.5 Faction Claim Circle**<br>
*Usage:* `/f claim circle <radius=1>`<br>
*Permissions:* `Leader`, `Officers`

Claim by circles and the size of claims varies from the radius chosen.

### <a name="Faction-Unclaim"></a>2.24 Faction Unclaim<br>

This is the counterpart of Faction Claim. To avoid confusion, just think of these commands as the opposite of Faction Claim, they basically do the same thing but only for the purpose of unclaiming.

**<a name="Faction-Unclaim-One"></a>2.24.1 Faction Unclaim One**<br>
*Usage:* `/f unclaim one`<br>
*Permissions:* `Leader`, `Officers`

Unclaims one chunk of wilderness.

**<a name="Faction-Unclaim-Auto"></a>2.24.2 Faction Unclaim Auto**<br>
*Usage:* `/f unclaim auto`<br>
*Permissions:* `Leader`, `Officers`

Auto unclaims a chunk of wilderness.

**<a name="Faction-Unclaim-Fill"></a>2.24.3 Faction Unclaim Fill**<br>
*Usage:* `/f unclaim fill`<br>
*Permissions:* `Leader`, `Officers`

Unclaims a group of connected territories, converting all of your territories in the space into Wilderness. It won't unclaim territories that are far away.

**<a name="Faction-Unclaim-Square"></a>2.24.4 Faction Unclaim Square**<br>
*Usage:* `/f unclaim square <radius=1>`<br>
*Permissions:* `Leader`, `Officers`

Unclaim by squares and the size of unclaims varies from the radius chosen.

**<a name="Faction-Unclaim-Circle"></a>2.24.5 Faction Unclaim Circle**<br>
*Usage:* `/f unclaim circle <radius=1>`<br>
*Permissions:* `Leader`, `Officers`

Unclaim by circles and the size of unclaims varies from the radius chosen.

### <a name="Faction-Access"></a>2.25 Faction Access<br>
**<a name="Faction-Access-View"></a>2.25.1 Faction Access View**<br>
*Usage:* `/f access view`<br>
*Permissions:* `Leader`, `Officers`

Views who has accesses to that territory chunk.+

**<a name="Faction-Access-Player"></a>2.25.2 Faction Access Player**<br>

**Faction Access Player** = *`On and Off`*<br>
*Usage:* `/f access player <player> <on/off/toggle>`<br>
*Permissions:* `Leader`

Gives access to a player on a faction territory chunk.<br>

Putting "*`on`*" on the command will give them access regardless of the current access while "*`off`*" does the opposite meanwhile if not specifying if it is "*`on`*" or "*`off`*" will change the access from "*`on`*" to "*`off`*" or vice versa.

**<a name="Faction-Access-Faction"></a>2.25.3 Faction Access Faction**<br>

**Faction Access Faction** = *`On and Off`*<br>
*Usage:* `/f access faction <faction> <on/off/toggle>`<br>
*Permissions:* `Leader`

Gives access to a faction on a faction territory chunk.<br>

Putting "*`on`*" on the command will give them access regardless of the current access while "*`off`*" does the opposite meanwhile if not specifying if it is "*`on`*" or "*`off`*" will change the access from "*`on`*" to "*`off`*" or vice versa.

