# Spawn Data

This page describes how the entity naturally spawns in the world.

---

## Spawn Values

| Property | Value | Description |
|----------|------:|-------------|
| **Spawn Weight** | `30` | Relative chance of spawning compared to other birds. Higher values result in more frequent spawns. |
| **Min Pack Size** | `3` | Minimum number of entities spawned together. |
| **Max Pack Size** | `8` | Maximum number of entities spawned together. |
| **Spawn in Bad Weather** | ✅ Yes | Whether the mob can spawn during rain or thunderstorms. |
| **Spawn During Day** | ✅ Yes | Whether spawning is allowed during daytime. |
| **Spawn During Night** | ✅ Yes | Whether spawning is allowed during nighttime. |

---

## Allowed Biomes

The bird can naturally spawn in biomes matching the following biome tags:

| Biome Tag |
|-----------|
| `IS_OVERWORLD` |

---

## Valid Spawn Blocks

The bird may spawn on blocks matching any of the following block tags:

| Block Tag |
|-----------|
| `ANIMALS_SPAWNABLE_ON` |
| `DIRT` |
| `LEAVES` |
| `LOGS` |
| `SAND` |
| `SNOW` |
| `TERRACOTTA` |
| `BASE_STONE_OVERWORLD` |