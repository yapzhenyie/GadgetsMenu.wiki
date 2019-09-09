# Frequently Asked Questions

<p> </p>

- [General Issues](#general-issues)
- [Mystery Vault & Mystery Boxes](#mystery-vault--mystery-boxes)
---

<p> </p>

## General Issues
### Q: The plugin doesn't load correctly and shows this error.
```
Unsupported major.minor version 52.0
```
 - You may have using Java 1.7 or below, please install Java 1.8.

### Q: Morphs is not working?
 - To enable Morphs, you need to install these plugins. [Click-Here](https://github.com/OnlyNoobDied/GadgetsMenu/wiki/Morphs)

### Q: Why player doesn't get menu selector on join?
 - Players are required a permission to get menu selector. (gadgetsmenu.menuselector)

### Q: What are the commands?
 - Commands [Click-Here](https://github.com/OnlyNoobDied/GadgetsMenu/wiki/Commands)

### Q: What are the permissions?
 - Permissions [Click-Here](https://github.com/OnlyNoobDied/GadgetsMenu/wiki/Permissions)
 - Check permissions in-game by using command /gmenu permissions <commands|cosmetics>

### Q: How to enable MySQL database?
```
# This option allows you to set where
# player's data do you want to save.
# 
# Storages: 'file' or 'mysql'.
# 
# If you enable mysql, you need to setup MySQL infos.
Player-Data:
  Storage: mysql <-- set to 'mysql'
  MySQL:
    hostname: localhost
    username: root
    database: minecraft
    port: '3306'
    password: ''
```
 - Set the storage to 'mysql' and setup MySQL infos.

### Q: How can I use placeholders?
 - You need to install [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) plugin on your server.
 - [Placeholders](https://github.com/OnlyNoobDied/GadgetsMenu/wiki/Placeholders)

### Q: Can I run this plugin on a CraftBukkit server or any other server?
 - No, you can only run this plugin on a Spigot server.

### Q: What is the problem when player fails to get a cosmetic item from opening mystery boxes or purchase it using mystery dust?
 - GadgetsMenu Free version doesn't save unlocked cosmetic items in it's database, it only runs a command to add permission to that particular player. In order to do that, you need to change the command which depends on your permission plugin.
 - There's two parts of the command you need to change.
```
1) Cosmetic-Item-Purchase:(Can be found in 'config.yml' file)
     # This is the command when player purchase cosmetic items.
     # This command is depends on your permission plugin.
     Execute-Command: pex user {PLAYER} add {PERMISSION}

2) Mystery-Boxes: (Can be found in 'mystery boxes.yml' file)
     Execute-Command: pex user {PLAYER} add {PERMISSION}
```

 - For GroupManager plugin.
```
manuaddp {PLAYER} {PERMISSION}
```
 - For PermissionsEx plugin
```
pex user {PLAYER} add {PERMISSION}
```
 - For PowerfulPerms plugin
```
pp user {PLAYER} add {PERMISSION}
```
 - For LuckPerms plugin
```
lp user {PLAYER} permission set {PERMISSION}
```
 - For CloudNet permissions plugin
```
cperms user {PLAYER} add permission {PERMISSION}
```

### Q: How can I change the mystery dust storage?
 - Set the storage you want to use.
```
Cosmetic-Item-Purchase: (config.yml)
  # Set the storage where do you want to save mystery dust.
  # Available storages: 'file', 'mysql', 'coinsapi', 'playerpoints', 'vault'.
  Mystery-Dust-Storage: file
```
Link: [Coins-JasperJH](https://www.spigotmc.org/resources/coins.6169/), [CoinsAPI](https://www.spigotmc.org/resources/coinsapi-1-8-1-9-1-10-1-11-1-12.35150/), [PlayerPoints](https://dev.bukkit.org/projects/playerpoints), [Vault](https://dev.bukkit.org/projects/vault)

### Q: How to get a player's skin texture?
You can get a player's skin texture using "Skin Texture finder".
 1) Install this software in your computer. [Link](https://www.dropbox.com/s/0kq5eelmw4vqefs/Skin%20Texture%20Finder.jar?dl=1)
 2) Type player's username or paste the "Give-Code" copied from [minecraft-heads.com](https://minecraft-heads.com).
 3) Copy the URL and paste it into the file.

Here is a sample of an URL
</p>

 http://textures.minecraft.net/texture/eb7af9e4411217c7de9c60acbd3c3fd6519783332a1b3bc56fbfce90721ef35
</p>

### Q: Found a bug?
 - Report here. [Click-Here](https://github.com/OnlyNoobDied/GadgetsMenu/issues/new)

<p> </p>

## Mystery Vault & Mystery Boxes

<p> </p>

### Q: How to create a Mystery Vault?
 - Look at a block that you want be a Mystery Vault and run this command. 
```
/gmysteryboxes mode add-vault <name>
```

### Q: How to remove Mystery Vault?
 - Look at the block that you have created and run this command 
```
/gmysteryboxes mode remove-vault [vaultName|r={radius}]
```

### Q: How to give a player Mystery Boxes?
 - Quality: between 1 to 5.
 - Expiry Date: 'h' for hours, 'd' for days, 'm' for months, 'false' for no expired date.
 - Require Permission: true or false. Set to true will required for permission to open mystery box.
```
/gmysteryboxes give <player> <amount> [quality] [ex=7h/d/m/false] [reqperm=false]
```

### Q: How to give a player random quality Mystery Boxes?
 - Syntax: c:(<quality>:<chances>)
The quality of the box following by the chances to get it.
Note that you must fill up all the quality which is 1 to 5. Missing any of it will causing error.
```
/gmysteryboxes give <player> <amount> c:(1:40,2:30,3:25,4:15,5:10)
```

### Q: How to give a player mystery gifts?
 - Each pack contains 5 mystery boxes.
```
/gmysteryboxes gift <player> <pack>
```

### Q: Why can't non-op players open Mystery Vault?
 - "Set "spawn-protection" to '0' in your server.properties file"

### Q: Why are players unable to open a Mystery Box?
 - Situation 1: Player do not have the permission to open that box. ([Permissions](https://github.com/OnlyNoobDied/GadgetsMenu/wiki/Permissions#mystery-boxes-gadgetsmenumysteryboxesopen-top))
 - Situation 2: Player do not have the permission to use that mystery vault animation. ([Permissions](https://github.com/OnlyNoobDied/GadgetsMenu/wiki/Permissions#mystery-vault-animations-gadgetsmenuanimations-top))

### Q: Why do players get Mystery Boxes randomly?
 - There's a mystery box reward system which give player's mystery boxes every hour by default.
 - You can find this in `mystery boxes.yml` file.
```
  Mystery-Boxes-Reward:
    Enabled: true
    Chance-To-Get-Mystery-Box: 60
    Chance:
      One-Star: 5
      Two-Star: 10
      Three-Star: 60
      Four-Star: 20
      Five-Star: 5
    Play-Time:
      Hours: 0
      Minutes: 60
      Seconds: 0
    Message:
      One-Star: '&fYou found a &e✰&7✰✰✰✰ &fMystery Box!'
      Two-Star: '&fYou found a &e✰✰&7✰✰✰ &fMystery Box!'
      Three-Star: '&fYou found a &e✰✰✰&7✰✰ &fMystery Box!'
      Four-Star: '&fYou found a &e✰✰✰✰&7✰ &fMystery Box!'
      Five-Star: '&fYou found a &e✰✰✰✰✰ &fMystery Box!'
```