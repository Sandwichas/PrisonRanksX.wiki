To use PrisonRanksX API in your plugin all you have to do is in this code section:
```java
public class Plugin extends JavaPlugin implements Listener {
  
  
  // new variable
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
	p.sendMessage("Your rank is: " + api.getPlayerRank(p));
  }
  
}
```