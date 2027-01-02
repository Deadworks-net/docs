---
title: "Tracing"
sidebar_label: "Tracing"
---

# Tracing

> **Namespace:** `DeadworksManaged.Api`

A trace draws an invisible line through the world and tells you the first thing it hits. Use it to find what a player is looking at, whether two players can see each other, or where the ground is.

## Trace a line between two points

Copy this method into your plugin. The other examples on this page use it.

```csharp
static CGameTrace TraceLine(Vector3 start, Vector3 end, InteractionLayer layers, CBaseEntity? ignore = null)
{
    var trace = CGameTrace.Create();

    Trace.SimpleTrace(
        start, end,
        RayType_t.Line, RnQueryObjectSet.All,
        layers, InteractionLayer.None, InteractionLayer.None,
        CollisionGroup.CitadelBullet, ref trace,
        filterEntity: ignore);

    return trace;
}
```

Then trace a line with it:

```csharp
var trace = TraceLine(start, end, InteractionLayer.Solid);

if (trace.DidHit)
{
    Console.WriteLine($"Hit something at {trace.HitPoint}");
}
```

`DidHit` is `false` when the line reached `end` without touching anything.

:::warning
`Trace.Ray` also hits invisible areas, such as the one around a team's base. Inside one, it always stops at `start`. Use `TraceLine` instead.
:::

## Find what a player is looking at

Start at the player's eyes and trace in the direction they are facing. Pass the player as `ignore`, or the line can hit them first.

```csharp
[Command("lookat")]
public void CmdLookAt(Caller caller)
{
    var pawn = caller.Player?.GetHeroPawn();
    if (pawn == null)
        throw new CommandException("You need a hero to do that.");

    var start = pawn.EyePosition;
    var end = start + ForwardFromAngles(pawn.EyeAngles) * 5000f;

    var trace = TraceLine(start, end, InteractionLayer.Solid | InteractionLayer.Player, ignore: pawn);

    if (trace.DidHit)
        caller.Reply($"You are looking at {trace.HitPoint}");
    else
        caller.Reply("You are looking at nothing.");
}

static Vector3 ForwardFromAngles(Vector3 angles)
{
    float pitch = angles.X * MathF.PI / 180f;
    float yaw = angles.Y * MathF.PI / 180f;

    return new Vector3(
        MathF.Cos(pitch) * MathF.Cos(yaw),
        MathF.Cos(pitch) * MathF.Sin(yaw),
        -MathF.Sin(pitch));
}
```

`ForwardFromAngles` turns the angles a player is facing into a direction. Copy it into your plugin.

## Find out what was hit

`trace.HitEntity` is the [entity](entities) the line hit. Add `InteractionLayer.Player`, or the line goes through heroes.

```csharp
var trace = TraceLine(start, end, InteractionLayer.Solid | InteractionLayer.Player, ignore: pawn);

var target = trace.HitEntity?.As<CCitadelPlayerPawn>();
if (target != null)
{
    // The line hit another player's hero
    target.Hurt(50f, attacker: pawn);
}
```

## Find how far away something is

```csharp
var trace = TraceLine(start, end, InteractionLayer.Solid, ignore: pawn);

if (trace.DidHit)
{
    float distance = Vector3.Distance(start, trace.HitPoint);
}
```

## Find the ground below a point

Trace straight down, and only let the line hit solid things.

```csharp
var start = pawn.Position;
var end = start - Vector3.UnitZ * 10000f;

var trace = TraceLine(start, end, InteractionLayer.Solid, ignore: pawn);

if (trace.DidHit)
{
    Vector3 ground = trace.HitPoint;
}
```

## Choose what the line can hit

The third argument says which kinds of thing stop the line. Join more than one with `|`.

```csharp
// Walls, floors and other solid things
TraceLine(start, end, InteractionLayer.Solid);

// Solid things, heroes and NPCs
TraceLine(start, end, InteractionLayer.Solid | InteractionLayer.Player | InteractionLayer.Npc);
```

## Check whether one player can see another

Trace from one player's eyes to the other's, ignoring both of them. If the line hits nothing, nothing is in the way.

```csharp
var trace = CGameTrace.Create();

Trace.SimpleTrace(
    a.EyePosition, b.EyePosition,
    RayType_t.Line, RnQueryObjectSet.All,
    InteractionLayer.Solid, InteractionLayer.None, InteractionLayer.None,
    CollisionGroup.CitadelBullet, ref trace,
    filterEntity: a, filterSecondEntity: b);

bool canSee = !trace.DidHit;
```

`TraceLine` can only ignore one entity, so this uses `Trace.SimpleTrace`, which can ignore two.

## See also

- [Entities](entities): the things a trace can hit.
