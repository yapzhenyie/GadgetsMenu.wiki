## Multiverse 2 Core Sample Config
```
GadgetsMenu:
  Prefix: '&3GadgetsMenu &6» '
  GUI:
    MainMenu: GadgetsMenu
    Hats: Hats
    Particles: Particles
    Gadgets: Gadgets
    Pets: Pets
    Morphs: Morphs
    Banners: Banners
    Emotes: Emotes
    Cloaks: Cloaks
    Suits: Suits
    Wardrobe: wardrobe
    DiscoArmor: test
    Settings: Settings
  Settings:
    Gadget-Slot: 5
    Max-Name-Pet-Length: 30
    Hat Name: '&eHat'
    Default Pet Name: '&b{PLAYER} Pet'
    Banner Name: '&eBanner'
    Emote Name: '&eEmote'
    Wardrobe Name: '&elol'
    DiscoArmor Name: '&elol'
Player-Data:
  MySQL:
    hostname: localhost
    username: root
    database: cosmetics
    port: '3306'
    password: yapzhenyie20001217
  Database: false
Purchase System:
  Enabled: true
  Enabled Cosmetics:
    Hats: true
    Particles: true
    Gadgets: true
    Pets: true
    Morphs: true
    Banners: true
    Emotes: true
    Cloaks: true
  Run-Command: pex user {PLAYER} add {PERMISSION}
  Starter Mystery Dust: 0
  Lore:
    Enough Mystery Dust:
    - ''
    - '&eClick to craft for &b{MYSTERY_DUST} &eMystery Dust!'
    Not Enough Mystery Dust:
    - ''
    - '&cClick to craft for &b{MYSTERY_DUST} &cMystery Dust!'
    - '&cYou need &b{SURPLUS_MYSTERY_DUST} &cmore mystery dust!'
    Item Unpurchasable:
    - ''
    - '&cCan''t craft with mystery dust.'
  Storage: file
Menu Item:
  Give Item: true
  Able to Move: true
  Material: '399:0'
  Slot: 4
  Name: '&aGadgetsMenu'
  Lore:
  - '&7Credits: &b{CREDITS}'
  - ''
  - '&7Enjoy fun cosmetic features!'
  - '&7More stuff will be added over time,'
  - '&7make sure to check our update forums!'
  - '&7Thanks You for supporting our server.'
Enabled Worlds:
- world
- world_nether
- world_the_end
Disabled Cosmetics:
  Hats: false
  Particles: false
  Gadgets: false
  Pets: false
  Morphs: false
  Banners: false
  Emotes: false
  Cloaks: false
  Suits: false
  Wardrobe: false
  Disco Armor: false
CloseInventory:
  No Permission: true
  Select: false
Permission:
  Show in Lore: true
  No Permission:
    Material: '351:8'
    Play Sound:
      Enabled: true
      Sound: ENTITY_ENDERMEN_TELEPORT
    Lore: ''
  Has Permission:
    Play Sound:
      Enabled: true
      Sound: ENTITY_EXPERIENCE_ORB_PICKUP
    Lore: ''
Check Update: true
Auto Update: true
Config Version: 8
Coin System:
  Enabled: true
  Enabled Cosmetics:
    Hats: true
  Run Command: pex user {PLAYER} add {PERMISSION}
  Starter Credits: 0
  Lore:
    Enough Credits:
    - ''
    - '&eClick to craft for &b{CREDITS} &eCredits!'
    Not Enough Credits:
    - '&cYou need &b{SURPLUSCREDITS} &cmore credits!'
Menu:
  Give Item: true
  Material: '399:0'
  Slot: 4
  Name: '&aGadgetsMenu'
  Lore:
  - '&7Credits: &b{CREDITS}'
  - ''
  - '&7Enjoy fun cosmetic features!'
  - '&7More stuff will be added over time,'
  - '&7make sure to check our update forums!'
  - '&7Thanks You for supporting our server.'
Disabled worlds:
- disableworld1
- disableworld2
- disableworld3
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
```