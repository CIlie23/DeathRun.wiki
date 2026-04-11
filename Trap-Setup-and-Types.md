# Welcome to Traps 101!
![trapexmaple](https://github.com/CIlie23/DeathRun/blob/ver/latest/.github/assets/image/trap.gif)

 
On this page you will learn about the **5 traps**, yea you heard it, there are **5 available traps** in the plugin that can be used to spice up the gameplay or something idk.

### Table of Contents:
   * [Before we start:](#before-we-start)
   * [Appearing Blocks Trap:](#appearing-blocks-trap)
   * [Arrows Trap Example:](#arrows-trap-example)
   * [Disappearing Blocks:](#disappearing-blocks)
   * [Particles Example](#particles-example)
   * [TNT Trap Example](#tnt-trap-example)

> [!IMPORTANT]
> Make sure you have installed **WorldEdit** if you haven't! It is required for **ALL THE TRAPS** in this plugin!

> [!WARNING]
>Also all the `/dr trap add` commands **HAVE to be typed while looking at a button, otherwise, it won't work!**

## Before we start:
The command for adding traps looks something like this:
```
/dr trap add <trap type> <argument>
```
Not all trap types require the ```<argument>``` and some of the traps require more arguments than the others. Everything will be explained in the examples below! 

You can list all the traps in the map by typing:
```
/dr trap list
```
You can also teleport and delete the traps from the menu that appears

## Appearing Blocks Trap:
![appearing blocks](https://github.com/CIlie23/DeathRun/blob/ver/latest/.github/assets/image/appearingblocks.gif)

This is the most basic out of the bunch and it does exactly what it says (it makes blocks appear in case you haven't figured it out lol). Here's how you can set it up:
1. Select your desired area with WorldEdit using the [Wooden Axe](https://minecraft.wiki/w/Wooden_Axe) If you see "First position set" and "Second position set" you're good to go
2. Type the following command while looking at a button:

```
/dr trap add APPEARINGBLOCKS COBWEB
```

> [!TIP]
You can put ANY block instead of `COBWEB` and a list of available blocks can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)


## Arrows Trap Example:
![arrows example](https://github.com/CIlie23/DeathRun/blob/ver/latest/.github/assets/image/arrows.gif)

This one easy to setup, so here's what you gotta do:
1. Place a row of [Dispensers](https://minecraft.wiki/w/Dispenser)
2. Select the [Dispensers](https://minecraft.wiki/w/Dispenser) with WorldEdit using the [Wooden Axe](https://minecraft.wiki/w/Wooden_Axe) If you see "First position set" and "Second position set" you're good to go!
3. Type the following command while looking at a button:
```
/dr trap add ARROWS
```

## Disappearing Blocks:
![disappearing blocks](https://github.com/CIlie23/DeathRun/blob/ver/latest/.github/assets/image/disappearingblocks.gif)

There's nothing more evil than dragging someone's rug from under their toes or something, and since water is deadly, here's how you can make it so that players fall to their death in water:

1. Select your desired area with WorldEdit using the [Wooden Axe](https://minecraft.wiki/w/Wooden_Axe) If you see "First position set" and "Second position set" you're good to go
2. Type the following command while looking at a button:
```
/dr trap add DISAPPEARINGBLOCKS 
```

## Particles Example
![Particles example](https://github.com/CIlie23/DeathRun/blob/ver/latest/.github/assets/image/particles.gif)
This command spawns particles that damage the player upon coming in contact, here's how you can set it up:

1. Select your desired area with WorldEdit using the [Wooden Axe](https://minecraft.wiki/w/Wooden_Axe) If you see "First position set" and "Second position set" you're good to go
2. Type the following command while looking at a button:
```
/dr trap add PARTICLES FLAME 10 0.5
```

What do the required parameters actually mean:

* ```<particle>``` - a valid Bukkit particle name like FLAME
* ```<count>``` - number of particles, e.g. 10
* ```<offset>``` - spread radius, e.g. 0.5

>[!TIP]
> You can put ANY particle in ```<particle>``` and a list of available particles can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html)

## TNT Trap Example:
![tnt](https://github.com/CIlie23/DeathRun/blob/ver/latest/.github/assets/image/tnt.gif)
Last but not least the TNT trap which is the most _explosive_ of the bunch. Here's how you set it up:

1. Select your desired area with WorldEdit using the [Wooden Axe](https://minecraft.wiki/w/Wooden_Axe) If you see "First position set" and "Second position set" you're good to go
2. Type the following command while looking at a button:
```
/dr trap add TNT
```

