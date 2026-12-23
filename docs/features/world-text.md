---
title: "World text"
sidebar_label: "World text"
---

# World text

> **Namespace:** `DeadworksManaged.Api`

World text is text that sits in the world, like a sign. Players see it when they are near it. To put text on a player's screen instead, see [Chat](chat) or [UI panels](ui).

## Put text in the world

```csharp
var text = CPointWorldText.Create("Hello World", new Vector3(100, 200, 300));
```

`Create` returns `null` if it can't create the text. Check the result before you use it.

## Change the text

```csharp
text.SetMessage("ROUND 2");
```

## Write more than one line

Put `\n` where you want a new line.

```csharp
var text = CPointWorldText.Create(
    "Every minute, each team\nis assigned a random hero!",
    new Vector3(100, 200, 300));
```

## Change the colour

Give `Create` a red, green and blue value, each from `0` to `255`.

```csharp
var text = CPointWorldText.Create("GAME OVER", new Vector3(100, 200, 300),
    r: 255, g: 0, b: 0);
```

To change it later:

```csharp
text.SetColor(0, 255, 0);
```

## Change the size

`WorldUnitsPerPx` is how big the text is in the world. A larger number makes larger text.

```csharp
var text = CPointWorldText.Create("DEADWORKS", new Vector3(100, 200, 300));
if (text == null) return;

text.WorldUnitsPerPx = 0.5f;
```

## Change the font

```csharp
var text = CPointWorldText.Create("DEADWORKS", new Vector3(100, 200, 300),
    fontName: "Reaver");
```

## Centre the text

By default the text starts at the position you gave and runs to the right. To centre it on that position:

```csharp
text.JustifyHorizontal = HorizontalJustify.Center;
text.JustifyVertical = VerticalJustify.Center;
```

## Turn the text

New text lies flat. Turn it with `Teleport`. A roll of `90`, the third number, stands it up.

```csharp
text.Teleport(angles: new Vector3(0, 270, 90));
```

The second number is the direction the text faces. Text at `270` is readable for a player who looks along yaw `0`. Players can only read text from the front.

## Make the text face whoever is looking

Pass `reorientMode: 1` to make the text turn to face each player's camera. It doesn't stand the text up. Set the roll to `90` as well.

```csharp
var text = CPointWorldText.Create("Hello World", new Vector3(100, 200, 300),
    reorientMode: 1);
if (text == null) return;

text.Teleport(angles: new Vector3(0, 0, 90));
```

## Put a name above a player

Create the text above the player's head, then attach it to their hero so it follows them. Do this when the player picks a hero. A player who has just joined hasn't picked one yet.

`player_hero_changed` can fire twice for one pick, and the text stays when the player changes hero. Remove the old text before you create a new one.

```csharp
private readonly Dictionary<int, CPointWorldText> _names = new();

[GameEventHandler("player_hero_changed")]
public HookResult OnPlayerHeroChanged(PlayerHeroChangedEvent args)
{
    var pawn = args.Userid?.As<CCitadelPlayerPawn>();
    var controller = pawn?.Controller;
    if (pawn == null || controller == null) return HookResult.Continue;

    if (_names.TryGetValue(controller.Slot, out var old) && old.IsValid)
        old.Remove();

    var text = CPointWorldText.Create(
        controller.PlayerName,
        pawn.Position + new Vector3(0, 0, 96),
        reorientMode: 1);
    if (text == null) return HookResult.Continue;

    text.WorldUnitsPerPx = 0.1f;
    text.JustifyHorizontal = HorizontalJustify.Center;
    text.Teleport(angles: new Vector3(0, 0, 90));
    text.SetParent(pawn);
    _names[controller.Slot] = text;

    return HookResult.Continue;
}
```

Attached text is removed when the player leaves.

## Hide and show the text

```csharp
text.Enabled = false;
text.Enabled = true;
```

## Remove the text

```csharp
text.Remove();
```

## Change something else

World text is a `point_worldtext` [entity](entities). Its [database page](https://deadworks.net/db/entities/point_worldtext) lists every setting and input it has, such as a background behind the text.

```csharp
text.AcceptInput("Toggle"); // hide it if it's showing, show it if it's hidden
```
