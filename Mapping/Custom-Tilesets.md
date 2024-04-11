## Designing a tileset
When creating a tileset, you can either use the vanilla template or the improved template by 0x0ade. If you're creating a tileset from scratch it is recommended you use 0x0ade's template. If you're editing an existing tileset you may have to use the vanilla template.

It is also possible to [create your own template](Tileset-Format-Reference), though that won't be discussed here.

#### Using the improved template by 0x0ade

The template below can be copied and edited in a standard image editor. Note that it must be saved as a png, and it cannot be resized.

![jade template](https://i.imgur.com/jUq838l.png)

Here is an annotated version of the template:

![annotated jade template](https://files.gamebanana.com/bitpit/annotated_better_template.png)

#### Using the vanilla template

Because of this template's relative complexity, it is only recommended you use it if you are editing an existing tileset. If for some reason you do wish to make a custom tileset with it, the template can be found [here :link:](https://files.gamebanana.com/bitpit/vanilla_template.png).

Here is an annotated version of the template:

![annotated vanilla template](https://files.gamebanana.com/bitpit/annotated_vanilla_template.png)

## Getting the tileset to appear ingame

Celeste stores information about each tileset in an xml file, which can be opened/edited with a regular text editor. By default your map will get tileset information from the vanilla xml, but you can configure it in the map editor to use a custom xml instead.

### Step 1 - Making your own xml
* [Download the vanilla ForegroundTiles.xml :link:](https://files.gamebanana.com/bitpit/foregroundtiles.xml) (alternatively find it in your Celeste folder -> Content -> Graphics) 
* Go to `YourModFolder/Graphics`
* Create new folders there (for example yournickname -> campaignname) to avoid naming conflicts
* Paste the `ForegroundTiles.xml` file into the new folder

> [!NOTE]
> Note when adding custom files, it is usually recommended to place them in 2 subfolders with your nickname _and_ your map / campaign name.  
> This is to avoid conflicting with maps from other people but also to prevent your maps from conflicting with each other.

### Step 2 - Enabling 0x0ade's custom template

If you are using [0x0ade's template](#Using-the-improved-template-by-0x0ade) you will need to add some lines to your xml. If you are using the vanilla template, skip this step.

Open the `ForegroundTiles.xml` file you just downloaded. Just below `<Data>` at the beginning of the file, copy-paste the entirety of [this text :link:](https://gist.github.com/0x0ade/3beb5eb3008f3f25be0b3204d1ee585a).

If you want you can edit the path to be for the first tileset in your mod `yournickname/campaignname/tilesetname`. 

### Step 3 - Adding a tileset to the xml

At the end of the `ForegroundTiles.xml` file, just before the `</Data>` line, copy-paste the following line:
```xml
<Tileset id="w" copy="z" path="yournickname/campaignname/tilesetname" sound="8"/>
```
* Replace `w` by the id you want, that is not one already used (so do not use `1`, `3`-`9`, `G`, `a`-`o`, `y` and `z`).  
* The `copy` value sets which template the tileset uses. **Use `y` for 0x0ade's template**, or use `z` for the vanilla template.
* Replace `yournickname/campaignname/tilesetName` by your nickname, your map or campaign name, and what you want to call your tileset. Remember those names, you will need them in the next step.
* Replace `8` by whatever sound you want (see [below](#Tileset-sound-IDs) for the list).

> [!IMPORTANT]
> The tileset ID has to be 1 character long.  
> It can be any valid Unicode character, but some characters have a meaning in XML, and subsequently may be parsed incorrectly by Lönn if not escaped.

Then, save and close the file.


### Step 4 - Adding the tileset image to your mod
* Go back to `YourModName/Graphics/Atlases/Gameplay`
* Create a `tilesets` folder, then a `yournickname` and a `campaignname` folder in them (the names should match what you used in `ForegroundTiles.xml` in the previous step)
* Copy your tileset there, and name it the same thing you put in ForegroundTiles.xml (`tilesetName.png` in this example)

### Step 5 - Linking the xml to your map
* Open your map editor and load your map
* Go to Map -> Metadata
* In the Foreground Tiles field, click the folder icon and select your `ForegroundTiles.xml`. (If you're still using Ahorn, you'll need to copy the path to your `ForegroundTiles.xml` manually instead: in this tutorial, it is `Graphics/yournickname/campaignname/ForegroundTiles.xml` (replace `yournickname/campaignname` by the name of the folders you created in step 1))
* Click Update. Save and reload your map.

_Thanks Xaphan and Coffe for the tutorial!_

> [!WARNING]
> When entering file paths in Ahorn be sure to use forward slash (`/`) and not back slash (`\`)


## Adding custom debris

A custom debris texture can be added to your tileset by including the optional `debris` attribute.  
Using the example above, your tileset definition should look like this:
```xml
<Tileset id="w" copy="y" path="name" sound="8" debris="Xaphan/debrisTexture"/>
```
Where the debris texture is located at `Mods/yourmod/Graphics/Atlases/Gameplay/debris/Xaphan/debrisTexture.png`.

Multiple debris textures for a single tileset, which will be selected from randomly, can be added by renaming the images as follows:
```
debrisTexture00.png
debrisTexture01.png
debrisTexture02.png
...
```

## Making your tileset ignore other tiles

Note the `ignores` tag in the tileset below:
```xml
<Tileset id="1" copy="z" path="dirt" ignores="g"/>
```
If you add this tag to your tileset, it will not connect to tilesets of given tileset id's.

You may list several id's as follows: `ignores="a,b,c"`

If you want to ignore every possible tile you can add: `ignores="*"`

## FAQ and common errors

#### My tileset won't appear in Ahorn!
Double check the ForegroundTiles.xml path you put in Ahorn is correct. 

#### My tileset appears, but it's just a pink texture!
Your XML has loaded correctly, but something is wrong with your tileset. Most likely you put the wrong file path to the image in the XML. It is also possible your tileset doesn't match the template if it's the wrong size, etc.
Your file structure should look like this:
![image](https://user-images.githubusercontent.com/43452521/176455132-16daaa10-2f68-4db2-834c-80ec83e039a3.png)

The corresponding path for the tileset in the XML file is then: `"Rain/Monochrome/Whitespace"`.

Replace `Rain` with your nickname, `Monochrome` with your campaign name and `Whitespace` with the name of the png file, minus the `.png` extension.




#### When I enter the xml path into Ahorn, it comes up with an error!
Most likely you accidentally messed up the formatting of the XML. See if there is an important line like `<Data>` you deleted. If you can't find the error, try starting with a fresh xml.

#### How do I add Background Tiles? 
The same way as Foreground, except you use BackgroundTiles.xml instead of ForegroundTiles.xml, and you don't give them a sound parameter. It's also a good practice to name them in bgTilesetName.png format. 

## Tileset Sound IDs

The following IDs were copied from the Celeste FMOD Studio project.  
They can be found in event:/char/madeline/footstep - thanks to Kevin Regamey from PowerUp Audio!

Entries marked as (unused) don't have any sound associated to them.  

<details>
<summary>Click to expand Tileset Sound IDs</summary>

0. null
1. **asphalt**
2. **car**
3. **dirt** (used in tilesets: dirt, core)
4. **snow** (used in tilesets: snow, summit)
5. **wood**
6. **bridge**
7. **girder** (used in tileset: girder)
8. **brick** (used in tilesets: tower, stone, cement, rock, woodStoneEdges, poolEdges, templeA, templeB, cliffsideAlt, reflection, summitNoSnow)
9. **traffic block**
10. (unused)
11. **dreamblock inactive**
12. **dreamblock active**
13. **resort wood** (used in tileset: wood)
14. **resort roof**
15. **resort platforms**
16. **resort basement**
17. **resort laundry**
18. **resort boxes**
19. **resort books**
20. **resort forcefield**
21. **resort clutterswitch**
22. **resort elevator**
23. **cliffside snow** (used in tileset: cliffside)
24. (unused)
25. **cliffside grass** (used in tileset: deadgrass)
26. (unused)
27. **cliffside whiteblock**
28. **gondola**
29. (unused)
30. (unused)
31. (unused)
32. **glass**
33. **grass** (used in tileset: grass)
34. (unused)
35. **cassette block**
36. **core ice**
37. **core rock**
38. (unused)
39. (unused)
40. **glitch** (used in tileset: scifi)
41. (unused)
42. **internet café**
43. **cloud**
44. **moon** (used in tileset: lostlevels)
</details>

<details>
<summary>Click to expand Tileset Sound ID Table</summary>

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->

Tileset ID | Tileset Name | Sound ID | Sound Name
-- | -- | -- | --
1 | dirt | 3 | dirt
3 | snow | 4 | soft snow
4 | girder | 7 | metal girder
5 | tower | 8 | brick
6 | stone | 8 | brick
7 | cement | 8 | brick
8 | rock | 8 | brick
9 | wood | 13 | resort wood
a | wood stone edges | 8 | brick
b | cliffside | 23 | cliffside snow
c | pool edges | 8 | brick
d | temple A | 8 | brick
e | temple B | 8 | brick
f | cliffside Alt | 8 | brick
g | reflection | 8 | brick
h | grass | 33 | reflection grass
i | summit | 4 | soft snow
j | summit No Snow | 8 | brick
k | core | 3 | dirt
l | deadgrass | 25 | dry grass
m | lostlevels | 44 | moon
n | scifi | 40 | glitch
o | {was never used} | 43 | cloud

<!--EndFragment-->
</body>
</html>
</details>