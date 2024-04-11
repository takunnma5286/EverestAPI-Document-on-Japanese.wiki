This tutorial is designed to help people who are interested in making code mods, but either don't know C#, or want some examples of how to make a basic mod. It will often link outside sources for more detailed explanations, and will show you what resources you have available to figure out problems for yourself rather than just show you exactly how to do something.
# Section 1 What is an IDE

The first step to start coding is to choose and set up an IDE. IDE stands for Integrated Development Environment, it can be thought of similar to choosing a word processor like Google Docs vs. Microsoft Word, or an image editor like Photoshop vs. Aseprite. While both Google Docs and Word take the same input, your text, what they can do with that, and how they achieve that varies, for example Word might have a font Google Docs doesn't, and Google Docs saves your work in your Google account, IDEs are the same concept. For this tutorial you will see how to set up Visual Studio, but most modern C# IDE's will work as well.
# Section 2 Installing Visual Studio
First go to the [Visual Studio download page :link:](https://visualstudio.microsoft.com/downloads/) and select Community Edition.

This will automatically start downloading the installer for Visual Studio.
For Celeste modding you will need to install [this :link:](https://dotnet.microsoft.com/en-us/download/dotnet/7.0) (note: .net 7 is the version which everest runs on, but any version higher than that, e.g .net 8, should work too), for a more detailed installation tutorial look [here :link:](https://learn.microsoft.com/en-us/visualstudio/install/install-visual-studio?view=vs-2022).
# Section 3 Set up the mod template
Once you have Visual Studio installed, You can follow this [guide](Code-Mod-Setup), or you can use this command `dotnet new celestemod --Samples`rather than what the guide says (you can open the console on Windows by pressing the Windows key and typing "cmd").
Once that is all set up, if you are having difficulties with installing the template feel free to reach out on the [Celeste Discord :link:](https://discord.com/invite/celeste).

# Section 4 What am I looking at?
This section is all about explaining what is happening in the example entity.

To open your mod open the Example `Mod.csproj`.
You should see this:
<img width="1280" alt="Screenshot 2023-09-19 004250" src="https://github.com/EverestAPI/Resources/assets/6924513/f3f1960e-5dc9-4b34-b2ee-2526ad8a71f9">

this side bar contains all the files that you have access to in your code, take note of dependencies, it contains the source code for celeste decompiled, so if you need an example of how celeste did something you can find it here:

<img width="223" alt="Screenshot 2023-09-19 004728" src="https://github.com/EverestAPI/Resources/assets/6924513/d8d4684d-16dc-496b-b464-67b196fe2a89">
<img width="217" alt="Screenshot 2023-09-19 005054" src="https://github.com/EverestAPI/Resources/assets/6924513/75eb252f-1b64-4aca-8377-d1527e64240b">

As an example to find the code for the seeker entity, double click celeste in the dependencies, it will open an explorer in your main window with a search bar at the top, search for seeker and you will see this:

<img width="1280" alt="Screenshot 2023-09-19 005353" src="https://github.com/EverestAPI/Resources/assets/6924513/9ac9bb2f-fb31-463a-b21f-40841a5fc31a">

Now there are a lot of things here, `Celeste.Seeker` is the entity, all things from Celeste will be named like this: Celeste.OOOO
Here's what it looks like inside the class:

<img width="1278" alt="Screenshot 2023-09-19 005400" src="https://github.com/EverestAPI/Resources/assets/6924513/bb6b2f5b-bc73-42a8-b82f-091276ff1c5c">

Orange triangles are classes.
Purple cubes are functions inside classes.

<img width="126" alt="Screenshot 2023-09-19 051702" src="https://github.com/EverestAPI/Resources/assets/6924513/a86cc6e0-57e2-452e-9e67-4316dc5aa1e2">

Anything starting with IL or ON is what is called a hook, basically a point you can use to add code when that thing happens like `ON.Celeste.Seekerbarrier` is used when you want to change or add stuff that happens when the seeker barrier is used.

<img width="370" alt="Screenshot 2023-09-19 010304" src="https://github.com/EverestAPI/Resources/assets/6924513/3be5005f-6beb-4208-a90a-30eb93eb34f9">

Now navigate to the entities folder, and double click on SampleEntity.cs to open that class it should look like this. Let's break down each part of this:

<img width="224" alt="Screenshot 2023-09-19 010900" src="https://github.com/EverestAPI/Resources/assets/6924513/059ec4af-0b18-4c4b-9fcb-1b4fa23eaec8">
<img width="983" alt="Screenshot 2023-09-19 011359" src="https://github.com/EverestAPI/Resources/assets/6924513/ecddd5c5-0f12-4bf4-82fb-583054b5d9df">

These are stating that you are using these libraries in your file, you shouldn't worry about these unless you have an error when you try to use a function
like this, you should hover over the code giving the error, click show potential fixes, and it will give you options like add `Using System` in this example, or change cos to Cos

<img width="322" alt="Screenshot 2023-09-19 011543" src="https://github.com/EverestAPI/Resources/assets/6924513/09ff41ff-e543-4cb0-aead-b5ac52f12b97">
<img width="479" alt="Screenshot 2023-09-19 012020" src="https://github.com/EverestAPI/Resources/assets/6924513/cc581258-4067-44b4-b73f-c986b0de0b24">

<img width="684" alt="Screenshot 2023-09-19 012100" src="https://github.com/EverestAPI/Resources/assets/6924513/152fafa8-ec89-4aa3-8398-f57e96e4a1c2">

<img width="719" alt="Screenshot 2023-09-19 012319" src="https://github.com/EverestAPI/Resources/assets/6924513/faf4af2f-846a-491d-8420-8eb8a26ea636">


('Math.Cos()' is used to find the cosine of an angle)


Next is the namespace, this is where this class exists inside the code, as an example this entity will exist inside Celeste inside Mod as this image shows

<img width="537" alt="Screenshot 2023-09-19 012549" src="https://github.com/EverestAPI/Resources/assets/6924513/45d4391e-002b-4981-bfa1-b81639a59dd9">
 
<img width="1075" alt="Screenshot 2023-09-19 013632" src="https://github.com/EverestAPI/Resources/assets/6924513/1cbef2f7-c38b-44ce-a4e8-31b640cd0dae">




A good way to think about this is these two are the same, and this is used for making things easier to understand, and structure:

<img width="564" alt="Screenshot 2023-09-19 013912" src="https://github.com/EverestAPI/Resources/assets/6924513/bc9e41cb-5de8-4932-bd49-3de01e940b20">

<img width="1274" alt="Screenshot 2023-09-19 014047" src="https://github.com/EverestAPI/Resources/assets/6924513/db3e14f2-57c2-4b39-97b0-68846645b4ad">


`[CustomEntity("Example_Mod/SampleEntity")]` is telling Everest and Lönn what your entity is called, we will go over this later in the Lönn section

<img width="380" alt="Screenshot 2023-09-19 012613" src="https://github.com/EverestAPI/Resources/assets/6924513/300bf505-2acd-4e76-9825-5f53a0757855">

`public class SampleEntity : Entity` this code is saying that this class named sample entity extends the class Entity, which means it inherits all variables, functions and anything else that this contains as an example the entity class contains these variables, so if you run `Active = false;` it will have that variable already and all the logic associated with it

<img width="537" alt="Screenshot 2023-09-19 012549" src="https://github.com/EverestAPI/Resources/assets/6924513/7c693de9-33ba-4312-8f35-7724aac1ad3d">

<img width="676" alt="Screenshot 2023-09-19 015033" src="https://github.com/EverestAPI/Resources/assets/6924513/efd18469-a875-433e-b056-1e52bca3a5a6">
<img width="534" alt="Screenshot 2023-09-19 015131" src="https://github.com/EverestAPI/Resources/assets/6924513/76cffe03-4258-4876-bf3d-5f9d5e0538f0">


This is what is called an initializer, it runs one time, when you create one of these, its good to set variables in here that you want to be the default, or any code that you only want to run once.


The `: base(data.Position + offset)` means that it extends the base function for its position and offset, best not to mess with this in most cases as it allows things like lonn to place your entity in the correct places.

<img width="604" alt="Screenshot 2023-09-19 015319" src="https://github.com/EverestAPI/Resources/assets/6924513/2943e44d-4308-4ffd-8b40-7fd246bc7574">

As a note, if you want to see for yourself what anything does you can hover over the function or any part of it to see what that code contains.

<img width="469" alt="Screenshot 2023-09-19 020006" src="https://github.com/EverestAPI/Resources/assets/6924513/0683750d-f2c8-4794-841a-779f939c03b8">

<img width="472" alt="Screenshot 2023-09-19 020024" src="https://github.com/EverestAPI/Resources/assets/6924513/6d1ab56f-f771-4a9d-a7d0-7780b2e2d3c3">

Now inside the initializer you have the logic that runs once when this is created, so when you place one of these in lonn, then load the map, when you enter the room with this entity, this code runs, in this example, it gets the data from `Sprites.xml`, then it sets the hitbox to be a `Hitbox` 16 pixels wide by 16 pixels tall that originates from the center of your sprite.

<img width="437" alt="Screenshot 2023-09-19 020336" src="https://github.com/EverestAPI/Resources/assets/6924513/f412c98d-6a9a-426a-b33a-a1a6da0b9f30">

<img width="652" alt="Screenshot 2023-09-19 020819" src="https://github.com/EverestAPI/Resources/assets/6924513/d18978b5-ad90-4a03-b980-ffbd72d6a40e">

Note you can use CelesteTAS and mess around with this to see what changing this does, such as setting the -8 to 0 or 16 to 12, in general, it shoudld be structured like this though Hitbox(x, y, -x / 2, -y /2) as this will make it originate from the center of the sprite.


Now let's explain the spritebank, or Sprites.xml that 'Add(GFX.SpriteBank.Create("sampleEntity"));' is reading from. Go to your solution explorer, and go to Graphics:

<img width="208" alt="Screenshot 2023-09-19 021540" src="https://github.com/EverestAPI/Resources/assets/6924513/6c933423-4d23-4007-8df8-f49b7dd7df2b">

double click on Sprites.xml and you will see this:

<img width="672" alt="thing2" src="https://github.com/EverestAPI/Resources/assets/6924513/360d8151-1955-446a-84cf-7b1d686ce7e3">

The top is some settings for reading this xml file.
Under that there's `<Sprites>`


<img width="672" alt="Screenshot 2023-09-19 021714" src="https://github.com/EverestAPI/Resources/assets/6924513/eef1790c-b65e-4212-ad7b-4381c9d35a82">


This works similar to a folder or a class, where everything inside this is your sprites it ends on `</Sprites>`

<img width="672" alt="thing" src="https://github.com/EverestAPI/Resources/assets/6924513/cc7da276-2a21-4ac2-815d-99f32c1b0dc2">


Next is the declaration of <sampleEntity> this is what `Add(GFX.SpriteBank.Create("sampleEntity"));` is using inside the create function, if we change it like this:

<img width="638" alt="Screenshot 2023-09-19 022518" src="https://github.com/EverestAPI/Resources/assets/6924513/d2f701ec-6dc1-40ce-915e-3b3a66e15862">
<img width="525" alt="Screenshot 2023-09-19 022532" src="https://github.com/EverestAPI/Resources/assets/6924513/550b4eb0-8a85-4c00-819f-2be7b122cc34">

It will do the exact same thing, this is just the name you can use to find this data.

Next you have it setting the path to be "objects/Example_Mod/sampleEntity/" which you can see here
image
and it is setting the starting animation to be "idle".
After this it sets the justification, which is where is 0,0 on the sprite, on this current one 0.5,0.5 it will be halfway up the sprite's height, and halfway through its width at 1,1 it justifies in the top left, and 0,0 bottom right
image
> next it is making a new animation, with the id "Idle" which is what the sprite defaults to using, for understanding how to make animations check [here](Adding-Sprites)


Now that we know what everything does, let's start making our own!

# Section 5 Making a Custom Goomba
**So the first thing you have to think about when making a custom entity is, is asking yourself, does this already exist?, a quick way to check is** [**the custom entity list** :link:](https://maddie480.ovh/celeste/custom-entity-catalog)

if it doesn't, or it doesn't work the way you need, either ask the creator if they can add the feature you want, or make your own!

For this example I want to make a goomba, I want it to move left until it hits a wall, then it moves right, you can jump on it to kill it, so first I check the custom entity list, press ctrl+f and search goomba, see that it's not there, and decide I'm gonna make it.

<img width="1280" alt="Screenshot 2023-09-19 024332" src="https://github.com/EverestAPI/Resources/assets/6924513/b8f77e23-b04d-4baf-9719-a1cfbdc8b999">

<img width="821" alt="Screenshot 2023-09-19 024358" src="https://github.com/EverestAPI/Resources/assets/6924513/bd3cab81-d8f1-4300-84fb-6f9b476637a7">


First let's make a class inside the entities file named Goomba.cs (cs stands for csharp)

<img width="695" alt="Screenshot 2023-09-19 024720" src="https://github.com/EverestAPI/Resources/assets/6924513/598cac8d-90ca-4f62-a06d-70b4963ea58a">

<img width="393" alt="Screenshot 2023-09-19 024732" src="https://github.com/EverestAPI/Resources/assets/6924513/9b784e03-7ec6-45b9-989d-8623ed52f4cc">


Next I copy paste the sample entity to get a base for making my goomba

<img width="518" alt="Screenshot 2023-09-19 024753" src="https://github.com/EverestAPI/Resources/assets/6924513/4601cd18-30b5-4723-8902-39f26ddffccd">

<img width="767" alt="Screenshot 2023-09-19 024823" src="https://github.com/EverestAPI/Resources/assets/6924513/4c34db6e-3368-4a6c-ba6a-76fc0d7f8315">




Then I change the class, initializer and '[CustomEntity("Example_Mod/Goomba")]' so they all are my entity's name "Goomba"

<img width="643" alt="Screenshot 2023-09-19 024919" src="https://github.com/EverestAPI/Resources/assets/6924513/d1640925-8c25-4ece-8ba9-fbfbc105b874">

Now I think about if there is anything in Celeste similar to a goomba so I can see how Celeste implemented it, so I look up the snowball because it moves left to right, and you can jump off it, and see it has these functions in it.

<img width="1071" alt="Screenshot 2023-09-19 025406" src="https://github.com/EverestAPI/Resources/assets/6924513/af5eddc9-0aac-466b-aee7-f8e48fb9bd3c">

<img width="1050" alt="Screenshot 2023-09-19 025416" src="https://github.com/EverestAPI/Resources/assets/6924513/185fdbd9-65a6-4563-9fd7-563731fc67af">

<img width="828" alt="Screenshot 2023-09-19 025440" src="https://github.com/EverestAPI/Resources/assets/6924513/a9e43018-17b2-4ee6-b294-3ee22741ceac">

<img width="640" alt="Screenshot 2023-09-19 025449" src="https://github.com/EverestAPI/Resources/assets/6924513/8995bc77-8343-46b3-afd9-7327b75da6ea">

Now because I am using this for reference, I pin the tab so I can check back quickly by clicking on it from the top.

<img width="1068" alt="Screenshot 2023-09-19 025611" src="https://github.com/EverestAPI/Resources/assets/6924513/73b08355-1ec3-4150-81ee-a14dea4cbf12">

Then I start making my own update function for my goomba, the update function is an override, so this will run instead of whatever is in the default entity's update function, so we add base.Update(); so that it runs the default update function, then our code:


<img width="640" alt="Screenshot 2023-09-19 025449" src="https://github.com/EverestAPI/Resources/assets/6924513/cb2fbd30-7304-4bd4-89ed-c34ad3931117">


_(Note that if you see a gray outline of text you can press tab to auto complete your code to that)_

<img width="654" alt="Screenshot 2023-09-19 025919" src="https://github.com/EverestAPI/Resources/assets/6924513/66ba085d-0431-4ba5-827d-ac54a44e93e5">

The update function runs once every frame and I want my goomba to move to the left to start and I see that in the snowball code has this:

<img width="470" alt="Screenshot 2023-09-19 030425" src="https://github.com/EverestAPI/Resources/assets/6924513/5576255b-0971-4c7d-b922-a9d5988aba28">

**this code can also be written as `base.X = base.X - (200 * Engine.DeltaTime)`**
Let's work through what this does on a couple frames to understand this, based on the reset position function here:

<img width="760" alt="Screenshot 2023-09-19 030837" src="https://github.com/EverestAPI/Resources/assets/6924513/2201c52c-8a32-48c4-a4d1-707a8a399820">

We know when it resets it starts at ten pixels to the right of the camera, we will pretend this is 410, in reality it is based on where the player is in the level but for thinking through this, it is 410.


**So now our equation is `410 = 410 - (200 * Engine.DeltaTime)`**


**now what about Engine.DeltaTime?**
Engine.DeltaTime is a number between 0 and 1 based on how much time has passed in the game
Typically it is 1/60 or 0.01666~ as the game runs at 60 frames per second but it is good to use this to avoid lag affecting things, or if the game speed is slowed, this does too

<img width="805" alt="Screenshot 2023-09-19 031511" src="https://github.com/EverestAPI/Resources/assets/6924513/42f7d0f3-dc4d-4b1f-a830-ced8a10c5337">

**so our equation is now**


**410 = 410 - (200 * 0.1666~)**


**Now we can see where our snowball will be on the next frame with some simple math!**
**pemdas it out, parentheses**


**410 = 410 - 3.333~**


**then subtraction**


**410 = 407.666~**


**So the next frame it will be at 407.666~**


**Now let's repeat for the next frame**


**Since delta time, and 200 haven't changed our equation looks like this**


**407.666~ = 407.666~ - 3.333~**


**407.666~ = 404.333~**


So we now know, this is moving left at a rate of **3 1/3 pixels per frame!**


Now I think I can make my goomba do the same because it is also an entity, so it has an X position.
So I write this in my update function:

<img width="553" alt="Screenshot 2023-09-19 032819" src="https://github.com/EverestAPI/Resources/assets/6924513/fdcaab18-d38d-401b-8bb2-04cffb2c2c22">

To test if this works, set up some sprites, and a Lönn plugin so it can be placed in the map:

<img width="596" alt="Screenshot 2023-09-19 033236" src="https://github.com/EverestAPI/Resources/assets/6924513/4f6d5681-17fc-4591-a8c4-99e9094ce11c">

<img width="227" alt="Screenshot 2023-09-19 035130" src="https://github.com/EverestAPI/Resources/assets/6924513/80447e9d-0ef3-40df-b927-80ff6589a737">

<img width="660" alt="Screenshot 2023-09-19 035122" src="https://github.com/EverestAPI/Resources/assets/6924513/0882c3a5-4723-4c02-8935-e97f7c158c0d">

<img width="699" alt="Screenshot 2023-09-19 035116" src="https://github.com/EverestAPI/Resources/assets/6924513/092a4904-19c7-43c3-8c60-b31f591e46c9">

_(There will be more about Lönn later)_
So now, I have my mod all set up, but when I run Lönn it isn't in there - first you need to build your solution. Celeste can't read cs files, so building makes it into a .dll file Celeste can read, so either press F6 or go to build in Visual Studio and press build, then, make a little testing map for your mod.

<img width="691" alt="Screenshot 2023-09-19 033810" src="https://github.com/EverestAPI/Resources/assets/6924513/673f4147-d3e9-4f67-a3e7-e25b25892db3">


Now, these images weren't loading in Lönn, so I looked at it for a while and realized, my folder had a space in the name, it needs to use _ instead of that, so after fixing that:


<img width="214" alt="Screenshot 2023-09-19 040621" src="https://github.com/EverestAPI/Resources/assets/6924513/e01b121c-f712-4793-910d-23b834abbc2f">

<img width="781" alt="Screenshot 2023-09-19 041028" src="https://github.com/EverestAPI/Resources/assets/6924513/51fbe041-37cc-422a-8dc7-8c03604cc303">


As you can see my goomba works, they move at the very least, but they move really fast right now, so I am gonna change the update to 50f rather than 200f.
Now I am gonna start working on making the goomba kill you if you touch it, unless you bounce on it:

<img width="358" alt="Screenshot 2023-09-19 041307" src="https://github.com/EverestAPI/Resources/assets/6924513/a9a677d6-22d6-4776-8492-aa969741b421">

I see that it has 2 functions for onbounce and onplayer, so I scroll up, and see those are connected to 2 hitboxes:

<img width="631" alt="Screenshot 2023-09-19 041716" src="https://github.com/EverestAPI/Resources/assets/6924513/3272940a-7b7c-41f3-a8ff-5ff8291d2ff7">

So I make my goomba have a similar setup:

<img width="555" alt="Screenshot 2023-09-19 042240" src="https://github.com/EverestAPI/Resources/assets/6924513/3d2b6c8e-37ef-49b0-b2cb-e21baee00fc6">


The logic for what happens when it collides with each one goes inside here so, I make the onplayer kill the player, and the onplayerbounce
so I copy paste in the code the snowball uses, see it requires a destroy function, but it doesn't remove the entity in it, so I make mine use `Scene.Remove()`:

<img width="624" alt="Screenshot 2023-09-19 042442" src="https://github.com/EverestAPI/Resources/assets/6924513/b9f453ee-9b62-4655-83a4-dc42cbc4f29e">

<img width="712" alt="Screenshot 2023-09-19 042511" src="https://github.com/EverestAPI/Resources/assets/6924513/bbbff2bc-c24c-4985-ad49-9762b0ce7ab4">

<img width="625" alt="Screenshot 2023-09-19 062627" src="https://github.com/EverestAPI/Resources/assets/6924513/13c7146f-dcfd-43a5-aadc-5024ec2924a3">


And voila!, this should work just like a snowball now, so let's test it out:


<img width="330" alt="Screenshot 2023-09-19 043005" src="https://github.com/EverestAPI/Resources/assets/6924513/ecde6478-1e47-4d74-9842-834cbd23ef91">

While messing with this I notice it's hard to jump on, so I look at the hitboxes, and see they are really close, so moving them apart a bit will probably make it less precise:

<img width="548" alt="Screenshot 2023-09-19 043331" src="https://github.com/EverestAPI/Resources/assets/6924513/44dbf498-65e3-4ad6-a559-0f51ec437f59">

Now it's working how I want, except it doesn't interact with walls, and I can't find anything that does, a good resource to use when you can't figure something out is to ask on the Celeste Modding Discord, so I poste in #code_modding , and they tell me about a couple functions called `OnGround()` and `MoveH()`

<img width="466" alt="Screenshot 2023-09-19 062924" src="https://github.com/EverestAPI/Resources/assets/6924513/c768dcd9-6a20-4d68-b473-8febc67fedd5">

These check if the vector you input into them will be on the ground, or a valid move that doesn't go into walls, and if it is, it moves the entity there
however, when I try and use it, it doesn't seem defined, so I ask again on the Discord and they tell me it only exists in `Actor`s, so I find the `Actor`s class and see it extends `Entity`, so I can just replace `public class Goomba : Entity` with `public class Goomba : Actor` and now everything works!

<img width="590" alt="Screenshot 2023-09-19 045012" src="https://github.com/EverestAPI/Resources/assets/6924513/348d6da9-e1fc-4876-b7f6-8438db265ca5">

<img width="733" alt="Screenshot 2023-09-19 045017" src="https://github.com/EverestAPI/Resources/assets/6924513/0ba29484-5a18-4bda-992f-5770aa09c8f6">

<img width="407" alt="Screenshot 2023-09-19 045046" src="https://github.com/EverestAPI/Resources/assets/6924513/c41573d0-ef9f-414e-864f-92116d628ecf">

<img width="717" alt="Screenshot 2023-09-19 063155" src="https://github.com/EverestAPI/Resources/assets/6924513/59887c9a-cea2-4a99-8c0e-e2dbe89b42b1">


So with a little bit of logic for determining whether it should be moving right or left, we have a fully functioning Goomba!


<img width="362" alt="Screenshot 2023-09-19 064501" src="https://github.com/EverestAPI/Resources/assets/6924513/24613bef-62b8-444e-a975-49f2c3209cda">


Now we just have to give it a sprite:

<img width="687" alt="Screenshot 2023-09-19 063952" src="https://github.com/EverestAPI/Resources/assets/6924513/330105f5-f13f-4a67-ac78-edc18dc15817">

<img width="666" alt="Screenshot 2023-09-19 064002" src="https://github.com/EverestAPI/Resources/assets/6924513/204a1901-ecc2-4c51-a763-9c120b14fa91">


Make that sprite animate:

![image](https://github.com/EverestAPI/Resources/assets/6924513/82824107-2c0f-42e3-9207-a548582c9ceb)


And it's all done go here to see the github of this entity:

![Gomba](https://github.com/EverestAPI/Resources/assets/6924513/b3bf3ed6-4df2-4940-9fe0-acf0e965daaf)

# Section 6 Understanding some C# concepts that will help you
This section is a reference explaining all the C# concepts you will use in this tutorial.

