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

## Possible types of variables to use

- `bool` (Boolean)
- `int` (Integer)
- `float` (Real)
- `string` (Text)
- `Vec2`
- `Vec3`
- `Int3`
- `Int2`
- Array with any of these types above
- Dictionary (Associative array) with any combination of these types above
- Struct with any members of these types above

## Declaring a trait

TBA

## Receiving a trait

TBA

## Defining/Declaring a struct

TBA

## Migration from old system to 1.1

TBA