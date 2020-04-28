

## Harmony patcher:

[https://github.com/pardeike/Harmony/wiki/Patching](https://github.com/pardeike/Harmony/wiki/Patching)


## Tools You Will Need


### dnSpy

dnSpy is a C# NET decompiler. It’s useful to see the game code as code. It will help you understand the programming logic and find good places to inject code for your mod. As of this writing, you’ll have to build from source code. They stopped releasing binary versions of the tool.

[https://github.com/0xd4d/dnSpy/releases](https://github.com/0xd4d/dnSpy/releases)


### Asset Studio

This will help you dig into the various assets and resources bundled up by unity. It’ll also help you get a sense for how things exist in the scene hierarchy.

[https://ci.appveyor.com/project/Perfare/assetstudio/branch/master/artifacts](https://ci.appveyor.com/project/Perfare/assetstudio/branch/master/artifacts)



### Unity **2018**.2.5f1 {#unity-2018-2-5f1}

This is the version of Unity that our game is built in. The Toolkit also expects to run in this version. Using a different version is not supported and you may have unexpected results.

[https://unity3d.com/get-unity/download/archive](https://unity3d.com/get-unity/download/archive)

If you have the UnityHub installed already, here’s the direct link to the correct version:

[unityhub://2018.2.5f1/3071d1717b71](unityhub://2018.2.5f1/3071d1717b71)

During installation, be sure to add build support for Windows, Mac, and Linux.


### C# Code Editor

I use Visual Studio 2017 Community, others use Visual Studio Code. There are also newer versions of Visual Studio available that will work just fine. For developing your Kingdoms and Castles mod, you’ll find it useful to include these DLL references in your mod’s project so you can leverage intellisense when interacting with game code. Here’s a common, but not necessarily complete, set of references modders end up using.

*   0Harmony //Harmony,  [Learn more](https://github.com/pardeike/Harmony/wiki/Patching)
*   Assembly-CSharp //Game code
*   Assembly-CSharp-firstpass //Game plugin code
*   System
*   System.Core
*   System.Data
*   System.Drawing
*   System.IO.Compression.FileSystem
*   System.Numerics
*   System.Runtime.Serialization
*   System.Xml
*   System.Xml.Linq
*   Unity.TextMeshPro
*   UnityEngine
*   UnityEngine.AudioModule
*   UnityEngine.AssetBundleModule
*   UnityEngine.CoreModule
*   UnityEngine.IMGUIModule
*   UnityEngine.InputModule
*   UnityEngine.StandardEvents
*   UnityEngine.UI
*   UnityEngine.UIElementsModule
*   UnityEngine.UIModule

You can find these DLLs inside the game’s folder.

For Windows:

`[PathToGame]\KingdomsAndCastles_Data\Managed`

For Mac:

`[PathToGame]/Kingdoms and Castles.app/Contents/Resources/Data/Managed`

For Linux:

`[PathToGame]/KingdomsAndCastles_Data/Managed`


### Kingdoms and Castles Toolkit

In lieu of a dedicated modder’s API, we’ve put together a basic unity scene with some models for scale and lot of reference assets that are used in the game. It should help you create and wrap up assets for mods into asset bundles for loading into the game. 

[Download Kingdoms and Castles Toolkit](https://github.com/mpeddicord/Kingdoms-and-Castles-Toolkit)

See [‘Making a Mod with Asset Bundles’](#making-a-mod-with-asset-bundles-ogre-sneakers).



### Setting It All Up

Download and install the tools listed above (dnSpy, Harmony, VS, and Unity, etc). Open Visual Studio and create a new .NET class library project.

File >> New >> Project



<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/How-To1.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/How-To1.png "image_tooltip")


Be sure the .NET framework version the project is targeting is 4.5. There is no requirement about where to save the project. Next, open the solution explorer and right-click References, click “Add references”.

You don’t need to add all the DLLs listed above, but that is a complete list. To get started, all you really need is:\
UnityEngine,

UnityEngine.CoreModule

UnityEngine.UI

Assembly-CSharp

Assembly-CSharp-firstpass

0Harmony

This is what a good reference manager might look like: \

[INSERT IMAGE HERE]

Please refer to the [C# Code Editor](#c#-code-editor) section to find the required DLLs


## Logging Locations

There are three places that logging spew will show up. So, it’s nice to know where to look if your mod isn’t behaving correctly.


### Game Runtime Log

The bulk of runtime spew will end up in this file. Kingdoms and Castles logging prints to this file.

And you can as well with Debug.Log() function calls.

Windows:

`C:\Users\[UserName]\AppData\LocalLow\LionShield\Kingdoms and Castles`

Mac:

`~/Library/Logs/Unity/Player.log`

Linux:

`~/.config/unity3d/CompanyName/ProductName/Player.log`


### Mod Load Logs

Mod loading information is logged inside the game’s directory inside the mods folder (log.txt).

For instance, here’s mine on Windows: \


[INSERT IMAGE HERE]


This will contain any compile errors encountered when trying to compile a game and runtime.


### Individual Mod Logging

Mods that include a KCModHelper parameter in their mod’s entry point function get a reference to a class that can log to mod specific file.

This file (output.txt) lives inside the mod folder itself. More information in the section below. [KCModHelper](#kcmodhelper).

[INSERT IMAGE HERE]
