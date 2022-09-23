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

You cannot store `null` into traits.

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

You can declare traits by adding new elements to the `Traits` dictionary, but there are `Declare` methods to majorly simplify this:

```cs
var map = GameBox.ParseNode<CGameCtnChallenge>("MyMap.Map.Gbx");
var metadata = map.ScriptMetadata;

metadata.Declare("IsValid", true); // bool
metadata.Declare("TimeLimit", 60000); // int
metadata.Declare("Percentage", 0.6547f); // float
metadata.Declare("OriginalLogin", "bigbang1112"); // string
metadata.Declare("ScreenPos", new Vec2(0.85f, 0.6f)); // Vec2
metadata.Declare("WorldPos", new Vec3(654.65f, 42.64f, 459.1f)); // Vec3
metadata.Declare("BlockPos", new Int3(16, 12, 21)); // Int3
metadata.Declare("MousePos", new Int2(1643, 731)); // Int2

metadata.Declare("Authors", new List<string> // Enumerable (array) with any of the types above
{
    "BigBang1112",
    "ThaumicTom",
    "Arkady"
});

metadata.Declare("BlocksPlaced", new Dictionary<string, int> // Dictionary (associative array) with any combination of the types above
{
    { "BigBang1112", 420 },
    { "ThaumicTom", 69 },
    { "Arkady", 42 }
});
```

For struct creation, see **Defining/Declaring a struct** below.

## Receiving a trait

A lot of methods to easily read metadata traits are available.

The `GetX(string name)` method returns the value of `name` with type `X`. If it's not available in the trait list, `null` is returned.

```cs
var isValid = metadata.GetBoolean("IsValid"); // bool
var timeLimit = metadata.GetInteger("TimeLimit"); // int
var percentage = metadata.GetReal("Percentage"); // float
var originalLogin = metadata.GetText("OriginalLogin"); // string
```

The `TryGetX(string name)` method returns the value of `name` with type `X` through the `out` parameter. If it's available, `true` is returned, otherwise `false`.

```cs
if (TryGetVec2("ScreenPos", out Vec2 value))
{
    Console.WriteLine(value);
}

if (TryGetVec2("WorldPos", out Vec3value))
{
    Console.WriteLine(value);
}
```

For lists/arrays, the methods are called `GetXArray(string name)` and `TryGetXArray(string name)` where X is the type of array.

For dictionaries, the methods are called `GetXYAssociativeArray(string name)` and `TryGetXYAssociativeArray(string name)` where X is the key and Y is the value.

## Defining/Declaring a struct

There are two approaches to this problem where you may prefer one over another depending on your situation:

- Declare a struct with assigned values right away
- Define a type first and then reuse that type on different struct traits (it's easier to manage multiple struct instances with different values across, but you still cannot pre-define default values currently)

The first approach would look something like this:

```cs
const string timeLimit = "TimeLimit"; // To not repeat strings

// Define a struct type builder that you wanna reuse in multiple cases
var structTypeBuilder = CScriptTraitsMetadata.DefineStruct("SComplexStruct")
    .WithBoolean("IsValid")
    .WithInteger(timeLimit)
    .WithReal("Percentage")
    .WithText("OriginalLogin");

// Set TimeLimit to 60000, while rest will stay at default values
var structTrait = structTypeBuilder.Set() // Use Set() on type builder to instantiate
    .WithInteger(timeLimit, 60000)
    .Build();

// Set TimeLimit to 33333, while rest will stay at default values
var structTrait2 = structTypeBuilder.Set() // Use Set() on type builder to instantiate
    .WithInteger(timeLimit, 33333)
    .Build();

// Declare them
src.Declare("Complex", structTrait);
src.Declare("Complex2", structTrait2);
```

It does not give a whole lot of benefits, as you have to set the members by repeating the strings anyway, but if you have a case where you wanna set only a few members of a struct multiple times, this becomes ideal.

The second approach is much shorter and very often more viable:

```cs
var structTrait = CScriptTraitsMetadata.CreateStruct("SComplexStruct")
    .WithBoolean("IsValid", true)
    .WithInteger("TimeLimit", 60000)
    .WithReal("Percentage", 0.6547f)
    .WithText("OriginalLogin", "bigbang1112")
    .Build();
        
src.Declare("Complex", structTrait);
```

### Defining a struct in a struct

The builder pattern (fluent API) allows to chain structs in structs. But note that recursion is not possible (you can attempt it, but it won't work ingame).

```cs
var structTrait = CScriptTraitsMetadata.CreateStruct("SComplexStruct")
    .WithBoolean("IsValid", true)
    .WithInteger("TimeLimit", 60000)
    .WithStruct("MoreComplex", CScriptTraitsMetadata.CreateStruct("SMoreComplexStruct")
        .WithText("Name", "Very complex indeed")
        .WithVec3("Position", default)
        .WithInt2("Whatever", (1, 2)))
    .WithReal("Percentage", 0.6547f)
    .WithText("OriginalLogin", "bigbang1112")
    .Build();
        
src.Declare("Complex", structTrait);
```

## Receiving a struct

## Migration from the old system to 1.1

If you have been just using the `Declare()`, `Remove()`, and `ClearMetadata()` methods, you can safely update without any issues.

TBA