# Spawn Data

This page describes how the entity naturally spawns in the world.

---

## Spawn Values

| Property | Value | Description |
|----------|------:|-------------|
| **Spawn Weight** | `25` | Relative chance of spawning compared to other mobs. Higher values result in more frequent spawns. |
| **Min Pack Size** | `1` | Minimum number of entities spawned together. |
| **Max Pack Size** | `2` | Maximum number of entities spawned together. |
| **Spawn in Bad Weather** | ❌ No | Whether the mob can spawn during rain or thunderstorms. |
| **Spawn During Day** | ✅ Yes | Whether spawning is allowed during daytime. |
| **Spawn During Night** | ❌ No | Whether spawning is allow. |

---

## Allowed Biomes

The mob can naturally spawn in biomes matching the following biome tags:

| Biome Tag |
|-----------|
| `IS_FOREST` |
| `IS_JUNGLE` |
| `IS_TAIGA` |

---

## Valid Spawn Blocks

The mob may spawn on blocks matching any of the following block tags:

| Block Tag |
|-----------|
| `ANIMALS_SPAWNABLE_ON` |
| `DIRT` |
| `LEAVES` |
| `LOGS` |
| `SNOW` |
| `BASE_STONE_OVERWORLD` |