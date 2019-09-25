# Custom Particles

You are able to create your own particles in 'custom particles.yml' file. </p>
Make sure you have read the whole page before creating your own particles.
<p> </p>

- [Example](#example)
- [Particle Effects](#particle-effects)

----

<p> </p>

## Example
```
# Please do not change this.
Custom-Particles:
  # This name will store in GadgetsMenu cache and use for mystery boxes, 
  # so do not use the same name!
  # The permission of the particle is 'gadgetsmenu.particles.endrod'.
  End Rod:

    # The name of particle.
    Name: '&5End Rod Particle'
    
    # The material of particle that will show in gui menu.
    # https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html
    # Material Format: [Material]:[Material Data]
    Material: END_ROD

    # The price of particle.
    Mystery Dust: 32

    # The rarity of the particle.
    # Rarity: Common, Rare, Epic, Legendary
    Rarity: Epic

    # Particle Effects: https://github.com/OnlyNoobDied/GadgetsMenu/wiki/Particle-Effects
    Effect: END_ROD

    # Set to true will able player's to equip it.
    Enabled: false

    # Can this particle found in mystery boxes?
    CanBeFound: true

    # Can player get this hat by purchasing it using mystery dust?
    Purchasable: true

    # The lore of particle.
    Lore:
      Locked: ''
      Unlocked: ''
```

## Particle Effects
Here is a list of particle effects.</p>
You can only use the particle effects that are available in your server. If you're using spigot 1.8 server, you're not able to use 1.9 particle effects.
https://github.com/OnlyNoobDied/GadgetsMenu/wiki/Particle-Effects

