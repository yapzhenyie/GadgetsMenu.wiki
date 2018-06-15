# Custom Emotes

You are able to create your own emotes in 'custom emotes.yml' file. </p>
Make sure you have read the whole page before creating your own emotes.
<p> </p>

- [Example](#example)
- [How to get a player's skin texture?](#how-to-get-a-players-skin-texture)

----

<p> </p>

## Example
```
# Please do not change this.
Custom-Emotes:
  # This name will store in GadgetsMenu cache and use for mystery boxes, 
  # so do not use the same name!
  # The permission of the emote is 'gadgetsmenu.emotes.slimes'.
  Slimes:

    # The name of emote.
    Name: '&aSmiles Emote'

    # The price of emote.
    Mystery Dust: 10

    # The cooldown timer of using emote once.
    Cooldown: 10

    # The rarity of the emote.
    # Rarity: Common, Rare, Epic, Legendary
    Rarity: Common 

    # Shows a hologram on the top of the player.
    Hologram:
      Enabled: false
      Text: ''

    # This is the texture of the hat that are stored in Mojang's database.
    # Simply paste the url right here.
    Texture: http://textures.minecraft.net/texture/60c432cbc490a8af6e9dfeb28095c0a0ec79fff705fb184674d1e743bd05baa

    # Set to true will able player's to equip it.
    Enabled: false

    # Can this particle found in mystery boxes?
    CanBeFound: true

    # Can player get this hat by purchasing it using mystery dust?
    Purchasable: true

    # How many ticks should wait before shows the next frame?
    # 20 ticks = 1 second
    TicksPerFrame: 5

    # The frames of emote.
    # Frames syntax: '<The amount of the frames>:<texture>'
    Frames:
    - 5:264614ad4bb2eb61b06b1a8b5d57f02448a975a8217ec16571f87c49227cbd
    - 1:60c432cbc490a8af6e9dfeb28095c0a0ec79fff705fb184674d1e743bd05baa
    - 11:41ac21d93ce17f2b7ee2e0e07a983eeb4a539e341ce5c77c36c722f77a2235
    - 1:4168b716281635ceafc3268dfa7d5f46466c8032e11c1cfb7db711a9f647d
    - 11:41ac21d93ce17f2b7ee2e0e07a983eeb4a539e341ce5c77c36c722f77a2235
    - 1:4168b716281635ceafc3268dfa7d5f46466c8032e11c1cfb7db711a9f647d
    - 3:41ac21d93ce17f2b7ee2e0e07a983eeb4a539e341ce5c77c36c722f77a2235

    # The lore of emote.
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