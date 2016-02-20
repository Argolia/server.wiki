[![Vampire Logo](https://www.massivecraft.com/wp-content/uploads/2015/01/Vampire-logo-1600x700.png)](https://www.massivecraft.com/vampire)
_Credit for documentation below goes to massivecraft.com_

# Contents
1. [Intro](#intro)
2. [Vampires](#vampires)
3. [Commands](#commands)
4. [The Dark Disease](#the-dark-disease)
5. [The Altars of Darkness and Light](#the-altars-of-darkness-and-light)
  1. [Altar of Darkness](#altar-of-darkness)
  2. [Altar of Light](#altar-of-light)
6. [Offer and Accept Blood](#offer-and-accept-blood)
7. [The Vampire Dining Table](#the-vampire-dining-table)
8. [The Sun](#the-sun)
9. [Bloodlust](#bloodlust)
10. [Night Vision](#night-vision)
11. [Stakes and Holy Water](#stakes-and-holy-water)

# Intro
Ancient powers of true light and darkness have awoken. Through the use of altars these powers tap into our dimension, in recent times the darkness has gained a stronger connection. It spreads as an infectious disease that only the altars of light and holy water can cure. Those who embrace the dark disease are granted the powerful curse of Vampirism.

Anyone can become a vampire, but do you want to? During daytime vampires cower from sunlight. During the night the humans reach for their holy water and wooden stakes as the vampires roam the lands with inhuman strength, speed and levitation-powers. Driven by their endless bloodlust, they devour all living in their way.

# Vampires
* are destroyed by sunlight.
* are extremely vulnerable to wood and holy water.
* spreads the dark disease through combat and exchanging their own blood.
* kill and drink blood instead of eating food.
* regenerate health quickly at the expense of food level.
* won’t be attacked by monsters unless the vampire attacks first.
* take no fall or suffocation damage.
* deal 25% more damage during close combat.
* have stationary food level unless in bloodlust mode.
* move faster, jump higher and deal 50% more damage during bloodlust.

# Commands
* /v ?,h,help [page=1]
* /v s,show [player=you] Show player info
* /v b,bloodlust [bool=flip] use bloodlust (SpoutCraft Hotkey “V”)
* /v i,intend [bool=flip] use intent to infect
* /v n,nightvision [bool=flip] use nightvision
* /v o,offer <playername> [amount=4.0] offer blood to someone
* /v a,accept accept blood offer
* /v shriek shriek (SpoutCraft Hotkey “X”)
* /v v,version Show plugin version and information.
* /v l,list [page=1] list vampires and infected
* /v set set player attributes

# The Dark Disease
The dark disease is not to be confused with Vampirism. The dark disease will make you sicker and sicker until you finally turn into a vampire. This will take around 3 in-game day-night cycles. Use /v s,show to see your current state of disease.

To contract the disease you can use an altar of darkness. You also risk infection if you accept a blood offer from a vampire or engage in close-combat with one. Vampires may decide if they intend to infect during combat or not. For each attack (from either you or the vampire) the risk is 5% with intent and an 0.3% without (/v i,intend).

To stop the disease you can use an altar of light or holy water (sparkling splash potion). The disease will not reset if you log off or die.

To cure actual vampirism you need to use an altar of light.

# The Altars of Darkness and Light
To use an altar you right-click the main block (gold or lapis lazuli). Altars can be built by anyone. The altars are made of the main block and some secondary blocks. The vampire plugin makes dead bushes and web easily obtainable. A web drops a web on destruction and a bush drops a bush.

##Altar of Darkness
![](https://www.massivecraft.com/wp-content/uploads/2011/07/altarOfDarkness-1024x640.jpg)
This is just an example. Your altar can have a different design

A Gold Block with these blocks within a 10 block radius:

30 Obsidian
5 Web
5 Dead Bush (Go to a desert. Find a dead bush. Hit it with your fist.)
2 Diamond Block
The altar of darkness can be used to contract the dark disease that after a while will turn you into a vampire (you will not turn instantly). To activate the altar you need these items in your inventory:
1 Mushroom Soup,10 Bone, 10 Sulphur / Gunpowder, 10 Redstone

##Altar of Light
![](https://www.massivecraft.com/wp-content/uploads/2011/07/altar_of_light-1024x640.jpg)
This is just an example. Your altar can have a different design

A Lapis Lazuli Block with these blocks within a 10 block radius:

30 Glowstone
5 Yellow Flower
5 Red Rose
2 Diamond Block
The altar of light removes the dark disease for free. To cure yourself from vampirism you need these items: 1 Water Bucket,1 Diamond, 20 Sugar, 20 Wheat.

To create holy water you need these items in your inventory: 1 Water Bottle, 1 Lapis Lazuli Dye and you can’t be a vampire. Only non vampires can create holy water.

# Offer and Accept Blood
Anyone (both vampires and humans) can use the commands /v o,offer and /v a,accept to trade blood. What you actually trade is food-level. This way vampires can have “blood-slaves”. It’s also a way to transfer the dark disease. You can at most offer 20 (all your blood). If you offer all 20 the infection risk is 100%. If you offer 4 the risk is 20% etc.

Drinking blood from others is visible to those within 7 block. If you want to keep your vampirism secret you must thus avoid drinking blood in crowded areas.

Finally we suggest you try drinking blood from yourself.
Try /v offer yourOwnPlayerName


# The Vampire Dining Table
![](http://i.imgur.com/cW3hNO9.png)

# The Sun
The Sun is the main vampire dis-advantage. When vampires are exposed to sunlight their body temperature will increase fast. Vampires simply can’t stand sunlight.

![](http://i.imgur.com/K4dGxsE.png)

Vampires can see their temperature and irradiation/exposure level at any time using the command /v s,show. In full cover the irradiation/exposure is -20 which means the vampire is cooling down. Irradiation is calculated using this formula: irradiation/exposure = sun * terrain * armor – 20

Sun is calculated as a value between 0 and 100. It depends on the time of the day and if there is rain.

Terrain is calculated as a value between 0 and 1 by looking at the blocks above the player all the way up to the roof of the world. This means we pretend the sun is always directly above the player. Most blocks are completely solid and will block all sun. But it would for example take 4 leaf-blocks to block all sun. See all the values here.

Armor is calculated as a value between 0 and 0.4. Each armor piece grants 0.125. The type of armor does not matter. This means armor never can block irradiation completely. It can however slow down the heatup process.

## Bloodlust
Bloodlust is the main vampire advantage. During bloodlust it is increased by 50% but most importantly the vampires run with intense speed and jump incredibly high with increased air maneuvering. During bloodlust you will have Speed 5 and Jump 5.

Vampires usually have a stationary food level. In bloodlust their food level will however drop on a time basis. After one minute the vampire is too hungry/thirsty to use bloodlust.

A vampire in bloodlust emits a smoke-trail while moving. Apart from being a nice effect it’s a way to distinguish vampires from flyhackers.

## Night Vision
Vampires can use night vision any time they want. It can be toggled on and off using the command “/v n”. The night vision is free and does not consume food level. It works just like the potion effect but you don’t emit particles. This way others can’t see you are using night vision.

# Stakes and Holy Water
A bloodlusting vampire is a very strong opponent. They are however very weak against wooden stakes and holy water. Rely on these two tools and you may protect yourself as the sun goes down.

![](http://i.imgur.com/GneDmy6.png)

Wooden stakes deal three times the damage of a diamond-sword to vampires. All of these items are considered wooden stakes: Stick, Wooden Sword, Wooden Axe, Wooden Pickaxe, Wooden Spade, Wooden Hoe, Sign, Torch, Redstone Torch, Fence and Fence Gate.

![](https://www.massivecraft.com/wp-content/plugins/massivecraft/img/s32/waterbottle.png)

Holy water is a splash potion. The ingredients required are 1 Water Bottle and 1 Lapis Lazuli Dye. Hold the water bottle and right-click an altar of light to create the splash potion. In you inventory this potion is called “Sparkling Potion” and seems to have no effects though it actually has two.

The potion cures those infected with the dark disease. It will not cure full vampires though. A vampire hit with holy water will suffer a 70% temperature increase. This means vampire will go blind and catch fire if they are hit by two holy water potions. The only damage taken is the one from burning but as the vampire is in no condition to fight the best way of action in that case is to flee before someone gets close with a wooden stake.