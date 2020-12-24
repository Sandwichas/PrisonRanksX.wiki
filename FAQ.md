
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
Link to PrisonRanksX: https://www.spigotmc.org/resources/prisonranksx-1-5-1-15.55899/

