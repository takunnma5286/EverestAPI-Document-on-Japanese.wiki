# Table of contents

<details>
<summary>Click to expand Table of Contents</summary>

* [Game Mechanics](#game-mechanics)
  * [Badeline Block](#moving-block--badeline-block)
  * [Badeline Boost](#badeline-boost)
  * [Badeline Boss](#badeline-boss)
  * [Badeline Chaser](#badeline-chaser)
  * [Bonfire](#bonfire--campfire)
  * [Booster (Green / Red)](#booster-green--red)
  * [Bounce Block](#bounce-block--core-block)
  * [Bird Path](#bird-path)
  * [Bubble (Green / Red)](#booster-green--red)
  * [Bumper](#bumper)
  * [Cassette](#cassette)
  * [Cassette Block](#cassette-block)
  * [Campfire](#bonfire--campfire)
  * [Chaser Barrier](#chaser-barrier)
  * [Cloud](#cloud-and-fragile-cloud)
  * [Clutter Block](#clutter-block-cabinet-door-and-switch)
  * [Clutter Cabinet](#clutter-block-cabinet-door-and-switch)
  * [Clutter Door](#clutter-block-cabinet-door-and-switch)
  * [Clutter Switch](#clutter-block-cabinet-door-and-switch)
  * [Condition Block](#condition-block)
  * [Core Block](#bounce-block--core-block)
  * [Core Mode Toggle](#core-mode-toggle)
  * [Cover-Up Wall](#cover-up-wall)
  * [Crumble Block](#crumble-block)
  * [Crumble Wall On Rumble](#crumble-wall-on-rumble)
  * [Crush Block](#kevin--crush-block)
  * [Crystal Heart](#crystal-heart)
  * [Crystal Spinner](#crystal-spinner--dust-bunny)
  * [Dash Block](#dash-block)
  * [Dash Switch](#dash-switch)
  * [Dream Block](#dream-block--space-jam)
  * [Dust Bunny](#crystal-spinner--dust-bunny)
  * [Exit Block](#exit-block)
  * [Fake Block](#fake-block)
  * [Fake Wall](#fake-wall)
  * [Falling Block](#falling-block)
  * [Feather](#feather)
  * [Fire Barrier](#fire-barrier--ice-block)
  * [Fireball](#fireball--ice-ball)
  * [Floaty Space Block](#floaty-space-block)
  * [Glass Block](#glass-block)
  * [Golden Block](#golden-block)
  * [Golden Strawberry](#golden-strawberry)
  * [Hanging Lamp](#hanging-lamp)
  * [Heart Door](#heart-door)
  * [Ice Ball](#fireball--ice-ball)
  * [Ice Block](#fire-barrier--ice-block)
  * [Ice Wall](#wall-booster--ice-wall)
  * [Intro Car](#intro-car)
  * [Intro Crusher](#intro-crusher)
  * [Invisible Barrier](#invisible-barrier)
  * [Jellyfish](#jellyfish)
  * [Jump Through](#jump-through)
  * [Kevin](#kevin--crush-block)
  * [Key](#key)
  * [Lightning](#lightning)
  * [Lightning Breaker Box](#lightning-breaker-box)
  * [Lock Block](#lock-block)
  * [Move Block](#move-block)
  * [Moving Block](#moving-block--badeline-block)
  * [Moving or Spinning Blade](#moving-or-spinning-blade-dust-bunny-and-star)
  * [Moving or Spinning Dust Bunny](#moving-or-spinning-blade-dust-bunny-and-star)
  * [Moving or Spinning Star](#moving-or-spinning-blade-dust-bunny-and-star)
  * [Moving Platform](#moving-platform)
  * [Oshiro Boss](#oshiro-boss)
  * [Player (Spawn Point)](#player-spawn-point)
  * [Pufferfish](#pufferfish)
  * [Refill](#refill)
  * [Rising Ice](#rising-lava--ice)
  * [Rising Lava](#rising-lava--ice)
  * [Sandwich Ice](#sandwich-lava--ice)
  * [Sandwich Lava](#sandwich-lava--ice)
  * [Seeker](#seeker)
  * [Seeker Barrier](#seeker-barrier)
  * [Sinking Platform](#sinking-platform)
  * [Snowball](#snowball)
  * [Space Jam](#dream-block--space-jam)
  * [Spikes](#spikes)
  * [Spring](#spring)
  * [Starjump Block](#starjump-block)
  * [Strawberry](#strawberry)
  * [Strawberry Blockfield](#strawberry-blockfield)
  * [Summit Background Manager](#summit-background-manager)
  * [Summit Checkpoint](#summit-checkpoint)
  * [Swap Block](#swap-block)
  * [Switch Gate](#switch-gate)
  * [Temple Cracked Block](#temple-cracked-block)
  * [Temple Gate](#temple-gate)
  * [Theo Crystal](#theo-crystal)
  * [Touch Switch](#touch-switch)
  * [Traffic Block](#zip-mover--traffic-block)
  * [Trigger Dust](#trigger-spikes--dust)
  * [Trigger Spikes](#trigger-spikes--dust)
  * [Wall Booster](#wall-booster--ice-wall)
  * [Water](#water)
  * [Wind](#wind)
  * [Zip Mover](#zip-mover--traffic-block)
* [Triggers](#triggers)
  * [Bloom Fade](#bloom-fade)
  * [Camera Offset](#camera-offset)
  * [Camera Target](#camera-target)
  * [Change Respawn](#change-respawn)
  * [Detach Followers](#detach-followers)
  * [Event](#event)
  * [Golden Berry Collection](#golden-berry-collection)
  * [Light Fade](#light-fade)
  * [Lookout Blockers](#lookout-blockers)
  * [Mini Textbox](#mini-textbox)
  * [Music](#music)
  * [Music Fade](#music-fade)
  * [Oshiro (Spawn / Leave)](#oshiro-spawn--leave)
  * [Respawn Target](#respawn-target)
  * [Refill (Disabled / Enabled)](#refill-disabled--enabled)
  * [Rumble](#rumble)
  * [Snowballs](#snowballs--wind-attack)
  * [Stop Boost](#stop-boost)
  * [Wind Attack](#snowballs--wind-attack)
  * [Wind Pattern](#wind-pattern)
  * [Other Triggers:](#other-triggers)

</details>

</div>

# Game Mechanics

### Badeline Boost

This is how Badeline can help out Madeline by literally giving her a boost. If placed individually, it will activate the "final boost" used to transition into the next checkpoint in the Summit vanilla chapters. If it's noded, it will move to the next node once the player activates the one previous to it. These boosts have a set distance but can be interrupted with a dash. Final Boosts boost Madeline upwards indefinitely until they either go through a screen transition or hit a [Stop Boost](#stop-boost) trigger or [Summit Background Manager](#summit-background-manager). "Lock Camera" makes it so the game will always keep it on the screen once it is in it.

![badeline-boost](https://github.com/EverestAPI/Resources/assets/49392266/cc68e447-4cca-498c-a0c7-ac9ce1bf1b77)

### Badeline Boss

It places a Badeline Boss entity wherever the initial mode is set, and it will move to its nodes once the player hits her. It has a big hitbox, and will try to move slightly away from the player once they get close, though that movement is purely visual. While it moves from node to node, it can break [Dash Blocks](#dash-block) and can activate [Falling Blocks](#falling-block) set to Final Boss or [Moving Blocks](#moving-block--badeline-block). Each node can have a different attack pattern.

<details>

<summary>Click to view Badeline Boss attack patterns</summary>

0. **Nothing**
1. **Slow Shots**
    * Wait 0.5s initially
    * Shoot every 1.95s
2. **Beam > Shot**
    * Beam after 0.5s
    * Shoot after 0.7s
    * Wait 0.8s
3. **Fast Double-shots**
    * Wait 0.1s initially
    * Shoot twice (0.15s in between), five times (0.5s in between)
    * Wait 2.7s
4. **Fast Double-shots > Beam**
    * Wait 0.1s initially
    * Shoot twice (0.15s in between), five times (0.5s in between)
    * Beam after 1.5s
    * Wait 1.5s
5. **Beam > Double-shots**
    * Wait 0.2s initially
    * Beam
    * Shoot twice (0.15s in between), three times (0.5s in between) after 0.9s
    * Wait 0.8s
6. **Beam**
    * Beam every 0.7s
7. **Normal Shots**
    * Shoot every 1.6s
8. **Slow Beam**
    * Wait 0.1s initially
    * Beam every 0.9s
9. **Slow Double-shots**
    * Wait 0.5 seconds initially
    * Shoot twice (0.15s in between) every 1s
10. **Nothing**
11. **Slower Shots**
    * Wait 0.6s initially (if first node)
    * Shoot every 2.5s
12. **Nothing**
13. **Nothing if first node, else Slow Shots**
14. **Fast Beam**
    * Wait 0.2s initially
    * Beam every 0.5s
15. **Slower Beam**
    * Wait 0.2s initially
    * Beam every 1.4s
</details>

![badeline-boss](https://github.com/EverestAPI/Resources/assets/49392266/b1296111-6316-4fae-9ffb-2be8cd11b0f1)

### Badeline Chaser

Their hitbox is smaller than the player's and follow the player's movement 1.55 seconds behind. If there are more than one, the others follow behind 0.4 seconds before the one in front of it. They ignore otherwise solid entities if they ever cross their paths. Where they are placed only determines where they appear at first; they always move towards where the player started moving.

![badeline-chasers](https://github.com/EverestAPI/Resources/assets/49392266/0d2a4b54-d3a8-4cd9-8643-71ee714926a9)

### Bird Path

When the player enters the room, the blue bird flies along the path specified by the entity's nodes. Must have an even number of nodes (not counting the entity itself), or the game will crash.

![bird-path](https://github.com/EverestAPI/Resources/assets/49392266/6d75052c-e380-432d-820a-342a76255aed)

### Bonfire / Campfire

Bonfires, such as the one Madeline lights up during the ending cutscene of Forsaken City. They can be set to Unlit, Lit, or Smoking. The flames will be green if the player is dreaming.

![campfire](https://github.com/EverestAPI/Resources/assets/49392266/facaabcd-8ca1-43b7-b331-b936a1c65f7d)

### Booster (Green / Red)

Often called bubbles because of their appearance. Once the player enters one, after a delay of 15 frames or pressing dash, the player will boost forwards in whichever direction they were holding, around the distance of a regular dash (6 tiles), at a speed of 240 pps. During this state, the player can either jump off if directly touching the ground, wallbounce if touching a wall, break [Dash Blocks](#dash-block), or (impossible in vanilla, but possible with custom maps) activate Kevins or go through Dream Blocks.

If set to Red, the bubble will keep going indefinitely instead of breaking after 6 tiles, and can even transition through screens, unless the player dies, interacts with another object or solid, or dashes out. Wind affects the trajectory of these boosters.

![green-booster](https://github.com/EverestAPI/Resources/assets/49392266/ac5e7c0b-7917-4181-b0bd-2f8b2dcc9a37)
![red-booster](https://github.com/EverestAPI/Resources/assets/49392266/59b72843-89b5-45fc-84d6-977a17a6e814)

### Bounce Block / Core Block

If the Core mode is None or Hot, when the player grabs on or lands on top, it will retract a bit, and "bounce" towards where the player is in relation to its center, marked by the diamond center, giving a boost to the player only if they jump when it's "bouncing", and it will break after this. It reforms after 96 frames (1.6 seconds) unless the player is inside, delaying its reappearance until the player exits, and then it reforms immediately.

If the core mode is Cold, it will instead start sinking very slowly for about 1.25 seconds before collapsing, and it reforms after 96 frames (1.6 seconds).

![core-block](https://github.com/EverestAPI/Resources/assets/49392266/66e11951-928c-4b55-9ad4-f8c296773d29)

### Bumper

The player can interact with them, which "bumps" the player in the opposite direction they hit it from. They move slightly left and right when idle. If a node is added, it'll move to and from its node periodically. If hit from the sides and one holds the direction they will be boosted into on the frame they interact, they will be boosted further. If the Core mode is none or Cold, it will act as default; if it's Hot, it will change its appearance and kill the player on contact.

![bumper](https://github.com/EverestAPI/Resources/assets/49392266/40010496-4321-43f7-8bac-815a867257ca)

### Cassette

These entities are used to gate a B-side of a level. Upon collection, the game will stop, play a cutscene, and then move the player through the nodes until it reaches the last one, where the bubble pops and the player is free to move. Collecting it will disable all cassette blocks from alternating.

![cassette](https://github.com/EverestAPI/Resources/assets/49392266/7d888c51-b2fa-458c-b3e4-2afbf51dccfd)

### Cassette Block

These blocks pop in and out of the background into solid blocks to the tempo of the music. Any entity attached to it will appear and disappear with the block. There are 4 colors available. The order of appearance is Pink, Blue, Bright Sun, and Malachite. Any [spikes](#spikes) attached to them will become the color of the block they are attached to. If two blocks of the same color are next to each other, they will become visually connected. If the player jumps off a Cassette Block as it pops in, they will jump higher than normal.

![cassette-block](https://github.com/EverestAPI/Resources/assets/49392266/e3bc7a44-5df9-4e06-9620-d57c23d3d563)

### Chaser Barrier

These rectangles make it so once a chaser enters through it, it will stop on its tracks, do a "laughing" animation, and disappear after a bit.

![chaser-barrier](https://github.com/EverestAPI/Resources/assets/49392266/f9e540b7-9698-4344-b985-4b466d9da452)

### Cloud and Fragile Cloud

The player can jump on these clouds, and if they press jump, they will get boosted even more. If they are fragile, they are pink, and a single bounce or jumping off will break them, giving a dash back in both cases. Fragile Clouds reappear after 2.5 seconds. Regular clouds have a hitbox that is 32 pixels wide; small ones have a hitbox of 26 pixels.

![cloud](https://github.com/EverestAPI/Resources/assets/49392266/bc3f03a7-cb86-483d-bb81-de7f69b30246)
![fragile-cloud](https://github.com/EverestAPI/Resources/assets/49392266/524b3788-4935-4b05-86cc-77e801e52d71)

### Clutter Block, Cabinet, Door, and Switch

There are 3 types of clutter blocks, each one with its Clutter Switch. Clutter Blocks on their own serve to block off paths or form platforms.

Once a Clutter Switch is activated, all the clutter blocks tied to it will collect, clearing anything it was blocking. Clutter Switch presses remain until the chapter ends or is reset. If there isn't a Clutter Cabinet in the room, activating a Clutter Switch will cause the game to crash.

Clutter Cabinets are where all clutter blocks get sucked into once a Clutter Switch is activated.

Clutter Doors block the player off a path once a specific Clutter Switch has been activated. In vanilla, Oshiro opens these up, but only the ones you haven't done yet.

![clutter-blocks](https://github.com/EverestAPI/Resources/assets/49392266/4623ff3f-8de8-4f4b-ae2e-20afd4978c4c)
![clutter-cabinet](https://github.com/EverestAPI/Resources/assets/49392266/b9a5b1d5-d4d8-4710-afb0-1faf3ee98d02)
![clutter-door](https://github.com/EverestAPI/Resources/assets/49392266/913c7b8b-f488-4866-bf91-ec6087a41548)
![clutter-switch](https://github.com/EverestAPI/Resources/assets/49392266/8a0ae79f-7dcc-4d3a-917a-13ce1abf0905)

### Condition Block

These work similarly to [Exit Blocks](#exit-block) but only become solid once their condition is met. These conditions can be linked to keys, strawberries, or buttons. The way the condition is set up is `room name:entity id`, and once the game recognizes the specific type of entity with the specified id in the specified room is collected, it becomes solid. To prevent softlocks, it's recommended that the Condition Block extends over the transition, so that it's not already solid when the player transitions but rather is inside it, preventing it from closing until the player exits its hitbox.

### Core Mode Toggle

These double heart-shaped switches change the Core mode from Hot to Cold and/or vice versa. It can be set to only change to Cold, only change to Hot, or both. If it's set to only change to one, it'll disable if it is on that Core mode, even if set by another Switch. If set to both, it will be able to change between the two core modes back and forth, but it can only be used again after its 1-second cooldown has passed. All change the Core Mode immediately, changing all entities affected by Core mode. If "Persistent" is checked, deaths will not return the Core mode back to what it was originally, but rather stay the same.

![core-mode-toggle](https://github.com/EverestAPI/Resources/assets/49392266/dd789e0c-8289-45c2-81b0-6f9af91122b0)

### Cover-Up Wall

Exactly the same as [Fake Walls](#fake-wall), except that it will not disappear when the player enters one. Used very scarcely in the vanilla game.

### Crumble Block

These platforms begin to crumble as soon as you interact with them (whether landing or grabbing). If you land on them, they disappear after 0.6 seconds (36 frames) or immediately after jumping, dashing, or sliding off. If you grab its side, it will always disappear after a timeout of 1 second, during which you can still jump on or off it. They regenerate after 2 seconds.

![crumble-block](https://github.com/EverestAPI/Resources/assets/49392266/0e8a3538-7d87-4b26-a797-c8cf0ddce596)

### Crumble Wall On Rumble

These blocks will crumble if a [Rumble](#rumble) trigger is activated that has nodes encompassing the block's horizontal position. The Tiletype parameter determines what tileset the block will appear as, the Blending parameter will cause the block to blend with nearby walls when ticked, and the Persistent parameter will cause the block to stay gone once destroyed, even if the room is reset.

![crumble-wall-on-rumble](https://github.com/EverestAPI/Resources/assets/49392266/619cd582-1ca1-4c14-961f-8878c64f9e83)

### Crystal Heart

The more serious collectibles. When the player touches it, they will bounce off and restore dashes. Dashing into it or throwing a [Theo Crystal](#theo-crystal) at it will make it shatter, and the player will collect it after a short cutscene, after which the player is frozen in place and the Chapter's Crystal Heart Poem line appears on the screen. The player can still die during this collection cutscene, which will not count as having collected it.

In the vanilla A-sides, Crystal Hearts are usually very hidden or hard to reach. In the vanilla B- and C-sides as well as Core, they are used as the chapter's end. The player can only collect one of them per side of a level, regardless of if there are more placed through the map. In the metadata menu, there is an option to make the collection of a Crystal Heart count as the chapter's end, similar to the Core or B/C-sides.

If Fake is ticked, the Crystal Heart will appear gray and will start the associated scene from Chapter 9 when collected. Shortly into the scene, the dialog ID specified by the Fake Heart Dialog parameter will play, and after that finishes, the heart graphic will shatter, and the dialog ID specified by the Keep Going Dialog parameter will play.

![crystal-heart](https://github.com/EverestAPI/Resources/assets/49392266/d8336ed1-677b-47cb-97b2-7fd0c17e4f24)

### Crystal Spinner / Dust Bunny

These are some of the most common obstacles used, especially from Celestial Resort through Farewell. Their hitboxes look like [this :link:](https://github.com/EverestAPI/Resources/assets/52103563/86ea4472-77f4-4d74-8c40-1a77e72e06c0): they have a main, circular hitbox in the middle that's slightly smaller than the sprite, and a second, rectangular hitbox of 4 pixels of height and 16 of length, across the center.

If 2 Spinners are set close enough, they will connect visually by covering the space between them with special Background sprites which have no hitbox. Their colors can vary, but all their hitboxes are the same, including Dust spinners. Optimal spinner placement is using the grid. It is often preferred that spinners never overlap unless necessary.

If two spinners are placed one above the other with grid alignment, the space between the two spinners is just enough (4 pixels) for a player to demodash between the two. If "Attach to solid" is marked, it will move with other moving entities, if any. If there is a regular spinner and another next to it with attached marked, they will not connect.

![dust-bunnies](https://github.com/EverestAPI/Resources/assets/49392266/fe0bbacd-8797-44d9-8631-38650ce11733)

### Dash Block

Blocks that break with a dash or other special conditions. The entities or conditions that can break one are: a player's dash, moving [Kevin](#kevin--crush-block) blocks, falling [Falling Blocks](#falling-block), or the player while inside of a [Booster](#booster-green--red) of either color.

If "Can Dash" is disabled, the player's dash can't break the block anymore, but everything else can. Marking "Permanent" means that the block will remain broken once destroyed, even after a respawn; having it unmarked will make the block reappear after every respawn. "Blending" means that, if it is in contact with Foreground tiles, it will appear to be part of the wall.

![dash-block](https://github.com/EverestAPI/Resources/assets/49392266/9a96ebdb-7a04-4251-87c6-1c6c755aa624)

### Dash Switch

These switches activate once the player dashes into it, or is activated by a [Theo Crystal](#theo-crystal). They open up the nearest closed [Temple Gate](#temple-gate) when activated.

![dash-switch](https://github.com/EverestAPI/Resources/assets/49392266/41bb805a-5d30-471d-a1de-e23c03cdd31c)

### Dream Block / Space Jam

These are the Blocks that appear all throughout Old Site/Summit 1000M. Although their outlines appear to be moving and flowing, their hitboxes are always the same. They are solid, so the player can climb on and walk on them. When the player dashes into it, they go through in whichever direction they entered until they come out through the other side. The player can go through Foreground tiles in this state, but if they collide with a hitbox that kills, they will still die, and if there are solid tiles where the player comes out, they will be "crushed" and die (unless it's another dream block, in which case they will keep going).

If the player holds the opposite direction they are moving and hold grab, when they come out of the block, they will hold onto it (if there are no spikes on the other side), unless it is only one tile wide and the player was dashing horizontally, in which case they will not grab. The player can jump out of dream blocks, and they can also hyper out of them, which consumes the player's dash.

Dream Blocks can be noded, and, if so, the Dream Block will follow the node and move back and forth slowly. Marking "Fast moving" will make it move faster. Marking "One use" will make the Dream Block disappear after the player comes out of it, but since this disappearing lacks an animation, it is rarely used. Setting the inventory to OldSite will freeze the Dream Blocks when the chapter starts, a state during which they can't be dashed through and don't move. They will unfreeze when the player activates a Dream Mirror or a trigger that changes the player's inventory.

![dream-block](https://github.com/EverestAPI/Resources/assets/49392266/5d69eea6-d904-4a26-aa56-e17ee11db984)

### Exit Block

These entities become solid if the player is not inside of its hitbox. Commonly used to block off backtracking.

![exit-block](https://github.com/EverestAPI/Resources/assets/49392266/bc539153-635a-464f-a079-9fc4f65226d6)

### Fake Block

Exactly the same as [Fake Walls](#fake-wall), except that it will not merge when in contact with Foreground tiles. [Fake Walls](#fake-wall) are recommended over Fake Blocks in most instances.

### Fake Wall

These entities appear to be solid walls from afar but have no solid hitbox. Once the player enters one, it will disappear, revealing everything under it. It's not possible to stack Fake Walls, as the edge of the others will still show. If it is touching Foreground tiles, it will "merge" with the wall.

![fake-wall](https://github.com/EverestAPI/Resources/assets/49392266/cae25c47-bdf8-4025-92f1-6a642e6b2c73)

### Falling Block

These blocks, as their name implies, fall upon interaction. If you land on top or hold on to its side, it falls after 0.6 seconds (36 frames), and if you let go or fall off, it falls immediately with a speed of 160 pps. They can break [Dash Blocks](#dash-block), and keep falling until offscreen or until they collide with Foreground tiles or other solid entities. If what they landed on moves or falls from under them, they will continue falling. One can also disable "climb fall" so that it can only be activated from the top or other entities such as [Kevins](#kevin--crush-block). It can also be used for [Badeline Boss](#badeline-boss), where they fall only after Badeline is hit in a specified node.

![falling-block](https://github.com/EverestAPI/Resources/assets/49392266/1b9ff6d6-792f-4b97-8445-ed28fcc546a6)

### Feather

Once the player touches it, they will enter a state where the player will stay in continuous movement until it times out after 2 seconds or the player lands, grabs a wall, dashes out, or dies; touching another one resets the timer. After being collected, it reappears after 3 seconds. Feathers are considered one of the hardest mechanics to control consistently (at least for players without much experience) because they take analog inputs for movement. Their movement is influenced by wind.

If shielded, they become enclosed in a bubble, which the player can bounce on and refill the dash, or can dash against to break the shield and grab the feather. If "One Use" is marked, it will not reappear once used.

![feather](https://github.com/EverestAPI/Resources/assets/49392266/93c33286-34b7-4c6e-b48d-e673e392a93c)

### Fire Barrier / Ice Block

These entities become active depending on the Core mode. Fire Barriers appear if the Core mode is set to Hot, while Ice Blocks appear if it's set to Cold. They kill the player on all sides, but they have a solid hitbox inside of their killbox, meaning the player can perform wall jumps or even wallbounces off of it (as long as they are around 1-3 pixels away from the block).

![fire-barrier](https://github.com/EverestAPI/Resources/assets/49392266/264069d6-f563-4a60-b125-d7133468eed3)
![ice-block](https://github.com/EverestAPI/Resources/assets/49392266/a0c3a99b-f161-4109-935d-13dfc3793cb1)

### Fireball / Ice Ball

If the Core mode is Hot or None, they are fireballs that kill the player on contact. If placed normally, it will remain immobile. If noded, it will follow all nodes at a regular speed, and it can cross Foreground tiles. They have a regular circular hitbox that's slightly smaller than its sprite. Multiple fireballs can be set on the same track.

If the Core mode is Cold, or "Not Core Mode" is set, they freeze over, making them Ice Balls, which gain a second horizontal hitbox. Now, the player can jump on top of one, which in turn will make the Ice Ball break, making it disappear. Apart from the top, every other side still kills the player like normal.

![fireball](https://github.com/EverestAPI/Resources/assets/49392266/e67b1083-0a23-4fd2-9669-969d3ba1f4bf)
![ice-ball](https://github.com/EverestAPI/Resources/assets/49392266/00964c97-e6bb-48bd-a2a2-e035357ee40d)

### Floaty Space Block

These blocks slowly hover up and down with a random offset, will sink slightly if Madeline stands on them, and if dashed into, they will briefly move in the direction of the dash before returning. Adjacent Floaty Space Blocks will automatically combine into a single connected block, and [Jump Through](#jump-through) Platforms and background tiles will stick to them.

![floaty-space-block](https://github.com/EverestAPI/Resources/assets/49392266/5def736e-13e2-4c8f-9a24-1152dca95fbc)

### Glass Block

Unused in vanilla Celeste, these blocks sport a wobbling starry texture and have the same contact noises as [Starjump Blocks](#starjump-block). By default, adjacent Glass Blocks will merge visually, similarly to [Starjump Blocks](#starjump-block) and [Floaty Space Blocks](#floaty-space-block).

![glass-block](https://github.com/EverestAPI/Resources/assets/49392266/2c1720a6-9d95-4229-9d8e-8e2ad790c1e2)

### Golden Block

Unused in vanilla Celeste. Originally designated for the Farewell [Golden Strawberry](#golden-strawberry), but have been relegated in favor of the final [Badeline Boost](#badeline-boost) golden room. They slide into place from the bottom if Madeline carries a [Golden Strawberry](#golden-strawberry) and is closer than 80 pixels from their left side. They sink when stood upon, similarly to Starjump Blocks.

![golden-block](https://github.com/EverestAPI/Resources/assets/49392266/84f3ec7f-34f5-41f9-8998-be942d7feb06)

### Golden Strawberry

These work almost the same as strawberries in the sense of being useless collectibles. However, these ones are usually located above the player when the chapter starts (given they have previously cleared it at least once before). They can only be collected with a [Golden Strawberry Collection](#golden-berry-collection) trigger, usually found at the end of a level. If the player dies with one, they will be returned to where the strawberry was collected, resetting the level timer if placed in the first room.

If Winged, it will try to fly away when the player dashes, like regular winged strawberries. If it's Winged No Dash, the golden strawberry will only spawn if the player hasn't dashed at all during the entire level. If used, it's typically found at the end of a level, like in vanilla Forsaken City A-Side.

![golden-strawberry](https://github.com/EverestAPI/Resources/assets/49392266/a21b49e9-a188-4cc6-abe3-a640de567397)

### Hanging Lamp

Hanging lamps from Old Site. They sway a bit when dashed through.

![hanging-lamp](https://github.com/EverestAPI/Resources/assets/49392266/9785f9cc-dd52-4cad-9ccb-9f28cbb16945)

### Heart Door

These are the gates blocking progress into Chapter 8, its B- and C-side, and the latter two-thirds of Chapter 9. The Requires parameter determines the number of [Crystal Hearts](#crystal-heart) the player needs to have collected to open the gate. If Start Hidden is ticked, the gate will be hidden at first, and come crashing down when the player gets within 12 tiles of it horizontally. The falling Heart Door will destroy any [Dash Blocks](#dash-block) in its way, and is the only thing that can kill the player in Assist Mode.

![heart-gate](https://github.com/EverestAPI/Resources/assets/49392266/442f7690-7065-491c-bac2-2cfe7761db13)

### Intro Car

Madeline's car from the Prologue. The roof and hood can be stood on, and, interestingly, springs and spikes will stick to them. If Has Road And Barriers is ticked, the road and barriers from the prologue will be generated along with the car.

![intro-car](https://github.com/EverestAPI/Resources/assets/49392266/0aabc9c4-c9e7-4829-9f81-1d8b30d2db51)

### Intro Crusher

The falling block from the first screen of Prologue. When approached (30 pixels past the left side, or 8 pixels before the right side), it will begin shaking for 1.2 seconds, and then move to its ending position over 1 second. If the player exits it early (8 pixels before the right side or 28 pixels before its left side), the shake ends prematurely.

![intro-crusher](https://github.com/EverestAPI/Resources/assets/49392266/ce376a87-c2fb-493f-936f-b6c0b0534ae4)

### Invisible Barrier

Just what they sound like: they block the player, as they are solid, but they are invisible. Often used in vanilla just offscreen to block off backtracking (such as in the Badeline fight). They are also used to prevent unintended routes, such as blocking the player from using a demodash to skip the "Search" checkpoint of Mirror Temple and get to Theo early.

### Jellyfish

Jellyfish are carryable like [Theo Crystals](#theo-crystal) but are much floatier, allowing Madeline to slowly glide downwards while holding one. The downward speed can be slightly decreased by holding up and increased by holding down. Like Theo Crystals, Jellyfish can activate [Touch Switches](#touch-switch) and [Dash Switches](#dash-switch), and if dashed into, they give a noticeable boost in the dash direction. If upwards wind is present, the jellyfish will float upwards by default, even when Madeline is holding one. If Tutorial is ticked, the jellyfish will display a tutorial box showing how to hold it, and if Bubble is ticked, it will spawn on a fragile lace platform and will not fall down until Madeline grabs it. Finally, if a Jellyfish touches a [Seeker Barrier](#seeker-barrier), it will disintegrate, not respawning until the room is reset.

![jellyfish](https://github.com/EverestAPI/Resources/assets/49392266/35224ad0-0214-4df4-8884-0d343b072f1a)

### Jump Through

These platforms found throughout the game enable the player to cross through its bottom and land on top safely. Used commonly for upwards screen transitions, aerial spikes, and one-way passages. If the player is crushed against it by a moving solid (like a [Kevin](#kevin--crush-block) or [Falling Block](#falling-block)), the player will fall through instead of dying. You can also clip through them if landing on them with a feather on the same frame you exit the feather state.

![jump-thru](https://github.com/EverestAPI/Resources/assets/49392266/b38d52e7-3d58-4470-bb76-19d67e345a4c)

### Kevin / Crush Block

Even though the code calls them Crush Blocks, everyone calls them Kevins in honor of Kevin from PowerupAudio, who provided the sounds used when they activate. Kevins can have one or both of the two axes of movement active. If the player dashes into one of Kevin's active axes, it will start moving in that direction at 240 pps indefinitely, breaking [Dash Blocks](#dash-block) and ignoring [Spinners](#crystal-spinner--dust-bunny) until it collides with something solid. If the Kevin collides with a [Falling Block](#falling-block), it will fall. Once it stops, it will attempt to return to its original position following the same path it took to get there. His movement can be interrupted at any point by hitting another of his not already active "enabled" axes or sides, and it will move in that direction.

If "Chillout" is marked, Kevin will start moving upon activation, but once it approaches the nearest solid object, it will start decelerating, stop, and remain there; its movement cannot be interrupted. If a Chillout Kevin is longer than 6 tiles in any direction, the game considers it "giant" and it becomes hardcoded to only move right, regardless of whether both axes are enabled.

![kevin](https://github.com/EverestAPI/Resources/assets/49392266/4e518910-e594-488b-91d8-6d9fa6059090)

### Key

Once you collect one, it will remain with you unless you use it, even if you die. They can only open a [Lock Block](#lock-block).

![key](https://github.com/EverestAPI/Resources/assets/49392266/7b5b2bb1-f112-4632-8066-a9270cbf9a91)

### Lightning

Lightning is a hazard with a completely solid hitbox, as opposed to that of [Crystal Spinners / Dust Bunnies](#crystal-spinner--dust-bunny). If noded, it will move back and forth between nodes over a time period defined by the Move Time parameter, in seconds. Like [Floaty Space Blocks](#floaty-space-block), adjacent lightning entities will connect visually, unless they differ in movement distance or time. If the global disabling flag set by [Lightning Breaker Boxes](#lightning-breaker-box) is set, the lightning will not spawn, unless the Per Level box is ticked.

![lightning](https://github.com/EverestAPI/Resources/assets/49392266/b4d1a1c5-96af-4745-a09b-f43aaba8a172)

### Lightning Breaker Box

When dashed into twice, these boxes will vanish and kill any [Lightning](#lightning) entities in the room. The first hit will not refresh the player's dash, but the second hit will. The Music and Music Progress parameters are used to modify the music when the breaker box is destroyed. When the Flag box is ticked, the breaker box will activate the lightning disabling flag when destroyed, permanently removing any lightning entities from the map that don't have the Per Level box ticked. Finally, if Flip X is ticked, the sprite of the breaker box will be flipped horizontally.

![lightning-breaker-box](https://github.com/EverestAPI/Resources/assets/49392266/d2ee008e-340a-4f2e-a918-e19e8600e9ed)

### Lock Block

These doors can only be opened with a Key and will open once you get close enough. Once it's opened, it will remain that way, even if you die.

![lock-block](https://github.com/EverestAPI/Resources/assets/49392266/bfac7f2a-443d-4720-9f24-86cf0301288c)

### Move Block

These blocks start moving in the direction their middle arrow states with a speed of 60 pps. They move at a constant speed. If "Fast Moving" is true, they will instead move at 75 pps. If set to "Steerable", one or two of its sides (those perpendicular to the arrow) can be grabbed or stood on, allowing the player can somewhat direct the block (the player can move the block sideways while going up or down, or up and down when going sideways) by using the directional inputs.

If it hits a solid object, the player has 9 frames to steer it away to keep it going; otherwise, it will collapse after 12 frames. After they collapse, they regenerate at their original position after 3 seconds.

![move-block](https://github.com/EverestAPI/Resources/assets/49392266/ec75c747-87ea-4fe7-b938-2e4b989de9b6)

### Moving Block / Badeline Block

These blocks move from their original position to their node and back upon being activated by a specific [Badeline Boss](#badeline-boss) node. They break once [Badeline Boss](#badeline-boss) is hit again.

![moving-block](https://github.com/EverestAPI/Resources/assets/49392266/fc03b080-2e23-4be0-bafd-cbd4b8a764bf)

### Moving or Spinning Blade, Dust Bunny and Star

They follow across a set path, whether it be circular or a straight line back and forth. Their hitbox is the same as that of a spinner, except circular ones lack the second rectangular hitbox. If the center of a circular moving blade is inside a moving entity, the spinning blade will move with it. Setting to "Dust" or "Star" will only change its appearance.

![moving-dust-bunny](https://github.com/EverestAPI/Resources/assets/49392266/cd14fc4a-8659-41d6-9579-732ca6354955)
![rotating-dust-bunny](https://github.com/EverestAPI/Resources/assets/49392266/5faff606-e9cf-4f5c-b87a-447af988d4dc)

### Moving Platform

These platforms move back and forth between its original position and its node, at regular intervals. Standing on it will not change its speed, but it will make it sink around 2 pixels.

![moving-platform](https://github.com/EverestAPI/Resources/assets/49392266/4662d43a-6c71-488a-bd7d-840fa19f1950)

### Oshiro Boss

Activated through a trigger, Oshiro spawns on the left side of the screen and follows the player across the vertical axis. After a set period of time, it will lock and charge forwards. During this time, it has a lethal hitbox, but the player can jump on his head, which will immediately neutralize him, and will give a dash back. After it goes offscreen, either after a charge or a jump on top, it will reappear.

In A-sides, there is a pattern for how long it takes to lock and charge after respawning: 1 second, 2 seconds, 3 seconds, 2 seconds, 3 seconds. In B-sides and C-sides, it is always 1 second.

![oshiro-boss](https://github.com/EverestAPI/Resources/assets/49392266/33afed36-4274-4723-bfcb-de771c190685)

### Player (Spawn Point)

These entities define where the player will respawn if they die. Upon a screen transition, the game will choose the one closest to the player to be the spawn point.

[Change Respawn](#change-respawn) triggers will change the spawn point to the nearest Player object to the trigger's center, or the nearest one to the trigger's node if one exists. [Respawn Target](#respawn-target) will act the same as a [Change Respawn](#change-respawn) trigger with a node, but will only activate if the player is transitioning.

The current spawn point will not automatically update without a transition or trigger, even if the player passes through a Player object. The game will not let the player enter a room if it does not have a Player object inside of it.

### Pufferfish

Pufferfish are launching entities that can be bounced on from above to send them downward by about 8 tiles and can be bounced upwards/sideways by springs. Additionally, if the player enters the marked radius around the bottom half of the pufferfish, it will explode, launching them away from it, and then will respawn after 2.5 seconds. Similarly to [Bumpers](#bumper), the player will be boosted further if they hold the direction they'll be launched in when the pufferfish explodes. If the Right parameter is ticked, the pufferfish will face to the right, but this is only a visual change.

![pufferfish](https://github.com/EverestAPI/Resources/assets/49392266/e408958a-cedf-459b-8eb7-203a6b7e2f14)

### Refill

These crystals refill the player's dash and stamina. If you run out of stamina while still having your dash and touch one, you'll use it, refilling the stamina. If you dash through one or touch it after having dashed, you'll refill your stamina and dash. If you have two dashes, only using one dash will still consume the refill, and using both dashes will refill both dashes, unless the second dash is temporary from a two-dash refill. Marking "One Use" will make it not reappear after being used until a respawn or a screen transition. Marking "Two Dash" will give Madeline a one-use second dash upon collection. They respawn after 2.5 seconds.

![refill](https://github.com/EverestAPI/Resources/assets/49392266/98261548-90e6-4989-9006-986281adb085)
![double-refill](https://github.com/EverestAPI/Resources/assets/49392266/9a050339-c8ac-4b54-b933-e60938a53b44)

### Rising Lava / Ice

If put in a screen, if the player is not inside a Lava blocker trigger (Everest inclusion), Lava will start rising from the bottom of the screen at a steady pace, which will kill the player on contact (though its hitbox is slightly lower than the lava appears on screen). If the Core mode is set to Ice, it will become ice instead, but otherwise function identically.

If the camera ever pans upwards, the lava will continue rising offscreen. If the screen pans sideways, the lava will move with the screen, as it's not programmed to scroll sideways. All screens of the Core in the vanilla game that uses this have a screen width of 40 tiles, the default.

![rising-lava](https://github.com/EverestAPI/Resources/assets/49392266/f9565479-09f7-45be-b456-e2231e93f8a4)

### Sandwich Lava / Ice

If set to a screen, Lava will appear on the bottom and the top of the screen. The top and the bottom will rise at the same pace as regular rising lava. If the Core mode is set to Cold, the lava will freeze over, and will start descending at a similar pace as rising Ice, but downwards. This forces the player to keep moving forward and activating the different [Core Mode Toggles](#core-mode-toggle) to avoid the lava rising too high or ice sinking too low.

![sandwich-ice](https://github.com/EverestAPI/Resources/assets/49392266/2f0cffa1-0965-452b-8b15-a04eaba9e8d7)

### Seeker

The monsters from the mirror. Once they spot the player, they will lock in and charge in. It usually charges in a straight line but can curve out if the player moves. If a charging Seeker collides with a [Temple Cracked Block](#temple-cracked-block), it will break. Seekers can also collect [Touch Switches](#touch-switch). A Seeker will ignore the player if it is inside a [Seeker Barrier](#seeker-barrier), which Seekers can't cross.

The player can jump on top of these Seekers, which makes them fall some distance, change appearance, and become intangible for about 2.65 seconds, after which they return to normal with a short shockwave that can break nearby [Temple Cracked Blocks](#temple-cracked-block), propel [Theo Crystals](#theo-crystal), and give a momentum boost to the player. It can be killed by crushing it (but it respawns if the player dies or leaves the screen). If it ever loses sight of the player, it will return to its original position.

![seeker](https://github.com/EverestAPI/Resources/assets/49392266/c982c2d4-a935-43e2-82ab-cbac1b00a387)

### Seeker Barrier

These translucent barriers have a fluid outline, but their hitboxes are even. If two or more Seeker Barriers are next to each other, they will "merge". As it blocks Seekers from moving through them, it creates safe places for the player. If a Seeker is placed inside a Seeker Barrier, it will be completely immobile, but it can still be jumped on. Seeker Barriers also cause [Jellyfish](#jellyfish) to disintegrate upon touching it.

The camera can pan sideways without a problem, but if the camera pans upwards, the lava/ice will stick to the camera, as it's not programmed to scroll vertically. All screens of the Core in the vanilla game that use this have a screen height of 23 tiles, the default.

![seeker-barrier](https://github.com/EverestAPI/Resources/assets/49392266/f436145e-d9f6-479d-91f7-6bdf0fdc0b5e)

### Sinking Platform

These platforms will begin to fall as soon as you stand on one. When you jump or fall off, it will rise until it reaches its original position or until activated again. If you land and immediately jump off of one while it is rising, you will gain extra vertical momentum.

![sinking-platform](https://github.com/EverestAPI/Resources/assets/49392266/1838ca67-9679-411c-8224-5af82afb7611)

### Snowball

The ~~infuriating~~ obstacles of the last subchapter of Golden Ridge, Cliff Face. They're enabled by entering the [Snowballs](#snowballs--wind-attack) trigger. They spawn 10 pixels past the right edge of the screen, unless Madeline is 64 pixels before the right edge of the screen. They kill the player upon contact unless the player jumps on top of them; this will destroy the snowball and let Madeline bounce off it.

![snowball](https://github.com/EverestAPI/Resources/assets/49392266/430ba548-cc5b-427a-b1e1-0d1c64a1eca8)

### Spikes

One of the most common obstacles in the game. Used for covering otherwise safe ground or walls. Their hitboxes extend 3 pixels from the base, meaning the tips don't kill the player. If you are moving in the same direction the spikes are facing, they will not kill you either. Despite them having different sprites for different chapters, their hitboxes are all the same. They attach to moving entities.

![spikes](https://github.com/EverestAPI/Resources/assets/49392266/91a83c6b-29b8-49d1-bc27-70b73e8ce0a9)

### Spring

When the player interacts with these, they lose all momentum they previously had and bounce with a set speed and direction. The bounce can be interrupted with a dash and is slightly influenced by the player's directional inputs. They attach to moving entities.

![spring](https://github.com/EverestAPI/Resources/assets/49392266/cf5e1a30-849e-4a6a-baae-6fd26921e851)

### Starjump Block

Apart from looking cool, they sink a little if you stand on them, unless "Sinks" is set to false. If two are touching each other, they will merge visually, but will still move separately. Overlapping blocks can result in the game crashing. If a Star Climb Controller is present, they will gain a light blue visual effect inside.

![starjump-block](https://github.com/EverestAPI/Resources/assets/49392266/d8e6b656-7f97-4522-987c-a349792287b7)

### Strawberry

Your regular fun but useless collectibles. If winged, it flies upward on dash, but it can still be collected while it is flying away. After grabbing a strawberry, you have to land on "safe ground" (FG tiles, most stationary solid objects, or water) for at least 9 frames to collect it.

If you add nodes to them, strawberry seeds will appear. If you touch the ground for more than 9 frames, or jump or dash while on the ground, you will lose any seeds you are carrying. (However, you can touch the ground and then walk off within 9 frames to keep them.) If all seeds are collected together, the strawberry itself will appear and remain until collected, even if the player dies.

If Moon is ticked, it will become the secret Moon Berry from Chapter 9. However, this won't work with winged or noded strawberries.

![strawberry](https://github.com/EverestAPI/Resources/assets/49392266/875035bd-d0f9-4b5b-b175-f5b89423c933)

### Strawberry Blockfield

If the player is touching one of these, they will not collect any strawberries, even if they are standing on otherwise safe ground.

![strawberry-blockfield](https://github.com/EverestAPI/Resources/assets/49392266/cc784ff7-e1f6-4541-bc89-a7061070d9e9)

### Summit Background Manager

This entity manages the Summit launch cutscenes; when Madeline passes through it during a [Badeline Booster](#badeline-boost)'s final boost, she'll freeze in place and the launch scene will begin. The Cutscene parameter determines what dialog entry to play for the cutscene, which will be skipped if the parameter is left empty or if the Intro Launch box is ticked. Badeline will always appear during the launch sequence for a cutscene included. The Ambience parameter determines the background ambience during the launch sequence, and if the Dark box is ticked, the background will become the dark version seen in Chapter 9. When the sequence finishes, the player will automatically take the screen transition directly above them in the room.

![summit-background-manager](https://github.com/EverestAPI/Resources/assets/49392266/2428aeff-bcbf-4135-9e98-64575ee05250)

### Summit Checkpoint

In essence, they are glorified mid-screen spawn point markers. Once the player is standing near it, it'll trigger a change of spawn point, so one needs to place spawn points near each one. Two Checkpoints can have the same number, but it has no purpose unless branching paths exist. The number set on their configuration window is what shows in-game. It is recommended to use these only when it should not be possible to backtrack, since they can only be activated once.

![summit-checkpoint](https://github.com/EverestAPI/Resources/assets/49392266/924652fa-1fa5-4c91-bc8d-93a453d6aaac)

### Swap Block

These blocks move from their original position to their node when the player uses their dash. It moves with a speed of 360 pps. It has a timeout of 0.8 seconds, and once it completes this timeout, it will return to its original position (regardless of whether it reaches its node or not). Dashing again resets this timeout. If the node of a given swap block is too far away, it may time out before it reaches the node, meaning it won't reach it unless the player dashes again, resetting the timeout and giving the block time to reach it.

![swap-block](https://github.com/EverestAPI/Resources/assets/49392266/a4353c74-f54b-4798-b3d2-898bd0c37c3b)

### Switch Gate

These gates move to their node once all [Touch Switches](#touch-switch) have been collected, ignoring anything solid in their way. If set to "Persistent", all Touch Switches remain collected and the Switch Gate in its node, even after a respawn. It always moves to its node in 2 seconds/120 frames.

![switch-gate](https://github.com/EverestAPI/Resources/assets/49392266/40b851f9-e72c-481f-8eb0-a988387cf54d)

### Temple Cracked Block

These red blocks can only be broken if a [Seeker](#seeker) dashes into it. If combined with Persistent, it will remain broken even if the player dies.

![temple-cracked-blocks](https://github.com/EverestAPI/Resources/assets/49392266/5105296e-66ac-4ce8-bfb6-2b7590b80aa1)

### Temple Gate

These gates have different modes, all of which act slightly differently. Closebehind makes the Temple Gate close once the player is to the right of it, and remains closed even after respawns. CloseBehindAlways close the gate once the player is on the right side, but it opens on respawns. NearestSwitch opens when the nearest [Dash Switch](#dash-switch) is activated. TouchSwitches opens when all [Touch Switches](#touch-switch) have been collected (combined with Persistent, it will remain open even after respawns). HoldingTheo turns it yellowish and only opens if a Theo Crystal is near it, and it will close if the [Theo Crystal](#theo-crystal) is far from it, which is usually used to prevent the player from reaching the end of a screen without the [Theo Crystal](#theo-crystal) (which the game really dislikes).

![temple-gate](https://github.com/EverestAPI/Resources/assets/49392266/5f86bb34-79ad-48e8-b8c3-7fe1ed378b30)

### Theo Crystal

The result of Theo entering the mirror, showing how he feels, frozen in place. The player must carry the crystal to the end of the room to proceed. Theo is invulnerable to [Seekers](#seeker) (which will merely bounce off), [Spikes](#spikes) and [Spinners](#crystal-spinner--dust-bunny) while inside this Crystal. However, if he falls offscreen or is crushed, he dies, which in turn kills the player as well. While holding the Crystal, the player loses the ability to climb up or hold on walls. Theo can also collect [Touch Switches](#touch-switch), press [Dash Switches](#dash-switch), and open HoldingTheo [Temple Gates](#temple-gate).

![theo-crystal](https://github.com/EverestAPI/Resources/assets/49392266/ec671502-93b2-4398-8fe2-ab8e643aea27)

### Touch Switch

These Switches are activated by simply touching them or getting near enough. If you collect every single one in a screen, either a [Switch Gate](#switch-gate) will activate or a [Temple Gate](#temple-gate) open up. [Seekers](#seeker) and [Theo Crystals](#theo-crystal) can activate these as well.

![touch-switch](https://github.com/EverestAPI/Resources/assets/49392266/23770f08-ed17-412b-b71c-7a236e678b3a)

### Trigger Spikes / Dust

A surface covered with trigger spikes will become deadly after the player has touched it. At first, it's harmless, but if the player touches it, it gets covered in spikes or dust once the player leaves its hitbox. It is safe as long as the player is standing inside it because it is not on a timer.

![trigger-dust](https://github.com/EverestAPI/Resources/assets/49392266/7c127fc2-48ad-41ad-a7da-9504a39ea241)

### Wall Booster / Ice Wall

When the Core mode is None or Hot, they will act as upward conveyors that automatically move the player up while they are grabbing it.

When the Core mode is set to Cold, or the entity has "Not Core Mode" set, it will act as an icy wall that the player cannot grab onto or climb jump off of (though they can still neutral jump off of it).

![wall-booster](https://github.com/EverestAPI/Resources/assets/49392266/c08cc76b-1b28-4810-b28b-a5623001b5d0)
![ice-wall](https://github.com/EverestAPI/Resources/assets/49392266/f1fec4b2-3e95-40dc-a3ef-1c0a5509bb07)

### Water

Though its outline is dynamic, it has an even hitbox. While swimming, the player will ignore all gravity and any other kind of acceleration, with all directional inputs having the same speed. If you dash while swimming, you'll immediately refill, even if you dash and exit the water, unless the water is one tile deep. There is no air gauge, so you can stay underwater indefinitely. It ignores gravity, so any water placed in the air will stay there.

![water](https://github.com/EverestAPI/Resources/assets/49392266/18d347c2-6c3a-4832-b423-89295dffb7ba)

### Wind

Activated by triggers, it pushes the player in the opposite direction depending on the strength. There are 4 directions: right, left, up, and down.

* **Left:**
  * Normal: 40 pps
  * Strong: 80 pps
* **Right:**
  * Normal: 40 pps
  * Strong: 80 pps
  * Crazy: 120 pps
* **Up:**
  * Normal: 40 pps
  * Space: 60 pps
* **Down:**
  * Normal: 30 pps
* **OnOff:** always uses 80 pps (strong).
  * Normal: switches every 3 seconds.
  * Fast: switches every 2 seconds.
* **Alternating:** always uses 40 pps (normal).
  * Blow wind for 3 seconds with 2-second pauses, switching between left and right after each pause.
* **LeftGemsOnly:** blows left at 40 pps (normal) if the player is holding strawberry seeds

![wind](https://github.com/EverestAPI/Resources/assets/49392266/2423552a-9a1e-46b4-9e2b-e3292d761b4f)

### Zip Mover / Traffic Block

These move from their original position to wherever their node is set, marked visually by the zip line, ignoring everything on their way, even Foreground tiles. When activated by grabbing or landing on top, they always take the same time to reach their node (0.5 seconds/30 frames), regardless of the distance; the farther the node is, the faster it'll go. After it reaches its node, there are 0.5 seconds/30 frames of cooldown before it returns to its original position in 2 seconds. It will only move again after it has returned to its original position, after 0.5 seconds/30 frames of cooldown.

![zipper](https://github.com/EverestAPI/Resources/assets/49392266/394a953a-a2a4-4225-a97d-b4ec8cd24df5)

# Triggers

### Bloom Fade

Works the same as [Light Fades](#light-fade), but they affect the Bloom instead of the Light.

### Camera Offset

This trigger forces the camera to move a certain amount of space specified, moving it away from the player being in the center. Camera X moves the camera in the X axis and Camera Y in the Y axis. The values can be any number, including decimals or negatives. The ratio of camera movement per value is 1 tile offset per 0.25 value, meaning a value of 1 will move the camera 4 tiles. The camera won't move past a screen's edges. This offset will remain after you exit the trigger until the player dies or transitions.

### Camera Target

This trigger will move the camera towards the top left corner of the node. Lerp strength determines how much the camera will move towards the node, so if it's set to 0, it won't move. It depends on the position mode to work as well. Marking only X or Y will make the camera move only in the axes marked. The camera offset resets upon leaving the trigger.

### Change Respawn

Sets the player's spawn point to the closest [Player](#player-spawn-point) object to the center of the trigger, or the object closest to the node if there is one.

### Detach Followers

This trigger will detach any entities following the player ([Strawberries](#strawberry), [Golden Strawberries](#golden-strawberry), [Keys](#key)), and move them to their node position. Evidence suggests that carrying a [Jellyfish](#jellyfish) into a detach followers trigger will crash the game.

### Event

Used for certain vanilla cutscenes.

### Golden Berry Collection

Causes any [Golden Strawberries](#golden-strawberry) the player is holding to collect.

### Light Fade

These triggers do exactly what their name implies: make the light fade. When setting it up, Light Fade indicates what level of light fade to force when entering the trigger, and Light Fade indicates the level when exiting the trigger. Both are based on values from 0 to 1 (including decimals), 0 being full light, and 1 being full darkness. The position mode determines in which order to take the information it's given, meaning that if the position is set backwards relative to how the trigger will be used, it will work incorrectly.

### Lookout Blockers

Prevents Watchtowers from scrolling past it.

### Mini Textbox

Causes a small text box with the specified dialog ID to appear at the top of the screen. If "Death Count" is set to -1, it will always display; otherwise, it will only play if the player has died the specified number of times in the current room.

"Mode" will determine the conditions for showing the text box: OnPlayerEnter will trigger if the player touches it, OnLevelStart will trigger immediately upon entering the room, and OnTheoEnter will trigger if a [Theo Crystal](#theo-crystal) touches it. "Only Once" will make the text box only display once per level; otherwise, it can trigger every time the player dies or the room is entered.

![mini-textbox](https://github.com/EverestAPI/Resources/assets/49392266/18afbcb9-36d2-4f5d-8907-49fd344b437c)

### Music

Used to change the music of a screen. If a screen already has music to it (set from the room configuration window), it will change while you're inside it,

### Music Fade

Works the same as a [Light Fade](#light-fade), except they affect the music volume instead. Resets if the player dies.

### Oshiro (Spawn / Leave)

If "State" is set to true, causes an [Oshiro Boss](#oshiro-boss) to spawn. Otherwise, it will cause an existing [Oshiro Boss](#oshiro-boss) to leave after it finishes its current charge. If multiple [Oshiro Bosses](#oshiro-boss) exist, only one will leave.

### Respawn Target

Acts like a [Change Respawn](#change-respawn) with a node, but only when the player is transitioning.

### Refill (Disabled / Enabled)

If "State" is set to true, touching it will disable the player from regaining their dash upon touching the ground. Otherwise, it disables this effect.

### Rumble

Entering this trigger will cause all [Crumble Wall on Rumble](#crumble-wall-on-rumble) entities between the trigger's nodes to crumble. The trigger only checks for the entities' horizontal position - the targeted entities will crumble regardless of their vertical position.

### Snowballs / Wind Attack

Entering it will either make [Snowballs](#snowball) start appearing at regular intervals.

### Stop Boost

These triggers will stop the player from moving upwards after using a final node of a [Badeline Boost](#badeline-boost). If the player doesn't screen transition or hit this trigger, she will continue to rise and get stuck offscreen or below anything solid, forcing the player to retry.

### Wind Pattern

These triggers activate whichever [Wind](#wind) pattern they have set when the player enters it.

## Other Triggers:

* Camera Advance Target
* Alt Music
* Ambience Param
* Checkpoint blocker
* Complete area
* Credits
