### Q: The plugin doesn't load correctly and show this errors.
```
Unsupported major.minor version 52.0
```
 - You may have using 1.7 java or below, please install 1.8 java.

### Q: Morphs is not working?
 - Morphs only support 1.8~1.11 spigot.
 - To enable Morphs, you need to install these plugins. [Click-Here](https://github.com/OnlyNoobDied/GadgetsMenu/wiki/Morphs)

### Q: What are the commands?
 - Commands [Click-Here](https://github.com/OnlyNoobDied/GadgetsMenu/wiki/Commands)

### Q: What are the permissions?
 - Permissions [Click-Here](https://github.com/OnlyNoobDied/GadgetsMenu/wiki/Permissions)
 - Check permissions in-game by using command /gmenu permissions <commands|cosmetics>

### Q: How to enable MySQL database?
```
Player-Data:
  Database: true <-- set to true
  MySQL:
    hostname: localhost
    username: root
    database: minecraft
    port: '3306'
    password: password
```
 - If you connected to database, you will receive this message.
```
Successful connect to database.
```
 - If you failed to connected to database, you will receive this message.
```
Failed to connect to the database!
```

### Q: How can I hook Mystery Dust to Vault/PlayerPoints/File or MySQL database?
```
Purchase System:
  Storage: file/mysql/vault/playerpoints
```
 - Set the storage what you want to hook.

 - If you hooked Mystery Dust, you will receive this message.
```
[MysteryDust] MySQL database hooked.
```

### Q: What is purchase system?

### Q: How can I use placeholders?
 - You need to installed [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) plugin on your server.
 - Placeholders:
   + %gadgetsmenu_mystery_dust% : The amount of mystery dust.
   + %gadgetsmenu_mystery_boxes% : The amount of mystery boxes.
   + %gadgetsmenu_pet_name% : The name of the pet.

### Q: Can I run this plugin on CraftBukkit server or any other server?
 - No, you can only run this plugin on Spigot server.

### Q: What is the problem when player failed to get cosmetics item from opening mystery boxes or purchase it using mystery dust?
You need to change the command that depends on your permissions plugin.
 - There's two parts you need to change
```
1)Purchase System:
    Run-Command:

2)Mystery Box:
    Run-Command:
```

 - If you're using GroupManager plugin.
```
Run-Command: manuaddp {PLAYER} {PERMISSION}
```
 - If you're using PermissionsEx plugin.
```
Run-Command: pex user {PLAYER} add {PERMISSION}
```

### Q: How can I use Mystery Dust commands?
| Commands | Aliases | Command explanation | Permissions |
| ------------- | :-------------: |:-------------:|:-----:|
| /mysterydust add [player] [amount] | none | Add mystery dust to a player. | gadgetsmenu.mysterydust.add |
| /mysterydust check [player] | none | Check current mystery dust of a player. | gadgetsmenu.mysterydust.check |
| /mysterydust pay [player] [amount] | transfer | Transfer mystery dust to a player. | gadgetsmenu.mysterydust.pay |
| /mysterydust remove [player] [amount] | none | Remove mystery dust from a player. | gadgetsmenu.mysterydust.remove|
| /mysterydust set [player] [amount] | none | Sets a player's mystery dust. | gadgetsmenu.mysterydust.set |

## Mystery Vault
### Q: How to create Mystery Vault?
 - Look at a block that you want be Mystery Vault and run a command "/mysteryboxes mode add-vault <name>".

### Q: How to remove Mystery Vault?
 - Look at the block that you have created and run command "/mysteryboxes mode remove-vault".

### Q: How to give player Mystery Boxes?
 - "/mysteryboxes give [player] [amount] [quality]"
 - Quality: between 1 to 5.

### Q: Found a bug?
 - Report here. [Click-Here](https://github.com/OnlyNoobDied/GadgetsMenu/issues/new)

### Q: Non-op players can't open Mystery Boxes?
 - "Set "spawn-protection" to '0' in your server.properties file"