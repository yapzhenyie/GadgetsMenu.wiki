Raw config:

```
GadgetsMenu:
  Prefix: '&3GadgetsMenu &6» '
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
  Settings:
    Gadget-Slot: 5
    Max-Name-Pet-Length: 30
    Hat Name: '&eHat'
    Wardrobe Name: '&eWardrobe'
    DiscoArmor Name: '&eDisco Armor'
    Default Pet Name: '&b{PLAYER} Pet'
    Banner Name: '&eBanner'
    Emote Name: '&eEmote'
Player-Data:
  Use Database: false
  MySQL:
    hostname: localhost
    username: root
    database: minecraft
    port: '3306'
    password: password
Coin System:
  Enabled: true
  Enabled Cosmetics:
    Hats: true
    Particles: true
    Gadgets: true
    Pets: true
    Morphs: true
    Banners: true
    Emotes: true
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
CloseInventory:
  No Permission: true
  Select: true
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
Config Version: 7
```