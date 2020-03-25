There are 9 different configuration files in PrisonRanksX each has a specific job and 3 of them you shouldn't touch.
# config.yml
Controls essential stuff for the plugin, while everything is already documented in the config. but here is a quick explanation:  

Ranklist-format - whether you want it to be a GUI or text, how it looks in the game, multi-paged or not?  
Prestigelist-format - the same as above.  
Rebirthlist-format - the same as Ranklist-format.  
Holograms - which requires HolographicDisplays to be installed in your server.  
MySQL - save players data in your MySQL Database.  
Rank, Prestige, And Rebirth Options - actions you want to happen upon ranking up or prestiging.. such as resetrank, execute commands.  
PlaceholderAPI - change placeholders fallbacks i.e when you are the latest rank and you want to change the output to "Last Rank!". You must have either PlaceholderAPI or MVdWPlaceholderAPI installed in your server for this to work.  
MoneyFormatter - formated balance shortcuts Million: M Billion: B  
Last but not least:  
default rank, first rebirth, last prestige, etc...  
# commands.yml
Enable, Disable, Edit the plugin commands like you want. by disabling them they will never get registered in the server. and for the editable things are: aliases, command usage, permissions, permission messages...
# messages.yml
Basically the messages for everything related to the plugin. you can edit them here as you like.
# ranks.yml, prestiges.yml, rebirths.yml
While ranks.yml has multi rank paths. these config files accept the same settings you can put for each one. and these settings are:
#### display
(Required) rank display name/prefix in chat, scoreboard, tab etc....
#### nextrank/nextprestige/nextrebirth
(Required) which rank/prestige/rebirth you will be promoted to if you successfully met the requirements of that.
#### cost
(Required) how much money it takes to get to the next rank/prestige/rebirth...
#### executecmds
(Optional) what commands you want to be executed when you rankup to that rank? it accepts 3 prefixes  
[console] \<command> = execute the command as a console.  
[op] \<command> = execute the command but with temp operator permissions that only has access to the specific command.  
[player] \<command> = execute the command like a normal player with his permissions and nothing different.  
\<command> = if there is no prefix the command will be executed as a console.  
accepted-placeholders: %player%, %rankup% for rankup executecmds, %prestige% for prestige executecmds, %rebirth% ....  
#### broadcast
(Optional) sends a message to everyone in the server unless allworlds-broadcast option is false.  
Basically to use it just put a list of message lines, the same you did for executecmds i.e \/  
```yaml
broadcast:
- "This is a broadcast message"
- "This is another broadcast message"
```
accepted-placeholders are the same placeholders you can use for executecmds  
#### msg
(Optional) sends a message to yourself uses list format like the broadcast and executecmds  
#### actionbar
(Optional) sends an actionbar message which shows above the player's Hotbar, by default it's animated of it contains more than one line. and you can control the animation speed by changing the interval which works on ticks. and that is how it looks in the config.  
```
      actionbar:
        interval: 10
        text:
        - "&aCongratulations!"
        - "&2Congratulations!"
        - "&3Congratulations!"
        - "&bCongratulations!"
```
accepted-placeholders are the same placeholders that you can use for broadcast and executecmds. and keep in mind that interval works on ticks and 20 ticks = 1 second. which means 10 ticks = 0.5 seconds.  
#### actions
(Optional) there are actions that I didn't implement in the plugin? you can use this by installing ActionUtil plugin in your server. which allows you to do various actions upon rankup, prestige, rebirth
here is how it looks in config:  
```
      actions:
      - "[MESSAGE] Hi, im being executed from actionutil plugin."
```
#### randomcmds
(Optional) Don't like how executecmds always dispatch the same commands over and over again? then use this which has chances for commands so player can be lucky and earn great stuff.
here is an example of how it looks in config:  
```
      randomcmds:
        '1':
          chance: 70
          commands:
          - "say Random Console Command 1 with chance: 70%"
        '2':
          chance: 30
          commands:
          - "say Random Console Command 2 with chance: 30%"
```
#### addpermission
(Optional) You don't want to add permissions by using executecmds? are they laggy? is a pain to you? then use this which supports permission to be added in a specific world or global. it uses Vault to add the permission which %90 of permission plugins use. so don't be afraid of using this. Yes it supports (LuckPerms, PEX, GM, UltraPermissions) and a lot of other plugins.  
so basically to add a permission in all worlds or the default world (according to your plugin):  
```
      addpermission:
      - "essentials.warps.B"
```
or for a specific world [<worldname>] <permission>:
```
      addpermission:
      - "[plots] essentials.fly"
```
#### delpermission
(Optional) Pretty much the same as addpermission but instead of adding it deletes the permissions.  
#### firework-builder
(Optional) sends a firework with your choice of colors, effects, fade colors, flicker or not, trail or not, and the power. and to enable this you must put _send-firework: true_ and here is an example of how it looks in the config:  
```
    send-firework: true
    firework-builder:
      flicker: true
      trail: true
      effect:
      - BALL_LARGE
      color:
      - RED
      fade:
      - WHITE
      power: 2
```
available colors:  
##### Vanilla Colors
name: AQUA aliases: <none>  
name: BLACK aliases: <none>  
name: BLUE aliases: DARKBLUE, DARK_BLUE  
name: FUCHSIA aliases: PINK  
name: GRAY aliases: GREY  
name: GREEN aliases: DARKGREEN, DARK_GREEN  
name: LIME aliases: LIGHTGREEN, LIGHT_GREEN  
name: MAROON aliases: <none>  
name: NAVY aliases: <none>  
name: OLIVE aliases: <none>  
name: ORANGE aliases: <none>  
name: PURPLE aliases: DARKPURPLE, DARK_PURPLE  
name: RED aliases: DARKRED, DARK_RED  
name: SILVER aliases: LIGHTGRAY, LIGHT_GRAY, LIGHTGREY, LIGHT_GREY  
name: TEAL aliases: <none>  
name: WHITE aliases: <none>  
name: YELLOW aliases: <none>  
##### Custom Colors  
name: LIGHT_PURPLE aliases: LIGHTPURPLE, LIGHT PURPLE  
name: GOLD aliases: <none>  
name: CYAN aliases: <none>  
name: BROWN aliases: <none>  
name: LIGHT_YELLOW aliases: LIGHTYELLOW, LIGHT YELLOW  
name: SKYBLUE aliases: SKY_BLUE, SKY BLUE, BLUE_SKY, BLUE SKY  
name: TURQUOISE aliases: BLUEGREEN, BLUE_GREEN, BLUE GREEN  
name: LIGHT_RED aliases: LIGHTRED, LIGHT RED  
name: LIGHT_BLUE aliases: LIGHTBLUE, LIGHT BLUE  
# rankdata.yml, prestigedata.yml, rebirthdata.yml
It's highly recommend to not touch these if you don't know what you are doing. but If you want to touch them make sure the server is offline to prevent data loss. these configuration files are the storage for players data contains (rank,path,prestige,rebirth) with players uuids.  