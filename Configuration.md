# GadgetsMenu Configuration

Here you can find the default config of GadgetsMenu.
- [Sample Config](#gadgetsmenu-sample-config)
- [Cosmetic item settings](#how-to-edit-cosmetic-item-settings)
- [Sounds](#sounds)


----




### GadgetsMenu config.yml
* database settings
* general settings
* menu selector
* item purchase settings
* discount rate settings

[config.yml](https://pastebin.com/5cFmWJxQ)


### How to edit cosmetic item settings?

In this sample I used the 'Hamburger Hat'. You can find related cosmetic file in 'categories' folder.
```
# Don't change this!
Hamburger:
    
  # The name of the item.
  Name: '&aHamburger Hat'

  # How much mystery dust does it cost to craft it
  Mystery Dust: 12
  
  # The rarity of the item.
  # Rarity: Common, Rare, Epic, Legendary
  Rarity: Common

  # Is it enabled?
  Enabled: true
    
  # Can this item be found in mystery box?
  CanBeFound: true

  # Can player purchase this item?
  Purchasable: true

  # The lore of the item.
  Lore:
    Locked:
    - 'Display this lore if'
    - 'player have not unlock'
    - 'this item.'
    Unlocked:
    - 'Display this lore if'
    - 'player unlocked this item.'
```



### Sounds
You can find a list with all the sound names [here](https://github.com/OnlyNoobDied/GadgetsMenu/wiki/Sounds)
```
Play-Sound:
  Enabled: true
  Sound: ENTITY_ENDERMAN_TELEPORT
```

Go to the [top](#gadgetsmenu-configuration) of the page