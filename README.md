# MetaStats

**Professional Item Statistics Tracking System for Minecraft**

Track every action, achievement, and legend in your Minecraft server.

## Features

- **Item Statistics** - Track tools, weapons, armor, and elytra usage
- **Legendary System** - Items evolve through rarity levels with particle effects
- **Multi-Language** - 6 languages supported (EN, PT_BR, ES, IT, RU, ZH)
- **Auto-Save** - Periodic automatic data saving
- **Notifications** - Players notified on rarity upgrades
- **NBT Storage** - No external database needed

## Statistics Tracked

### ⛏️ Tools
- Blocks Mined
- Crafter Name
- Creation Date

### ⚔️ Weapons
- Damage Dealt
- Kills
- Critical Hits
- Smith Name
- Forging Date

### 🛡️ Armor
- Damage Absorbed
- Hits Taken
- Armorer Name
- Crafting Date

### 🦅 Elytra
- Flight Time
- Distance Flown
- Crafter Name
- Creation Date

## Rarity System

Items upgrade automatically based on usage:

- **Common** → Start
- **Uncommon** → 50 uses
- **Rare** → 200 uses
- **Epic** → 500 uses
- **Legendary** → 1000 uses (with particle effects!)

## Installation

1. Download `MetaStats.jar`
2. Place in `plugins/` folder
3. Restart server
4. Configure in `plugins/MetaStats/config.yml`

## Commands

- `/metastats reload` - Reload configuration (Permission: `metastats.admin`)

## Compatibility

- **Minecraft:** 1.17 - 1.21
- **Server:** Spigot, Paper, Purpur
- **Java:** 8+

## Configuration

```yaml
auto-save-interval: 300
notifications:
  enabled: true
  sound: ENTITY_PLAYER_LEVELUP
language: en
```

## License

Provided as-is for Minecraft servers.

---

Made with ❤️ for the Minecraft community
