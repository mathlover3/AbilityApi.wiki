# API Reference

Here’s what the Ability API can do for you.

## Core Classes

### Api Class

The `Api` class has methods to help you create and manage abilities.

## Methods

### `T ConstructInstantAbility<T>(string name) where T : MonoUpdatable`

- **What it does**: Creates an instant ability of the given type.
- **Parameters**:
  - `name` (string): The name of the ability.
- **Returns**: An instance of the ability type.

### `Texture2D LoadImage(string path)`

- **What it does**: Loads an image from a file.
- **Parameters**:
  - `path` (string): The image file path.
- **Returns**: A `Texture2D` with the loaded image.

### `void RegisterNamedSprites(NamedSprite namedSprite, bool IsOffensiveAbility)`

- **What it does**: Registers a sprite for the game.
- **Parameters**:
  - `namedSprite` (NamedSprite): The sprite to register.
  - `IsOffensiveAbility` (bool): Is this ability offensive?

## Usage Examples

Check out the [Creating a Custom Ability](creation) page for examples on using these methods.
