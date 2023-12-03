# Radio Network
The Radio Network can be see has a countainer for radio, In game, it is the two icon at the top left corner of the radio player.

## The JSON Format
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
## The properties
| Key | Value Type | Default Value | Description |
| -   | -          | -             | -           |
| name|     String | NULL | Don't change this. |
| nameId|     String | NULL | The name of the Network |
| description | String | NULL | The description of the network |
| descriptionId | String | NULL | The description of the network |
| icon | String | NULL | The path to the icon, [More Information](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/icon) |
| allowAds | Bool | NULL |  |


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
| icon | String | NULL | The path to the icon, [More Information](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/icon) |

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
| icon | String | NULL | The path to the icon, [More Information](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/icon) |
| startTime | String | NULL | The time when this program start, 24H format, HH:MM |
| endTime | String | NULL | The time when this program stop, 24H format, HH:MM |
| loopProgram | Bool | NULL |  |
| pairIntroOutro | Bool | NULL |  |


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
