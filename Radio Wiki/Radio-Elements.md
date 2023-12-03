# Radio Network
The Radio Network can be see has a countainer for radio, In game, it is the two icon at the top left corner of the radio player.

## The JSON Format
```json
{
    "name": "",
    "nameId": "My Network",
    "description": "A custom Network",
    "descriptionId": "A custom Network",
    "icon": "coui://extendedradio/CustomRadio/TestNetwork/icon.svg",
    "allowAds": true
}
```
## The properties
Here I am going to explain eache propiety of the JSON above

### name
The name propiety is special, it's not the actual name of the network, it acte more like an ID. it can't be null, but you can do nothing with it. Is value is forced by the mod to be the name of the Folder, to avoid issue.

### nameid
The nameid propitey is the display name of the network in game, need to be a string.

### description
The description of the Network.

### descriptionid
The description of the Network.

### icon
The path to the icon of the Radio Network, is value depend of your mod, if yous use a Personal Radio or a Radio Mod


But here is the explanation for the value:
- `extendedradio`: you can see this as an ID, it's for my mod, if you use a Radio Mod you need to us the ID of your mod.
- `CustomRadio` is the folder `CustomRadio` in my mod.
- `TestNetwork` is the folder that contain the JSON file for the Network and the icon.
- `icon.svg` The name and the extension of the icon.

if you don't have any icon you can use this value : `coui://extendedradio/resources/DefaultIcon.svg`

### allowAds


# Radio Channel
The Radio Channel is the base of your radio.
You can find the radio channel at the left of the Radio Player under the Radio Network.

## The JSON Format
```json
{
    "name": "My cool radio",
    "nameId": "My cool radio",
    "description": "My cool radio",
    "icon": "coui://extendedradio/resources/DefaultIcon.svg",
}
```
## The properties
| Key | Value Type | Default Value | Description |
| -   | -          | -             | -           |
| name|     String | NULL | The name of the program |
| nameId|     String | NULL | The name of the program |
| description | String | NULL | The description of the program |
| icon | String | NULL | The path to the icon |

# Program

## The JSON Format
```json
{
    "name": "My Custom Program",
    "description": "My Custom Program",
    "icon": "coui://UIResources/Media/Radio/TheVibe.svg",
    "startTime": "00:00",
    "endTime": "00:00",
    "loopProgram": true,
    "pairIntroOutro": false
}
```

## The properties

| Key | Value Type | Default Value | Description |
| -   | -          | -             | -           |
| name|     String | NULL | The name of the program |
| description | String | NULL | The description of the program |
| icon | String | NULL | The path to the icon |
| startTime | String | NULL | The time when this program start, 24H format, HH:MM |
| endTime | String | NULL | The time when this program stop, 24H format, HH:MM |
| loopProgram | Bool | NULL | IDK |
| pairIntroOutro | Bool | NULL | IDK |


# Segment

The segment is an essential compoent of the radio, he store all the Audio Asset and say what these AudioAsset is for.

## The JSON Format
```json
{
    "type": "Playlist",
    "clips": [],
    "tags": [
        "type:Music",
        "radio channel:TestRadio"
    ],
    "clipsCap": 2
}
```
## The properties
Here I am going to explain eache propiety of the JSON above

### type
The type is the element that say what is this segment for, like Playlit or Commercial, here is all the available type: 

```
{
    Playlist,
    Talkshow,
    PSA,
    Weather,
    News,
    Commercial,
    Emergency
}
```

### clips
This propiety store all the [Audio Asset](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Radio-Elements#audioasset)

<details>
<summary>Example</summary>

This Clips store two [Audio Asset](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Radio-Elements#audioasset).
```json
    "clips": [
        {
            "PathToSong": "MyAudioFile1.ogg",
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
        },
        {
            "PathToSong": "MyAudioFile2.ogg",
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
    ],
```

</details>

### tags

IDK, The game add this tag, maybe it's useless

### clipsCap

The clips cap it's the amount of AudioAsset to loads when the game want plays this segment.

When the game want to load this segment is going to randomly take the clipsCap of AudioAsset from is clips.


# AudioAsset
