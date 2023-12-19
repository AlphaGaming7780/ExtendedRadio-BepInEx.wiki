# More information about the ICON

> [!WARNING]  
> This page is out of date, all the information here is still good, but not explained in the right terms.

Would you like further information regarding the path of an icon?

You've come to the right place.

What kind of custom radio do you use?

[I'm using a Personnal Radio](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/icon#icon-for-personal-radio)

[I'm using a Radio Mod](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/icon#icon-for-radio-mod)

## Icon for Personal Radio

### For Network

That's an example of path for an icon : 
`coui://extendedradio/CustomRadio/MyNetwork/icon.svg`.

Since you are using a Personal radio, you just need to add the path of your icon after `coui://extendedradio/`.

Let me explain.

Let's say I have a custom network named `MyNetwork`, my file hierarchy inside the CustomRadio folder should look like this :
```
CustomRadio
└───MyNetwork
        RadioNetwork.json
        icon.svg
```
As you can see, I already add my `icon.svg` inside the folder of my Network.

So the path of my icon is : `coui://extendedradio/CustomRadio/MyNetwork/icon.svg`.

### For RadioChannel

Same as the Network, that's the example : `coui://extendedradio/CustomRadio/MyNetwork/MyRadio/icon.svg`

Since you are using a Personal radio, you just need to add the path of your icon after `coui://extendedradio/`.

Let me explain.

Let's say I have a custom radio named `MyRadio`, my file hierarchy inside the CustomRadio folder should look like this : 
```
CustomRadio
└───MyNetwork
    │   RadioNetwork.json
    │   icon.svg
    │
    └───MyRadio
            icon.svg
            RadioChannel.json
```

As you can see, I already add my `icon.svg` inside the folder of my radio.

So the path of my icon is : `coui://extendedradio/CustomRadio/MyNetwork/MyRadio/icon.svg`.

## Icon for Radio Mod

To make your mod able to use the icon, you need to support `coui`, for that just add this code in your Patches file :
```c#
	[HarmonyPatch(typeof(GameManager), "InitializeThumbnails")]
    internal class GameManager_InitializeThumbnails
    {	
		static readonly string IconsResourceKey = $"{MyPluginInfo.PLUGIN_NAME.ToLower()}";

		public static readonly string COUIBaseLocation = $"coui://{IconsResourceKey}";

        static void Prefix(GameManager __instance)
        {		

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
		}
	}
```

Now you can use `coui://your_assembly_name_to_lower/path_to_image.svg`.

Let's say I have a mod named MyRadioMod, the start of the path would be `coui://myradiomod/`, after that you can add the rest of the path. 

Example, here is my file hierarchy of the mod :
```
MyRadioMod
│   0Harmony.dll
│   MyRadioMod.dll
│
└───CustomRadio
    └───MyNetwork
        │   RadioNetwork.json
        │   icon.svg
        │
        └───MyRadioChannel
                icon.svg
                RadioChannel.json
```

The path for the icon of my network named `MyNetwork`, is `coui://myradiomod/MyNetwork/icon.svg`.

And the path for the icon of `MyRadio` is `coui://myradiomod/MyNetwork/MyRadio/icon.svg`