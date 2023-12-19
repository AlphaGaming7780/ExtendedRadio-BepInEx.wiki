# How to create a personalized/custom radio ?

> [!WARNING]  
> This mod is still in development, so this wiki is maybe out of date, if you have any issue join the discord in the [Community Section](https://github.com/AlphaGaming7780/ExtendedRadio?tab=readme-ov-file#community) and ping me (triton_supreme).

> [!NOTE]  
> If you only want to create a radio with music easly, I recommend that you use this method, [before 0.3.0 method](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#create-a-radio-before-030), but tthis method is not recommended for big radio with a lot of files and mods.

> [!IMPORTANT]  
> There are two folder where you can put your RadioChannel and RadioNetwork : 
> - `BepInEx/plugins/ExtendedRadio/CustomRadios`, this folder is for personal radio and if you use Thunderstorm Mod Manager (TMM) you can't use it, because TMM delete everything when it updates the mod.
> - `BepInEx/plugins/ExtendedRadio_mods/CustomRadios` these folders might not exist, but if you create them, it will work. This folder can be used by everyone.

During the process of creating a custom radio, I recomend you to have this section of the wiki next to you : [Files hierarchy](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#files-hierarchy)

To create a custom radio there are two ways :
|     | [Before 0.3.0](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#create-a-radio-before-030) | [After 0.3.0](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#create-a-radio-after-030) |
| - | :----------: | :---------: |
| Custom Radio Network | ✅ | ✅ |
| Custom Radio Channel | ✅ | ✅ |
| Custome [Program](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Radio-Elements#program) | ❌ | ✅ |
| Custom [Segment](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#create-the-segment)  | ❌ | ✅ |
| Custom Audio Data | ✅ | ✅ |

<!-- | Custom Network Name | ✅ | ✅ |
| Custom Network Description | ✅ | ✅ |
| Custom Network Icon | ✅ | ✅ | -->


# Create a radio before 0.3.0

This method is the easieir and the fastest, and give you a bit of customisation.

## Create a Radio
Here are all the steps to create a custom radio channel:
1. You can create a new folder in your working folder, the name of this folder is going to be the name of your radio channel.
2. (OPTIONAL) If you want to have a custom icon, add your icon inside the same folder you create with the name `icon.svg`
3. (OPTIONAL) IF you want more customization, you can create a JSON file named `RadioChannel.json`, open it and copy/past this code : 
```json
{
    "name": "My cool radio",
    "nameId": "My cool radio",
    "description": "My cool radio",
    "icon": "coui://extendedradio/resources/DefaultIcon.svg",
}
```
4. Create a new folder inside your Radio folder and place all your OGG file inside.
5. it's done


If you want more information about this code, [Radio Channel Wiki](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Radio-Elements#radio-channel)

## Create a Network

> [!NOTE]
> You are not obliged to create a Network, you can just create a radio inside the CustomRadios folder, and your radio will be inside the `Public Citizen Radio` network.

Here are all the steps to create a custom radio Network:
1. You can create a new folder in your working folder, the name of this folder is going to be the name of your radio network.
3. Copy/move or create all you Radio inside this folder
4. it's done
5. (OPTIONAL) If you want to have a custom icon, add your icon inside the same folder you create with the name `icon.svg`
6. (OPTIONAL) IF you want more customization, you can create a JSON file named `RadioNetwork.json`, open it and copy/past this code : 
```json
{
    "name": "",
    "nameId": "My Network",
    "description": "A custom Network",
    "descriptionId": "A custom Network",
    "icon": "coui://extendedradio/resources/DefaultIcon.svg",
    "allowAds": true
}
```
If you want more information about this code, [Radio Network Wiki](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Radio-Elements#radio-network)

# Create a radio after 0.3.0

> [!NOTE]  
> I recomend you to have this section of the wiki next to you : [Files hierarchy](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#files-hierarchy).  
And if you need example of custom radio, just download radio mod from Thunderstore, like the ones made by [CityRat](https://thunderstore.io/c/cities-skylines-ii/p/CityRat/)

First find the folder `CustomRadios`, The position of this folder may vary depending on whether you are using Thunderstore Mod Manager (TMM) or not.
<details>
<summary>I use TMM</summary>

Here is the step to find the CustomRadios folder: 
1. Open TMM and go in the settings TAB
![TMM_Settings](Images/TMM_Settings.png)
2. Once you are in the Settings TAB, click on `Browse profile folder`
![Browse Profile Folder](Images/BrowseProfileFolder.png)
3. In the opened file explorer, go into the `BepInEx` folder.
4. Go into the `plugins` folder.
5. now you can create a new folder named `ExtendedRadio_mods` and go inside.
6. Create a new folder named `CustomRadios`.

</details>
<details>
<summary>I don't use TMM</summary>

Here is the step to find the CustomRadios folder: 
1. Go inside your game directory.
2. Go inside the `BepInEx` folder.
3. Go inside the `plugins` folder.
5. now you can create a new folder named `ExtendedRadio_mods` and go inside.
6. Create a new folder named `CustomRadios`.
</details>

Here's a summary of how to create a custom radio:
1. First you need to [create a network](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#create-a-radio-network)
2. Then in your network folder you [create a radio channel](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#create-a-radio-channel)
3. In your Radio Channel folder you [create a Program](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#create-the-program)
4. In your Program folder you [create a Segment](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#create-the-segment)
5. And in your Segment folder, you [add your audio files](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#audioasset-add-audio-files).

## Create a Radio Network

Here are all the steps to create a custom radio network :
1. In your CustomRadios folder, you can create a new folder, is name is going to be the Network name.
2) (OPTIONAL) Create a file named `RadioNetwork.json`, be sur the extension of the file is .json, not .txt or whatever.  
    2.1. Inside this `RadioNetwork.json` copy/past this :
    ```json
    {
        "name":"",
        "nameId": "ReplaceThisWithTheNameOfYourNetwork",
        "description": "A small description of your network IE a tag line or moto",
        "descriptionId": "A small description of your network IE a tag line or moto",
        "icon": "coui://extendedradio/resources/DefaultIcon.svg",
        "allowAds": true
    }
    ```
    2.2. Now edit the JSON to adapte it for your Network, Read this : [Radio Network Wiki](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Radio-Elements#radio-network)  
    2.3. save your change and quit.
6) Copy/move or [create](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#create-a-radio-channel) all the radio channel you want to be in this network, inside this Network folder.
7) it's done


## Create a Radio Channel

To create a Radio Channel follow this steps:
1) in your Network folder, create a folder, and go inside.
2) create a new file named `RadioChannel.json`.
3) Open the file you just create and copy/past this code and edit as needed ([more information](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Radio-Elements#radio-channel)) :
    ```json
    {
        "name": "TheNameOfYourRadioChannel",
        "nameId": "TheNameOfYourRadioChannel",
        "description": "TheDescriptionOfYourRadioStation",
        "icon": "coui://extendedradio/resources/DefaultIcon.svg",
    }
    ```
6) save and quit.

Now you need to create your progrm, you can create as many program as you want, to create a program read : [Create The Program](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#create-the-program).

### Create The Program
To create a program follow this steps:
1) Go inside your radio channel folder.
2) create a new folder, and go in.
3) (OPTIONAL) If you want more customization option, create a new file named `Program.json`.  
    3.1. Open the file you just create and copy/past this code and edit as needed ([more information](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Radio-Elements#program)) :
    ```json
    {
        "name": "My Custom Program",
        "description": "My Custom Program",
        "icon": "coui://extendedradio/resources/DefaultIcon.svg",
        "startTime": "00:00",
        "endTime": "00:00",
        "loopProgram": true,
        "pairIntroOutro": false
    }
    ```
    3.2. Save and quit.  
4) done

If you want to create more programs just repeat the process.

to create a segment read : [Create The Segment](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#create-the-segment).

### Create The Segment

> [!IMPORTANT]  
> you can create one segment for each type, for more information read [Segment Wiki](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Radio-Elements#segment).

To create a segment follow this steps:
1) Go inside your program folder.
2) create a folder, name it with the segment [type](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Radio-Elements#the-properties-3) and go inside.
3) (OPTIONAL) If you want more customization option, create a new file named `Segment.json`.  
    3.1. Open the file you just create and copy/past this code :
    ```json
    {
        "type": "Playlist",
        "tags": [],
        "clipsCap": 2
    }
    ```
    3.2. Now edit the JSON to adapte it for your segment, Read the [segment Wiki](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Radio-Elements#segment)  
    3.3. save and quit.
4. Done.

If you want to create more segment repeat the process.

To add audio files read : [Add Audio Files](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#add-audio-files)


### Add Audio Files

To add audio file, you can follow these steps:
1) Go inside your segment folder.
2) create a folder. You can create a folder for each of your audio file or add all your audio file into one folder.
3) In this folder place the audio file you want.
4) (OPTIONAL) If you want more customization option, for each audio file, create a .JSON with the name of the audioclip you want to customize.  
    4.1. Open the file you just create and copy/past this :
    ```json
    {
        "Title": null,
        "Album": null,
        "Artist": null,
        "Type": null,
        "Brand": null,
        "RadioStation": null,
        "RadioChannel": null,
        "PSAType": null,
        "AlertType": null,
        "NewsType": null,
        "WeatherType": null,
        "loopStart": -1,
        "loopEnd": -1,
        "alternativeStart": -1,
        "fadeoutTime": 1
    }
    ```
    4.2. Now edit the JSON to adapte it for your AudioAsset, Read the [AudioAsset Wiki](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Radio-Elements#audioasset).  
    4.3. save and quit.
5. Done.

# Radio mod

<!-- If you just want to create a radio/network and share it, you can simply zip your radio/network and share it. But let the users know they need to install this mod and install your mod inside this folder : `BepInEx/plugins/ExtendedRadio_mods/CustomRadios`. -->

First you need to [create your custom radio](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#how-to-create-a-personalizedcustom-radio-).

Once you create your custom radio, you can zip the CustomRadios folder, and add it at the root of your mod. You need to zip it because Thunderstore mod manager destroy the file structure when installing mod.

Now you need to create a mod, you can download this template made by [Captain-Of-Coit here](https://github.com/Captain-Of-Coit/cities-skylines-2-mod-template) or use my [radio mod example](https://github.com/AlphaGaming7780/MyRadioMod).

If you don't use my radio mod [radio mod example](https://github.com/AlphaGaming7780/MyRadioMod) you can continue to follow these step.  
Once you set up the mod correctly, you need to add the code to load the icon for your radio/network, to unzip your radio/network and the code that load your radio into the game.

Here there is an example code to add in your patches file :
<details>
<summary>Example Code for patches</summary>

```c#
[HarmonyPatch(typeof(GameManager), "InitializeThumbnails")]
internal class GameManager_InitializeThumbnails
{	

    static readonly string pathToZip = Path.GetDirectoryName(Assembly.GetExecutingAssembly().Location)+"\\CustomRadios.zip";
    static readonly string PathToCustomRadios = Path.GetDirectoryName(Assembly.GetExecutingAssembly().Location)+"\\CustomRadios";

    static readonly string IconsResourceKey = $"{MyPluginInfo.PLUGIN_NAME.ToLower()}";

    public static readonly string COUIBaseLocation = $"coui://{IconsResourceKey}";

    static void Prefix(GameManager __instance)
    {	

        // This code extracts the zip if it exists.

        if(File.Exists(pathToZip)) {
            ZipFile.ExtractToDirectory(pathToZip, Path.GetDirectoryName(Assembly.GetExecutingAssembly().Location));
            File.Delete(pathToZip);
        }

        // This code add your custom .svg into the game "database", so now you can use "coui://your_assembly_name_to_lower/path_to_image.svg"

        var gameUIResourceHandler = (GameUIResourceHandler)GameManager.instance.userInterface.view.uiSystem.resourceHandler;
        
        if (gameUIResourceHandler == null)
        {
            Debug.LogError("Failed retrieving GameManager's GameUIResourceHandler instance, exiting.");
            return;
        }
        
        gameUIResourceHandler.HostLocationsMap.Add(
            IconsResourceKey,
            [
                Path.GetDirectoryName(Assembly.GetExecutingAssembly().Location)
            ]
        );

        // now this lins is going to register the directory of your radio, so the mod know they need to look at this directory to load your radio.

        ExtendedRadio.ExtendedRadio.RegisterCustomRadioDirectory(PathToCustomRadios);

    }
}
```

</details>

This mod also have an API, which let mod communicate with it. You can find everything you can do with this API in the [API section](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/API).

If you don't know how to create a mod, join one or the two discord mentioned in the [Community](https://github.com/AlphaGaming7780/ExtendedRadio#community) and asked people how to do it. There is also a lot of mod template for C:S2.




# Files hierarchy

<details>
<summary>Before 0.3.0</summary>
<!-- <details>
<summary>Without a Network</summary>

```
CustomRadios
└───My Cool Radio Channel
    │   icon.svg (OPTIONAL)
    │   RadioChannel.json (OPTIONAL)
    │
    └───audiofiles
            audio1.ogg
            audio1.json (OPTIONAL)
            audio2.ogg
            audio2.json (OPTIONAL)
```

```
CustomRadios
└───My Cool Radio Channel
    │   icon.svg (OPTIONAL)
    │   RadioChannel.json (OPTIONAL)
    │
    ├───audio1
    │		audio1.json (OPTIONAL)
    │       audio1.ogg
    │
    └───audio2
            audio2.ogg
            audio2.json (OPTIONAL)
```

</details> -->

<!-- <details>
<summary>With a Network</summary> -->

```
CustomRadios
└───My Custom Network
    │   icon.svg (OPTIONAL)
    │   RadioNetwork.json (OPTIONAL)
    │
    └───My Cool Radio
        │   icon.svg (OPTIONAL)
        │   RadioChannel.json (OPTIONAL)
        │
        └───audiofiles
                audio1.ogg
                audio1.json (OPTIONAL)
                audio2.ogg
                audio2.json (OPTIONAL)
```

```
CustomRadios
└───My Cool Network
    │   icon.svg (OPTIONAL)
    │   RadioNetwork.json (OPTIONAL)
    │
    └───My Cool Radio Channel
        │   icon.svg (OPTIONAL)
        │   RadioChannel.json (OPTIONAL)
        │
        ├───audio1
        │       audio1.json (OPTIONAL)
        │       audio1.ogg
        │
        └───audio2
                audio2.ogg
                audio2.json (OPTIONAL)
```
<!-- </details> -->
</details>

<details>
<summary>After 0.3.0</summary>

<!-- <details>
<summary>Without a Network</summary>

```
CustomRadios
└───My Cool Radio Channel
    │   icon.svg (OPTIONAL)
    │   RadioChannel.json (OPTIONAL)
    │
    └───program1
        │   Program.json (OPTIONAL)
        │
        └───Playlist
            │   Segment.json (OPTIONAL)
            │
            └───audiofiles
                    audio1.ogg
                    audio1.json (OPTIONAL)
                    audio2.ogg
                    audio2.json (OPTIONAL)
```

```
CustomRadios
└───My Cool Radio Channel
    │   icon.svg (OPTIONAL)
    │   RadioChannel.json (OPTIONAL)
    │
    └───program1
        │   Program.json (OPTIONAL)
        │
        └───Playlist
            │   Segment.json (OPTIONAL)
            │
            ├───audio1
            │		audio1.json (OPTIONAL)
            │       audio1.ogg
            │
            └───audio2
                    audio2.ogg
                    audio2.json (OPTIONAL)
```

</details> -->

<!-- <details>
<summary>With a Network</summary> -->

```
CustomRadios
└───My Custom Network
    │   icon.svg (OPTIONAL)
    │   RadioNetwork.json (OPTIONAL)
    │
    └───My Cool Radio
        │   icon.svg (OPTIONAL)
        │   RadioChannel.json
        │
        └───program1
            │   Program.json (OPTIONAL)
            │
            └───Playlist
                │   Segment.json (OPTIONAL)
                │
                └───audiofiles
                        audio1.ogg
                        audio1.json (OPTIONAL)
                        audio2.ogg
                        audio2.json (OPTIONAL)
```

```
CustomRadios
└───My Cool Network
    │   icon.svg (OPTIONAL)
    │   RadioNetwork.json (OPTIONAL)
    │
    └───My Cool Radio Channel
        │   icon.svg (OPTIONAL)
        │   RadioChannel.json
        │
        └───program1
            │   Program.json (OPTIONAL)
            │
            └───Playlist
                │   Segment.json (OPTIONAL)
                │
                ├───audio1
                │       audio1.json (OPTIONAL)
                │       audio1.ogg
                │
                └───audio2
                        audio2.ogg
                        audio2.json (OPTIONAL)
```
<!-- </details> -->
</details>

> [!NOTE]  
> This image is maybe outdated.

<img src="Images/FS for NRPP.jpg" width="1024">

_Made by CityRat_


