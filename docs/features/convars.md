---
title: "ConVars"
sidebar_label: "ConVars"
---

# ConVars

> **Namespace:** `DeadworksManaged.Api`

A console variable (ConVar, or cvar) is a named setting you can read or change from the console. The game has thousands of them. A plugin changes the rules of the game by setting them.

## Change a game setting

Find the game's ConVar by name and set it. Do this in `OnStartupServer`, because it runs every time a map starts.

```csharp
public override void OnStartupServer()
{
    ConVar.Find("citadel_allow_duplicate_heroes")?.SetInt(1);
    ConVar.Find("citadel_player_starting_gold")?.SetInt(0);
    ConVar.Find("citadel_voice_all_talk")?.SetInt(1);
}
```

Use `SetInt`, `SetFloat`, `SetBool` or `SetString`, depending on the setting.

`SetString` accepts text for any setting, such as a value a player typed. It returns `false` if the text isn't a valid value:

```csharp
if (ConVar.Find("citadel_player_starting_gold")?.SetString(value) != true)
    throw new CommandException($"{value} isn't a valid value.");
```

The [ConVar database](https://deadworks.net/db/convars) lists every ConVar in the game.

## Read a game setting

```csharp
var convar = ConVar.Find("citadel_player_starting_gold");
if (convar == null) return;

int gold = convar.GetInt();
```

Use `GetInt`, `GetFloat`, `GetBool` or `GetString`, depending on the setting. `Find` returns `null` when there is no ConVar with that name.

## Add your own ConVar

Put `[ConVar]` on a property, and start the name with `dw_`.

```csharp
public class MyPlugin : DeadworksPluginBase
{
    public override string Name => "My Plugin";

    [ConVar("dw_my_plugin_damage", Description = "Damage multiplier")]
    public float DamageMultiplier { get; set; } = 1.0f;
}
```

The value you give the property is the default. The property can be an `int`, `float`, `bool` or `string`.

In your code, read the property. It always holds the current value.

## Change your ConVar from the console

Type the name by itself in the server console or RCON to see the current value. Type the name and a value to change it.

```text
dw_my_plugin_damage
dw_my_plugin_damage 1.5
```

Players can't change it from their own game console. To let staff change a setting in game, add a [command](commands) with a `Permission`.

To let every player change it, add `ServerOnly = false`:

```csharp
[ConVar("dw_my_plugin_shuffle", Description = "Shuffle teams next round", ServerOnly = false)]
public bool ShuffleTeams { get; set; }
```

:::warning
There is one value for the whole server, and no permission check. Any player can change it for everyone.
:::
