# Mobs.yml
Here you can set the parameters of each entity, and ban some spawn reasons.
## Entities
Here you can add the entity names of every type of entity. By default, the plugin will add all existing entities disabled. You can see the [full list here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html). You can also add entities from mobs, if you don't know the internal name of the entity, you can [enable the debug mode](https://github.com/AnonymousDr/MobMoney/wiki/Config.yml#debug).
### money
You can set the amount of money to be given to the user. Formulas are allowed.

Parameters availables:
- damage: Amount of damage dealt by the killer to the entity
- LMlevel: Level of the entity according to [LevelledMobs](https://www.spigotmc.org/resources/levelledmobs.74304/)
- MMlevel: Level of the entity according to [MythicMobs](https://www.spigotmc.org/resources/%E2%9A%94-mythicmobs-free-version-%E2%96%BAthe-1-custom-mob-creator%E2%97%84.5702/)
- AuraMobsLevel: Level of the entity according to [AuraMobs](https://www.spigotmc.org/resources/auramobs-a-mob-levels-add-on-for-auraskills.94168/)
- money: Amount of money of the victim. This parameters only works for the entity type [PLAYER](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html#PLAYER)

[Click here to see all the available formulas.](https://github.com/AnonymousDr/MobMoney/wiki/Formulas)
### name
Name of the entity to display. You can set colors here.
### whenSpawnedBy
**[!] PAPER IS REQUIRED TO MAKE THIS TO WORK!**

Define a list of other amounts to give to the player when the entity has another spawn reason. You can see the [full list of spawn reasons here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/CreatureSpawnEvent.SpawnReason.html).
### minDamage
This field is optional and not showed by default. Here goes the required damage dealt to the entity to give money. Formulas are allowed.

Parameters availables:
- maxHealth: Mas health of the killed entity

[Click here to see all the available formulas.](https://github.com/AnonymousDr/MobMoney/wiki/Formulas)
### animations
This parameter is optional and not showed by default. You can detail some animations here.

[Click here to see more information](https://github.com/AnonymousDr/MobMoney/wiki/Animations).

### negativeValues
By default, not shown and it's false. If is set to true, negative values will be allowed. Otherwise, the minimum amount to give will be 0.

### customMessageOnKill
By default, not shown and it's null. If is set, when a player kills the entity, will show this custom message instead the message setted in the lang file.

Parameters available:
- %entity%: Name of the killed entity. Here will show the [name parameter](https://github.com/AnonymousDr/MobMoney/wiki/Mobs.yml#name).
- %reward%: The amount of money to give to the user formmated according to your Economy plugin.
- %rewardAbs%: The absolute amount of money to gove to the user, according to your Economy plugin. By absolute amount, it means that if the amount is negative, will show a positive amount (will remove the '-').
### withdrawMoney
This parameters is only available for the entity type [PLAYER](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html#PLAYER).

If true, the money to give to the killer, will be withdrawn from the victim.

### affectMultiplier
This parameters is only available for the entity type [PLAYER](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html#PLAYER).

If false, the multipliers given by permissions or from the strike system won't affect to the reward.

***
## payEntitiesSpawnedBy
**[!] PAPER IS REQUIRED TO MAKE THIS TO WORK!**

Here you can see a full list of spawn reasons, all reasons are enabled by default, but you can set to false to disable this. [Click here to see the full list with descriptions](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/CreatureSpawnEvent.SpawnReason.html).
## Sample
```yml 
entities:
  creeper:
    money: 1
    name: creeper
    minDamage: maxHealth/4
  skeleton:
    money: min(1, damage/3)
    name: skeleton
  zombie:
    money: 2
    name: zombie
    animations: # This overrides default animation
      sampleAnimation:
        animation: DROP_COINS
        format: '&2$&a%value%'
        amountDrops: money/2 # Max
        items:
        - GOLD_NUGGET
        order: RANDOM
        recollectableByEveryone: false
        autoPickUpInTicks: 0
        pickUpToPay: true
        silentMessageOnKill: true
        messageOnPickUp: '&aYou''ve got &9%money%&a for killing &6%entity%&a!'
  villager:
    money: -1
    name: villager
    negativeValues: true
    customMessageOnKill: '&cWhy!?!?? You''ve killed a %entity% and now you pay %rewardAbs%'
    animations:
      disablingAnimations:
        enabled: false # This overrides default animation, and disables all animations.
  player:
    withdrawMoney: true
    affectMultiplier: false
    money: min(0.2*money, 30) # Give the 20% of the victim's money, up to $30 
    name: player
  witch:
    money: 1
    name: witch
    whenSpawnedBy:
      LIGHTNING: 10
  elder_guardian:
    money: 0
    name: elder_guardian
  wither_skeleton:
    money: 0
    name: wither_skeleton
  stray:
    money: 0
    name: stray
  husk:
    money: 0
    name: husk
  skeleton_horse:
    money: 0
    name: skeleton_horse
  zombie_horse:
    money: 0
    name: zombie_horse
  armor_stand:
    money: 0
    name: armor_stand
  donkey:
    money: 0
    name: donkey
  mule:
    money: 0
    name: mule
  evoker:
    money: 0
    name: evoker
  vex:
    money: 0
    name: vex
  vindicator:
    money: 0
    name: vindicator
  illusioner:
    money: 0
    name: illusioner
  spider:
    money: 0
    name: spider
  giant:
    money: 0
    name: giant
  slime:
    money: 0
    name: slime
  ghast:
    money: 0
    name: ghast
  zombified_piglin:
    money: 0
    name: zombified_piglin
  enderman:
    money: 0
    name: enderman
  cave_spider:
    money: 0
    name: cave_spider
  silverfish:
    money: 0
    name: silverfish
  blaze:
    money: 0
    name: blaze
  magma_cube:
    money: 0
    name: magma_cube
  ender_dragon:
    money: 0
    name: ender_dragon
  wither:
    money: 0
    name: wither
  bat:
    money: 0
    name: bat
  endermite:
    money: 0
    name: endermite
  guardian:
    money: 0
    name: guardian
  shulker:
    money: 0
    name: shulker
  pig:
    money: 0
    name: pig
  sheep:
    money: 0
    name: sheep
  cow:
    money: 0
    name: cow
  chicken:
    money: 0
    name: chicken
  squid:
    money: 0
    name: squid
  wolf:
    money: 0
    name: wolf
  mushroom_cow:
    money: 0
    name: mushroom_cow
  snowman:
    money: 0
    name: snowman
  ocelot:
    money: 0
    name: ocelot
  iron_golem:
    money: 0
    name: iron_golem
  horse:
    money: 0
    name: horse
  rabbit:
    money: 0
    name: rabbit
  polar_bear:
    money: 0
    name: polar_bear
  llama:
    money: 0
    name: llama
  parrot:
    money: 0
    name: parrot
  zombie_villager:
    money: 0
    name: villager
  turtle:
    money: 0
    name: turtle
  phantom:
    money: 0
    name: phantom
  cod:
    money: 0
    name: cod
  salmon:
    money: 0
    name: salmon
  pufferfish:
    money: 0
    name: pufferfish
  tropical_fish:
    money: 0
    name: tropical_fish
  drowned:
    money: 0
    name: drowned
  dolphin:
    money: 0
    name: dolphin
  cat:
    money: 0
    name: cat
  panda:
    money: 0
    name: panda
  pillager:
    money: 0
    name: pillager
  ravager:
    money: 0
    name: ravager
  trader_llama:
    money: 0
    name: trader_llama
  wandering_trader:
    money: 0
    name: wandering_trader
  fox:
    money: 0
    name: fox
  bee:
    money: 0
    name: bee
  hoglin:
    money: 0
    name: hoglin
  piglin:
    money: 0
    name: piglin
  strider:
    money: 0
    name: strider
  zoglin:
    money: 0
    name: zoglin
  piglin_brute:
    money: 0
    name: piglin_brute
  axolotl:
    money: 0
    name: axolotl
  glow_squid:
    money: 0
    name: glow_squid
  goat:
    money: 0
    name: goat
  allay:
    money: 0
    name: allay
  frog:
    money: 0
    name: frog
  tadpole:
    money: 0
    name: tadpole
  warden:
    money: 0
    name: warden
  camel:
    money: 0
    name: camel
  sniffer:
    money: 0
    name: sniffer
general:
  payEntitiesSpawnedBy:
    natural: true
    jockey: true
    chunk_gen: true
    spawner: true
    egg: true
    spawner_egg: true
    lightning: true
    build_snowman: true
    build_irongolem: true
    build_wither: true
    village_defense: true
    village_invasion: true
    breeding: true
    slime_split: true
    reinforcements: true
    nether_portal: true
    dispense_egg: true
    infection: true
    cured: true
    ocelot_baby: true
    silverfish_block: true
    mount: true
    trap: true
    ender_pearl: true
    shoulder_entity: true
    drowned: true
    sheared: true
    explosion: true
    raid: true
    patrol: true
    beehive: true
    piglin_zombified: true
    spell: true
    frozen: true
    metamorphosis: true
    duplication: true
    command: true
    custom: true
    default: true
```