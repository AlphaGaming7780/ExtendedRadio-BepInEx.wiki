> [!WARNING]
This mod is still in development, so this wiki is maybe out of date, if you have any issue join the discord and ping me (triton_supreme).

# Introduction

The process of creating a custom radio is divided in two categories : 
- [Personal Radio](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#personal-radio)
- Radio Mode

# Personal Radio
## Introduction
> [!IMPORTANT]
> The goal of this radio, is for a personnal use, testing/debuging, but not to be used as a MOD, for that read [Radio Mod](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#radio-mod)

To create this radio you need to:
- First, Locate the Folder named `CustomRadio` inside the plugins files, (`YourGame/BepInEx/Plugins/ExtendedRadio/CustomRadio`)

Once you find this folder you can, either create a [RadioNetwork](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#create-a-radio-network) or a [RadioChannel](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#the-arrangement-of-files-for-your-radiochannel)

> [!NOTE]
Your radio will appear in the `Public citizen radio` radio network, if you want to have a custom radio network go [here](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/How-to-create-a-custom-radio#create-a-radio-network)

## Folder example
```
CustomRadio
├───TestNetwork -> New radio network
│   │   icon.svg -> Icon for the network
│   │
│   └───TestRadio -> New Radio station inside the network
│           icon.svg -> Icon for the radio
│           audio1.ogg -> Audio file in the radio
│           audio2.ogg -> Audio file in the radio
│           ...
│
└───TestRadio_2 -> New Radio station
        audio1.ogg -> Audio file in the radio
        audio2.ogg -> Audio file in the radio
        ...
```

# The arrangement of files for your radiochannel

Before creating your RadioChannel, you need to choice an arrangement of files for it.

|   | [RadioJson](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#radiojson)  | [RadioJsonAndPath](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#radiopathandjson) | [RadioPath]() |
| - | ------------- | ------------- | - |
| Customisable | Yes  | Yes  | No | 
| Time to load in game | 21ms  | 7ms  | 14ms | 
| version | 0.3.0 | 0.3.0 | 0.1.0 |

(See also [Files Arrangement Benchmark](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#files-arrangement-benchmark))

Your folder can have 3 different arrangement :
- [RadioJson](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#radiojson) (Only use one big Json file to store everything's) (Not recommended, see [Files Arrangement Benchmark](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#files-arrangement-benchmark)) (v0.3.0)
- [RadioJsonAndPath](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#radiopathandjson) (Use Both folder and Json to create all the elements) (Recommended) (v0.3.0)
- [RadioPath](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#radiopath) (use only folder to create all the elements) (Not recommended, see [Files Arrangement Benchmark](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#files-arrangement-benchmark))


## Files Arrangement Benchmark

Here is the test, where I take the time it takes to create the same Radio using the 3 different Files Arrangement
```
test whiteout quitting the game
Test 1
[Info   : Unity Log] RadioFromJson = 22ms
[Info   : Unity Log] RadioFromPathAndJson = 7ms
[Info   : Unity Log] RadioFromPath = 13ms

Test 2
[Info   : Unity Log] RadioFromJson = 13ms
[Info   : Unity Log] RadioFromPathAndJson = 4ms
[Info   : Unity Log] RadioFromPath = 10ms

Test 3
[Info   : Unity Log] RadioFromJson = 10ms
[Info   : Unity Log] RadioFromPathAndJson = 2ms
[Info   : Unity Log] RadioFromPath = 5ms

Test quitting the game each time.
Test 1
[Info   : Unity Log] RadioFromJson = 21ms
[Info   : Unity Log] RadioFromPathAndJson = 6ms
[Info   : Unity Log] RadioFromPath = 12ms

Test 2
[Info   : Unity Log] RadioFromJson = 20ms
[Info   : Unity Log] RadioFromPathAndJson = 7ms
[Info   : Unity Log] RadioFromPath = 14ms

Test 3
[Info   : Unity Log] RadioFromJson = 23ms
[Info   : Unity Log] RadioFromPathAndJson = 6ms
[Info   : Unity Log] RadioFromPath = 13ms
```

# Create a Radio Network

Here are all the steps to create a custom radio network :
1. In your working folder, you can create a new folder, the name of this folder is going to be the name of your radio network.
2. Copy or [create all the radio channel](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#create-a-radio-channel) you want to be in this network, inside the folder you just create.
3. it's done

## Add an custom Icon to the Network
To add an icon to a radio network, follow these steps:
1. Your icon file needs to be an SVG format.
2. Go inside your radio Network folder.
3. place your icon inside this folder.
4. Rename your SVG file to `icon.svg`.
5. Done

## Add a JSON File to have more customisation possiblity
> [!NOTE]
If you add a JSON file, the name of the folder for your Radio Network don't need to be the name of your Network anymore and you can add a custom path and name for your icon.


To add a JSON file to your Network follow this steps:
1) Go inside your radio Network folder.
2) Create a file named `RadioNetwork.json`, be sur the extension of the file is .json, not .txt or whatever.
3) Inside this `RadioNetwork.json` copy/past this :
```
{
    "name":"",
    "nameId": "My Network",
    "description": "A custom Network",
    "descriptionId": "A custom Network",
    "icon": "coui://extendedradio/CustomRadio/TestNetwork/icon.svg",
    "allowAds": true
}
```
4) Now edit the JSON to adapte it for your Network, Read this : [Radio Network Wiki](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Radio-Elements#radio-network)
5) Done.


# Create a Radio Channel

There is 3 way to create your radio depending on the file arrangement you choice, If you didn't choice, read [File](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#the-arrangement-of-files-for-your-radiochannel)

Select the way to create your radio, depending of the file format you choice
- [Create a radio using RadioJson](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#radiojson)
- [Create a radio using RadioPathAndJson](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#radiopathandjson)
- [Create a radio using RadioPath](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#radiopath)

## RadioJson
This file arrangement store all the data inside one single JSON file.

### Example of JSON file

<details>
<summary>Example</summary>

```json
{
    "name": "RadioJson",
    "nameId": "IDK", // Useless, don't know what it does.
    "description": "My cool radio",
    "icon": "coui://extendedradio/CustomRadio/TestRadio/icon.svg",
    "network": "TestNetwork",
    "programs": [
        {
            "name": "My Custom Program",
            "description": "My Custom Program",
            "icon": "coui://UIResources/Media/Radio/TheVibe.svg",
            "startTime": "00:00",
            "endTime": "00:00",
            "loopProgram": true,
            "pairIntroOutro": false,
            "segments": [
                {
                    "type": "Playlist",
                    "clips": [
                        {
                            "PathToSong": "audio1.ogg",
                            "Title": "TEST",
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
                        },
                        {
                            "PathToSong": "MyFolder\\audi2.ogg",
                            "Title": "TEST2",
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
                    ],
                    "tags": [
                        "type:Music",
                        "radio channel:TestRadio"
                    ],
                    "clipsCap": 2
                }
            ]
        }
    ]
}
```

</details>

## Example of file hierarchy
```
CustomRadio
└───TestRadio -> New Radio station
    │   Radio.json -> The JSON file that contain the JSON example, NEED TO BE CALLED THIS
    │   icon.svg -> The image of the radio (OPTIONAL)
    │   audio1.ogg
    │
    └───MyFolder
            audio2.ogg
```

## RadioPathAndJson
This file arrangement to store everything's in both Folder and JSON file.

### Create The Radio Channel
To create a Radio Channel follow this steps:
1) Go into the folder where you want to create your radio.
2) create a folder, and go in.
3) create a new file named `RadioChannel.json`.
4) Open the file you just create and copy/past this code :
```
{
    "name": "TheNameOfYourRadio",
    "nameId": "DoNothing",
    "description": "TheDescriptionOfYourRadio",
    "icon": "coui://extendedradio/resources/DefaultIcon.svg",
    "network": "TheNetworkOfYourRadio"
}
```
5) Now edit the JSON to adapte it for your radio channel, Read this : [Radio Channel Wiki](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Radio-Elements#radio-channel)
6) save and quit.

If you want to create more Radio Channel repeat the process.

Now you need to create your progrm, you can create many program as you want, for more information read [Program Wiki](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Radio-Elements#program).

to create a program read : [Create The Program](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#create-the-program).

### Create The Program
To create a program follow this steps:
1) Go inside your radio channel folder.
2) create a new folder, and go in.
3) create a new file named `Program.json`.
4) Open the file you just create and copy/past this code :
```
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
5) Now edit the JSON to adapte it for your program, Read this : [program Wiki](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Radio-Elements#program)
- save and quit.

If you want to create more program repeat the process.

Now you need to create your segment, you can create one segment for each type, for more information read [Segment Wiki](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Radio-Elements#segment).

to create a segment read : [Create The Segment](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#create-the-segment).

### Create The Segment
To create a segment follow this steps:
1) Go inside your program folder.
2) create a folder (I recommend you to name the folder with the segment Type) and go inside.
3) create a new file named `Segment.json`.
4) Open the file you just create and copy/past this code :
```
{
    "type": "Playlist",
    "clips": [
        {
            "PathToSong": "Path To Your Song starting from the folder where this file is in",
            "Title": "MySong1",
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
        },
        {
            "PathToSong": "Path To Your Song 2 starting from the folder where this file is in",
            "Title": "MySong2",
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
    ],
    "tags": [],
    "clipsCap": 2
}
```
5) Now edit the JSON to adapte it for your segment, Read this : [segment Wiki](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Radio-Elements#segment)
6) save and quit.

If you want to create more segment repeat the process.

To add audio files read : [Add Audio Files](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#add-audio-files)

### Add Audio Files

Add all your audio file inside the segment folder you just create a the previous stage.

I recommend you to add your audio file in the same folder where it's located `Segment.json` file you create at the previous stage.
So you only need to write the name of the file.ogg inside `PathToSong` propriety.

## RadioPath

### Create a Radio
Here are all the steps to create a custom radio channel:
1. You can create a new folder, the name of this folder is going to be the name of your radio channel.
3. Place all your OGG file inside the folder you just create.
4. it's done