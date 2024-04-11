# Setting up a Mod

## [Required Software](Required-Software)

## Mod Setup
After installing Everest, open the folder on your computer where Celeste is installed. You can do this in Olympus by clicking manage on the installation tab.
![open celeste folder step 1 ](https://github.com/EverestAPI/Resources/assets/71840364/21afdc21-9d23-484b-b13d-b52e39fe80f7)




Then click browse on a particular celeste install. 
![open celeste folder step 2](https://github.com/EverestAPI/Resources/assets/71840364/9281f31e-0432-4002-97b4-e6d5c4de88f0)

You can also find the install location by following this guide: <https://www.pcgamingwiki.com/wiki/Glossary:Game_data#Installation_folder>



You should find a folder there called `Mods`. This is where your mod will need to be in order for Everest to find it.

Inside the `Mods` folder, create a new folder for your mod with a unique name.  
**:information_source: For the purposes of this tutorial, the placeholder "MyExampleMod" will be used for the name of the mod.**

Before continuing, verify that you have the "show file name extension setting" enabled. This is important because Windows might not save files with the right name otherwise.

![show file name extensions](https://github.com/EverestAPI/Resources/assets/71840364/94683522-5c55-4342-b6d6-9670dab96e42)


Create a text file, then rename it to `everest.yaml`. Ensure that there is not an additional `.txt` extension by enabling file extensions in File Explorer:

Open the `everest.yaml` file in a text editor. There may be a warning that the file does not have an associated editor, select any text editor to use.

This file will be used to tell Everest the name and version of the mod, as well as what additional mods are required by it. It should look something like this:

```yaml
- Name: MyExampleMod
  Version: 1.0.0
  Dependencies:
  - Name: Everest
    Version: 1.3471.0
```

**All mods must include Everest as a dependency.** Adding more mods as dependencies is as simple as adding more entries under the Everest dependency:

```yaml
- Name: MyExampleMod
  Version: 1.0.0
  Dependencies:
  - Name: Everest
    Version: 1.3471.0
  - Name: SomeOtherMod
    Version: 2.4.7
```