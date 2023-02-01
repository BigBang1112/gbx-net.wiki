Replay and ghost contain validation data that is used to, obviously, validate the run - to automatically check if the physics engine hasn't been modified before or during the run.

This automatic validation method does not work for slow motion, so in these cases, you would rather wanna see the inputs visually to see if they are humanly doable. Or, you just want to know how people drive certain tracks or utilize the input list in different ways.

# THIS DOCUMENTATION IS CURRENTLY OUTDATED AND USES OLD METHODS THAT WILL BECOME OBSOLETE. UPDATES SOON

## Extracting inputs from TMU/TMNF/TMUF/TM2 ghosts

Inputs in these games are stored in the object of the **`CGameCtnGhost` class**. If you're working with a replay, you need to get to the ghost object first.

The primary member of inputs is the `ControlEntries` array. Each element represents **a change of state**. There are two kinds of states:
- `ControlEntry`
  - `Name` - Name of the state
  - `Time` - Timestamp of the state in `TimeInt32` format, see *`TimeInt32` and `TimeSingle`*
  - `Data` - Bits to describe the value of the state
  - `IsEnabled` - If the state is `true` or `false` (enabled/disabled, on/off)
- `ControlEntryAnalog` - Same as `ControlEntry` with an additional `float` value
  - `Value` - Analog value, usually during analog steering or analog gas

> Inputs of analog gas are tracked precisely, but the game always represents acceleration as 0 or 1 in the physics engine.

Here is a list of all the possible state (input) names:
- `_FakeDontInverseAxis` [`ControlEntry`] - Likely corresponds to the setting to invert the input directions.
- `_FakeIsRaceRunning` [`ControlEntry`] - Tells the point in time where the acceleration/brake becomes active.
- `_FakeFinishLine` [`ControlEntry`] - Tells the point in time where the brake becomes active and acceleration inactive.
- `Accelerate` [`ControlEntry`] - Digital acceleration aka the Up key (true/false means on/off).
- `AccelerateReal` [`ControlEntryAnalog`] - Analog acceleration (range 0-1).
- `Brake` [`ControlEntry`] - Digital brake aka the Down key (true/false means on/off).
- `BrakeReal` [`ControlEntryAnalog`] - Analog brake (range 0-1).
- `Gas` [`ControlEntryAnalog`] - Analog acceleration/brake, where 1 is full acceleration and -1 is full brake.
- `Horn` [`ControlEntry`] - Horn key aka Num 0 by default.
- `Respawn` [`ControlEntry`] - Respawn key aka Enter/Backspace by default.
- `Steer` [`ControlEntryAnalog`] - Analog steering.
- `Steer (analog)` [`ControlEntryAnalog`] - Old name for `Steer`.
- `SteerLeft` [`ControlEntry`] - Digital left steering aka the Left key (true/false means press/release).
- `SteerRight` [`ControlEntry`] - Digital right steering aka the Right key (true/false means press/release).
- `Steer left` [`ControlEntry`] - Old name for `SteerLeft`.
- `Steer right` [`ControlEntry`] - Old name for `SteerRight`.

> You may know different names of these states, but the ones above are the official names. There's no personal choice involved.

This is the rough approach to go about reading them:

```cs
var replay = GameBox.ParseNode<CGameCtnReplayRecord>("Path/To/My/Replay.Replay.Gbx");

// Taking just the first ghost makes thing cleaner
var ghost = replay.GetGhosts().FirstOrDefault();

if (ghost is null)
{
    throw new Exception("No ghost found.");
}

if (ghost.ControlEntries is not null)
{
    // Loop through all inputs
    foreach (ControlEntry input in ghost.ControlEntries)
    {
        // Input can be analog or digital
        if (input is ControlEntryAnalog analogInput)
        {
            // Using IsEnabled won't make a whole lot of sense in this case
            Console.WriteLine($"{input.Time} {input.Name} {analogInput.Value}");
        }
        else
        {
            // Typical on/off state
            Console.WriteLine($"{input.Time} {input.Name} {input.IsEnabled}");
        }
    }
}
```

> The inputs are pretty much always ordered by timestamp, but it's something to not completely rely on. In older games, this may be much less often the case.

You can filter these inputs as much as you wish by simple conditions in the `foreach` or with LINQ.

The ghost also has a member called `EventDuration` which tells the length of the captured period of input events. It is presented in `TimeInt32` format.

### Extracting inputs from TM1.0/TMO/TMS/TMNESWC replays

Inputs in these games are stored in the object of the **`CGameCtnReplayRecord` class**.

Getting the inputs from these kinds of replays is almost exactly the same as in TMU/TMUF/TM2, except you don't access the `CGameCtnGhost.ControlEntries`, but **the `CGameCtnReplayRecord.ControlEntries`**.

```cs
var replay = GameBox.ParseNode<CGameCtnReplayRecord>("Path/To/My/Replay.Replay.Gbx");

if (replay.ControlEntries is not null)
{
    foreach (ControlEntry input in replay.ControlEntries)
    {
        if (input is ControlEntryAnalog analogInput)
        {
            Console.WriteLine($"{input.Time} {input.Name} {analogInput.Value}");
        }
        else
        {
            Console.WriteLine($"{input.Time} {input.Name} {input.IsEnabled}");
        }
    }
}
```

> If the replay has multiple ghosts inside, there's still only one member to use to store inputs. This has changed since TMU due to its flaws.

## Extracting inputs from TM2020 replays

**Since GBX.NET 1.1.0**, the `CGameCtnGhost` `0x01D` chunk has been a major focus and many behaviors of TM2020 inputs have been recognized.

It is possible to read inputs from all sorts of runs **since GBX.NET 1.1.1**.

> Not all TM2020 kinds of inputs may be supported at the moment - the focused version at the moment is `_2020_07_20`. All runs before this date have a high chance of being unstable.

The focused property is the `CGameCtnGhost.PlayerInputs` (class `PlayerInputData`).

The storage of data is tick-based. The number of counted ticks can be seen with the `Ticks` property, which is used to determine the correct length of data, as the data is stored via bits, not bytes.

The GBX.NET API introduces the `InputChanges` list which behaves similarly to the `ControlEntry` class, but the possible state changes are all merged into a single `IInputChange` interface (in case of TM2020, `TrackmaniaInputChange` struct).

An input change includes `Tick` as integer and `Timestamp` in `TimeInt32` format. 

An input change can include the change of any of these (the property won't be null in that case):
- `Steer` - the range will be between 127 to -127 (`sbyte`).
- `Gas` - The acceleration button/key was pressed (true) or released (false)
- `Brake` - The brake button/key was pressed (true) or released (false)
- `Respawn` - The respawn button/key was pressed **at that moment**
- `Horn` - The horn button/key was pressed (true) or released (false)
- `MouseAccuX` - Some form of mouse position on the X axis (`ushort`)
- `MouseAccuY` - Some form of mouse position on the Y axis (`ushort`)
- `ActionSlot1` - Removed Action key
- `ActionSlot2` - New **Action key 1**
- `ActionSlot3` - Removed Action key
- `ActionSlot4` - New **Action key 2**
- `ActionSlot5` - Removed Action key
- `ActionSlot6` - New **Action key 3**
- `ActionSlot7` - Removed Action key
- `ActionSlot8` - New **Action key 4**
- `ActionSlot9` - Removed Action key
- `ActionSlot0` - New **Action key 5**
- `FreeLook` - Look back key
- `SecondaryRespawn` - Respawn key that resets your velocity without having to double press `Respawn`

Example:

```cs
var replay = GameBox.ParseNode<CGameCtnReplayRecord>("Path/To/My/Replay.Replay.Gbx");

// Taking just the first ghost makes thing cleaner
var ghost = replay.GetGhosts().FirstOrDefault();

if (ghost is null)
{
    throw new Exception("No ghost found.");
}

// There could be multiple sets of inputs, but I haven't seen more than one just yet
var playerInputs = ghost.PlayerInputs.FirstOrDefault();

if (playerInputs is null)
{
    throw new Exception("No player inputs found.");
}

var startOffset = playerInputs.StartOffset ?? TimeInt32.Zero;

var tempGas = default(bool?);
var tempBrake = default(bool?);
var tempHorn = default(bool?);

foreach (var inputChange in playerInputs.InputChanges.OfType<CGameCtnGhost.PlayerInputData.TrackmaniaInputChange>())
{
    var timestamp = inputChange.Timestamp + startOffset;

    if (inputChange.Horn.HasValue && inputChange.Horn != tempHorn)
    {
        Console.WriteLine($"{inputChange.Timestamp} Horn {inputChange.Horn}");
        tempHorn = inputChange.Horn.Value;
    }

    if (inputChange.Respawn)
    {
        Console.WriteLine($"{inputChange.Timestamp} Respawn");
    }

    if (inputChange.MouseAccuX.HasValue)
    {
        Console.WriteLine($"{inputChange.Timestamp} Mouse X: {inputChange.MouseAccuX}");
    }

    if (inputChange.MouseAccuY.HasValue)
    {
        Console.WriteLine($"{inputChange.Timestamp} Mouse Y: {inputChange.MouseAccuY}");
    }

    if (inputChange.Steer is null)
    {
        continue;
    }

    if (inputChange.Gas.HasValue && inputChange.Gas != tempGas)
    {
        Console.WriteLine($"{inputChange.Timestamp} Gas {inputChange.Gas}");
        tempGas = inputChange.Gas.Value;
    }

    if (inputChange.Brake.HasValue && inputChange.Brake != tempBrake)
    {
        Console.WriteLine($"{inputChange.Timestamp} Brake {inputChange.Brake}");
        tempBrake = inputChange.Brake.Value;
    }

    if (inputChange.Steer == 0)
    {
        continue;
    }
        
    var steer = inputChange.Steer.Value / 127f;
    
    Console.WriteLine($"{inputChange.Timestamp} Steer {steer}");
}
```

> It is also possible to read ghost inputs from ghost visual samples in some way, however, the precision is decreased from 100 ticks to 20 ticks.

## Extracting inputs from Shootmania

Shootmania follows a (roughly?) similar data structure to TM2020, but most importantly, the GBX.NET API is similar. The current latest version is `_2017_09_12`.

The struct to distinguish Shootmania changes is called `ShootmaniaInputChange`.

```cs
foreach (var inputChange in playerInputs.InputChanges.OfType<CGameCtnGhost.PlayerInputData.ShootmaniaInputChange>())
{
   // look for some changes...
}
```

[See above how you can handle the changes as an example.](#extracting-inputs-from-tm2020-replays) One difference is that `StartOffset` is not utilized in Shootmania.

An input change can include the change of any of these (the property won't be null in that case):
- `MouseAccuX` - Some form of mouse position on the X axis (`ushort`)
- `MouseAccuY` - Some form of mouse position on the Y axis (`ushort`)
- `Strafe` (`None`, `Left`, or `Right`)
- `Walk` (`None`, `Forward`, or `Backward`)
- `Vertical` (unknown; values: 0, 1, 3)
- `Jump`
- `Horn`
- `IsGunTrigger` (primary fire)
- `IsAction` (secondary fire? right click basically)
- `Respawn` (the Backspace variant)
- `FreeLook`
- `Fly` (the F key in map editor)
- `Camera2` (the only tracked camera key recognized at the moment)
- `ActionSlot1`
- `ActionSlot2`
- `ActionSlot3`
- `ActionSlot4`
- `Use1`
- `Use2`
- `Menu` (Esc key)