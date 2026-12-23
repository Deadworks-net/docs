---
title: "Animation"
sidebar_label: "Animation"
---

# Animation

> **Namespace:** `DeadworksManaged.Api`

An **animation graph** picks a hero's or NPC's animations from named parameters, such as `crouch_fraction` and `hero_state`. The game sets the parameters every tick. An **override** makes the graph read your value instead. Players see the result without a client mod.

:::note
An override only reaches animations the graph already has. Heroes ignore the `SetAnimation`, `PlaySequence` and `SetPlaybackRate` inputs, so use overrides instead.
:::

## Get an entity's graph

```csharp
var graph = pawn.AnimGraph;
if (graph == null) return;
```

Hero pawns and lane troopers have a graph. `AnimGraph` is null on entities without one, such as player controllers.

Every hero runs the same graph. `HeroAnimParameters` lists its parameters, and `TrooperAnimParameters` lists the troopers'.

## Override a parameter

This crouches the hero for 3 seconds:

```csharp
graph.Override(HeroAnimParameters.CrouchFraction, 1f, duration: 3.Seconds());
```

Leave out `duration` to keep the override until you remove it:

```csharp
var crouch = graph.Override(HeroAnimParameters.CrouchFraction, 1f);

crouch.Value = 0.5f; // Half crouched
crouch.Remove();     // Back to the game's value
```

An override also ends when the entity is removed or your plugin unloads. It survives respawns and hero swaps. `ClearOverrides()` removes all of your plugin's overrides on the entity.

Each parameter holds one type of value. A value of the wrong type doesn't compile.

| Type | C# type | Example |
|---|---|---|
| `Float` | `float` | `crouch_fraction`: `0` standing, `1` crouched |
| `Bool` | `bool` | `has_look_target` |
| `Id` | `string` | `movement_type`: `"running"` or `"in_air"`. `""` means none. |
| `Vector` | `Vector3` | `look_target` |

## Hold a pose

An `Id` parameter puts the graph in a state by name. This holds Infernus' Flame Dash pose for 5 seconds:

```csharp
graph.Override(HeroAnimParameters.HeroState, "flame_dash", duration: 5.Seconds());
```

`KnownValues` lists the IDs a parameter is checked against. Other values don't change the pose.

```csharp
foreach (var id in graph[HeroAnimParameters.BaseAction].KnownValues)
    Console.WriteLine(id);
```

:::note
Some poses also need other parameters to match. `hero_state` = `"flame_dash"` only shows while the hero moves, as with the real ability.
:::

An emote keeps playing after its override ends.

## Change the animation speed

```csharp
graph.Override(HeroAnimParameters.TimeScale, 0.5f);
```

`time_scale` is the animation speed. `1` is normal, `0.5` is half speed, `2` is double and `0` freezes the pose.

## Make a hero look at something

```csharp
var look = graph.LookAt(otherPawn);
```

The hero turns toward the target and follows it until the target is removed. `LookAt` aims at a hero's eyes and at any other entity's origin. Pass an `offset` to aim elsewhere.

To look at a fixed point, pass a world position:

```csharp
graph.LookAt(position, duration: 2.Seconds());
```

Troopers have no look target. `LookAt` on a trooper throws `KeyNotFoundException`.

## Compute the value every tick

Pass a function instead of a value. It runs straight away, then every tick. This crouches the hero further the more health it loses:

```csharp
graph.Override(HeroAnimParameters.CrouchFraction, () => 1f - (float)pawn.Health / pawn.MaxHealth);
```

If the function throws on its first run, `Override` throws the same exception. If it throws later, the override ends and the error goes to the server console. Setting `Value` stops the function.

## Share a parameter with other plugins

Any number of overrides can target one parameter, from any plugin. The highest `priority` wins, and the newest wins a tie. When it ends, the next one takes over. `priority` defaults to `0`.

```csharp
graph.Override(HeroAnimParameters.HeroState, "flame_dash", priority: 10);
```

`IsApplied` is true while the graph reads an override's value. `graph.Overrides` lists every override on the entity.

## Read a parameter

```csharp
float crouch = graph.Get(HeroAnimParameters.CrouchFraction);
float gameCrouch = graph.Get(HeroAnimParameters.CrouchFraction, ignoreOverrides: true);
```

`Get` returns the value the graph reads. With `ignoreOverrides`, it returns the game's own value.

## List a graph's parameters

The `dw_animgraph` console command prints a graph's parameters. It only runs from the server console.

| Syntax | Description |
|---|---|
| `dw_animgraph` | Lists each player's hero with its entity index, graph variation, parameter count and override count. |
| `dw_animgraph <entity index>` | Prints each parameter's type and value, its active override and the IDs it's checked against. |

A game update can rename or drop parameters. `dw_animgraph` shows what the running game has. The `string` overloads, such as `graph.Override("crouch_fraction", 1f)`, take any name.

## See also

- [AnimGraph example plugin](https://github.com/Deadworks-net/deadworks/tree/main/examples/plugins/AnimGraphPlugin): chat commands that crouch, dash, aim and slow a hero
- [Heroes](heroes)
- [NPCs](npcs)
- [`AnimGraph`](/api-reference/animation/animgraph), [`AnimOverride<T>`](/api-reference/animation/animoverride-t), [`HeroAnimParameters`](/api-reference/animation/heroanimparameters)
