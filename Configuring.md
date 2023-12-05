```
# If true, will spawn the Pokemon with 2x the amount of normal HP for the added challenge
Double-HP=true
# Sets an EXP modifier for defeating a Totem, figured I gotta give the players SOME kind of reason to want to battle them
# I.e if 1.75 then the player's Pokemon will gain 1.75x the normal EXP they would have naturally earned for defeating a Totem
# Set to 0 to disable
EXP-Modifier=1.75
# Sets a modifier on the Pokemon's level, for the added challenge
# I.e. if 5, the Totem Pokemon will be 5 levels higher than the player's highest Pokemon
# Set to 0 to disable
Level-Modifier=5
# Sets the message sent to players when a Totem spawns
Message="&e&lTotem %pokemonName% &aappeared!"
# The color of the particles on the Totem
Particles="227, 230, 83"
Scale=2.5
Spawn-Chance=0.005
# Sets the chance that a Pokemon-specific Z-Crystal (like Eevium Z) drops from that species
# Set to 0 to disable, though I'm not sure why you would ever want to do that...
Special-Crystal-Drop-Chance=0.20
Tint="232, 200, 42"
Z-Crystal-Drop-Chance=0.50
```

This is the default configuration file for TotemPokemon. In here, we have a few values we can mess with.

There's not really much to go over in here, but I'll give an example scenario.

Let's say I wanted to make TotemPokemon have blue particles instead of the default yellow. That value is here:
```
# The color of the particles on the Totem
Particles="227, 230, 83"
```
Now if we head over to any source of RGB color generation (I personally use this one: https://g.co/kgs/dzqgwc) and just select a random blue (https://gyazo.com/0379dadf5c84df5b1a19a87d7c15beb9) all we have to do at this point is copy-paste the 3 numbers in the bottom left (under RGB) into the config file like so:
```
# The color of the particles on the Totem
Particles="50, 115, 168"
```
and then run the `/totems reload` command and bam, Totems will now have blue particle effects.

The same process can be applied to pretty much any value here in the config file. Find what you want to change, change it, save it, reload it and you're good to go!