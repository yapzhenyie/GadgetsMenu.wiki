# GadgetsMenu Cosmetic Item Purchase
Welcome to the GadgetsMenu purchase system page.
Here is a detailed walkthrough on how to set it up and use it.

- [Config](#config)
- [Screenshots](#screenshots)

----

<p> </p>

## Config
```
Cosmetic-Item-Purchase:

  # Set to true allows player to purchase cosmetic items.
  Enabled: true

  # Set the storage where do you want to save mystery dust.
  # Available storages: 'file', 'mysql', 'coins-jasperjh', 'coinsapi', 'playerpoints', 'vault'.
  Mystery-Dust-Storage: file

  # Set to true will allows player to purchase specified cosmetic.
  Enabled-Cosmetics:
    Hats: true
    Particles: true
    Suits: true
    Gadgets: true
    Pets: true
    Morphs: true
    Banners: true
    Emotes: true
    Cloaks: true

  # This is the command when player purchase cosmetic items.
  # This command is depends on your permission plugin.
  Execute-Command: pex user {PLAYER} add {PERMISSION}
```

## Screenshots

Step 1 (Choose a cosmetic):

![Step 1](http://i.imgur.com/GeTv9Xa.jpg)


Step 2 (Select a item):

![Step 2](http://i.imgur.com/HLasOLU.jpg)


Step 3 (Confirm or Cancel purchasing):

![Step 3](http://i.imgur.com/pgwA8DN.jpg)
![Step 3](http://i.imgur.com/4WdoEjf.jpg)


Step 4 (Wear your new item):

![Step 4](http://i.imgur.com/OEf2yDl.jpg)

Go to the [top](#gadgetsmenu-cosmetic-item-purchase) of the page