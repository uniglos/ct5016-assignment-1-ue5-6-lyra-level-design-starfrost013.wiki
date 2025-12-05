The initial design and concept of the Nuclear Boxing Initiative level started in September 2025. I wanted to create a compact and well-designed level with a truly unique concept that few had seen before. The idea was inspired by the classic Half-Life 1 Deathmatch level "crossfire", where the player can press a button to release a missile that kills everyone that is not within a certain building (although they have to fight their way to it as there is an armory right next to it), and by the design of real boxing arenas (which I have always found interesting as a space). There were two specific inspirations for the boxing theme of this level - the online meme where Vince McMahon (ex-head of WWE) snorts money as if it was a drug, as well as a scene in Season 6 Episode 5 of Better Call Saul, when Howard Hamlin enters into a fistfight with Saul Goodman and knocks him out, in an effort to stop and out of anger towards his harassment of him and attempts to sabotage his life.

## Gallery / Moodboard 

![images](https://github.com/user-attachments/assets/ea6f7671-acd8-483e-a6c4-d081cb013b9c)
 
_The safe zone in the Half-Life Deathmatch map "crossfire" from outside_

![xrd-exrd](https://github.com/user-attachments/assets/16d645e3-3dd3-4e00-93f5-7f9915c2ee32) 

_Vince McMahon sniffing money in a somewhat popular online meme._

![images](https://github.com/user-attachments/assets/8d73eb2e-bfb3-4db9-9339-430b819b854e) 

_Saul Goodman on the floor after being knocked out_

add more

## Design 
After the general theme of the level (a nuclear-armed boxing ring) was established the initial development of the level was constructed. A node map was created to mock up the overall level design prior to actually starting any development on the level; the design was inspired by the sparse design of the Better Call Saul boxing ring - most boxing rings have extensive services available for spectators, but as the fight between Hamlin and Goodman occurred within a gym, there was mostly just a boxing ring - I also wanted a low TTK for frenetic action and a high level of verticality so implemented several floors and corridors around the level. 

The result of these design goals applied to a nodemap was this: 

<img width="480" height="270" alt="NodemapV1" src="https://github.com/user-attachments/assets/76fc7b2d-e0e1-47ef-934a-54be01fcbbfa" />

On 30 September 2025 this design was presented to at a Level Design lecture and it immediately became obvious that the level design was extremely controversial; a partially satirical tierlist-format competition was held in order to rank all of the hypothetical level designs and the level ultimately received a B. However, the overall rating disguises the extreme controversy inherent to the level design - while most levels were ranked either B or C by most people, my level was ranked everything from S (the highest tier) to F, starting a pattern that continues to this day. The design was considered as very unique, esepcially the "Super Ultra DEATH Zone" section. However immediate issues were identified such as several of the spawn points being connected to each other and the "DEATH ZONE" being an oxymoron, as it was actually the safe area that you went to in order to not be killed by a nuclear bomb. Therefore an updated nodemap was created:

<img width="480" height="270" alt="NodemapV2" src="https://github.com/user-attachments/assets/30ffab3f-a105-4a33-8590-f69f623d96a2" />

This fixed the issue of the map spawn points for different teams being connected to each other and added the concept of an underground car park area, which was later dropped for making the map too large and not really making any thematic sense (insofar as a nuclear facility being attached to a boxing ring makes any thematic sense). After this design was completed the in-engine development of the level started. A playtest was scheduled not long later and a basic version of the level had to be up and running; this became Iteration 1. I decided to merge the antigravity room into the main room in order to (perhaps it could be explained as a bouncy castle); it also transpired that no special programming was required to implement this as two sets of Lyra standard boost pads, one set to go up and another set to go down, easily sufficed. Various other tests were also attempted such as a moving object (successful) and a damage pad (partially successful; it only ever harmed the player if they had less than 100 health). 

## Iteration 1
The original version of the level did not have the nuke as there was not sufficient time to research and develop it. The level basically consisted of a boxing ring and "anti-gravity pads" surrounded by some corridors, with a very basic sketch layout of the rest of the level including several exterior areas leading up to the nuclear facility, with a "I am sorry" sign placed to apologise for the lack of the nuclear bomb; there was not really much else in the level other than a few pickups and spawn points, which were placed very hurriedly at the last minute. I also decided to avoid making any except necessary changes to the base Lyra gameplay - the only changes being made being increasing the player speed from 600 to 775 units per second and maximum acceleration from 2400 to 3200 to account for the level's large size, and also fixing the absolutely broken melee ability by reducing its damage from 100 to 25. to start with in order to allow feedback on how the gameplay of Lyra would adapt to the geometry of my level. 

Overall, this version of the level was not particularly good - it had basically one thing to do, the primary gimmick of the level was not even implemented and the level was poorly designed, with the ability to fall off being present. 

(screenshot here)

### Playtest & Feedback

The feedback from the playtest of the first iteration of the level was an extremely mixed bag and the level of controversy increased from the nodemap evaluation. Overall, 26 people responded to the poll; the first and possibly most interesting question in the poll was the overall rating of the level:

<img width="801" height="404" alt="image" src="https://github.com/user-attachments/assets/3f638ea9-e519-4642-ba01-d3dab6277c78" />

_The most common rating being 7/10 is highly interesting, as this is approximately similar to the average game review. This may be due to games having a level of inherent fun that rates their rating to the average observer above the average._

As you can see, nearly every single score except 9 was given to the level. The average rating of the level was a mediocre 5.65/10 and the standard deviation of this dataset is a fairly high 2.36; I doubt that the answers to this question are accurately showing the actual evaluation of the level and are more a comment on the feelings around the level's concept. The many further questions are more interesting; the level was rated as having a good concept (3.30) but with a high level of variation (you can't please everyone). The questions on gameplay were intended to evaluate the enjoyment of the base Lyra experience and tended to be very slightly above average. The actual level aspects were also considered to be a mixed bag by the playtesters; verticality was interestingly rated as 2.73 stars on average, despite there being very little actual verticality, and pickups were rated at a mere 2.08 stars on average, indicating the need ffor serious improvements. Routing was listed as 2.73 stars as well (probalby because there simply wasn't much to route around); the map was also generally considered too big and the player movement speed too small. However, the variety of the spawn points came in for praise (with 73% considering them "varied enough"). The main complaint about the map was a lack of nuclear bombs, as well as an overall lack of things to do, which caused every single player to focus themselves in the main spawn room. Notably, one particularly unhappy person called for the entire concept of the level to be changed.

## Iteration 2 - Redesigning the Level

It was pretty obvious that the level needed a large number of changes and basically a large redesign. To this point, the level was encased in order to prevent people from falling off of the map, the nuclear bomb was implemented (details on the implementation are explained below), the level was re-lit (via deleting the ambient light and placing point lights manually in all areas of the level) in order to provide more atmosphere to the level. Many aspects were added to the central area including pads on teleporters with weapon spawners (which can be reached with the "anti-gravity" pads) and a hidden area that can be used for cover and provides an additional weapon pickup. The level was also shrunk in size; the underground car park section was removed (although it had not actually been built out) and the nuclear bomb area was consolidated from several intermediate rooms to a single room connected by a cylindrical corridor in order to make the map's gameplay more compact. Another decision that was made based on feedback (most Iteration 1 players stated that the player speed was too low) was to increaes the player's abilties a bit; the player's speed was further increased to 800 units per second and the player's air control was massively increased (by 20x) due to the fact that it was almost impossible to control where you landed once launching off of the more powerful pads. 

It was also decided that the game's weapons were seriously weak and needed to be amped up and balanced. The pistol had its damage chanegd from 9 to 15 and its falloff curve changed to increase its range; the shotgun and SMG simply had their weapon falloff distances changed, since it was felt that they were too low for the gameplay styles (largely ranged) that the Nuclear Boxing Initiative map inspired.

(screenshot here)

### Nuclear Bomb Implementation

One of the most important tasks between Iterations 1 and 2 was implementing the "Nuclear" part of the "Nuclear Boxing Initiative"; the nuclear bomb weapon, which was not available in the first playtest due to time constraints. Implementation choices started with the language; I am not a particularly large fan of Blueprints, so I chose to implement the nuclear bomb as an Unreal Actor in C++ (visual scripting does not really flow with my way of working); aspects of the nuclear bomb's operation are exposed via `UPROPERTY`s in order to allow map makers to change aspects of the weapon's behaviour without having to modify its code. The nuke is implemented as a state machine with several states: 

***

**Unarmed**: The bomb continually checks the distance of every player from the bomb. If it is less than the contents of the UPROPERTY `attackRadius`, the bomb will change its state to **Armed.**

**Armed**: The bomb will print a message and count down from the contents of its UPROPERTY `warningTimeMS`. It should also play a sound, but there was not time available to do that. After the timer has elapsed, the bomb will change its state to **Armed**.

**Firing**: The bomb will print a message. It should also play another sound, but there was not time available to do that; after printing the message it changes to the state **Fired**. This state is mostly just a placeholder for future expansion; one example of such expansion would be to allow the players to see the bomb being fired at them.

**Fired**: The bomb will kill all players that are not within a radius specified by the UPROPERTY `safetyRadius`. They will not have any deaths awarded to them; this is a bug, but after evaluation of the implications of awarding kills it became a deliberate design decision that was kept as is. It was believed that it would not be fair to award kills or deaths for nuke victims; the combat advantage of temporarily incapacitating all of the players on the map is likely enough. After killing the players, the bomb will change to the state **Cooldown**.

**Cooldown**: The bomb will print another message and count down from the contents of its UPROPERTY `cooldownTimeMS`. While this timer is running, it is not possible to activate the bomb. The bomb will change its state to **Unarmed** after the timer elapses.

The primary issue while developing the nuclear bomb was caused by my lack of experience with Unreal Engine, which caused a difficulty in determining how to kill all of the players on the map in a way that would replicate across to all clients; an additional issue was the fact that, while Unreal ships with a default player controller which provides a health/ability system for game developers to use, the Lyra developers had chosen not to use it and had instead chosen to implement their own gameplay system. The net result of this is a very annoying pattern in software design - the functions that were being called were succeeding when strictly considering the functions' intended behaviour and return values, but the game layer (Lyra) was simply ignoring them. As a result, a large amount of "programmatic spelunking" needed to be done in order to find the right and in fact a core-level change was seemingly required (a component of the Lyra character needed to have its visibility changed) in order to kill all of the players. 

(images here)

It was then discovered at the last minute that Unreal distinguishes between player controllers (which are not replicated) and states (which are) as a security measure against cheating in online games - the nuke was crashing all clients (due to leftover memory from players being removed) or doing nothing instead of killing their players due to attempting to access invalid memory, turning it into more of a griefing tactic than a weapon. However, the fix turned out to be pretty easy since the two classes basically have the same interface.

(image here)


### Feedback

As with Iteration 1, the first question that will be presented is the most important one - the overall evaluation question. I added some additional questions to the feedback form to rate the fairness and fun factor of each individual weapon because of the weapon rebalancing introduced between Iterations 1 and 2. 

<img width="791" height="361" alt="image" src="https://github.com/user-attachments/assets/7ac119b1-a139-4f20-9587-60e5ab085247" />

The average score was effectively identical at a mediocre 5.61/10, but the standard deviation increased even more to 2.93. This means that the level was considered to be extremely controversial. Whatever useful feedback may have been gained was simply overridden by the overwhelming power of the nuclear bomb weapon - it was so powerful its fairness rating was just 1.2!

## Iteration 3
 
Iteration 3 largely focused on tightening up the design; the main issue of Iteration 2 was an overzealous nuclear bomb and therefore the nuclear bomb's timeout was increased from 30 to 80 seconds and its warning time was increased from 7 to 15 seconds. Additionally, some minor gameplay tweaks were added such as making the spawn rooms larger, removing the stairs to the spawn room (it was very difficult to align the stairs and spawn blocks correctly), moving the spawn blocks, and reducing the size of the anti-gravity pads so that they are easier to use to go up, while still allowing the user to use it like a two-way bouncy castle if they wish, as it was considered to be very fun by most of the people who used it.

## Evaluation of the level

The level's overall creation is a mixed bag. 