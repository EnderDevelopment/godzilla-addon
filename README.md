# Ken Titans — Minecraft Bedrock Add-on

Ken Titans is a Minecraft Bedrock Edition add-on inspired by Ben 10 titans that adds Godzilla, a giant titan monster boss to your worlds. This Minecraft Bedrock add-on includes a behavior pack and a resource pack that together implement the kentitans:godzilla entity with 500 HP, powerful melee and ranged attacks, an atomic breath projectile, custom animations, custom sounds and natural spawning in jungle biomes, giving your survival or creative worlds a true titan-scale challenge.

## Install

1. Build or download the add-on as a `.mcaddon` file (the file contains both `Ken_Titans_BP` and `Ken_Titans_RP`).
2. Open the `.mcaddon` file on any device running Minecraft Bedrock Edition. Minecraft imports both packs automatically.
3. Create or edit a world and activate both the Ken Titans behavior pack and the Ken Titans resource pack.
4. Enable spawning in the world settings, or summon the titan manually with the command below.

## Use

- **Spawn egg:** after activating the packs, a green Godzilla spawn egg appears in the creative inventory; use it to place Godzilla anywhere.
- **Command:** run `/summon kentitans:godzilla` to summon the titan instantly.
- **Natural spawning:** Godzilla spawns rarely (weight 4) on the surface of jungle biomes at light level 7 or below, including during rain or thunder, in groups of one.
- **Combat:** Godzilla targets players within 48 blocks, deals 18 melee damage, and fires bursts of 3 atomic breath projectiles (12 damage each) up to 24 blocks away. It is immune to fire and knockback and has 500 health.
- **Loot:** defeating Godzilla drops 2 to 6 bones.
- **Tuning:** adjust spawn rarity, biome or light conditions in `Ken_Titans_BP/spawn_rules/godzilla.json`; adjust health, damage and attack behavior in `Ken_Titans_BP/entities/godzilla.json`.

<<<LISTING>>KEN TITANS - Minecraft Bedrock Add-on (Godzilla Titan)

WHAT IT DOES
Ken Titans adds Godzilla, a giant titan boss inspired by Ben 10 titans, to Minecraft Bedrock Edition. The titan patrols jungle biomes, hunts players on sight and fights with melee attacks and a ranged atomic breath projectile. It comes with a custom model, walk and attack animations, roar/hurt/death/step sounds and a green spawn egg for creative mode.

MAIN FEATURES
- Godzilla titan entity (kentitans:godzilla) with 500 health and 18 melee attack damage.
- Ranged atomic breath attack (kentitans:atomic_breath): bursts of 3 projectiles, 12 impact damage each, range up to 24 blocks, with explosion particle and hit sound.
- Giant scale (4x) with a large collision box (2.4 x 4.8 blocks), full knockback resistance and fire immunity.
- Targets players within 48 blocks and retaliates when hurt.
- Custom blocky model with body, head, tail and four legs, plus animated walking (legs, arms, tail sway) and attack animations.
- Custom sound definitions for ambient roars, hurt, death and heavy steps.
- Natural spawning: rare on the surface of jungle biomes at low light (including during rain/thunder), one titan per spawn, drop bones (2-6) when killed.
- Spawn egg in creative inventory (dark green base, teal overlay).
- No experimental toggles required.

WHAT YOU RECEIVE
- Ken_Titans_BP: behavior pack with the Godzilla entity definition, atomic breath projectile entity, spawn rules and loot table.
- Ken_Titans_RP: resource pack with the client entity definitions, geometry models, animations and sound definitions.
- One .mcaddon package containing both packs, ready to import.

HOW TO INSTALL
1. Open the .mcaddon file on any device with Minecraft Bedrock Edition; Minecraft imports both packs automatically.
2. Create or edit a world and enable both the Ken Titans behavior pack and the Ken Titans resource pack.
3. Make sure mob spawning is enabled if you want natural spawns.

HOW TO USE
- Creative mode: use the Godzilla spawn egg from the creative inventory.
- Commands: /summon kentitans:godzilla to summon the titan anywhere.
- Fight it or watch it roam: it attacks players within 48 blocks, breathes atomic fire in bursts and drops bones when defeated.
- Advanced users can edit spawn rules (biome, light, rarity) and entity stats (health, damage, attack behavior) in the behavior pack JSON files.

REQUIREMENTS
- Minecraft Bedrock Edition, minimum engine version 1.26.40.
- Works on any Bedrock platform that supports add-ons (Windows, mobile, consoles where pack importing is available).
- No experimental game modes or extra resources required.

Note: entity textures are referenced by the resource pack; make sure the provided texture files are included in the package when installing.

---

More Minecraft Bedrock add-on projects by EnderDevelopment: https://github.com/EnderDevelopment

Project page: https://dash.enderdevelopment.com/community/f546236c-c391-440d-a61f-05c46289a75f?utm_source=github&utm_medium=readme&utm_campaign=auto_publish&utm_content=f546236c-c391-440d-a61f-05c46289a75f
