# Welcome to the WLCKTANEModding Project Guide
This serves as a guide to changes that need to made manually to the project when certain events happen. Refer to the section that pertains to what you need to do at any given time.

## How do I get setup?
Welcome! We'll get you up and running here very quickly.
First, make sure you have Unity Hub installed ([download page](https://unity3d.com/get-unity/download)).\
Next, install the Unity 2017.4.33f1 version, labeled with LTS (long-time support) in the installs tab.\
Then, open up where you would like your project stored (we recommend creating a "Unity Projects" folder) and create a folder to house the project, "WLCKTANE Mods".\
After that, download the GitHub repo as a .zip ([download](https://github.com/Jackal-Coders/WLCKTANEModding/archive/master.zip)), extract, and paste the contents straight into that bare new folder you made.\
In Unity Hub, projects tab, click Add in the top right, select the "WLCKTANE Mods" folder in your projects directory and Unity will do the rest!

## Okay, but how do I ___mod___?
This is not an easy question. There are some things you are going to need to know. [TODO]

## KTANE Framework has been updated, what do I do?
First, don't panic, but they may have moved their files all around and deleted some but not others, etc. In the beginning, we moved all of our assets into a separate folder: WLCKTANE Assets. This folder houses all of the assets we created, and nothing whatsoever of what KTANE has created. What this means for you is this: Delete (that's right, _delete_) the **top level** folders labeled: Editor, Examples, Scripts, TestHarness, along with the two prefab assets: 3x3 Square Bomb and D-Battery. Also, in the Plugins folder, delete every fold __except__ the GitHub folder. You need that. \
Now, this leaves you with a project that consists only of WLCKTANE assets. You have effectively removed KTANE's framework from the project (hence the console errors). Simply download the new framework, extract, and copy the contents of the Assets folder into your assets folder. Let your project refresh and voila, you should have their new framework. Not too bad right?\
__IMPORTANT__: After upgrading, some changes to their scripts are necessary. Open up the AssetBundler.cs in Assets/Editor/Scripts and make these changes:
1. Add to the EXCLUDE_FOLDERS array the following strings: "Assets/Plugins/GitHub", "Assets/WLCKTANE Assets/Editor" (makes sure the AssetBundler doesn't scan the GitHub plugin or our editor scripts)
2. Find the method `BuildModBundle(bool useMSBuild)` and near the end of that method is the code: `if (success)...`. Right inside that if-statement, add this code: 
```
// Added to supplement deployment to program
if (EditorPrefs.HasKey("AUTODEPLOY") && EditorPrefs.GetBool("AUTODEPLOY"))
	DeploymentEditor.Deploy();
```
3. Find the method `CompileAssemblyWithEditor()`, then the line that says: \
`managedReferences.Add(unityAssembliesLocation + "UnityEngine");` \
And add, right after it:\
`managedReferences.Add(unityAssembliesLocation + "../UnityExtensions/Unity/GUISystem/UnityEngine.UI");` \
This makes sure the UnityEngine.UI namespace is added to the scripting platform and our UI systems work in the deployed mod.

Why did we have you delete all of that just to put it right back? It's for the same very reason this page was created. Once upon a time, they had a framework, then changed the entire structure (folders and everything) which left the project files in disarray and errors everywhere, requiring developers to go through every folder and delete the old ones. The problem was identifying the old ones and how long it took. So we figured, make our own folder, and just reset their framework each time. 

## I'm getting errors when building the mod...
Well, it depends on what errors you are getting. 

### Check natural scripting compilation errors
Unity should have already logged errors for compilation before attempting to build the mod. Fix those errors first.

### Errors about deployment locations
If you want your mod to be published automatically to your local KTANE Steam mods directory (or any directory for that matter), you need to make sure the deployment location is set. \
Click Mod Deployment->Deploy Location in the title bar and enter where your KTANE mods folder is such as: \
`C:\Program Files (x86)\Steam\steamapps\common\Keep Talking and Nobody Explodes\mods` \
If you would rather it not get pushed to another directory besides the project build folder, click Mod Deployment->Deploy Location and turn off Auto-deploy.

### Auto-deploy isn't working (no errors, just don't get the "Deployment Complete" message)
There could be two reasons for this. 

First, make sure Auto-deploy is on under Mod Deployment->Deploy Location.

Second, the KTANE AssetBundle.cs has been reset to its original form (happens with KTANE framework upgrade). See above about KTANE framework upgrading (the important note).
