# Config.yml
The configuration file has the global parameters of the plugin.
### notificationsInActionBar
This allows to send message like this:

![image](https://github.com/AnonymousDr/MobMoney/assets/18268517/c2450233-be72-4fb6-a1fa-8151a15911df)

If disabled, messages will be sended via chat
### disabledWorlds
A list of worlds where the plugin won't work. You can set this config as: `disabledWorlds: [world1, world2, world3, ...]`
### debug
This is a developer feature. His main function is to print the name of the killed entities.
This can be useful if you have a modded server and you need to know the internal entity names.
### Language
You can set your own language for the plugin. The names will be readen from MobMoney/language/<Language>.yml
### DisableCreative
If enabled, you won't get any money from any entity if you are in creative.
***
## Timer
This limits the amount of entities that you can get money from by the time.
### maxKills
Maximum number of entities that you can get money from in the specified time.
### resetTimeInSeconds
This defines the amount to seconds to pass to reset the timer.
***
## dailyLimit
This defines the maximum amount of money. Every amount it's saved and the data will expire after 24 hours, allowing to get more money.
***
## defaultAnimations
The animations to show for the entities with no animations configured.
You can see more information about animations [clicking here](https://github.com/AnonymousDr/MobMoney/wiki/Animations).
***
## Hooks
This plugin has soft-depends with other plugins, you can disable this connections here. If it's enabled and the plugin it's not found, will act as if it were disabled in the config.

## Sample
```yml
notificationsInActionBar: true
disabledWorlds: []
debug: false
Language: English
DisableCreative: false
Timer:
  enable: false
  maxKills: 20
  resetTimeInSeconds: 30
dailylimit:
  enabled: false
  limit: 300
defaultAnimations:
  coinsSample:
    enabled: false
    animation: DROP_COINS
    format: '&2$&a%value%'
    amountDrops: 3
    items:
    - 1 DIAMOND {Enchantments:[{id:unbreaking,lvl:1}]}
    - 2 EMERALD
    order: RANDOM
    recollectableByEveryone: true
    autoPickUpInTicks: 0
    pickUpToPay: true
    silentMessageOnKill: true
    messageOnPickUp: '&aYou''ve got &9%money%&a for killing &6%entity%&a!'
  hologramSample:
    enabled: false
    animation: HOLOGRAM
    format: '&6%money%'
    velocity: 0.025
    ticksToDestroy: 60
    offsetY: 1.5
  dropItemsSample:
    enabled: false
    animation: DROP_ITEMS
    damageRequired: maxHealth/4
    recollectableByEveryone: false
    drops:
    - 2 stick
hooks:
  CrackShot: true
  MyPets: true
  MythicMobs: true
  LevelledMobs: true
```