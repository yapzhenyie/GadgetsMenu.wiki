## GadgetsMenu Configuration

Here you can find the default config for GadgetsMenu. Note the version at the bottom of the config, we will try to update this page with newer configs as the come out.
- [Versions](#make-sure-you-have-the-latest-version)
- [Sample Config](#gadgets-menu-sample-config)
- [Cosmetics settings](#how-to-use-cosmetics-yml-files-cosmetics-folder)
- [Colored item names](#how-can-i-use-colored-item-names)
- [Sounds](#sounds)


### Make sure you have the latest version.
You can check the plugin version by using the command /gmenu about.
A message will pop up, with multiple content, but only one thing is important for you:

Plugin Version: 3.6.15 (Up to date).
When an older version is installed it will say (Out of date).

Or check if an update is found with /gmenu checkupdate.


----




### GadgetsMenu Sample Config
```
GadgetsMenu:
  # This is the text displayed in front of the messages after you type an command.
  Prefix: '&3GadgetsMenu &6» '

  # This is where you can change the titles of every GUI menu.
  GUI:
    MainMenu: GadgetsMenu
    Hats: Hats
    Particles: Particles
    Suits: Suits
    Gadgets: Gadgets
    Pets: Pets
    Morphs: Morphs
    Banners: Banners
    Emotes: Emotes
    Cloaks: Cloaks

  # All global settings are here.
  Settings:

    # Change in which slot the Gadget, Emote or Morph skills item should be placed. (0 - 8)
    Gadget-Slot: 5

    # Max amount of characters used for a pet's name.
    Max-Name-Pet-Length: 30

    # Display this name when you wear a hat.
    Hat Name: '&eHat'
    
    # The default name of the pet.
    Default Pet Name: '&b{PLAYER} Pet'

    # Display this name when you wear a banner.
    Banner Name: '&eBanner'

    # Display this name when you activate emote.
    Emote Name: '&eEmote'

# Set your settings for player-data storage.
Player-Data:
  
  # Set to true to enable MySQL database.
  Database: false
  MySQL:
    hostname: localhost
    username: root
    database: minecraft
    port: '3306'
    password: password

# Settings for the purchase system.
# Player can use Mystery Dust to purchase cosmetic items.
Purchase System:
  
  # Set to true to enable player purchase item.
  Enabled: true

  # The storage that save Mystery Dust.
  # Storages: file/mysql/vault/playerpoints
  Storage: file

  # Which cosmetics that player able to purchase?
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

  # What command should be used to give the player 
  # permissions for the cosmetic after the 
  # item is crafted with mystery dust?
  Run-Command: pex user {PLAYER} add {PERMISSION}

  #How many mystery dust should player get when first join?
  Starter Mystery Dust: 0

  # Set the lore for all cosmetics.
  Lore:

    # Lore if the player has enough mystery dust to 'craft' the cosmetic.
    Enough Mystery Dust:
    - ''
    - '&eClick to craft for &b{MYSTERY_DUST} &eMystery Dust!'

    # Lore if the player doesn't have 
    # enough mystery dust to 'craft' the cosmetic.
    Not Enough Mystery Dust:
    - ''
    - '&cClick to craft for &b{MYSTERY_DUST} &cMystery Dust!'
    - '&cYou need &b{SURPLUS_MYSTERY_DUST} &cmore mystery dust!'
    
    # Lore if the item cannot be craft.
    Item Unpurchasable:
    - ''
    - '&cCan''t craft with mystery dust.'

# Menu Selector 
Menu Item:

  # Should an item been given which the player can 
  # right-click to open the menu.
  Give Item: true

  # Should player able to take/move the menu selector?
  Able to Move: false

  # What should be the material of the menu selector?
  # Default: nether star
  Material: '399:0'

  # In which slot should the item be on join. (0 - 8)
  Slot: 4

  # The name of the menu selector.
  Name: '&aGadgetsMenu'

  # The lore of the menu selector.
  Lore:
  - '&7Mystery Dust: &b{MYSTERY_DUST}'
  - ''
  - '&7Enjoy fun cosmetic features!'
  - '&7More stuff will be added over time,'
  - '&7make sure to check our update forums!'
  - '&7Thanks You for supporting our server.'
Mystery Box:
  Enabled: true
  Loots-Can-Be-Found:
    Hats: true
    Particles: true
    Suits: true
    Gadgets: true
    Pets: true
    Banners: true
    Morphs: true
    Emotes: true
    Cloaks: true
  Chance:
    Common: 70
    Rare: 15
    Epic: 10
    Legendary: 5
  Get-Loot:
    Common:
      Play Sound:
        Enabled: true
        Sound: ENTITY_CHICKEN_EGG
      Send-Message:
        Enabled: true
        Message:
        - ▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄
        - '             &b&lMystery Box'
        - ''
        - '  &7You found loot!'
        - '  &71x &a&lCommon {ITEM}'
        - ''
        - ▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄
    Rare:
      Play Sound:
        Enabled: true
        Sound: ENTITY_VILLAGER_AMBIENT
      Send-Message:
        Enabled: true
        Message:
        - ▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄
        - '             &b&lMystery Box'
        - ''
        - '  &7You found loot!'
        - '  &71x &9&lRare {ITEM}'
        - ''
        - ▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄
    Epic:
      Play Sound:
        Enabled: true
        Sound: ENTITY_PLAYER_LEVELUP
      Send-Message:
        Enabled: true
        Message:
        - ▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄
        - '             &b&lMystery Box'
        - ''
        - '  &7You found loot!'
        - '  &71x &5&lEpic {ITEM}'
        - ''
        - ▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄
    Legendary:
      Play Sound:
        Enabled: true
        Sound: ENTITY_ENDERDRAGON_AMBIENT
      Send-Message:
        Enabled: true
        Message:
        - ▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄
        - '             &b&lMystery Box'
        - ''
        - '  &7You found loot!'
        - '  &71x &6&lLegendary {ITEM}'
        - ''
        - ▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄
  Already-Have-This-Item:
    Common:
      Give-Mystery-Dust:
        Enabled: true
        Min: 1
        Max: 3
      Send-Message:
        Enabled: true
        Message:
        - '&7You already had &aCommon {ITEM} &7so you'
        - '&7received &a{MYSTERY_DUST} Mystery Dust &7instead.'
    Rare:
      Give-Mystery-Dust:
        Enabled: true
        Min: 4
        Max: 8
      Send-Message:
        Enabled: true
        Message:
        - '&7You already had &9Rare {ITEM} &7so you'
        - '&7received &a{MYSTERY_DUST} Mystery Dust &7instead.'
    Epic:
      Give-Mystery-Dust:
        Enabled: true
        Min: 9
        Max: 25
      Send-Message:
        Enabled: true
        Message:
        - '&7You already had &5Epic {ITEM} &7so you'
        - '&7received &a{MYSTERY_DUST} Mystery Dust &7instead.'
    Legendary:
      Give-Mystery-Dust:
        Enabled: true
        Min: 26
        Max: 35
      Send-Message:
        Enabled: true
        Message:
        - '&7You already had &6Legendary {ITEM} &7so you'
        - '&7received &a{MYSTERY_DUST} Mystery Dust &7instead.'
  Hologram:
    Show-Loot:
      Common: '&aCommon {ITEM}'
      Rare: '&9Rare {ITEM}'
      Epic: '&5Epic {ITEM}'
      Legendary: '&6Legendary {ITEM}'
    Mystery-Vault:
      Line 1: '&bMystery Vault'
      Line 2: '&e&lRight Click'
  Broadcast:
    Opening-Mystery-Box:
      Enabled: true
      Message: '&b[Mystery Box] &7{PLAYER} &ris opening a Mystery Box!'
    Found-Loot:
      Enabled: true
      Message:
        Common: '&b[Mystery Box] {PLAYER} &bfound a &aCommon {ITEM}&b!'
        Rare: '&b[Mystery Box] {PLAYER} &bfound a &9Rare {ITEM}&b!'
        Epic: '&b[Mystery Box] {PLAYER} &bfound a &5Epic {ITEM}&b!'
        Legendary: '&b[Mystery Box] {PLAYER} &bfound a &6Legendary {ITEM}&b!'
  Run-Command: pex user {PLAYER} add {PERMISSION}

# List of the worlds where cosmetics are enabled.
Enabled Worlds:
- world
- world_nether
- world_the_end

# Which cosmetics should be disabled for use?
Disabled Cosmetics:
  Hats: false
  Particles: false
  Suits: false
  Gadgets: false
  Pets: false
  Morphs: false
  Banners: false
  Emotes: false
  Cloaks: false

# Close GUI menu when player select an item.
Close GUI Menu After Select:
  
  # Should close GUI menu when player select an item
  # and does not have permission?
  No Permission: true

  # Should close GUI menu when player select an item?
  Select: true


Permission:

  # Should display the lore in all cosmetic items.
  Show in Lore: true

  # If player doesn't have permission.
  No Permission:

    # What the item should be, if the player doesn't have permission to use it?
    Material: '351:8'

    #Settings to play a sound.
    Play Sound:

      # Should a sound be played if the player clicks a cosmetic, for which it doesn't have the required permission?
      Enabled: true

      # What sound should be played?
      Sound: ENTITY_ENDERMEN_TELEPORT

    # What lore should be display on the item, if the player doesn't have required permission?
    Lore: ''
  # If player has permission.
  Has Permission:

    #Settings to play a sound.
    Play Sound:

      # Should a sound be played if the player selects a cosmetic?
      Enabled: true

      # What sound should be played if the player clicks a cosmetic?
      Sound: ENTITY_EXPERIENCE_ORB_PICKUP

    # What lore should be display on the item, if the player has required permission to equip that cosmetic?
    Lore: ''

# Should plugin check for updates automatically?
Check Update: true

# Config version, don't change this!
Config Version: 9
```

### How to use Cosmetics yml files (Cosmetics folder)

In this sample I used the 'Hamburger Hat'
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
    - 'A Hamburger texture'
```

### How can I use colored item names?
```
    # Instead of just 'GadgetsMenu', put it between '' and enter your colorcode
    MainMenu: '&7GadgetsMenu'
```

### Sounds
You can find a list with all the sound names [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html)
```
Play Sound:
      Enabled: true
      Sound: ENTITY_ENDERMEN_TELEPORT
``` 

Go to the [top](#gadgetsmenu-configuration) of the page