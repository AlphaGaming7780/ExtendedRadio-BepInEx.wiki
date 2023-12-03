# Event

## CallOnRadioLoad
This event is called when the mod load the custom radio. You can use it like this : 
```cs
ExtendedRadio.ExtendedRadio.CallOnRadioLoad += FunctionToCall;
```

# Method

> [!NOTE]  
> I named some method using a paterne.
> - All the "convert" method use this paterne.  
> The Paterne : SomethingToSomething  
> Example : JsonToRadioChannel  
> In this example I convert a "Json" to the RadioChannel component/element

> [!NOTE]
> In the name of the method you will find both Radio and RadioChannel, this is two different things.  
> - Radio: Is used when it converts/creates an entire radio, which creates a RadioChannel with all programs and segments inside.
> - RadioChannel: Is used when it converts/create a RadioChannel component/element, there is no program inside.

## RegisterCustomRadioDirectory
This method add your `CustomRadio` directory to the a List. ExtendedRadio loop inside this list and load all the radio/network inside your folder.

Example : 
```cs
ExtendedRadio.ExtendedRadio.RegisterCustomRadioDirectory(path)
```
Arguments :

- path : String : The path to your custom radio directory, Example of value : `Path.GetDirectoryName(Assembly.GetExecutingAssembly().Location)+"\\MyCustomRadioDirectory"`

## AddRadioNetworkToTheGame
This method let you add a RadioNetwork to the game. This function need to be called during the `CallOnRadioLoad` event.

Example :
```cs
ExtendedRadio.ExtendedRadio.AddRadioNetworkToTheGame(radioNetwork);
```
Arguments :

- radioNetwork : RadioNetwork : The radio network you want to add into the game.

Return : 
- true : If the RadioNetwork is added correctly.
- false : Failed to add the RadioNetwork, because it already exists.

## AddRadioChannelToTheGame
This method let you add a RadioChannel to the game. This function need to be called during the `CallOnRadioLoad` event.

Example :
```cs
ExtendedRadio.ExtendedRadio.AddRadioChannelToTheGame(radioChannel);
```
Arguments :

- radioChannel : RadioChannel : The radio channel you want to add into the game.

Return : 
- true : If the RadioChannel is added correctly.
- false : Failed to add the RadioChannel, because it already exists.

## JsonToRadio
This method create a radio channel with all is program and segment.

Example :
```cs
ExtendedRadio.ExtendedRadio.JsonToRadio(path, radioNetworkName);
```
Arguments :
- path : String : The path of the folder that contain the `RadioChannel.json` file.
- radioNetworkName : String : (OPTIONAL) The name of the Network this radio should be in, it override the info inside the `RadioChannel.json` and `Segment.json`.

Return : a RadioChannel.

## JsonToRadioChannel
This method create a radio channel from is Json file.

Example :
```cs
ExtendedRadio.ExtendedRadio.JsonToRadioChannel(path);
```
Arguments :
- path : String : The path of the folder that contain the `RadioChannel.json` file.

Return : a RadioChannel.

## JsonToProgram
This method create a Program from is Json file.

Example :
```cs
ExtendedRadio.ExtendedRadio.JsonToProgram(path);
```
Arguments :
- path : String : The path of the folder that contain the `Program.json` file.

Return : a Program.

## JsonToSegment
This method create a Segment from is Json file.

Example :
```cs
ExtendedRadio.ExtendedRadio.JsonToSegment(path);
```
Arguments :
- path : String : The path of the folder that contain the `Segment.json` file.

Return : a Segment.