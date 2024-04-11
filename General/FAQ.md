# Table of Contents:
- [**Playing Mods**](#playing-mods)
  - [**Where do I start?**](#where-do-i-start)
  - [**Where do I get mods?**](#where-do-i-get-mods)
  - [**Can I mod a Nintendo Switch?**](#can-i-mod-a-nintendo-switch)
  - [**Can I mod a Steam Deck?**](#can-i-mod-a-steam-deck)
  - [**Which PC versions can be modded?**](#which-pc-versions-can-be-modded)
  - [**How can I backup my save data?**](#how-can-i-backup-my-savedata)
  - [**What's .NET Core Everest?**](#whats-net-core-everest)

- [**Making Maps**](#making-maps)
  - [**What do I need to start making maps?**](#what-do-you-use-to-make-maps)
  - [**How do I play my map?**](#how-do-i-play-my-custom-map)
  - [**How do I see file extensions?**](#how-do-i-see-file-extensions)
  - [**Why do I have to include my nickname in my folders?**](#why-do-i-have-to-include-my-nickname-and-modname-in-my-folders)
  - [**What are "Flags"?**](#what-are-flags)

- [**Making Code Mods**](#making-code-mods)
  - [**How do I look at Celeste's code?**](#what-are-you-using-to-look-at-celestes-code)
  - [**How do I modify Celeste's code?**](#what-are-you-using-to-modify-celestes-code)
  - [**How do I create a code mod?**](#how-do-i-start-making-code-mods)
  - [**Why can't I build my code mod after an update to Core?**](#why-cant-i-build-my-code-mod-after-an-update-to-core)


# Playing Mods

## Where do I Start?
Install [Olympus :link:](https://everestapi.github.io/#installing-everest) (the installer and mod manager) and [Everest :link:](https://everestapi.github.io/) (the mod loader).

## Where do I get mods?
Most people host their mods on [GameBanana :link:](https://gamebanana.com/games/6460), but you can also find finished and work-in-progress mods posted in the `#modding_showcase` and `#modding_wip` channels of the [Celeste Discord :link:](https://discord.gg/6qjaePQ).

## Can I mod a Nintendo Switch?
<a id="switch"></a>
No. See [here](Nintendo-Switch-Modding) for more information.

## Can I mod a Steam Deck?
Yes, follow the [Linux install instructions :link:](https://everestapi.github.io).

## Which PC versions can be modded?
<a id="pc"></a>
At the time of writing:

:heavy_check_mark: The Steam, Epic Games, and itch.io versions **can** be modded.

:x: The Microsoft / Xbox Store version **cannot** be modded.  
For more information see [this post :link:](https://discord.com/channels/403698615446536203/683777712115941407/774671383828496514) from the [Celeste Discord :link:](https://discord.gg/6qjaePQ) (Paraphrased here):
>- **The game is encrypted** on a per-user license basis, meaning **no mods without cracking the game, even to just replace maps or text**.
>- It is built using the [Universal Windows Platform :link:](https://docs.microsoft.com/en-us/windows/uwp/get-started/universal-application-platform-guide) and [.NET Native :link:](https://docs.microsoft.com/en-us/dotnet/framework/net-native/net-native-and-compilation), meaning **the mod loader would have to be completely rewritten**.
>- In short, **UWP Celeste is as locked down as the Xbox version. Neither the Celeste devs nor the Modding Community can change this**.

Note that on Windows there are actually two versions of the game available, XNA and FNA, with slightly different behaviour; on Steam you can opt in to the FNA version by selecting the "opengl" beta.

## How can I backup my savedata?
Make a copy of the `Saves` folder.  
For the platform-specific location of this folder, look [here :link:](https://www.pcgamingwiki.com/wiki/Celeste#Save_game_data_location).

## What's .NET Core Everest?
As some readers might already know, Celeste is written in C#, which is one language in the .NET ecosystem.
The base game, in addition to previous versions of Everest, used to run on an older .NET runtime called .NET Framework.
.NET Core Everest however, as the name implies, runs a more modern runtime, simply called ".NET" (which used to be called .NET Core - blame MS for not being able to properly name things).

Switching runtimes offers numerous advantages; see the following (paraphrased) list of advantages from the initial announcement:
> **For players:**
> - full backwards compatibility with mods
> - `core`-branch Windows installs run as 64 bit instead of 32 bit processes. **This means that the 4GB memory limit is no longer present, Celeste can now take advantage of all the RAM in your system!**
> - **big performance improvements on all platforms: load times have been reported as being up to halved** (first starts may take longer because Everest needs to rebuild the relinker cache)**
> 
> **For modders:**
> - ability to use up-to-date cross-platform tooling to for your mods, including debuggers
> - access to modern .NET API improvements like e.g. fast `Span`s
> - `reorg` MonoMod is being used instead of the old legacy MonoMod, increasing performance and stability of hooks
> - full technical consistency across all platforms. Mods made on one platforms should now always work on all other platforms out of the box, instead of sometimes encountering API differences / other compatibility issues

Everest versions 4465 and above are running on .NET Core Everest, while 4449 and below are considered legacy. Make sure to update Everest if you haven't played for a while.

If you encounter any issues, let us know in the `#modding_help` channel over at [official Celeste Discord server :link:](https://discord.gg/celeste)!

# Making Maps

## What do you use to make maps?
[Lönn :link:](https://github.com/CelestialCartographers/Loenn/blob/master/README.md), the community made map making program. It is a visual editor, with full support for modded entities.  
Lönn can be installed through [Olympus :link:](https://everestapi.github.io/#olympus) (recommended), or manually by following the instructions on the [README page :link:](https://github.com/CelestialCartographers/Loenn/blob/master/README.md).

## How do I play my custom map?
Once you have Everest installed, you can play your map simply by saving the `.bin` file from Lönn into the Mods folder inside your Celeste install folder.  
*However*, it is recommended to follow the [Mod Structure](Mod-Structure) guide, since it allows you to do things like add custom assets, change your map's name in-game, and much more.

## How do I see file extensions?
![Enable "File name extensions" in explorer](https://github.com/EverestAPI/Resources/assets/52103563/c3952fd0-ba87-4ce8-828d-ded455265940)

## Why do I have to include my nickname and modname in my folders?
<a id="conflicts"></a>
While Celeste loads, Everest merges all custom assets with the ones from the base game. When it does, *it does not keep track of the mod that the assets came from*.  
This means that if two mods have a file in the same location *relative to the mod folder*, one will overwrite the other. This also applies to vanilla assets, and it is heavily discouraged to overwrite vanilla assets (textures, maps, dialog, etc) because it can be difficult to pin down which mod is overwriting them.  
:information_source: Some files are handled specially by Everest, and conflicting ones will be merged together rather than overwritten. This includes dialog files and top-level spritebanks.

## How do I change/add/configure ______ for my map?
Check the [Mod Structure](Mod-Structure) and [Map Metadata](Map-Metadata) pages, your question will likely be answered there. 

## What is ______ called in Lönn?
See the list of [base-game Entities](Entity-and-Trigger-Documentation) for the commonly used names (The Celeste Fandom wiki is unreliable).

## How do I add a background to my map?
Read the [Stylegrounds](Adding-Stylegrounds) guide.

## How do I add custom _____ to my map?
1. Check for a wiki page that covers it (check the sidebar too!):  
   [Dialog](Adding-Custom-Dialogue), [Tilesets](Custom-Tilesets), [Portraits](Custom-Portraits), [Music/Audio](Adding-Custom-Audio)
2. Make sure to check the [Mod Structure](Mod-Structure) and [Map Metadata](Map-Metadata) pages too
3. Look for an existing [custom entity :link:](https://maddie480.ovh/celeste/custom-entity-catalog) that does what you want
4. Ask in the `#modding_help` channel on the [Celeste Discord :link:](https://discord.gg/6qjaePQ)

## What are "Flags"?
<a id="flags"></a>
In short, a session flag is something that can be enabled or disabled.  
When starting a level, all flags start disabled and can be turned on/off with flag triggers, some custom entities, and within [Lua Cutscenes :link:](https://gamebanana.com/mods/53678).  
Flags are particularly useful for two things: 
1. When you enable a flag it stays enabled until the player exits or restarts your level so you can use it to make something happen only once.
2. Many things react to flags being enabled or disabled, like flag switch gates or stylegrounds, which makes it possible to easily create new interactions between different helpers.

The easiest to play around with flags is with the Lever and Lamp from the Pandora's Box mod. By setting the flag property of both entities to the same thing, you can toggle the session flag by flipping the lever, and the lamp will react accordingly.

# Making Code Mods

## What are you using to look at Celeste's code?
There are many different [decompilers :link:](https://en.wikipedia.org/wiki/Decompiler) that can be used to look at Celeste's code, commonly used are [dnSpy :link:](https://github.com/dnSpyEx/dnSpy) and [ILSpy :link:](https://github.com/icsharpcode/ILSpy).

## What are you using to modify Celeste's code?
While dnSpy lets you modify Celeste's code directly, it's not really a feasible way to distribute mods to others.  
Everest uses [MonoMod :link:](https://github.com/MonoMod/MonoMod), which allows methods to be "hooked", or detoured, at runtime. If you do find something that _must_ be patched by Everest, ask for help in the `#modding_help` channel on the Discord server.

## How do I start making code mods?
[Set up your code mod](Code-Mod-Setup), then try [modifying vanilla code](Making-Code-Mods), making [custom entities](Custom-Entities-and-Triggers), or [writing your own cutscenes](Creating-Custom-Events). This wiki assumes an existing knowledge of the C# programming language. 

## Why can't I build my code mod after an update to Core?
Older Code mods need to be migrated to properly work on .NET Core versions of Everest - see [the migration guide](Code-Mod-Core-Migration-Guide) for details on how to do this.