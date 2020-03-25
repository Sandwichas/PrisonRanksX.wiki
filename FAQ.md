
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
Since many people are having issues understanding how to make prisonranksx to work with luckperms I decided to write this.  
There are 2 ways to do that.  
Method 1:  
It's pretty simple. all you have to do is change this:  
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
The idea of this method is setting the player luckperms group when he rankup  
by adding a command to executecmds list  
so to do it:  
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

Link to PrisonRanksX: https://www.spigotmc.org/resources/prisonranksx-1-5-1-15.55899/

