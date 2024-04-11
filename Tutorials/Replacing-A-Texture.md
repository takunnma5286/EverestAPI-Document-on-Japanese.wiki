This tutorial involves creating a simple mod that replaces a texture within Celeste and packaging it to be ready for release.

This page assumes that you have already set up [Everest :link:](https://everestapi.github.io).

# Table of Contents:

<details>
<summary>Click to expand the Table of Contents</summary>

*    [Mod setup](#mod-setup)
*    [Accessing vanilla textures](#accessing-vanilla-textures)
  *    [Navigating the graphics dump](#navigating-the-graphics-dump)
*    [Texture replacement](#replacing-a-texture)
<!-- *    [Editing sprite data](#editing-sprite-data) (keys?) -->
*    [Packaging your mod](#packaging-your-mod)
*    [Tips and tricks](#tips-and-tricks)

</details>

# Mod setup
Follow the [Mod Setup Tutorial](Mod-Setup) to set up your mod.

Create the following folders inside your mod folder. The `Graphics` folder should be next to the `everest.yaml` file:
```
Celeste
- Mods
  - MyExampleMod
    - Graphics
      - Atlases
        - Gameplay
```

# Accessing vanilla textures
Vanilla textures are available in the [Graphics Dump :link:](https://drive.google.com/open?id=1ITwCI2uJ7YflAG0OwBR4uOUEJBjwTCet). Download it and [extract :link:](https://support.microsoft.com/en-us/windows/zip-and-unzip-files-f6dde0a7-0fec-8294-e1d3-703ed85e7ebc) it somewhere **not in your game files**.

## Navigating the graphics dump
In Celeste, graphics are separated into multiple [Atlases :link:](https://en.wikipedia.org/wiki/Texture_atlas) based on where they are used.
In this tutorial we will only be using on the `Gameplay` atlas, but other notable ones are the `Gui` atlas, for high-resolution overworld and UI textures, and the `Portraits` atlas for character dialog portraits.

Open the graphics dump and navigate to `Graphics/Atlases/Gameplay/decals/1-forsakencity/`. In this folder there will be an number of `PNG` image files that are used for the decals specific to Chapter 1.

# Replacing a texture
In the `Gameplay/` folder you created [earlier](#mod-setup), create the following additional folders:
```
- Gameplay
  - decals
    - 1-forsakencity
```
:information_source: This must match the folder structure of the graphics dump *exactly*.

Download [this image file ![decal replacement](https://files.gamebanana.com/bitpit/sign_under_construction.png) :link:](https://files.gamebanana.com/bitpit/sign_under_construction.png) (provided courtesy of `@juno (raine)#3540`) and move it into the `1-forsakencity` folder. Make sure that the image file is named `sign_under_construction.png`. You may need to [turn on file extensions](FAQ#how-do-i-see-file-extensions) to verify this.

Now open (or restart) Celeste and enter the very first room of Forsaken City to see your new texture. If it does not show up in place of the "under construction" sign, please create a post in the `#modding_help` channel of the [Celeste Discord :link:](https://discord.gg/celeste).
<!-- 
# Editing sprite data
Most complex animated sprites in Celeste are defined in [XML :link:](https://en.wikipedia.org/wiki/XML) spritebank files.

This tutorial will edit the sprite data for the "Bumper" entity.

## Overwriting sprites
Within your mod's `Graphics/` folder, create a file called `Sprites.xml`. This mirrors the vanilla file located at `Celeste/Content/Graphics/Sprites.xml`.
```
- MyExampleMod
  - Graphics
    - Sprites.xml
```

While most vanilla assets will be completely replaced by adding a file to a mod with the same relative path, [some files will be merged together]() by Everest across all mods.
This includes the "global" `Sprites.xml` file (one located directly in the `Graphics/` folder), which means that we only need to include the sprite definitions that we intend to overwrite.

Copy the vanilla Bumper sprite definition provided below into your `Sprites.xml` file.
```xml
<Sprites>
  <bumper path="objects/bumper/" start="idle">
    <Center/>
    <Anim id="on" path="idle" frames="42-44" delay="0.06" goto="idle"/>
    <Loop id="idle" path="idle" frames="0-33" delay="0.06"/>
    <Anim id="hit" path="idle" frames="34-42" delay="0.06" goto="off"/>
    <Loop id="off" path="idle" frames="42" delay="0.06"/>
  </bumper>
</Sprites>
```


```xml
<bumper path="objects/coolmod/bumper/" start="idle">
  <Center/>
  <Anim id="on" path="on" frames="0-2,2,2" delay="0.08" goto="idle"/>
  <Loop id="idle" path="idle/active" frames="0-11" delay="0.06"/>
  <Anim id="hit" path="hit" frames="0-4" delay="0.06" goto="hit2,off"/>
  <Anim id="hit2" path="hit" frames="5-8" delay="0.06" goto="off"/>
  <Loop id="off" path="idle/off" frames="0,0-2,1,1" delay="0.06"/>
</bumper>
```
-->
# Packaging your mod
Since you already have the `everest.yaml` set up for your mod, all that is needed to package it is to compress it into a zip archive.

:warning: Make sure to zip the *contents* of your mod folder, not the folder itself
![Archive the mod folder](https://maddie480.ovh/img/zip.png)

:warning: Don't keep a zipped version of your mod alongside the folder version, since it will cause issues with asset conflicts. Only zip your mod to send it to others.

# Tips and tricks



### Make sure to check out the sidebar of this wiki for many more resources!