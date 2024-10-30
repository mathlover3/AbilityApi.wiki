Welcome! this is a guide on how to setup custom abilities

## Step 1: Set Up Your Mod

1. **Install BepInEx**:

   - Make sure BepInEx is in your game folder. You need it for modding.

2. **Create a Mod Folder**:
   - Go to where ever you would like to create your custom ability at.
   - Make a new bepinex plugin using `dotnet new bepinex5plugin` or a different way.

## Step 2: Create the Main Plugin File

1. **Find the C# File**:

   - Inside your new folder, find the file called `Plugin.cs`.

2. **Basic Plugin Code**:
   - Copy this code into `Plugin.cs`:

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

           // Initialize Harmony and
           Harmony harmony = new Harmony("com.YourName.MyFirstCustomAbility");
           harmony.PatchAll();

           // Load the mod
           var DirectoryToModFolder = Path.GetDirectoryName(Assembly.GetExecutingAssembly().Location);

           // Create your ability
           var AbilityPrefab = Api.ConstructInstantAbility<FirstInstantAbility>("My Custom Ability");

           // Load your ability Texture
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

- **Awake()**:
  - This runs when your mod is loaded.
  - Logs a message to let you know it's working.
  - Creates a `Harmony` instance to allow patching.
  - Patches all methods (connects your code with the game).
  - Loads the ability image and creates a sprite.
  - Registers the new ability so the game knows about it.

## Step 3: Create the Ability Class

1. **Add Ability Class**:

   - Right below the `Plugin` class, add a new class called what your ability is called. eg, `FirstInstantAbility`.

2. **Ability Code**:

   - Add this code inside the new class:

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

        // What is run when the ability is used
       public void CastAbility()
       {
            // For now, play a simple sound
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

- **Awake()**:

  - Registers this ability to update every frame.
  - Gets the `InstantAbility` component attached to the game object.
  - Sets up the function to call when the ability is used (if it’s not set already).
  - Links `CastAbility` to the ability's activation.

- **CastAbility()**:

  - This runs when the ability is activated.
  - Plays a sound called `"startGame"`.

- **Init()**:

  - This is empty for now. You can add setup code here if needed later.

- **UpdateSim()**:
  - Also empty for now. This is where you can put logic to run every frame.

## Step 4: Add the Ability Texture

1. **Add Image**:
   - Put an image called `YourTextureName.png` (or whatever you called it) in the same folder as your mod. This will be the icon for your ability.

## Step 5: Build Your Mod

1. **Compile Your Mod**:
   - Use a C# editor (like Visual Studio) to build the project.
   - Place the output DLL in the `BepInEx/plugins/AbilityName` folder along with your AbilityImage

## Step 6: Test Your Mod

1. **Run Your Game**:

   - Start the game to check if your mod loads correctly.
   - Look for "Plugin MyFirstCustomAbility is loaded!" in the logs to confirm.

2. **Test the Ability**:
   - Make sure your ability works in the game.

## Extra Tips

- **Debugging**: Use `Logger.LogInfo()` to help find issues.

## Conclusion

You’ve made a custom ability! Keep playing around with it and adding more features. Happy modding!
