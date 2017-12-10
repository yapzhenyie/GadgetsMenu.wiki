plugin.yml
```
depend: [GadgetsMenu]
```

Main class
```
import com.yapzhenyie.GadgetsMenu.economy.GEconomyProvider;

public class Main extends JavaPlugin {
	@Override
	public void onEnable() {
              GEconomyProvider.setMysteryDustStorage(new Economy_Custom());
        }
}
```

Custom Economy
```
import com.yapzhenyie.GadgetsMenu.economy.GEconomyProvider;
import com.yapzhenyie.GadgetsMenu.economy.GStorage;
import com.yapzhenyie.GadgetsMenu.player.PlayerManager;

public class Economy_Custom extends GEconomyProvider {

	public Economy_Custom() {
                //Plugin plugin, String storage
		super(plugin, storage);
	}

	@Override
	public int getMysteryDust(PlayerManager pManager) {
		return 0;
	}

	@Override
	public void addMysteryDust(PlayerManager pManager, int amount) {

	}

	@Override
	public void setMysteryDust(PlayerManager pManager, int amount) {

	}

	@Override
	public void removeMysteryDust(PlayerManager pManager, int amount) {
		
	}

	@Override
	public int syncMysteryDust(PlayerManager pManager) {
		return 0;
	}
}

```
