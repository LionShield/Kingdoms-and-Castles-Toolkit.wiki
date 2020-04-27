Welcome to the official Kingdoms and Castles modding guide!
If you have questions or comments, join us on our Kingdoms and Castles Discord, #game-modification. It’s full of nice people that can help!
https://discord.gg/ErBUp6e

Michael and Pete



Welcome to the official Kingdoms and Castles modding guide!
Quick Reference
Tools You Will Need
dnSpy
Asset Studio
Unity 2018.2.5f1
C# Code Editor
Kingdoms and Castles Toolkit
Making Mods for Kingdoms and Castles
Logging Locations
Game Runtime Log
Mod Load Logs
Individual Mod Logging
The Basic Workflow / Making Your First Mod (Jumbo Villagers)
Getting Started
Simple Mod
Code Explanation
KCModHelper
How Do I Upload Mods to Steam’s Workshop?
File Filter and Test Compile
Making a Mod with Asset Bundles (Ogre sneakers)
1. Find a place to put the shoes
2. Modeling shoes in place
3. Making shoe prefabs
4. Making the asset bundle
5. Loading the asset bundles in the mod
6. Put the shoes on with a Harmony patch
After thoughts about this mod

Quick Reference
Harmony patcher:
https://github.com/pardeike/Harmony/wiki/Patching
Tools You Will Need
dnSpy
dnSpy is a C# NET decompiler. It’s useful to see the game code as code. It will help you understand the programming logic and find good places to inject code for your mod. As of this writing, you’ll have to build from source code. They stopped releasing binary versions of the tool.
https://github.com/0xd4d/dnSpy/releases
Asset Studio
This will help you dig into the various assets and resources bundled up by unity. It’ll also help you get a sense for how things exist in the scene hierarchy.
https://ci.appveyor.com/project/Perfare/assetstudio/branch/master/artifacts


Unity 2018.2.5f1
This is the version of Unity that our game is built in. The Toolkit also expects to run in this version. Using a different version is not supported and you may have unexpected results.
https://unity3d.com/get-unity/download/archive

If you have the UnityHub installed already, here’s the direct link to the correct version:
unityhub://2018.2.5f1/3071d1717b71

During installation, be sure to add build support for Windows, Mac, and Linux.

C# Code Editor
I use Visual Studio 2017 Community, others use Visual Studio Code. There are also newer versions of Visual Studio available that will work just fine. For developing your Kingdoms and Castles mod, you’ll find it useful to include these DLL references in your mod’s project so you can leverage intellisense when interacting with game code. Here’s a common, but not necessarily complete, set of references modders end up using.

0Harmony //Harmony,  Learn more
Assembly-CSharp //Game code
Assembly-CSharp-firstpass //Game plugin code
System
System.Core
System.Data
System.Drawing
System.IO.Compression.FileSystem
System.Numerics
System.Runtime.Serialization
System.Xml
System.Xml.Linq
Unity.TextMeshPro
UnityEngine
UnityEngine.AudioModule
UnityEngine.AssetBundleModule
UnityEngine.CoreModule
UnityEngine.IMGUIModule
UnityEngine.InputModule
UnityEngine.StandardEvents
UnityEngine.UI
UnityEngine.UIElementsModule
UnityEngine.UIModule

You can find these DLLs inside the game’s folder.
For Windows:
[PathToGame]\KingdomsAndCastles_Data\Managed

For Mac:
[PathToGame]/Kingdoms and Castles.app/Contents/Resources/Data/Managed

For Linux:
[PathToGame]/KingdomsAndCastles_Data/Managed

Kingdoms and Castles Toolkit
In lieu of a dedicated modder’s API, we’ve put together a basic unity scene with some models for scale and lot of reference assets that are used in the game. It should help you create and wrap up assets for mods into asset bundles for loading into the game. 
Download Kingdoms and Castles Toolkit

See ‘Making a Mod with Asset Bundles’.



Setting It All Up
Download and install the tools listed above (dnSpy, Harmony, VS, and Unity, etc). Open Visual Studio and create a new .NET class library project.
File >> New >> Project


Be sure the .NET framework version the project is targeting is 4.5. There is no requirement about where to save the project. Next, open the solution explorer and right click References, click “Add references”.

You don’t need to add all the DLLs listed above, but that is a complete list. To get started, all you really need is: 
UnityEngine,
UnityEngine.CoreModule
UnityEngine.UI
Assembly-CSharp
Assembly-CSharp-firstpass
0Harmony

This is what a good reference manager might look like:

Please refer to the C# Code Editor section to find the required DLLs



Making Mods for Kingdoms and Castles
Logging Locations
There are three places that logging spew will show up. So, it’s nice to know where to look if your mod isn’t behaving correctly.

Game Runtime Log
The bulk of runtime spew will end up in this file. Kingdoms and Castles logging prints to this file.
And you can as well with Debug.Log() function calls.

Windows:
C:\Users\[UserName]\AppData\LocalLow\LionShield\Kingdoms and Castles

Mac:
~/Library/Logs/Unity/Player.log

Linux:
~/.config/unity3d/CompanyName/ProductName/Player.log

Mod Load Logs
Mod loading information is logged inside the game’s directory inside the mods folder (log.txt).
For instance, here’s mine on Windows:

This will contain any compile errors encountered when trying to compile a game and runtime.

Individual Mod Logging
Mods that include a KCModHelper parameter in their mod’s entry point function get a reference to a class that can log to mod specific file.

This file (output.txt) lives inside the mod folder itself. More information in the section below. KCModHelper.

The Basic Workflow / Making Your First Mod (Jumbo Villagers)
Getting Started
Start your mod by creating a new folder. If you wish to test your new mod in-game before uploading to the Workshop (and you do). Put your mod folder inside the ‘mods’ folder under [GameDirectory]\KingdomsAndCastles_Data\mods

Here’s what it looks like on my Windows computer, for example.

Valid mods in the mods directory are loaded automatically at runtime.

Simple Mod
Kingdoms and Castles uses a ‘compile at runtime approach’ to modding. This makes it easier to see how a mod works and to help mitigate malicious mods from hurting people. Here’s some code to use as a basis for your mod:

using Harmony;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Reflection;
using System.Reflection.Emit;
using UnityEngine;

namespace KCMod {
    public class BigPeopleMod: MonoBehaviour
    {
        public static KCModHelper helper;
        
        //After scene loads
        void SceneLoaded(KCModHelper helper){
        
        }

        //Before scene loads
        void Preload(KCModHelper helper)
        {
            //Demonstrating how KCModHelper is used 
            this.helper = helper;
            helper.Log(helper.modPath);
            //Load up Harmony
            var harmony = HarmonyInstance.Create("harmony");
            harmony.PatchAll(Assembly.GetExecutingAssembly());
        }

        private void Update()
        {
            //Code here if mod needed updated per frame
        }

        //Harmony
        [HarmonyPatch(typeof(Villager))]
        [HarmonyPatch("Awake")]
        public static class BigVillagerPatch
        {
            //A function to run after target function invocation
            static void Postfix(Villager __instance)
            {
                //Run arbitrary code
                __instance.transform.localScale = new Vector3(4, 4, 4);
            }
        }
    }
}

You can put this code inside your new mod folder. Like this:

This is your first mod! You should be able to run the game and see that the villagers are four times their regular size! Skip to: How Do I Upload Mods?
Code Explanation
So, that was pretty easy, but it seems like there is a lot going on in this code file. Let’s go through it bit by bit.

using Harmony;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Reflection;
using System.Reflection.Emit;
using UnityEngine;
These are a common collection of C# packages that most modders will need.

namespace KCMod {
    public class BigPeopleMod: MonoBehaviour
    {
You can name your namespace and class anything you want. This mod is deriving from MonoBehaviour, a built-in unity type. You can read more about MonoBehaviours here.

        public static KCModHelper helper;
        
        //After scene loads
        void SceneLoaded(KCModHelper helper){
        
        }

        //Before scene loads
        void Preload(KCModHelper helper)
        {
            //Demonstrating how KCModHelper is used 
            this.helper = helper;
            helper.Log(helper.modPath);
PreScriptLoad and OnScriptLoad are special functions that the Kingdoms and Castles Modloader uses to start code executing in your mod. The difference between the two is that PreScriptLoad is called before the main game is loaded. So, it’s the ideal place to initialize your Harmony patcher (more on that in a second). OnScriptLoad is called after the scene is loaded and you could put other code that depends on the scene to be loaded first. Like UI or object generation code.

KCModHelper
If you include a KCModHelper parameter, the Kingdoms and Castles mod loader will inject a helpful class with information and tools that help. KCModHelper contains: 
modPath: a string that contains where your mod folder exists on disk. 
Log(): Log output shows up in the folder of the mod itself. 
KCModHelper.LoadAssetBundles(): A static function for loading asset bundles this is covered the later section Making a Mod with Asset Bundles.
Here’s a quick class definition of the KCModHelper class:
public class KCModHelper
{
	public readonly string modPath;
	
	//Logs to a file inside this specific mod's folder
      public void Log(string msg);

      //Return: AssetBundle if a bundle containing [bundlename] was found.Else null.
      public static AssetBundle LoadAssetBundle(string modPath, string bundlename);
}



            var harmony = HarmonyInstance.Create("harmony");
            harmony.PatchAll(Assembly.GetExecutingAssembly());
Harmony is a patching utility that uses code injection or replacement to alter the state of game logic at runtime. It’s a very powerful tool. And this is where it’s being initialized.

        [HarmonyPatch(typeof(Villager))]
        [HarmonyPatch("Awake")]
        public static class BigVillagerPatch
        {
            //A function to run after target function invocation
            static void Postfix(Villager __instance)
            {
                //Run arbitrary code
                __instance.transform.localScale = new Vector3(4, 4, 4);
            }
        }
This static function with attributes is the way in which Harmony is configured to act on the game’s code. In this case, Harmony is being asked to target the Awake function of the Villager type. static void Postfix(Villager __instance) is telling Harmony that we’re defining code that we want ran immediately after the original Villager::Awake function is finished running. __instance is a special keyword here.

Then we take the instance of that villager and set its local scale to X:4, Y:4, Z:4.

And that’s it! Harmony is a power tool with lots of features. Read more about Harmony here.

Optionally, you can include a JSON file named info.json to your mod directory. The game will use this to display name and description when loading the mod locally.
{
	"uniqueid": "bigvillager-migzero",
	"name": "Make Villagers Big!",
	"description": "Increased the size of villagers by 4x their original size",
	"author": "mpeddicord",
	"version": "1.0.0"
}


How Do I Upload Mods to Steam’s Workshop?
You will need ‘Kingdoms and Castles Workshop’, this tool is available for download and install in the Steam Library if you already own Kingdoms and Castles.



Note: For beta users, your base game must be on the workshop-beta branch for the Kingdoms and Castles Workshop tool to function properly.

Here’s what the workshop tool looks like at the time of writing:


Is shows the existing mods you’ve uploaded on the left. Clicking on an item will allow you to push updates to the selected mod.
 
To upload a new one, you need to fill out all the fields to the right. 
Title
Description 
[Not required when updating] Preview Image (of less than one megabyte (<1MB))
[Not required when updating] Path to the folder where your mod code (and assets) live
Tags you’d like to add (optional)
Version Notes, a description of the change you’re currently uploading
Visibility
For testing you’ll want the mod to be hidden, or viewable only to friends for external testing. When you’re ready and satisfied that your mod is ready to be seen by all, you can set it to public here.

Last, you click the Create Item button. This will upload your mod to the Steam servers and be available to whoever can see it with the selected visibility. If you’ve never created something on Steam’s servers, it might ask you to accept a Steam user agreement to use the workshop before your item can be seen. Your new item will show up on the left panel. 

File Filter and Test Compile
Many people will be uploading their mod from the mod’s project directory itself. This folder usually contains all sort of files not necessary for the mod to compile or function at runtime. For this reason, mods that are going to be uploaded are filtered first by a whitelist of valid file extensions. The whitelist includes .cs files, common image formats like .jpg and .png. Some model formats such as .fbx and .obj, and various others.

It’s important that mods are verified as loadable and executable. During upload, after the files are filtered, a test load is performed. Results of which are displayed in the console.

If you’re like to test compile your mod against the game’s compiler, you can use the ‘Test Compile’ button.


This will run the filter and compile process without uploading anything to Steam Workshop.

Making a Mod with Asset Bundles (Ogre sneakers)
This section assumes that your project is setup the same way as if you had just finished the first section ‘Making Your First Mod’, if you haven’t done that, skim or follow along with that section first. The setup is the same, but I’ve renamed things to fit with the new mod we’re making here. Ogre sneakers!

In this section we’ll be diving into the Kingdoms and Castles Toolkit to create an asset bundle to help with the more graphical and 3d bits of our mod. The way I imagine this process is most of the visual meat of the mods might get made here and then we’ll use our mod code to connect all the dots and glue it all together.

Note: While this Toolkit contains lot of actual Kingdoms and Castles assets, all of the source code has been removed. You’ll find many prefabs that are missing scripts. That’s normal. They are only for reference anyway.


This is roughly what the Toolkit should look like when loaded up. This will change because the Toolkit will likely get updates over time.

Using the toolkit, we can use the model of the ogre to design some sneakers around his feet.

Here’s the steps we will take to do this:
Find a good place for the shoe models to snap onto the ogre’s feet.
Model a pair of shoes around its feet. (Making sure the shoe node’s parent node doesn’t have any extra transform, rotation or scale data associated with it, otherwise it might be the wrong size, position or orientation when it’s loaded into the game)
Create a prefab of each shoe.
Add both shoes to a uniquely named asset bundle and build the asset bundle (for each platform).
Update our mod code to load in our asset bundle.
Create a Harmony patch function to add our model to the ogre when a new ogre is created.

1. Find a place to put the shoes
I’ve dug into the ogre’s model hierarchy and found his lowest toe bones. This is probably a good place to attach his shoes.

2. Modeling shoes in place
We’re going to model a shoe under that toe bone since it remains fixed with relation to the foot.  We can see exactly what it’ll look like when it’s added in-game by our mod. I’ve gone ahead and done one of them:

I just used Unity cubes, but you can use a mesh or whatever you’d like. Now I’m going to copy it to the other foot.



Those are some fly kicks!

3. Making shoe prefabs
A unity prefab is a collection of objects that can be loaded and instantiated together during runtime. We’re going to make two prefabs, one for each shoe. Do this by dragging the shoe root to the Workspace folder.



Great! Prefabs created!
4. Making the asset bundle
Add both shoes to a new asset bundle by clicking on them and then finding the small asset bundle UI on the bottom of the Inspector windows:


If you don’t see the AssetBundle bit, you have to drag up on that double lined bar.



Note: note that we only have to add the prefabs to the asset bundle. You might have noticed that I used three different new materials in the construction of the shoes. To give the shoes color. When Unity builds the asset bundle in the next step, it will pull in all the materials and/or other dependencies of the prefab if they are needed, automagically. (Textures, sprites, audio?, etc)

Also note: Prefabs can’t import scripts.


Now, to build the asset bundle, I’ve included a build command to the topmost menu bar.
KC Toolkit -> Build Asset Bundle.




This will take a few minutes to compile all the asset bundles for all 4 platforms that game is available. When it completes, you’ll have four new folders inside of Assets/Workspace/ one new folder for each platform.



Let’s move these folders and their contents into our mod folder. Unity no doubt created .meta files. But you can leave them. They will be filtered out when the mod is uploaded.



Excellent. Our asset bundles are in position. Next we’ll add some code to load them up.

5. Loading the asset bundles in the mod
We’re nearly there. I’ve written a helper function to ease the pain of loading the correct mod file into the game. This is LoadAssetBundle and it is a static function of KCModHelper.

public class OgreSneakers
    {
		public static AssetBundle assetBundle;
		public static KCModHelper helper;
		public static GameObject leftSneakerPrefab;
		public static GameObject rightSneakerPrefab;
		
		public void PreScriptLoad(KCModHelper _helper)
		{
			helper = _helper;
			
			assetBundle = KCModHelper.LoadAssetBundle(_helper.modPath, "ogresneakersbundle_migzero");
			
			leftSneakerPrefab = assetBundle.LoadAsset("assets/workspace/leftshoe.prefab") as GameObject;
			rightSneakerPrefab = assetBundle.LoadAsset("assets/workspace/rightshoe.prefab") as GameObject;

To use this AssetBundleLoader function, you’ll just need to supply the location of your mod on disk. Which is provided by the KCModHelper parameter. Also, the name of the bundle you made in Unity. The AssetBundleLoader function will pick the right asset bundle for the OS that’s running your mod and also load up the right dependencies if you end up having multiple asset bundles that depend on each other.

Next, you use new the reference to the loaded assetBundle to load the asset using the same relative path that the prefab existed when the asset bundle was built.

If you recall:


Great! We’ve loaded the asset bundle and have references to the prefab stored off and ready to instantiate and put on our ogre’s feet.

6. Put the shoes on with a Harmony patch

First, we need to make sure Harmony is initializing correctly. I have Harmony initializing after we know we’ve got our assets loaded in correctly.

public void PreScriptLoad(KCModHelper _helper)
		{
			helper = _helper;
			
			assetBundle = KCModHelper.LoadAssetBundle(_helper.modPath, "ogresneakersbundle_migzero");
			
			if(assetBundle != null)
			{
				leftSneakerPrefab = assetBundle.LoadAsset("assets/workspace/leftshoe.prefab") as GameObject;
				rightSneakerPrefab = assetBundle.LoadAsset("assets/workspace/rightshoe.prefab") as GameObject;
				
				if(leftSneakerPrefab != null && rightSneakerPrefab != null)
				{
					var harmony = HarmonyInstance.Create("harmony");
					harmony.PatchAll(Assembly.GetExecutingAssembly());
				}
			}
		}

Using the information from the Toolkit scene. Here’s the entire Harmony patch function.

        [HarmonyPatch(typeof(SiegeMonster))]
        [HarmonyPatch("Start")]
        public static class OgreSneakersPatch
        {
	    static void Postfix(SiegeMonster __instance)
            {
		var leftToe = __instance.transform.Find("ogre/mixamorig:Hips/mixamorig:LeftUpLeg/mixamorig:LeftLeg/" + 
                                                                      "mixamorig:LeftFoot/mixamorig:LeftToeBase/mixamorig:LeftToe_End");
		var rightToe = __instance.transform.Find("ogre/mixamorig:Hips/mixamorig:RightUpLeg/mixamorig:RightLeg" +
                                                                "/mixamorig:RightFoot/mixamorig:RightToeBase/mixamorig:RightToe_End");

                if (leftToe.childCount == 0)
                {
		   var leftSneakerGO = GameObject.Instantiate(leftSneakerPrefab);
		   leftSneakerGO.transform.SetParent(leftToe, false);
                }
				
		if (rightToe.childCount == 0)
                {
		   var rightSneakerGO = GameObject.Instantiate(rightSneakerPrefab);
		   rightSneakerGO.transform.SetParent(rightToe, false);
                }
            }
        }

We are injecting this function to run after the Start function of the SiegeMonster class (this is the name of the Ogre in code).  Read more about Harmony here.

We get the lowest toe transform by doing a transform.Find() search to navigate down the ogre’s part hierarchy until we find the toe bone we designed the shoes around.

Next, I do a safety check to make sure there aren’t any other things on the feet. A bug where shoes are somehow added twice? Another mod already put shoes on the ogre? It’s a good idea to write code defensively. Especially in mod creation.

And lastly, we create an instance of both sneaker prefabs and make their instance a child of the transform bone that we designed them to be attached to.

And that’s it! Load up the game and make sure there are no errors.
We’ve put sneakers on the Ogres by designing them in the Unity editor and importing them into the game with Asset Bundles!



After thoughts about this mod
I find that trial and error is a normal part of my development process. I have an idea for how something will work, and sometimes it’s perfectly correct and sometimes it flat out doesn’t work. In this case, my sneaker solution works, but it’s not perfect. I realized after running the mod that the toe bone is actually animated with slight differences from the foot bones. What happens is that the shoe does point up when walking (as desired), but it tends to slide off the back of the heel a little. Like he’s wearing rigid shoes that are untied. 



Also, because of the bend of his foot, parts of his foot intersects through the shoe model.
One way to correct this would be to split the model into more pieces and parent it over two or three different parts of the foot. For example, the base of the sneaker on mixamorig:LeftFoot and the bendy part of the toe of the shoe on mixamorig:LeftToe_End. I’m not going to correct it for this tutorial though. :) It works well enough.


