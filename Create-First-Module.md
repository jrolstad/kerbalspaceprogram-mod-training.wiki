Now that you have everything setup, let's create your first mod!

# HelloKerbinMod
Similar to the Hello World tutorials you worked through previously, we are going to create a _Hello, Kerbin_ mod part module.
## Create the Mod
1. If not already open, ensure you have the **ksp-mod-training.sln** solution open in Visual Studio
2. Open the MyKspProject and add a new class.  It should look like:
```c#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
 
namespace MyKSPProject
{
    public class Class1
    {
    }
}
```
3. Part Modules all have one thing in common: They extend the PartModule class. The PartModule class defines a bunch of easy to use and intuitive methods and properties which you must override to do things with your module.  We'll also need to add a using directive for the UnityEngine namespace in order to access debug functionality.  Update your class to look like the following:
```c#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using UnityEngine;
 
namespace MyKSPProject
{
    public class HelloKerbinMod : PartModule
    {
    }
}
```
4. When a part module is first loaded, PartModule.OnStart(StartState state) is called. This is where we can set up low-level things like icons.  Let's override OnStart so we can get started.  If you want to better understand what OnStart does, see the [Lifecycle of a part module primer](https://forum.kerbalspaceprogram.com/index.php?/topic/145340-the-lifecycle-of-a-part-module-a-primer/)
```c#
namespace MyKSPProject
{
    public class HelloKerbinMod : PartModule
    {
        public override void OnStart(StartState state)
        {
        }
    }
}
```
5. For our first step, let's do something simple like adding a _Hello, Kerbin_ entry to the log
```c#
namespace MyKSPProject
{
    public class HelloKerbinMod : PartModule
    {
        public override void OnStart(StartState state)
        {
            print("Hello, Kerbin!");
        }
    }
}
```

## Add to a Part
1. Now that we have the HelloKerbin mod doing something, we need to make it availble to the game.  The first thing to do is build the **ksp-mod-training.sln** solution and publish it to the folder where KSP knows where to find the game.  To do so, run the **src/publish.ps1** Powershell script as an [Administrator])(https://www.itechtics.com/run-programs-administrator/)
   * _Publish moves the MyKSPProject.dll into the GameData/MyKSPProject/Plugins/ directory on you machine._
2. If you don't already have the KSP [Module Manager](https://github.com/sarbian/ModuleManager) installed, follow these instructions to do so:
   1. Download the ModuleManager dll [here](https://ksp.sarbian.com/jenkins/job/ModuleManager/157/artifact/ModuleManager.4.1.3.dll).
   2. Copy the downloaded file to the GameData/ folder 
3. In a text editor such as [Notepad++](https://notepad-plus-plus.org/), create a new file at GameData/MyKSPProject/HelloKerbinMod_rcs.cfg with the following content
```
@PART[RCSBlock]
{
        // Add a new module
        MODULE
        {
                // using the HelloKerbinMod PartModule subclass
                name = HelloKerbinMod
        }
}
```
## Show me Hello, Kerbin!
1. Open Kerbal Space Program, create a new vessel and add your new part to it.
2. Open the KSP.log file to see your message or press ALT+F12 to bring up the in-game debug console
   * See https://forum.kerbalspaceprogram.com/index.php?/topic/83212-how-to-get-support-read-first/ for details on where to find the game logs

# Make your own Mods
Now that you have learned the basics, start building your own mods. Code examples can be found on the KSP wiki at https://wiki.kerbalspaceprogram.com/wiki/Module_code_examples

_Note: These instructions were taken from the [KSP wiki](https://wiki.kerbalspaceprogram.com/wiki/Tutorial:Creating_your_first_module)_