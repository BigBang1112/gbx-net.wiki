Script metadata is a set of variables that can be used in Trackmania 2, Trackmania 2020, or Shootmania gamemodes and editor plugins. This feature was added in ManiaPlanet and is unavailable in TMUF and older TM games. It makes it possible to read additional info from the map in scripts like this:

```php
declare metadata Integer TimeLimit for Map;
TimeLimit = 60000;
```

> You cannot set the value inline due to the ManiaScript language limitation.

### **This tutorial applies to the upcoming GBX.NET 1.1.0+!**

The older metadata API is not supported, however, the migration process is explained at the bottom.

## Introduction

Script metadata can be applied via the `ScriptMetadata` property on two classes currently:

- `CGameCtnChallenge` - A map
- `CGameCtnMacroBlockInfo` - A macroblock model

The class is called `CScriptTraitsMetadata`. Inside, it contains a set of named variables, internally called "traits".

## Possible types of traits to use

- `bool` (Boolean)
- `int` (Integer)
- `float` (Real)
- `string` (Text)
- `Vec2`
- `Vec3`
- `Int3`
- `Int2`
- List (array) with any of the types above
- Dictionary (associative array) with any combination of the types above
- Struct (`ScriptStructTrait`) with any members of the types above

> These types are strictly defined in [the source-generated code and source-generated method names](https://github.com/BigBang1112/gbx-net/blob/dev/Generators/GBX.NET.Generators/Engines/Script/CScriptTraitsMetadataMethodGenerator.cs). No generic handling is exposed by default, so it's not easily possible to create any other trait types than these above.

## Declaring a trait

TBA

## Receiving a trait

TBA

## Defining/Declaring a struct

There are two approaches to this problem where you may prefer one over another depending on your situation:

- Declare a struct with assigned values right away
- Define a type first and then reuse that type on different struct traits (it's easier to manage multiple struct instances with different values accross, but you still cannot pre-define default values currently)

TBA

## Migration from old system to 1.1

TBA