The initial design and concept of the Nuclear Boxing Initiative level started in September 2025. I wanted to create a level with a truly unique concept that few had seen before. The idea was inspired by the classic Half-Life 1 Deathmatch level "crossfire" (where the player can press a button to release a missile that kills everyone that is not within a certain building) and by the design of real boxing arenas (which I have always found interesting as a space). There were two specific inspirations for the boxing theme of this level - the online meme where Vince McMahon (ex-head of WWE) snorts money as if it was a drug, as well as a scene in Season 6 Episode 5 of Better Call Saul, when Howard Hamlin enters into a fistfight with Saul Goodman and knocks him out, in an effort to stop and out of anger towards his harassment of him.

## Gallery / Moodboard 

![images](https://github.com/user-attachments/assets/ea6f7671-acd8-483e-a6c4-d081cb013b9c)
 
_The safe zone Half-Life Deathmatch "crossfire" from outside_

![xrd-exrd](https://github.com/user-attachments/assets/16d645e3-3dd3-4e00-93f5-7f9915c2ee32) 

_Vince McMahon sniffing money in a somewhat popular online meme._

![images](https://github.com/user-attachments/assets/8d73eb2e-bfb3-4db9-9339-430b819b854e) 

_Saul Goodman on the floor after being knocked out_

add more

## Design 
After the general theme (a nuclear-armed boxing ring) was established the initial development of the level was constructed. A node map was created to mock up the overall level design prior to actually starting any development on the level; the design was inspired by the sparse design of the Better Call Saul boxing ring; most boxing rings have extensive services available for spectators, but as the fight between Hamlin and Goodman occurred within a gym, there was mostly just a boxing ring. I also wanted a low TTK for frenetic action and a high level of verticality so implemented several floors and corridors around the level. 

The result was this: 

<img width="480" height="270" alt="NodemapV1" src="https://github.com/user-attachments/assets/76fc7b2d-e0e1-47ef-934a-54be01fcbbfa" />

On 30 September 2025 this design was presented to at a Level Design lecture and it immediately became obvious that the level design was extremely controversial; a partially satirical tierlist-format competition was held in order to rank all of the hypothetical level designs and the level ultimately received a B. However, the overall rating disguises the extreme controversy inherent to the level design - while most levels were ranked either B or C by most people, my level was ranked everything from S (the highest tier) to F, starting a pattern that continues to this day. The design was considered as very unique, esepcially the "Super Ultra DEATH Zone" section. However immediate issues were identified such as several of the spawn points being connected to each other and the "DEATH ZONE" being an oxymoron, as it was actually the safe area that you went to in order to not be killed by a nuclear bomb. Therefore an updated nodemap was created:

<img width="480" height="270" alt="NodemapV2" src="https://github.com/user-attachments/assets/30ffab3f-a105-4a33-8590-f69f623d96a2" />

This fixed the issue of the map spawn points for different teams being connected to each other and added the concept of an underground car park area, which was later dropped for making the map too large and not really making any thematic sense (insofar as a nuclear facility being attached to a boxing ring makes any thematic sense). After this design was completed the in-engine development of the level started. A playtest was scheduled not long later and a basic version of the level had to be up and running; this became Iteration 1. I decided to merge the antigravity room into the main room in order to (perhaps it could be explained as a bouncy castle); it also transpired that no special programming was required to implement this as two sets of Lyra standard boost pads, one set to go up and another set to go down, easily sufficed. Various other tests were also attempted such as a moving object (successful) and a damage pad (partially successful; it only ever harmed the player if they had less than 100 health). 

## Iteration 1
The original version of the level did not have the nuke as there was not sufficient time to research and develop it. The level basically consisted of a boxing ring and "anti-gravity pads" surrounded by some corridors, with a very basic sketch layout of the rest of the level including several exterior areas leading up to the nuclear facility, with a "I am sorry" sign placed to apologise for the lack of the nuclear bomb. There was not really much else in the level. 

(screenshot here)

The original intention while designing the level was to try and create a compact level

### Playtest & Feedback

The feedback from the playtest of the first iteration of the level was an extremely mixed bag and the level of controversy increased from the nodemap evaluation. 

## Iteration 2

### Redesigning the Level

### Nuclear Bomb Implementation

I am not a particularly large fan of Blueprints, so I chose to implement the nuclear bomb as an Unreal Actor in C++ (visual scripting does not really flow with my way of working); aspects of the nuclear bomb's operation are exposed via `UPROPERTY`s in order to allow map makers to work with the. The nuke is implemented as a state machine with several states: 

***

**Unarmed**: The bomb continually checks the distance of every player from the bomb. If it is less than the contents of the UPROPERTY `attackRadius`, the bomb will change its state to **Armed.**

**Armed**: The bomb will print a message and count down from the contents of its UPROPERTY `warningTimeMS`. It should also play a sound, but there was not time available to do that. After the timer has elapsed, the bomb will change its state to **Armed**.

**Firing**: The bomb will print a message. It should also play another sound, but there was not time available to do that; after printing the message it changes to the state **Fired**. This state is mostly just a placeholder for future expansion; one example of such expansion would be to allow the players to see the bomb being fired at them.

**Fired**: The bomb will kill all players that are not within a radius specified by the UPROPERTY `safetyRadius`. They will not have any deaths awarded to them; this is a bug, but after evaluation of the implications of awarding kills it became a deliberate design decision that was kept as is. It was believed that it would not be fair to award kills or deaths for nuke victims; the combat advantage of temporarily incapacitating all of the players on the map is likely enough. After killing the players, the bomb will change to the state **Cooldown**.

**Cooldown**: The bomb will print another message and count down from the contents of its UPROPERTY `cooldownTimeMS`. While this timer is running, it is not possible to activate the bomb. The bomb will change its state to **Unarmed** after the timer elapses.
 
### Feedback

## Iteration 3
 