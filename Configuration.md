# GadgetsMenu Configuration

Here you can find the default config of GadgetsMenu.
- [Sample Config](#gadgetsmenu-sample-config)
- [Cosmetic settings](#how-to-edit-cosmetic-settings-categories-folder)
- [Colored item names](#how-can-i-use-colored-item-names)
- [Sounds](#sounds)


----




### GadgetsMenu Sample Config
https://pastebin.com/5cFmWJxQ


### How to edit cosmetic settings? (Categories folder)

In this sample I used the 'Hamburger Hat'.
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
  - 'This is a hat with'
  - 'A Hamburger texture.'
```

### How can I use colored item names?
```
# Instead of just 'Hamburger Hat', put it between '' and enter your colorcode
Name: '&aHamburger Hat'
```

### Sounds
You can find a list with all the sound names [here](https://github.com/OnlyNoobDied/GadgetsMenu/wiki/Sounds)
```
Play-Sound:
  Enabled: true
  Sound: ENTITY_ENDERMAN_TELEPORT
```

Go to the [top](#gadgetsmenu-configuration) of the page