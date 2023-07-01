# Animations
Every animation has to have a key name. The key name is just a name to order the animation, you have to write a name that you can understand.

[ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/) is required to make this to work.

Every animation needs some parameters that will be explained here:
## General parameters
### enable
By default true, if is false, the animation will be disabled.
### animation
Name of the animation. Animation availables:
- [HOLOGRAM](https://github.com/AnonymousDr/MobMoney/wiki/Animations#hologram)
- [DROP_COINS](https://github.com/AnonymousDr/MobMoney/wiki/Animations#drop_coins)
- [DROP_ITEMS](https://github.com/AnonymousDr/MobMoney/wiki/Animations#drop_items)
***
## HOLOGRAM
The hologram is an armor stand that shows a text to the user. The armor stand is an _illusion_, and is not spawned in the real world map.

This is the parameters to show for this animation:
### format
Text to show after entity is killed.
### velocity
Speed of the armor stand to move vertically. The velocity is in blocks by ticks. In some versions the velocity may diferent, like blocks/second.
### ticksToDestroy
Amount of ticks to despawn the text (armor stand).
### offsetY
Initial elevation of the text (armor stand) vertically when spawning when the entity is killed.
***
## DROP_COINS
Animation of coins dropping. The dropped items is just an illusion. The user will see dropping items, the plugin will manipulate the connection between the server and the client to manipulate the packets and show other items to the user. The real dropped items are signed books, and this plugin will manipulate the packets sended to the client with the configured items. This is designed to avoid to get the real coins dropped. If the user gets the real dropped signed book by a bug, the plugin has sytems to remove this internal items.

After this explanation, I will explain the parameters to configure this animation:
### amountDrops
Amount of drops. The reward will be divided between the amount of drops. Formulas are available.

Variables available: 
- money: Amount of money to give to the user.

[Click here to see all the available formulas.](https://github.com/AnonymousDr/MobMoney/wiki/Formulas)
### items
Items to drop. You have to use the following format:`<Amount> <Material> [tag]`

You can see the [full material list here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).
### order
Order to drop the items of the list. Since the amount of drops may be different of the number of listed items, the order can be one of the followings:
- ORDERED: For a list of 2 items, and 3 items to drop, will drop the first item of the list, then the second, then the first one again.
- RANDOM: Random order.
### recollectableByEveryone
If is true, everyone will be able to collect the dropped coin. Otherwise, only the killer will be available to pick up the coin.
### pickUpToPay
If is true, the money won't be given until the player pick ups the item. If is false, the money will be given to the killer when the entity is killed.

If this value is set to true, and the parameter `recollectableByEveryone` is set to false, the player that pick ups the item, will get the money.
### autoPickUpInTicks
Ticks to autopickup the item to the killer. If is set to 0, this feature will be disabled. 1 second is 20 ticks if the server has 20TPS.
### silentMessageOnKill
If this is set to true, the killer won't receive the message of killing an entity.
### messageOnPickUp
The message to send to the player who pick ups the dropped coin.

Available parameters:
- %money%: Money got from the entity. This is the sum of the dropped coins that has been pick-up of this player.
- %entity%: Name of the entity killed. the value of this parameter can be changed [here](https://github.com/AnonymousDr/MobMoney/wiki/Mobs.yml#name).
### sound
This parameter is optional, and is the sound to play to the user when pick ups the dropped item.
- name: Name of the sound. You can see the [full list here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html).
- pitch: Sound' pitch. 1 by default.
- volume: Sound' volume. 1 by default.
***
## DROP_ITEMS
### damageRequired
Damage required to start this animation. Formulas are available.

Variables available:
- maxHealth: Maximum health of the killed entity

[Click here to see all the available formulas.](https://github.com/AnonymousDr/MobMoney/wiki/Formulas)
### recollectableByEveryone
If this is set to true, everyone will be available to pick up the dropped item. Otherwise, only the killer will be available to get the dropped item.
### drops
Full list of items to drop. You have to use the following format:`<Amount> <Material> [tag]`
***
## Sample
```yml
  coinsSample:
    animation: DROP_COINS
    format: '&2$&a%value%'
    amountDrops: 3
    items:
    - 1 DIAMOND {Enchantments:[{id:unbreaking,lvl:1}]}
    - 2 EMERALD
    order: RANDOM
    sound:
      name: BLOCK_NOTE_BLOCK_PLING
      pitch: 1.9
      volume: 1
    recollectableByEveryone: true
    autoPickUpInTicks: 0
    pickUpToPay: true
    silentMessageOnKill: true
    messageOnPickUp: '&aYou''ve got &9%money%&a for killing &6%entity%&a!'
  hologramSample:
    animation: HOLOGRAM
    format: '&6%money%'
    velocity: 0.025
    ticksToDestroy: 60
    offsetY: 1.5
  dropItemsSample:
    animation: DROP_ITEMS
    damageRequired: maxHealth/4
    recollectableByEveryone: false
    drops:
    - 2 stick```