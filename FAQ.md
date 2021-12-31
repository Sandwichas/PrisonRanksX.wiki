
#### My players can't rankup even if I gave them the correct permission node (prisonranksx.rankup) what do I have to do?  
Make sure per-rank-permission is disabled in the config.  
```yaml
Options:
  per-rank-permission: false
```
or just give them this permission: "prisonranksx.rankup.<nextrank>".  


#### The placeholders do not work.  
You must install [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) plugin in your server or [MVdWPlaceholderAPI](https://www.spigotmc.org/resources/mvdwplaceholderapi.11182/) if you are using one of MVdW plugins.  
#### How do I setup luckperms to work with PrisonRanksX?
There are 2 ways to do that.  
Method 1:  
  
  It's pretty simple. All you have to do is change this:  
```yaml
  # Want vault plugin to handle the ranks instead of prisonranksx? then use this.
  rankup-vault-groups: false
  # You can write here "GroupManager" or "PermissionsEX" or "LuckPerms" or "Vault" otherwise you can write the command using the placeholders %player% and %rank%.
  rankup-vault-groups-plugin: "Vault"
```
to:
```yaml
  # Want vault plugin to handle the ranks instead of prisonranksx? then use this.
  rankup-vault-groups: true
  # You can write here "GroupManager" or "PermissionsEX" or "LuckPerms" or "Vault" otherwise you can write the command using the placeholders %player% and %rank%.
  rankup-vault-groups-plugin: "LuckPerms"
```
* change rankup-vault-groups to true
* change rankup-vault-groups-plugin to LuckPerms or Vault  

Method 2:  
  
  The idea of this method is setting the player luckperms group when he/she rankup by adding a command to executecmds list, so to do it:  
```yaml
Ranks:
  default:
    B:
      display: '&7[&2B&7]'
      nextrank: C
      cost: 0.0
      allow-prestige: false
      executecmds:
     - "lp user %player% parent set C"
```
#### How do I setup PrisonRanksX to sync ranks and player data across the network (BUNGEECORD)  
You can do that by enabling mysql and changing the settings in config.yml  
```yaml
MySQL:
  enable: false <----- change to true
  host: localhost
  port: 3306
  database: test
  table: prisonranksx
  username: root
  password: "123"
  useSSL: false
  autoReconnect: true
  useCursorFetch: true
```
After that, you have to enable one of these options inside config.yml under Options section:  
```yaml
  save-on-leave: false <----- change to true
```
or
```yaml
  forcesave: false <----- change to true
```
However, save-on-leave is recommended to avoid high cpu usage when there are lots of players leveling up.  
And of course you have to do that in every server prisonranksx is installed on.  
#### Should I use infinite prestige or normal prestige?
It depends on your needs. Normal prestige is good enough for non-op prison servers since most of the time they don't have much prestiges. On the other hand, infinite prestige is more than good for op prison servers. Just saying if you're familiar with the following: Normal prestige prestiges get cached and loaded on server start up which can negatively impact server start up speed if you have about 10k prestiges for example. In contrast, infinite prestige prestiges don't cached while still being as fast the normal system. How? This is because in infinite prestige you're forced to use a number system unlike the normal prestige in which you can name the prestige whatever you want. Also, you don't have to configure settings for each prestige. In other words, {Infinite Prestige -> One Prestige Handler -> All Prestiges} | {Normal Prestige -> One Prestige Handler, For Each Prestige} ==>> {Infinite Prestige -> Uses CPU more than RAM} | {Normal Prestige -> Uses RAM more than CPU}  
#### What's the difference between ranks, prestiges, and rebirths?  
There are some differences that you the operator decide in order for each stage to be unique.  
But one of the differences between the ranks and prestiges is that you will always have a rank no matter what.  
On the other hand, you will only get a prestige once you reach the latest rank.  
And now to things that server owners are used to do to make prestiges differ from ranks:  
* Reset Money - resetting player money when the player prestiges to make it more challenging to level up. Speaking of leveling up let's go to the next one  
* Reset Rank - reset player rank after he prestiges. That way he will need more time to rankup to the next rank.  
* Rankup Cost Increase Percentage - increase rankup prices after prestiging which makes it more difficult to rankup. 
* Prestige Key - server owners might use a crate keys plugin to reward players after they prestige. Which encourages players to spend more time grinding on your server.  
* Money Multiplier/Booster - sometimes we give the players a money multiplier to help them ascend to higher prestiges faster or maybe even ranking up faster if there is no rankup cost increase percentage for that prestige.  
* Season End Rewards - nowadays there are a lot of servers with that seasonal thing. Which includes resetting all players data and then giving the players with the highest prestige a reward such as a paid rank for free or a crate with insane prizes for the next season.  
* Prestige Mines - you can also add custom mines for players who reach a certain level of prestiges.  
And now for the rebirths. Actually it all depends on you. However, the main concept of rebirths is to reset player rank and prestige in return of a big reward. It's like a personal season reset for single player. You can simply take some things from the prestige and rank differences section and put them for the rebirth. And you maybe you can enhance them too.  

Link to PrisonRanksX: https://www.spigotmc.org/resources/prisonranksx-1-5-1-15.55899/

