## Purchase System (Mystery Dust)
Welcome to the GadgetsMenu purchase system page.
Here is a detailed walkthrough on how to set it up and use it.
- [Config](#config)
- [Screenshots](#screenshots)

***


### Config
```
Purchase System:

  # Enable or disable the Coin system
  Enabled: true

  # What storage you want to save Mystery Dust, or link it to other plugin.
  # Available Storages:  file, mysql, vault, playerpoints
  Storage: file

  # What cosmetics can be crafted/bought using the purchase system (Mystery Dust)
  Enabled Cosmetics:
    Hats: true
    Particles: true
    Suits: true
    Gadgets: true
    Pets: true
    Morphs: true
    Banners: true
    Emotes: true
    Cloaks: true
  
  # What command should be executed after the cosmetic item has been bought.
  Run-Command: pex user {PLAYER} add {PERMISSION}
  
  # How many mystery dust should each player get if they join the server for the first time.
  Starter Mystery Dust: 0

  Lore:

    # Display this lore when the player have enough Mystery Dust to buy cosmetic item.
    Enough Mystery Dust:
    - ''
    - '&eClick to craft for &b{MYSTERY_DUST} &eMystery Dust!'

    # Display this lore when the player do not have enough Mystery Dust to buy cosmetic item.
    Not Enough Mystery Dust:
    - ''
    - '&cClick to craft for &b{MYSTERY_DUST} &cMystery Dust!'
    - '&cYou need &b{SURPLUS_MYSTERY_DUST} &cmore mystery dust!'
  
    # Display this lore when cosmetic item cannot be craft.
    Item Unpurchasable:
    - ''
    - '&cCan''t craft with mystery dust.'
```

### Screenshots

Step 1 (Choose a Cosmetic):

![Step 1](http://i.imgur.com/GeTv9Xa.jpg)


Step 2 (Select a Cosmetic):

![Step 2](http://i.imgur.com/HLasOLU.jpg)


Step 3 (Accept or Cancel Buying):

![Step 3](http://i.imgur.com/pgwA8DN.jpg)
![Step 3](http://i.imgur.com/4WdoEjf.jpg)


Step 4 (Wear your new Cosmetic):

![Step 4](http://i.imgur.com/OEf2yDl.jpg)

Go to the [top](#coin-system-credits) of the page.