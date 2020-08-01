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
  
}
```
### Events:  
```java

// Cancellable
@EventHandler
public void onRankUpdate(XRankUpdateEvent e) {
  RankUpdateCause ruc = e.getCause();
  e.getPlayer().sendMessage("Your rank changed because of " + ruc.toString());
}

// Cancellable
@EventHandler
public void onAutoRankup(XAutoRankupEvent e) {}

// Cancellable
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
api.getPluginMainClass().manager;
// leaderboard stuff
api.getPluginMainClass().lbm;
```