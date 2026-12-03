# SiRP - The Simple Role-Playing Game

SiRP is a collection of modules for crafting your own tabletop role-playing game in a fantasy world.
It aims to be as simple and versatile as possible, allowing each module to be used in different settings, such as sci-fi or fantasy.

# Module 1: The Player Characters

The heroes of a role-playing game are characters. Each player controls one of them.
Player characters have individual skills that show what they are good and bad at.

## The Character Sheet

A character's skills are summarized on the character sheet, which keeps track of scores for different **attributes**, **classes**, and **hit points**.

A character has four **attributes**:

- **Fitness** describes how strong, fast, and enduring a character is.
- **Agility** describes the character's fine motor skills and dexterity.
- **Intelligence** describes a character's reasoning and knowledge.
- **Charisma** describes a character's empathy and social skills.

Next, a character has one **class** that the player can choose freely.
Classes are professions like *detective* or *battlefield medic*.
They describe the skills of your character.

**Hit points** measure a character's health in combat.

### Character Creation

Initially, the player assigns the scores -1, 0, 1, 2 to their character's **attributes**.
They choose a **class** and assign it a score of 2.
A character's initial **hit points** are set to 10 plus their **Fitness** score.

### Leveling up

When players level up their characters, each player may increase the score of one of their **attributes** or **classes** by one.
If a player improves their **Fitness** score, their hit points also increase by one.
Each player then rolls 1D6 and adds the result (minimum 2) to their hit points.

New **classes** can be acquired at any time.
To do so, write down the **class** you are interested in learning and give it an initial score of zero.
You can use it immediately, initially without a bonus, and improve it by leveling up.

## Using Skills

To determine whether an action succeeds, the player performs a **skill check**.
The result is the sum of:

 - a 1D20 roll
 - the most relevant **attribute**
 - the **class**, if the action is part of that skill

For every **skill check**, make a reasonable decision about whether a **class** applies to the situation.
For the action to succeed, the result has to be greater than a difficulty grade.
The threshold can be a fixed value for a static obstacle or the result of an opposing skill check in a contest between characters.

### Using Equipment and the Environment

Using equipment can help you succeed in a **skill check**.
You can use one piece of equipment per action, such as a magnifying glass to look for hidden clues.
In this case, you can add a bonus to your **skill check**.
Equipment can have an assigned bonus value.
For weapons and shields, this is typically an attack or defense bonus.
If no bonus is specified for a piece of equipment, its bonus is one.

In some cases, the environment can also help with a skill check.
Darkness can help you hide, a corner can help you take cover from enemy fire.
Every beneficial environmental factor gives you one bonus.

# Module 2: Weapons and Armor

This is a guide to designing weapons and armor for your game.
They come in different tiers, each representing a more complex and better piece of equipment.

## Weapons
Weapons can be categorized into five tiers, each with a **Base Damage (BD)**:

 - **Tier 0** bare hands - **BD** 1
 - **Tier 1** improvised weapons: sticks, stones, bottles - **BD** 2
 - **Tier 2** small weapons: knives, slingshots, throwing stars. They can be built quickly out of simple materials. - **BD** 3
 - **Tier 3** one-handed weapons: rapiers, pistols, axes - **BD** 4
 - **Tier 4** two-handed weapons: longswords, muskets, halberds, longbows - **BD** 5

The tier number indicates how many points can be distributed among the four weapon stats:
 - **Skill Bonus** Adds to the attack skill check. Assign points here if the weapon is easy to aim or can get through armor.
 - **Damage Bonus** Adds to the weapon's **Base Damage**. Assign points here if the weapon is sharp.
 - **Defense Bonus** Adds to the character's base defense. Assign points here if the weapon is used for blocking, like a shield or parrying dagger.
 - **Range** Ranged weapons must have at least one point here. Melee weapons can also have one point, allowing them to attack even if someone is between the attacker and target.

A weapon gains one point if it is a special artifact, masterfully crafted, or magical. This point can be distributed among its stats.
If the weapon is rusty or cursed, you can subtract a point from its stats.
Additionally, a very special weapon can receive a special ability or effect.

## Armor

An unarmored character has a **base defense** of 10.
Add the **defense** value of each worn piece of armor to this value.
If a character holds a shield or a weapon with a **defense bonus**, add that value to the character's **defense** as well.

Armor covers four distinct slots: head, torso, arms, and legs.

Armor can be classified into three tiers, with the tier number indicating its defense value.
 - **Tier 1 Soft**: fabric or leather, gloves, jackets, boots
 - **Tier 2 Hard**: metal, cuirass, helmet
 - **Tier 3 Energy/Magic**: shield generator, spell

## Attacking and Defending

Attacking is a **skill check**.
A weapon that requires muscular force to attack uses the **Fitness** attribute.
Breaking with role-playing tradition, this definition also includes bows.
Use **Agility** when an attack does not require force and the attacker can focus on aiming.

This system treats shields as weapons.
A shield with all its points invested in defense is not very effective for attacking, but can still be used as a last resort.

The **Skill Bonus** value of a weapon is added to the **skill check**.
An attack succeeds if the result is greater than the target's **defense**.
If the attack succeeds, damage equals the weapon's **Base Damage** plus its **Damage Bonus**.

# Module 3: Special Abilities

Special abilities give characters interesting and unique play styles.
They may come from many sources, such as rare abilities, biological traits of fantasy races and aliens, cybernetic enhancements, or supernatural magic.
Players may pick a fitting special ability during character creation, or receive powers as the adventure unfolds.

The following list contains examples of special abilities, but many other possibilities may suit your game better.

## Rare Abilities

 - **Expert in Speech/Tech/Sports/...** Once per scene, reroll a failed skill check in your chosen domain.
 - **Teacher** When another player rolls a skill check, and you can help, add one of your fitting classes or attributes to the skill check.
 - **Dual Wielding** After an attack hits with your first weapon, attack again with your other weapon.

## Biological Traits

 - **Nightvision** See better in the dark, but worse in the sunlight.
 - **Gills** Breathe underwater.
 - **Claws** Your hands are Tier 2 weapons.

## Magic

In a simple magic system, each spell is a special ability.
Each spell has a power level, which starts at 0 and can be increased to 4 when a character levels up instead of investing in attribute or class points.
Casting a spell costs a number of spell points equal to its level.
For each spell, a character's maximum spell points are the sum of the spell's level and its favored attribute.

 - **Telekinesis (Fitness)** Move an object you can see, up to a weight of 10^lvl kg. You may use this spell to attack as if it were a weapon of the same tier.
 - **Teleportation (Agility)** Appear at a place you know or can see, up to 10^lvl meters away.
 - **Telepathy (Charisma)** Communicate telepathically with a person you know or can see, up to 10^lvl words.
 - **See the Future (Intelligence)** Gain insight into the next 10^lvl seconds. For short periods, this may help you dodge an attack, avoid a trap, or predict a dice roll. For longer periods, it may help you take a tool you will need.

The maximum power of a spell is 10^lvl: from level 0 to level 4, the values are 1, 10, 100, 1,000, and 10,000.
A spell cast at level 0 has a limited range but is free.

## Special Abilities for Weapons

A powerful weapon can also apply an effect when wielded.

 - **Area Damage** The attack targets all enemies in front of the wielder.
 - **Poison** The attack poisons the target, causing them to take 1D4 damage on their next turn.
 - **Smoke Shot** The attack shrouds you in a cloud of powder smoke, giving you one additional defense point against ranged attacks until your next turn.
 - **Versatile Weapon** The weapon has multiple modes that the user can switch between. For example, a halberd can use its hammer for additional skill bonus, its axe for damage, and its point for range.

# Module 4: Simplifications for Big Battles

In a big battle, each player controls soldiers or an entire army made up of squads.
For these situations, numbers can be simplified to focus purely on the battle aspects of the game.

The character sheet for a soldier focused purely on combat can consist of these points:

 - **Maximum Hit Points** The soldier's regular hit points.
 - **Defense** The sum of the defense values of weapons and armor.
 - **Attack Bonus** The sum of the character's skill score and the weapon's bonus.
 - **Damage** The weapon's damage value.
 - **Special Ability** An extra ability for hero characters or specialized units.

To play with squads, you can group soldiers of the same type and control them as one.
For each squad, you need to keep track of:

 - **Character Type** Identifies the character sheet for the soldiers.
 - **Squad Size** The number of soldiers in the squad.
 - **Hit Points** The current hit points of one soldier.

When a squad attacks, each soldier makes an attack roll against the target.
When a squad is attacked, subtract the damage dealt from the squad's **hit points**.
When a soldier's hit points reach zero, that soldier dies.
Reduce the **squad size** by one and restore the remaining soldiers' hit points to their **maximum hit points**.

# Module 5: Vehicles

Vehicles can transport characters and goods, serve as mobile bases, and fight each other.

Different vehicles can be compared using these attributes:

 - **Speed** Measures performance over long distances; higher is better.
 - **Acceleration** Measures performance over short distances; higher is better.
 - **Mass** Lower mass improves maneuverability and makes it easier to avoid obstacles.

## Customizable Rooms

Large vehicles contain rooms that can be fitted for many purposes.
Use these examples or invent your own.

 - **Empty Room** A good choice for storage.
 - **Hidden Room** A good choice for secret storage.
 - **Cage** An empty room with bars, suitable for animals or prisoners.
 - **Hospital** Heal your friends, access medicine, and craft potions here.
 - **Workshop** A room fitted with tools for repairing the vehicle and crafting items.
 - **Reactor/Magic Artifact** Powers shields, life support, and other systems.
 - **Water Filter Room** Makes salt water drinkable, useful when sailing the oceans.
 - **Luxury Cabin** A cozy space.
 - **Additional Move Speed** Provides extra speed through additional rows or engines.
 - **Landing Bay** Provides space for smaller vessels.
 - **Cannon Bay** Contains a large gun and its ammunition.

In addition to rooms, some vehicles, such as ships and pickup trucks, have a deck area that can hold other equipment:

 - **Cannon** A very heavy weapon that can be modeled as a tier 5 or 6 weapon.
 - **Boarding Bridge** When closing in on another vehicle, the bridge can be lowered and hooked onto it.
 - **Sails/Solar Power Array** Provides additional power or speed.

## Sailing Ship Customization

Sailing ships can have a figurehead at the bow that grants a unique bonus to the crew or the ship.
Here are some suggestions:

 - **Scary Skeleton** Gives the crew a +1 bonus to all fighting skill checks.
 - **Charming Mermaid** Gives the crew a +1 bonus to all social skill checks.
 - **Symbol of an Expensive Manufacturer** Makes the ship faster.
 - **Stylish Dragon Sculpture** Sea dragons won't attack this ship.
