**Welcome! This is a Guide on How to Set Up Custom Abilities**

### Step 1: Set Up Your Mod

**Install BepInEx**  
Make sure BepInEx is in your game folder. You need it for modding.

**Create a Mod Folder**  
Go to where you would like to create your custom ability. Make a new BepInEx plugin using `dotnet new bepinex5plugin` or a different method.

### Step 2: Create the Main Plugin File

**Find the C# File**  
Inside your new folder, find the file called `Plugin.cs`.

**Basic Plugin Code**  
Copy the following code into `Plugin.cs`:

```csharp
using BepInEx;
using HarmonyLib;
using UnityEngine;
using System.IO;
using System.Reflection;
using AbilityApi;

namespace MyFirstCustomAbility
{
   // Plugin Info
   [BepInPlugin("com.YourName.MyFirstCustomAbility", "MyFirstCustomAbility", "1.0.0")]

   // This is required so that ability API loads first
   [BepInPlugin("com.AbilityAPITeam.AbilityAPI", "Ability API", "0.1.1")]

   public class Plugin : BaseUnityPlugin
   {
       private void Awake()
       {
           // Log that your ability has loaded!
           Logger.LogInfo("Plugin MyFirstCustomAbility is loaded!");

           // Initialize Harmony
           Harmony harmony = new Harmony("com.YourName.MyFirstCustomAbility");
           harmony.PatchAll();

           // Load the mod
           var DirectoryToModFolder = Path.GetDirectoryName(Assembly.GetExecutingAssembly().Location);

           // Create your ability
           var AbilityPrefab = Api.ConstructInstantAbility<FirstInstantAbility>("My Custom Ability");

           // Load your ability texture
           var AbilityTexture = Api.LoadImage(Path.Combine(directoryToModFolder, "YourTextureName.png"));

           // Create the texture for the ability
           var Sprite = Sprite.Create(AbilityTexture, new Rect(0f, 0f, AbilityTexture.width, AbilityTexture.height), new Vector2(0.5f, 0.5f));

           // Register the texture
           NamedSprite AbilityIcon = new NamedSprite("My Custom Ability", Sprite, AbilityPrefab.gameObject, true);

           Api.RegisterNamedSprites(AbilityIcon, true);
       }
   }
}
```

### Breakdown of Functions

**Awake()**  
This runs when your mod is loaded. It logs a message to indicate it's working, initializes Harmony for patching, loads the ability image, creates a sprite, and registers the new ability with the game.

### Step 3: Create the Ability Class

**Add Ability Class**  
Right below the `Plugin` class, add a new class named after your ability, for example, `FirstInstantAbility`.

**Ability Code**  
Add the following code inside the new class:

```csharp
public class FirstInstantAbility : MonoUpdatable
{
   public void Awake()
   {
       // Mark this item as an updating item
       Updater.RegisterUpdatable(this);

       // Get the instant ability component
       InstantAbility Ability = GetComponent<InstantAbility>();

       // Register the `OnEnter` function
       if (Ability.funcOnEnter == null)
       {
           Ability.funcOnEnter = new();
       }

       // Active cast ability when the ability is used
       var FunctionOnEnter = Ability.funcOnEnter;
       FunctionOnEnter.AddListener(CastAbility);
   }

   // What runs when the ability is used
   public void CastAbility()
   {
       // Play a simple sound
       AudioManager.Get().Play("startGame");
   }

   public override void Init()
   {
       // Ability Initialization Code
       // None for now
   }

   public override void UpdateSim(Fix SimDeltaTime)
   {
       // Called when the game updates
       // None for now
   }
}
```

### Breakdown of Ability Functions

**Awake()**  
Registers this ability to update every frame, gets the `InstantAbility` component, and sets up the function to call when the ability is used.

**CastAbility()**  
This runs when the ability is activated and plays a sound called `"startGame"`.

**Init()**  
This is currently empty. You can add setup code here later.

**UpdateSim()**  
Also empty for now. This is where you can place logic to run every frame.

### Step 4: Add the Ability Texture

**Add Image**  
Place an image named `YourTextureName.png` (or whatever you called it) in the same folder as your mod. This will serve as the icon for your ability.

### Step 5: Build Your Mod

**Compile Your Mod**  
Use a C# editor (like Visual Studio) to build the project. Place the output DLL in the `BepInEx/plugins/AbilityName` folder along with your ability image.

### Step 6: Test Your Mod

**Run Your Game**  
Start the game to check if your mod loads correctly. Look for "Plugin MyFirstCustomAbility is loaded!" in the logs to confirm.

**Test the Ability**  
Make sure your ability works in the game.

### Extra Tips

**Debugging**  
Use `Logger.LogInfo()` to help identify issues.

### Conclusion

You’ve successfully created a custom ability! Keep experimenting and adding more features. Happy modding!