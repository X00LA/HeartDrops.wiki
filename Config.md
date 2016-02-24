# Default Config

This is the default HeartDrops config file.
You can easily change the various variables by changing the numbers behind the entity name.
If you want to get hearts from other entities you can easily add them into the list like:

    - 'HORSE : 0.2 : 0 : 1 : 1'
***
or for PVP-Servers

    - 'PLAYER : 0.2 : 0 : 1 : 1'

## CONFIG

***

    #the material of the item(it will not be visible on the client)
    material: 'REDSTONE'
    #the chance for a double heal
    doubleHealChance: 0.2
    #the delay between the spawn of a heart particle
    particleTime: 15
    #the sound of an item pickup
    pickupsound: 'LEVEL_UP'
    #the volume of the pickup sound
    pickupvolume: 0.5
    #the pitch of the pickup sound
    pickuppitch: 0
    #the amount to heal the player
    healAmount: 1
    entities:
    #Pattern: entitytype : dropchance : minimum drop amount : maximumdropamount : maximum of hearts per item
      - 'ENDERMAN : 0.2 : 0 : 1 : 1'
      - 'CREEPER : 0.2 : 0 : 1 : 1'
      - 'ZOMBIE : 0.2 : 0 : 1 : 1'
      - 'PIG_ZOMBIE : 0.2 : 0 : 1 : 1'
      - 'SKELETON : 0.2 : 0 : 1 : 1'
      - 'GHAST : 0.2 : 0 : 1 : 1'
      - 'SPIDER : 0.2 : 0 : 1 : 1'
      - 'CAVE_SPIDER : 0.2 : 0 : 1 : 1'
      - 'SLIME : 0.2 : 0 : 1 : 1'
      - 'BLAZE : 0.2 : 0 : 1 : 1'
      - 'MAGMA_CUBE : 0.2 : 0 : 1 : 1'
      - 'WITCH : 0.2 : 0 : 1 : 1'
      - 'ENDERMITE : 0.2 : 0 : 1 : 1'
      - 'ENDER_DRAGON : 0.2 : 0 : 1 : 1'
      - 'WITHER : 0.2 : 0 : 1 : 1'
      - 'SILVERFISH : 0.2 : 0 : 1 : 1'