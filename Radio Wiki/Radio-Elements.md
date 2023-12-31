
# CustomRadios

## Radio Network
The Radio Network can be see has a countainer for radio, In game, it is the two icon at the top left corner of the radio player.

### The JSON Format
```json
{
    "name": "The name of your Network",
    "description": "A custom Network",
    "descriptionId": "A custom Network",
    "icon": "coui://extendedradio/resources/DefaultIcon.svg",
    "allowAds": true
}
```
### The properties
| Key | Value Type | Default Value | Description |
| -   | -          | -             | -           |
| name|     String | NULL | The name of the Network. |
| description | String | NULL | The description of the network |
| descriptionId | String | NULL | The description of the network |
| icon | String | NULL | The path to the icon, [More Information](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/icon) |
| allowAds | Bool | NULL |  |


## Radio Channel
The Radio Channel is the base of your radio.
You can find the radio channel at the left of the Radio Player under the Radio Network.

### The JSON Format
```json
{
    "name": "My cool radio",
    "description": "My cool radio",
    "icon": "coui://extendedradio/resources/DefaultIcon.svg",
    "network": "Public Citizen Radio" ,
}
```
### The properties
| Key | Value Type | Default Value | Description |
| -   | -          | -             | -           |
| name|     String | NULL | The name of the program |
| description | String | NULL | The description of the program |
| icon | String | NULL | The path to the icon, [More Information](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/icon) |
| Network (Optional) | String | NULL | The name of the network this radio channel is in. The mod handle that, only use this proprety for test or debug. |

## Program

### The JSON Format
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

### The properties

| Key | Value Type | Default Value | Description |
| -   | -          | -             | -           |
| name|     String | NULL | The name of the program |
| description | String | NULL | The description of the program |
| icon | String | NULL | The path to the icon, [More Information](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/icon) |
| startTime | String | NULL | The time when this program start, 24H format, HH:MM |
| endTime | String | NULL | The time when this program stop, 24H format, HH:MM |
| loopProgram | Bool | NULL |  |
| pairIntroOutro | Bool | NULL |  |


## Segment

The segment is an essential compoent of the radio, he store all the Audio Asset and say what these AudioAsset is for.

### The JSON Format
```json
{
    "type": "Playlist",
    "tags": [
        "type:Music",
        "radio channel:TestRadio"
    ],
    "clipsCap": 2
}
```
### The properties
| Key | Value Type | Default Value | Description |
| -   | -          | -             | -           |
| type | String | NULL | The possible type are : `Playlist`, `Talkshow`, `PSA`, `Weather`, `News`, `Commercial` and `Emergency`.|
| tags | String[] | NULL |  |
| clipsCap | String | NULL | The clipscap it's the amount of AudioAsset to loads when the game want plays this segment. When the game wants to load this segment is going to randomly take the clipsCap amount of AudioAsset from all. |

## AudioAsset

The AudioAsset is an essential compoent of the radio, he let you override the date of your audio file.

### The JSON Format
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
### The properties
> [!NOTE]  
> Every property here is optional.

| Key | Value Type | Used by {SegmentType} | Default Value | Description |
| -   | -          | -                     | -             | -           |
| Title | String | `Playlist` | NULL | |
| Album | String | `Playlist` | NULL |  |
| Artist | String | `Playlist` | NULL |  |
| Type | String | ALL | NULL |  |
| Brand | String | `Commercial` | NULL |  |
| RadioStation | ALL | String | NULL | The RadioStation/RadioNetwork where this AudioAsset play. |
| RadioChannel | ALL | String | NULL | The RadioChannel where this AudioAsset play. |
| PSAType | String | `PSA` | NULL |  |
| AlertType | String | | NULL |  |
| NewsType | String | `News` | NULL |  |
| WeatherType | String | `Weather` | NULL |  |
| loopStart | Int | | -1 |  |
| loopEnd | Int | | -1 |  |
| alternativeStart | Int | | -1 |  |
| fadeoutTime | Int | | -1 |  |


# RadioAddons

## RadioAddon

### The JSON Format
```json
{
    "RadioNetwork": "My Network",
    "RadioChannel": "I love My Radio",
    "Program": "My Custom Program",
    "SegmentType": "Playlist"
}
``` 
### The properties
| Key | Value Type | Default Value | Description |
| -   | -          | -             | -           |
| RadioNetwork | String | NULL | The name of the network |
| RadioChannel | String | NULL | The name of the rad channel |
| Program | String | NULL | the name of the program |
| SegmentType | String | NULL | the segment type, can be `Playlist`, `Talkshow`, `PSA`, `Weather`, `News`, `Commercial` and `Emergency`.|
