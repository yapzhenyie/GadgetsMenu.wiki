 - First, we need to open the plugin.yml and add the "depend" or "softdepend" entry so the server knows that your plugin depends on GadgetsMenu.
```
name: CustomEconomy
main: com.yapzhenyie.CustomEconomy.CustomEconomyMain
version: 1.0.0
author: yapzhenyie
softdepend: [GadgetsMenu]
```

---------


 - Then, create a new class which extends GEconomyProvider.
 - Create a constructor and add unimplemented methods.
```
import com.yapzhenyie.GadgetsMenu.economy.GEconomyProvider;
import com.yapzhenyie.GadgetsMenu.economy.GStorage;
import com.yapzhenyie.GadgetsMenu.player.PlayerManager;

public class Economy_CustomEconomy extends GEconomyProvider {

	public Economy_CustomEconomy(CustomEconomyMain yourPlugin) {
                //Plugin plugin, String storage
		super(yourPlugin, "Custom-Storage");
	}

	@Override
	public int getMysteryDust(PlayerManager pManager) {
		return 0;
	}

	@Override
	public void addMysteryDust(PlayerManager pManager, int amount) {
               // Add your code here.
	}

	@Override
	public void setMysteryDust(PlayerManager pManager, int amount) {
               // Add your code here.
	}

	@Override
	public void removeMysteryDust(PlayerManager pManager, int amount) {
               // Add your code here.
	}

	@Override
	public int syncMysteryDust(PlayerManager pManager) {
		return 0;
	}
}

```
------

 - Lastly, set mystery dust storage if GadgetsMenu is found.

```
import com.yapzhenyie.GadgetsMenu.economy.GEconomyProvider;

public class CustomEconomyMain extends JavaPlugin {
	@Override
	public void onEnable() {
              if(Bukkit.getPluginManager().isPluginEnabled("GadgetsMenu")) {
                    // Set Mystery Dust Storage.
                    GEconomyProvider.setMysteryDustStorage(new Economy_CustomEconomy(this));
              }
        }
}
```


