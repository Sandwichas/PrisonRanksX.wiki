There are 9 different configuration files in PrisonRanksX each has a specific job and 3 of them you shouldn't touch.
# config.yml
Controls essential stuff for the plugin, while everything is already documented in the config. but here is a quick explanation:  

```yaml
worlds:
- disabled_world
- another_world
```  
disable worlds from messing with prisonranksx chat-formatting, commands, ranks, prestiges, and rebirths.  
```yaml
Options:
  rank-enabled: true
  prestige-enabled: true
  rebirth-enabled: true
```  
if you don't want one of these to be used in your server just disable em.  
```yaml
  force-display-order: '{rebirth}{prestige}{rank}'
```  
the order of force display setting format.  
```yaml
  force-rank-display: true
  force-prestige-display: true
  force-rebirth-display: true
```  
show the rank or prestige or rebirth display name/prefix before the player name according to `force-display-order` without using a placeholder. <!> doesn't work for DeluxeChat (must use _PlaceholderAPI_ placeholders instead).  
```yaml
  no-prestige-display: ""
  no-rebirth-display: ""
```  
how do you want the prestige and rebirth displayed when you don't have any one of them in chat? (this is for both chat placeholders& force display).  
```yaml
  allworlds-broadcast: false
```  
if true bypasses disabled worlds and broadcast the `msg: []` section in ranks & prestiges & rebirths in every world on the server.  
```yaml
  send-rankupmsg: true
  send-prestigemsg: true
  send-rebirthmsg: true
```
if you want the message in messages.yml to be sent to the player who got promoted by rankingup etc... then set it to true.  
```yaml
  GUI-RANKLIST: false
  GUI-PRESTIGELIST: false
  GUI-REBIRTHLIST: false
```  
If you want to list the ranks or prestiges or rebirths in a GUI instead of the chat. then set to true. this can be configured in `Ranklist-gui` or `Prestigelist-gui` or `Rebirthlist-gui` sections in config.yml.  
```yaml
  prestigesound-name: "LEVEL_UP"
  prestigesound-volume: 1.0
  prestigesound-pitch: 1.0
  rankupsound-name: "LEVELUP"
  rankupsound-volume: 1.0
  rankupsound-pitch: 1.0
  rebirthsound-name: "GHAST_SCREAM"
  rebirthsound-volume: 1.0
  rebirthsound-pitch: 1.0
```  
Sounds that will be played upon a rankup or prestige etc..., can be disabled if you set to empty like this for example: `prestigesound-name: ""`.  
```yaml
 per-rank-permission: false
```  
If you want for every rank to have a specific permission to rankup to. permission: prisonranksx.rankup.\<rankup>  
```yaml
  rankupmax-broadcastlastrankonly: true
  rankupmax-msglastrankonly: true
  rankupmax-rankupmsglastrankonly: true
```  
If you don't want your server chat to be spammed with rankup messages and broadcast messages. then set it to true.  
```yaml
  rankup-vault-groups: false
  rankup-vault-groups-plugin: Vault
```  
If you want a permission plugin to change the player group upon rankup to the rank he ranked up to. set it to true, rankup-vault-groups-plugin accepts: `Vault,GroupManager,PermissionsEX,LuckPerms` vault is for every permission plugin. using it will be the best option.  
```yaml
  autorankup-delay: 1
  autoprestige-delay: 20
```
The time between rankups, prestiges when you enable the autorankup, autoprestige using the commands `/autorankup, /autoprestige`.  
```yaml
  actionbar-progress: true
  actionbar-progress-only-pickaxe: true
  actionbar-progress-format: "%prisonranksx_rankup_progress% &e%prisonranksx_rankup_percentage%"
  actionbar-progress-updater: 40
```  
Use at your own risk as a replacement of actionbar progress.
```yaml
  expbar-progress: false
  expbar-progress-updater: 10
  expbar-progress-format: "%prisonranksx_rankup_percentage%"
```  
It's highly recommended to set this to true, so the data gets saved every (autosave-time) ticks. `save-notification` is to show you that the data has been successfully saved.  
```yaml
  autosave: true
  autosave-time: 18000
  save-notification: true
```  
`save-on-leave` is good for servers that often crash. On the other hand, `forcesave` might be laggy for servers with HDD drivers.  
```yaml
  forcesave: false
  save-on-leave: true
```  
If you have a warp command followed by `[player]` prefix, it will be filtered. It will only execute the warp command of the latest rankup instead of uselessly executing them all.  
```yaml
  rankupmax-warp-filter: false
```  
Allows the plugin to wish you a merry christmas, a happy halloween, and a happy valentine when their time is near, and spawns custom particles when you prestige, related to that holiday theme. In addition, the command `/prx` will have a color style related to that holiday.  
```yaml
  allow-easter-eggs: true
```  
This enables filtering player status into the commands /topprestiges, and /toprebirths, so you can have leaderboards in your server showing players with the highest prestige and rebirth.
```yaml
  enable-leaderboard: true
```  
There are four different types of prestigemax instead of one like rankupmax. Each one of these letters represent a word.  
AMTQ = AsyncMultiThreadedQueue || Fastest way to prestigemax, supports infinite prestiges. Might be buggy for some people.  
ASTQ = AsyncSingleThreadedQueue || Similar to the one above, less buggy, but doesn't support infinite prestiges.  
AR = AsyncRegular || Works perfectly just like rankupmax. However, it doesn't support infinite prestige.  
ARS = AsyncRegularSilent || Same as above, but makes you prestige up without any message or anything that tells you that you prestiged up.  
```yaml
  prestigemax-type: "AMTQ"
```  
Allows the use of infinite_prestige.yml config file, and ignores prestiges.yml.  
Infinite Prestige uses much much lower ram, but higher cpu. Which garantee you that you can have over 1 billion prestiges if you wanted.  
Normal Prestige uses normal amount of ram, much lower cpu. If you aren't going to have a lot of prestiges. Then, use this instead by disabling infinte-prestige.
```yaml
  infinite-prestige: false
```  
Actionbar that will be sent to players when they join till they leave that shows the progress to the next stage (rank, prestige, rebirth) you choose!.  
```yaml
Ranklist-gui:
  title: "&6Ranks"
```  
the title of ranks gui list.  
```yaml
  constant-items:
  - "slot=0 item=DIAMOND amount=1 name=&6Spaces_Of_Course lore=&eRanks_Space@&7List enchantments=durability:1 flags=HIDE_ENCHANTS"
  - "slot=1 item=DIAMOND amount=1 name=&6Illegal_Enchantments lore=&eRanks@&7List@&6GUI enchantments=durability:1@sharpness:7 flags=HIDE_ENCHANTS"
  - "slot=2 item=DIAMOND amount=1 name=&6_&6 lore=&eRanks@&7List@&6GUI enchantments=durability:1"
  - "slot=3 item=DIRT amount=1 name=&3&lCustomName enchantments=durability:1 flags=HIDE_ENCHANTS"
  - "slot=4 item=STONE amount=1"
  - "slot=5 item=GLASS amount=1 name=&9Glass"
  - "slot=6 item=DIAMOND amount=1 name=&4Same_Enchantment lore=&f&lDifferent_name enchantments=unbreaking:1 flags=HIDE_ENCHANTS"
  - "slot=7 item=DIAMOND amount=1 name=&6_&6 lore=&eRanks@&7List@&6GUI enchantments=durability:1 flags=HIDE_ENCHANTS"
  - "slot=8 item=DIAMOND amount=1 name=&6_&6 lore=&eRanks@&7List@&6GUI enchantments=durability:1 flags=HIDE_ENCHANTS"
```  
items that are not ranks so you can decorate your gui.  
```yaml
  allowed-slots: "9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31,32,33,34,35,36,37,38,39,40,41,42,43,44,45,46,47,48,49,50,51,52,53,54,55"
```  
where do you want to put the rank items in the gui?  
```yaml
  current-format:
    itemNAME: "stained_clay;14"
    itemAMOUNT: 1
    itemDISPLAYNAME: "&a%currentrank_display%"
    itemLORE: # placeholder api supported
    - "&6Your current rank!"
    itemENCHANTMENTS:
    - DURABILITY 10
    itemFLAGS:
    - HIDE_ENCHANTS
    itemCOMMANDS: # placeholder api supported. possible prefixes { (cancel-item_move),(closeinv),[op] <command>,[console] <command>,[player] <command>}
    - "(cancel-item_move)"
    - "[console] warp %currentrank%"
```
Rank item settings to be shown in the gui.
```yaml
    custom:
      B:
        itemLORE:
        - "&4Your rank is B!"
```
If you want to overwrite the default rank item settings.
# commands.yml
Enable, Disable, Edit the plugin commands like you want. by disabling them they will never get registered in the server. and for the editable things are: aliases, command usage, permissions, permission messages...
# messages.yml
Basically the messages for everything related to the plugin. you can edit them here as you like.
# ranks.yml, prestiges.yml, rebirths.yml
While ranks.yml has multi rank paths. these config files accept the same settings you can put for each one. and these settings are:
#### display
(Required) rank display name/prefix in chat, scoreboard, tab etc.... 
example:   
```yaml
      display: "&7[&9A&7]"
```
#### nextrank/nextprestige/nextrebirth
(Required) which rank/prestige/rebirth you will be promoted to if you successfully met the requirements of that rank.  
```yaml
      nextrank: "B"
      nextprestige: "P2"
      nextrebirth: "R2"
```  
if the rank is the latest rank in ranks.yml or any other level config..  
```yaml
      nextrank: LASTRANK
      nextprestige: LASTPRESTIGE
      nextrebirth: LASTREBIRTH
```  
#### cost
(Required) how much money it takes to get to the next rank/prestige/rebirth...
```yaml
      cost: 10000.0
```  
#### executecmds
(Optional) what commands you want to be executed when you rankup to that rank? it accepts 3 prefixes  
[console] \<command> = execute the command as a console.  
[op] \<command> = execute the command but with temp operator permissions that only has access to this command.  
[player] \<command> = execute the command like a normal player with his permissions and nothing different.  
\<command> = if there is no prefix the command will be executed as a console.  
accepted-placeholders: %player%, %rankup% for rankup executecmds, %prestige% for prestige executecmds, %rebirth% ....  
```yaml
      executecmds:
      - "[console] broadcast %player% ranked up to B"
      - "[player] warp %rankup%"
      - "[op] say I am bypassing my permissions"
```  
#### broadcast
(Optional) sends a message to everyone in the server unless allworlds-broadcast option is false.  
Basically to use it just put a list of message lines, the same you did for executecmds i.e \/  
```yaml
      broadcast:
      - "&6This is a broadcast message"
      - "&9This is another broadcast message"
      - "&d&l%player% &6sucessfully ranked up!"
```
accepted-placeholders are the same placeholders you can use for executecmds  
#### msg
(Optional) sends a message to yourself uses list format like the broadcast and executecmds 
```yaml
      msg:
      - "&9You ranked up!"
      - "&6You got a rankup key :)"
```  
#### actionbar
(Optional) sends an actionbar message which shows above the player's Hotbar, by default it's animated if it contains more than one line. and you can control the animation speed by changing the interval which works on ticks. and that is how it looks in the config.  
```yaml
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
```yaml
      actions:
      - "[MESSAGE] Hi, I am being executed from actionutil plugin."
```
#### randomcmds
(Optional) Don't like how executecmds always dispatch the same commands over and over again? then use this which has chances for commands so player can be lucky and earn great stuff.
here is an example of how it looks in config:  
```yaml
      randomcmds:
        '1':
          chance: 70
          commands:
          - "say Random Console Command 1 with chance: 70%"
          - "give %player% diamond 1"
        '2':
          chance: 30
          commands:
          - "say Random Console Command 2 with chance: 30%"
          - "give %player% dirt 1"
          - "say Congratulations, You got the ultimate dirt!"
```
#### addpermission
(Optional) You don't want to add permissions by using executecmds?  then use this which supports permission to be added in a specific world or global. it uses Vault to add the permission which %90 of permission plugins use. so don't be afraid of using this. Yes it supports (LuckPerms, PEX, GM, UltraPermissions) and a lot of other plugins.  
so basically to add a permission in all worlds or the default world (according to your plugin):  
```yaml
      addpermission:
      - "essentials.warps.B"
```
or for a specific world [\<worldname>] <permission>:
```yaml
      addpermission:
      - "[plots] essentials.fly"
```
#### delpermission
(Optional) Pretty much the same as addpermission but instead of adding it deletes the permissions.  
```yaml
      delpermission:
      - "essentials.warps.A"
      - "essentials.kits.A"
      - "[plots] essentials.fly"
```
#### requirements
(Optional) wanna add more requirements instead of just rankup/prestige/rebirth cost then use this  
You must use **PlaceholderAPI** placeholders.  
```yaml
      requirements:
      # number requirement
      - "%ezblocks_blocks%>>1000" # 1000 broken blocks required to get promoted to the next level
      - "%some_placeholder%>>500" # Just an example, this placeholder is not real and it will break the rankup
      # string requirement
      - "%vault_group%->Admin" # You must be an admin to ascend to the next level
```
#### custom-requirement-message
(Optional) a message that shows up if you didn't met the requirements of that level  
```yaml
      custom-requirement-message:
      - "&6You need to break &e1000 &6blocks to rankup!"
      - "&4And you must be an admin too..."
```
#### firework-builder
(Optional) sends a firework with your choice of colors, effects, fade colors, flicker or not, trail or not, and the spawn power. and to enable this you must put _send-firework: true_ and here is an example of how it looks in the config:  
```yaml
    # you can put more than one value on color, fade and effect sections.
    send-firework: true
    firework-builder:
      flicker: true
      trail: true
      effect:
      - BALL_LARGE
      color:
      - RED
      - BLUE
      fade:
      - WHITE
      power: 2
```  
available effects:  
- STAR  
- CREEPER  
- BURST  
- BALL  
- BALL_LARGE  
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
#### Custom settings for each config:  

### ranks.yml  
#### allow-prestige  
this option allows you to prestige at any rank you want.  
```yaml  
      allow-prestige: true
```
### prestiges.yml
#### rankup_cost_increase_percentage  
increases rankup cost when you prestige to that prestige  
if you are using the default expression then the value must be above 100 to increase.  
```yaml
      # increases rankup cost by %10
      rankup_cost_increase_percentage: 110
      # increases rankup cost by %15
      rankup_cost_increase_percentage: 115
```  
### rebirths.yml
#### prestige_cost_increase_percentage  
works exactly like the rankup_cost_increase_percentage  
```yaml
  # increases next prestige cost by %900
  prestige_cost_increase_percentage: 1000
```
#### required_prestiges
how many prestiges are needed to rebirth. this is counted by this formula: ({rebirthNumber} + 1) * {prestigeNumber}  
```yaml
  # let's say this is rebirth 1, to rebirth to it you must be at prestige 100
  required_prestiges: 100
  # if it's rebirth 2, you must double the number to be the same as above.
  required_prestiges: 200
  # if you don't put this option then it will check if you are at the latest prestige
```  
# rankdata.yml, prestigedata.yml, rebirthdata.yml
It's highly recommend to not touch these if you don't know what you are doing. but If you want to touch them make sure the server is offline to prevent data loss. these configuration files are the storage for players data contains (rank,path,prestige,rebirth) with players uuids.  