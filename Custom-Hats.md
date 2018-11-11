# Custom Hats

You are able to create your own hats in 'custom hats.yml' file. </p>
Make sure you have read the whole page before creating your own hats.
<p> </p>

- [Example](#example)
- [How to get a player's skin texture?](#how-to-get-a-players-skin-texture)

----

<p> </p>

## Example
```
# Please do not change this.
Custom-Hats:
  # This name will store in GadgetsMenu cache and use for mystery boxes, 
  # so do not use the same name!
  # The permission of the hat is 'gadgetsmenu.hats.steve'.
  Steve:

    # The name of hat.
    Name: '&aSteve Hat'

    # The price of hat.
    Mystery Dust: 12

    # The rarity of the hat.
    # Rarity: Common, Rare, Epic, Legendary
    Rarity: Common

    # This is the texture of the hat that are stored in Mojang's database.
    # Simply paste the url right here.
    Texture: http://textures.minecraft.net/texture/eb7af9e4411217c7de9c60acbd3c3fd6519783332a1b3bc56fbfce90721ef35

    # Set to true will able player's to equip it.
    Enabled: false

    # Can this hat found in mystery boxes?
    CanBeFound: true

    # Can player get this hat by purchasing it using mystery dust?
    Purchasable: true

    # The lore of hat.
    Lore: ''

  # This name will store in GadgetsMenu cache and use for mystery boxes, 
  # so do not use the same name!
  # The permission of the hat is 'gadgetsmenu.hats.sponge'.
  Sponge:

    # The name of hat.
    Name: '&aSponge Hat'

    # The price of hat.
    Mystery Dust: 12

    # The rarity of the hat.
    # Rarity: Common, Rare, Epic, Legendary
    Rarity: Common

    # The material of hat.
    # https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html
    # Material Format: [Material]:[Material Data]
    Material: SPONGE

    # Set to true will able player's to equip it.
    Enabled: false

    # Can this hat found in mystery boxes?
    CanBeFound: true

    # Can player get this hat by purchasing it using mystery dust?
    Purchasable: true

    # The lore of hat.
    Lore: ''
```

## How to get a player's skin texture?
You can get a player's skin texture using "Skin Texture finder".
 1) Install this software in your computer. [Link](https://www.dropbox.com/s/0kq5eelmw4vqefs/Skin%20Texture%20Finder.jar?dl=1)
 2) Type player's username or paste the "Give-Code" copied from [minecraft-heads.com](https://minecraft-heads.com).
 3) Copy the URL and paste it into the file.

Here is a sample of an URL
</p>

 http://textures.minecraft.net/texture/eb7af9e4411217c7de9c60acbd3c3fd6519783332a1b3bc56fbfce90721ef35
</p>

You just need to copy these thing into the file.
```
eb7af9e4411217c7de9c60acbd3c3fd6519783332a1b3bc56fbfce90721ef35
```