## GadgetsMenu Configuration

Here you can find the default config for GadgetsMenu. Note the version at the bottom of the config, we will try to update this page with newer configs as the come out.
- [Versions](https://github.com/OnlyNoobDied/GadgetsMenu/wiki/Config/_edit#make-sure-you-have-the-latest-version)
- [Sample Config](https://github.com/OnlyNoobDied/GadgetsMenu/wiki/Config/_edit#gadgets-menu-sample-config)
- [Cosmetics settings](https://github.com/OnlyNoobDied/GadgetsMenu/wiki/Config/_edit#how-to-use-cosmetics-yml-files-cosmetics-folder)
- [Colored item names](https://github.com/OnlyNoobDied/GadgetsMenu/wiki/Config/_edit#how-can-i-use-colored-item-names)


### Make sure you have the latest version.
You can check the plugin version by using the command /gmenu about.
A message will pop up, with multiple content, but only one thing is important for you:

Plugin Version: 3.5.17 (Up to date).
When an older version is installed it will say (Out of date).

Or check if an update is found with /gmenu checkupdate.


----




### Gadgets Menu Sample Config
```
GadgetsMenu:
  # This is the text displayed in front of the messages after you type an command
  Prefix: '&3GadgetsMenu &6» '
  
  # This is where you can change the titles of every GUI menu.
  GUI:
    MainMenu: GadgetsMenu
    Hats: Hats
    Particles: Particles
    Wardrobe: Wardrobe
    DiscoArmor: Disco Armor
    Gadgets: Gadgets
    Pets: Pets
    Morphs: Morphs
    Banners: Banners
    Emotes: Emotes

  #All global settings are here.
  Settings:

    # Change in wich slot the Gadget item should be placed, gadgets or emote (0 - 8)
    Gadget-Slot: 5

    # Max amount of characters used for a pet's name
    Max-Name-Pet-Length: 30
    
    # Change the title in the GUI menu for all the 'sub-menus'
    Hat Name: '&eHat'
    Wardrobe Name: '&eWardrobe'
    DiscoArmor Name: '&eDisco Armor'
    Default Pet Name: '&b{PLAYER} Pet'
    Banner Name: '&eBanner'
    Emote Name: '&eEmote'

# Set your settings for player-data storage
Player-Data:

  # Should GadgetsMenu use a MySQL-database?
  Use Database: false
  MySQL:
    hostname: localhost
    username: root
    database: minecraft
    port: '3306'
    password: password

# Settings for the coin system
Coin System:

  # Should GadgetsMenu use coins to 'craft' cosmetics?
  Enabled: true

  # Which cosmetics should use coins, to be crafted?
  Enabled Cosmetics:
    Hats: true
    Particles: true
    Gadgets: true
    Pets: true
    Morphs: true
    Banners: true
    Emotes: true

  # What command should be used to give the player 
  # permissions for the cosmetic after the 
  # item is crafted with credits?
  Run Command: pex user {PLAYER} add {PERMISSION}

  #How many credits should you get on your first join?
  Starter Credits: 0

  # Set the global lore (permissions) for all cosmetics.
  Lore:

    # Lore if the player has enough credits to 'craft' the cosmetic
    Enough Credits:
    - ''
    - '&eClick to craft for &b{CREDITS} &eCredits!'

    # Lore if the player doesn't have 
    # enough credits to 'craft' the cosmetic
    Not Enough Credits:
    - '&cYou need &b{SURPLUSCREDITS} &cmore credits!'

# Global settings for GadgetsMenu 
Menu:

  # Should an item been given, 
  # which the player can right 
  # click to open the main Gadgets menu.
  Give Item: true

  # What should be the material of the join item?
  Material: '399:0'

  # In which slot should the item be on join (0 - 8)
  Slot: 4

  # What is the name of the join-item
  Name: '&aGadgetsMenu'

  # What is the lore of the join-item
  Lore:
  - '&7Credits: &b{CREDITS}'
  - ''
  - '&7Enjoy fun cosmetic features!'
  - '&7More stuff will be added over time,'
  - '&7make sure to check our update forums!'
  - '&7Thanks You for supporting our server.'

# In which worlds should GadgetsMenu be disabled
Disabled worlds:
- disableworld1
- disableworld2
- disableworld3

# Which cosmetics should be disabled for use
Disabled Cosmetics:
  Hats: false
  Particles: false
  Wardrobe: false
  Disco Armor: false
  Gadgets: false
  Pets: false
  Morphs: false
  Banners: false
  Emotes: false

# When should the GUI menu close
CloseInventory:

  # If a player clicks an item, for what it doesn't have permission
  No Permission: true

  # If the player selected a cosmetic
  Select: true

# Global settings for permisisons
Permission:

  # Should the permission be displayed in the lore of the item
  Show in Lore: true

  # What should happen if the player 
  # doesn't have permission for a cosmetic
  No Permission:

    # What should the item be, if the player hasn't permission to use it
    Material: '351:8'

    #Settings to play a sound
    Play Sound:

      # Should a sound be played if the player clicks a cosmetic, for which it doesn't have the required permission
      Enabled: true

      # What sound should be played
      Sound: ENTITY_ENDERMEN_TELEPORT

    # What should the lore be, if the player doesn't have the required permission
    Lore: ''

  # What should happen if the player does have the required permission to use the cosmetic
  Has Permission:
    
    #Settings to play a sound
    Play Sound:

      # Should a sound be played if the player selects a cosmetic
      Enabled: true

      # What sound should be played if the player clicks a cosmetic
      Sound: ENTITY_EXPERIENCE_ORB_PICKUP

    # What should the lore be if the player has the required permission to equip the cosmetic
    Lore: ''

# Should the plugin check for updates
Check Update: true

# Config version
Config Version: 7
```

### How to use Cosmetics yml files (Cosmetics folder)

In this sample I used the 'Hamburger Hat'
```
  # Don't change this!
  Hamburger:
    
    # What is the name of the cosmetic in it's menu
    Name: '&aHamburger Hat'

    # How much credits does it cost to craft it
    Credits: 12

    # Is it enabled
    Enabled: true
    
    # What is the lore of the item in it's menu
    Lore:
    - 'This is a hat with'
    - 'A Hamburger texture'
```

### How can I use colored item names?
```
    # Instead of just 'GadgetsMenu', put it between '' and enter your colorcode
    MainMenu: '&7GadgetsMenu'
```

Go to the [top](https://github.com/OnlyNoobDied/GadgetsMenu/wiki/Config/_edit#gadgetsmenu-configuration) of the page