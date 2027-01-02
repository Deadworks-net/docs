---
title: "Game library"
sidebar_label: "Game library"
---

# Game library

> **Namespace:** `DeadworksManaged.Game`

The game library has everything the game defines, as C#: classes and their fields, entities, cvars, and the names of heroes, items and abilities. It's generated from the game's files. Use it when `DeadworksManaged.Api` doesn't have what you need.

## Add the reference

Add the DLL to your `.csproj`, next to the [references you already have](../getting-started/developers/setup#3-add-api-references):

```xml
<Reference Include="DeadworksManaged.Game">
  <HintPath>C:\Program Files (x86)\Steam\steamapps\common\Deadlock\game\bin\win64\managed\DeadworksManaged.Game.dll</HintPath>
  <Private>false</Private>
</Reference>
```

Then add the namespace to your plugin:

```csharp
using DeadworksManaged.Game;
```

## Use names instead of text

```csharp
pawn.AddItem(ItemNames.upgrade_sprint_booster);
```

A misspelled name doesn't compile. There are also `HeroNames`, `AbilityNames`, `ModifierNames` and `EntityNames`.

## Let a player choose an item

`OfferItems` shows the player up to 3 item cards. They get the one they pick for free.

```csharp
var offer = pawn.OfferItems(
    [ItemNames.upgrade_ability_power_shard, ItemNames.upgrade_sprint_booster],
    onPicked: item => Console.WriteLine($"Picked {item}"),
    onSkipped: () => Console.WriteLine("Picked nothing"));
```

Items the player already owns are left out. Pass `corrupted: true` to offer the corrupted version of each item that has one.

`OfferItems` returns `null` if the player owns every item or is in a Street Brawl draft. It throws an `ArgumentException` for more than 3 items or an item that doesn't exist.

A new offer replaces the one the player has open. To close an offer yourself:

```csharp
offer?.Cancel();
```

`Cancel` runs neither `onPicked` nor `onSkipped`.

:::warning
The cards use the Christmas Broker's menu. The Broker is off by default, and `OfferItems` returns `null` while it's off. Turn it on first:

```csharp
ConVars.citadel_christmas_broker_enabled.Value = true;
```
:::

## Read or change any field

`.Schema` gives you every field the game has for an entity, under the game's own names.

```csharp
var stamina = pawn.Schema.m_CCitadelAbilityComponent.m_ResourceStamina;

Console.WriteLine($"{stamina.m_flCurrentValue} of {stamina.m_flMaxValue} stamina");
```

Set a field the same way. `.Entity` goes back to the `DeadworksManaged.Api` class.

:::warning
A field you set is written as it is, with no checks. If `DeadworksManaged.Api` has a method for the same thing, use that instead.
:::

## Find entities by class

```csharp
foreach (var trooper in GameEntities.OfType<Schema.CNPC_Trooper>())
{
    Console.WriteLine($"Lane {trooper.m_iLane}: {trooper.m_iHealth} health");
}
```

## Spawn an entity

`Spawn` has a method for each entity you can create. Its keyvalues are properties, so you don't need `CEntityKeyValues`.

```csharp
var guardian = Spawn.npc_boss_tier1(
    new() { origin = position, teamnumber = 2 },
    beforeSpawn: boss => boss.m_iLane = 1);
```

`Spawn` returns `null` if the entity couldn't be created. `beforeSpawn` runs after the entity is created and before it spawns.

The entity's model must be [precached](precaching).

## Read the numbers behind an ability

`VData` is the data an ability was made from. Look up a property by name.

```csharp
foreach (var ability in pawn.Schema.m_CCitadelAbilityComponent.m_vecAbilities)
{
    if (ability?.VData is not { } data) continue;

    Console.WriteLine($"{data.EntryName}: {data.Property(AbilityProperties.AbilityCooldown)} second cooldown");
}
```

These are the base values, before upgrades and items.

## Read or change a cvar

```csharp
if (!ConVars.sv_cheats)
    ConVars.sv_cheats.Value = true;

ConVars.citadel_trooper_gold_reward.Value *= 2;
```

Each cvar has its own type, so there's no `GetInt` or `SetInt`. See [ConVars](convars) for finding one by name.

## Hook an input or output

`Inputs` and `Outputs` have the names to use in an [entity I/O](entity-io) hook.

```csharp
[EntityOutputHook(EntityNames.trigger_multiple, Outputs.CBaseTrigger.OnStartTouch)]
public HookResult OnTouched(EntityOutputEvent e)
{
    Console.WriteLine("Something touched a trigger");

    return HookResult.Continue;
}
```

## Check it after a game update

A game update can remove a field. Using a removed field throws a `SchemaFieldMissingException` that names it. To list every missing field, run this in the server console:

```text
dw_schema_verify
```

## See also

- [Entities](entities): create and find entities without the game library
- [ConVars](convars): change game settings
- [Entity I/O](entity-io): run code when an entity does something
