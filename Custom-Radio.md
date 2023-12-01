> [!WARNING]
This mod is still in development, so this wiki is maybe out of date, if you have any issue join the discord and ping me (triton_supreme).

# Introduction

The process of creating a custom radio is divided in two categories : 
- Personal Radio
- Radio Mode

# Personal Radio
## Introduction
> [!IMPORTANT]
> This Radio is for player and is not mean to be share through a mod, if you want to create a radio and share it to other player, please read the RadioMode section.

This radio is unoptimized but really simple to create, to edit and give access to the basic modification.

## Create a Radio channel
Here are all the steps to create a custom radio channel:
1. First, you need to locate where the customs Radio folder is `YourGame/BepInEx/Plugins/ExtendedRadio/CustomRadio`.
2. In this folder you can create a new folder, the name of this folder is going to be the name of your radio channel.
3. Place all your OGG file inside the folder you just create.
4. it's done

> [!NOTE]
Your radio will appear in the `Public citizen radio` radio network, if you want to have a custom radio network go [here](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/How-to-create-a-custom-radio#create-a-radio-network)


## Create a Radio Network

Here are all the steps to create a custom radio network :
1. First, you need to locate where the customs Radio folder is `YourGame/BepInEx/Plugins/ExtendedRadio/CustomRadio`.
2. In this folder you can create a new folder, the name of this folder is going to be the name of your radio network.
3. Copy or create all the radio station you want to be in this network, inside the folder you just create.
4. it's done

## Add Custom Icon
To add an icon to a radio channel/network, follow these steps:
1. Your icon file needs to be an SVG format.
2. Go in the folder of the radio station/network you want to add an icon.
3. place your icon inside this folder.
4. Rename your SVG file to `icon.svg`.
5. Done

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

# The arrangement of files For Radio

Your folder can have 3 different arrangement :
- [RadioJson](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#radiojson) (Only use one big Json file to store everything's) (Not recommended, see [Files Arrangement Benchmark](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#files-arrangement-benchmark)) (DEV BUILD ONLY)
- [RadioJsonAndPath](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#radiopathandjson) (Use Both folder and Json to store the Data) (Recommended) (DEV BUILD ONLY)
- [RadioPath]() (use only folder to store Data, can store fewer data Than the Two else) (Not recommended, see [Files Arrangement Benchmark](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#files-arrangement-benchmark))

## RadioJson
This file arrangement store all the data inside one single JSON file.

### Example of JSON file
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
This file arrangement store all the data in both Folder and JSON file.

### Create The Radio Channel
To understand how radio are created and why you need to create all the Folder and files, Read []()
- Go into the folder where you want to create your radio (see [Introduction](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#introduction))
- create a folder, and go in.
- create a new file named `RadioChannel.json`.
- Open the file you just create and copy/past this code :
```
{
    "name": "TheNameOfYourRadio",
    "nameId": "DoNothing",
    "description": "TheDescriptionOfYourRadio",
    "icon": "coui://extendedradio/resources/DefaultIcon.svg",
    "network": "TheNetworkOfYourRadio"
}
```
- save and quit.

### Create The Program
- create a folder, and go in.
- create a new file named `Program.json`.
- Open the file you just create and copy/past this code :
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
- save and quit.

### Create The Segment
- create a folder, and go in.
- create a new file named `Segment.json`.
- Open the file you just create and copy/past this code :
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
- save and quit.

### Add Audio Files
I recommend you to add your audio file in the same folder where it's located `Segment.json` files you create at the previous stage.
So you only need to write the name of the file.ogg inside `PathToSong` propriety.

# Files Arrangement Benchmark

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