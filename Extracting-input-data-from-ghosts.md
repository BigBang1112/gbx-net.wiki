Replay and ghost contain validation data that is used to, obviously, validate the run - to automatically check if the physics engine hasn't been modified before or during the run.

This automatic validation method does not work for slow motion, so in these cases, you would rather wanna see the inputs visually to see if they are humanly doable. Or, you just want to know how people drive certain tracks or utilize the input list in different ways.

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
// example
```

### Extracting inputs from TM1.0/TMO/TMS/TMNESWC replays

Inputs in these games are stored in the object of the **`CGameCtnReplayInfo` class**.

Getting the inputs from these kinds of replays is almost exactly the same as in TMU/TMUF/TM2, except you don't access the `CGameCtnGhost.ControlEntries`, but **the `CGameCtnReplayInfo.ControlEntries`**.

```cs
// example
```

> If the replay has multiple ghosts inside, there's still only one member to use to store inputs. This has changed since TMU due to its flaws.

