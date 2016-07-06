GadgetsMenu:
  Prefix: '&3GadgetsMenu &6» '
  GUI:
    MainMenu: GadgetsMenu
    Hats: Hats
    Particles: Particles
    Wardrobe: Wardrobe
    DiscoArmor: DiscoArmor
    Gadgets: Gadgets
    Pets: Pets
    Morphs: Morphs
    Banners: Banners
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
    Wardrobe: true
    DiscoArmor: true
    Gadgets: true
    Pets: true
    Morphs: true
    Banners: true
  Run Command: pex user {PLAYER} add {PERMISSION}
  Starter Credits: 200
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
  Name: '&cGadgetsMenu &bMenu &7(Right-Click)'
  Lore:
  - ''
  - '&7Enjoy fun cosmetic features!'
  - '&7More stuff will be added over time,'
  - '&7make sure to check our update forums!'
  - '&7Thanks You for supporting our server.'
Sign:
  Line 1: '&e[&cGadgets&bMenu&e]'
Disabled worlds:
- disableworld1
- disableworld2
- disableworld3
Disabled Cosmetics:
  Hats: false
  Particles: false
  Wardrobe: false
  DiscoArmor: false
  Gadgets: false
  Pets: false
  Morphs: false
  Banners: false
Quit Game:
  ClearInventory: false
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
Items:
  Go Back:
    Name: '&eGo Back'
    Material: '262:0'
    Show: true
    Lore: ''
  Previous Page:
    Name: '&ePrevious Page'
    Material: '262:0'
    Lore: ''
  Next Page:
    Name: '&eNext Page'
    Material: '262:0'
    Lore: ''
  Already Selected:
    Show in Lore: true
    Lore:
    - ''
    - '&7Already selected'
  Click To Select:
    Show in Lore: true
    Lore:
    - ''
    - '&eClick To Select'
SignUsage:
- '&3Usage &6» &3GadgetsMenu Sign'
- '&fLine 1: &e[GadgetsMenu]'
- '&fLine 2: &eMenu&f, &eHats&f, &eParticles&f, &eWardrobe....'
- '&fLine 3: &ecustomize'
- '&fLine 4: &ecustomize'
- You can use Color Code(&) when you edit the sign.
Messages:
  No Permission: '&cYou do not have the required permission &3(&b{PERMISSION}&3)&c!'
  Get-Version: '&b{PLUGIN} &3is running &b{VERSION} &3version by OnlyNoobDied.'
  Create-Sign: '&3Successful create &b{SIGN} &3sign.'
  Break-Sign: '&3Successful break &b{SIGN} &3sign.'
  Disabled World: '&cYou do not have permission to do that on this world!'
  Player Not Found: '&cPlayer not found!'
  Add Menu: '&3GadgetsMenu Menu added into your inventory.'
  Select Hat: '&eYou selected {HAT}&e.'
  Select Particle: '&eYou selected {PARTICLE} &eparticle.'
  Select Pet: '&eSpawned your {PET} &epet.'
  Select Morph: '&eYou selected {MORPH} &emorph.'
  Select Banner: '&eYou selected {BANNER}&e.'
  Cooldown: '&cYou must wait &b{COOLDOWN}s &cbefore using this!'
  Is Not Morphed: '&cYou are not currently morphed!'
  Reset Hat: '&eReset your Hat.'
  Reset Particle: '&eReset your Particle.'
  Reset Wardrobe: '&eReset your Wardrobe.'
  Reset DiscoArmor: '&eReset your DiscoArmor.'
  Reset Gadget: '&eReset your Gadget.'
  Reset Pet: '&eReset your Pet.'
  Reset Morph: '&eReset your Morph.'
  Reset Banner: '&eReset your Banner.'
  No Pet Spawned: '&cYou don''t currently have a pet spawned!'
  Pet Name Too Long: '&cThis name is too long!'
  Purchase Is Disabled: '&cPurchase feature has been disabled!'
  Not Enough Credits: '&cSorry, you don''t have enough Credits to buy this item! You
    can buy more at www.spigotmc.org!'
Reset Button:
  Reset Cosmetics:
    Name: '&3Reset Cosmetics'
    Material: '95:14'
    Lore:
    - '&7Clear all active cosmetics!'
    Play Sound:
      Enabled: true
      Sound: ENTITY_EXPERIENCE_ORB_PICKUP
  Reset Hat:
    Name: '&3Reset Hat'
    Material: '95:14'
    Lore: ''
    Play Sound:
      Enabled: true
      Sound: ENTITY_EXPERIENCE_ORB_PICKUP
  Reset Particle:
    Name: '&3Reset Particle'
    Material: '95:14'
    Lore: ''
    Play Sound:
      Enabled: true
      Sound: ENTITY_EXPERIENCE_ORB_PICKUP
  Reset Wardrobe:
    Name: '&3Reset Wardrobe'
    Material: '95:14'
    Lore: ''
    Play Sound:
      Enabled: true
      Sound: ENTITY_EXPERIENCE_ORB_PICKUP
  Reset DiscoArmor:
    Name: '&3Reset Disco Armor'
    Material: '95:14'
    Lore: ''
    Play Sound:
      Enabled: true
      Sound: ENTITY_EXPERIENCE_ORB_PICKUP
  Reset Gadget:
    Name: '&3Reset Gadget'
    Material: '95:14'
    Lore: ''
    Play Sound:
      Enabled: true
      Sound: ENTITY_EXPERIENCE_ORB_PICKUP
  Reset Pet:
    Name: '&3Reset Pet'
    Material: '95:14'
    Lore: ''
    Play Sound:
      Enabled: true
      Sound: ENTITY_EXPERIENCE_ORB_PICKUP
  Reset Morph:
    Name: '&3Reset Morph'
    Material: '95:14'
    Lore: ''
    Play Sound:
      Enabled: true
      Sound: ENTITY_EXPERIENCE_ORB_PICKUP
  Reset Banner:
    Name: '&3Reset Banner'
    Material: '95:14'
    Lore: ''
    Play Sound:
      Enabled: true
      Sound: ENTITY_EXPERIENCE_ORB_PICKUP
Check Update: true
Config Version: 6
Import-ConfigMessages-On-Reload: true