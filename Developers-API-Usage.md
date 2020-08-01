dependency name: PrisonRanksX
Put this on your plugin.yml:
```yaml
depend: [PrisonRanksX]
// or
softdepend: [PrisonRanksX]
```
To use PrisonRanksX API in your plugin all you have to do is in this code section:
```java
public class Plugin extends JavaPlugin implements Listener {
  
  
  // new field
  PRXAPI api;
  
  public void onEnable() {
    Bukkit.getPluginManager().registerEvents(this, this);
    // load the api
    api = new PRXAPI();
  }

  @EventHandler
  public void onJoin(PlayerJoinEvent e) {
    // usage example
	Player p = e.getPlayer();
    // get player rank name
	p.sendMessage("Your rank is: " + api.getPlayerRank(p));
    // change player rank
        api.setPlayerRankPath(p, new RankPath("Z", "default"));
        p.sendMessage("Your rank has been changed to Z!");
  }
 
  // you can access the player data asynchronously by using the uuid
  @EventHandler
  public void onLogin(AsyncPlayerPreLoginEvent e) {
    Bukkit.broadcastMessage(e.getName() + " prestige is: " + api.getPlayerPrestige(e.getUniqueId()));
    // in case you are using mc 1.5.2 or 1.6.4
    UUID uuid = XUUID.getXUUID(e.getName());
    Bukkit.broadcastMessage(e.getName() + " prestige is: " + api.getPlayerPrestige(uuid));
  } 
}
```
### Events:  
```java

// Cancellable
@EventHandler
public void onRankUpdate(XRankUpdateEvent e) {
  RankUpdateCause ruc = e.getCause();
  Player p = e.getPlayer();
  p.sendMessage("Your rank changed because of " + ruc.toString());
  // there is not e.getRank() however you can use the api
  api.getPlayerRank(p); // rank before the update
  api.getPlayerNextRank(p); // rank after the update
  // or when using a runTaskLater
  Bukkit.getScheduler().runTaskLater(this, () -> {
    api.getPlayerRank(p); // rank after the update
  }, 1);
}

// Cancellable
@EventHandler
public void onAutoRankup(XAutoRankupEvent e) {}

// Cancellable using XRankUpdateEvent RankUpdateCause.RANKUPMAX
@EventHandler
public void onRankupMax(XRankupMaxEvent e) {}

// Cancellable
@EventHandler
public void onPrestige(XPrestigeUpdateEvent e) {}

// Cancellable
@EventHandler
public void onRebirth(XRebirthUpdateEvent e) {}
```
### Other stuff:
```java
PRXAPI api = new PRXAPI();
// to edit ranks/prestiges/rebirths in game
api.getPrisonRanksXManager();
```