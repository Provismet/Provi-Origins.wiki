This page contains guidance on how the tags from Provi's Origins are intended to be populated. This may help with creating modpacks, for example.

# [Items](https://github.com/Provismet/Provi-Origins/tree/1.20/src/main/resources/data/proviorigins/tags/items)
## [Common](https://github.com/Provismet/Provi-Origins/tree/1.20/src/main/resources/data/proviorigins/tags/items/common)
- `proviorigins:common/hydration`
  - Used for items that should hydrate the player when drunk, such as water bottles and potions.
## [Alraune](https://github.com/Provismet/Provi-Origins/tree/1.20/src/main/resources/data/proviorigins/tags/items/alraune)
### Summoning
- `proviorigins:alraune/summon_aoe`
- `proviorigins:alraune/summon_pull`
- `proviorigins:alraune/summon_push`
- `proviorigins:alraune/summon_projectile`

These tags should only contain flowers and flower-like items. The projectile tag in specific is intended to contain rarer flowers.

### Super Fertiliser
- `proviorigins:alraune/super_fertiliser`
  - Used to extend the lifespan of Alraune minions, should be renewable end-game items.

## [Kraken of Decay](https://github.com/Provismet/Provi-Origins/tree/1.20/src/main/resources/data/proviorigins/tags/items/decaykraken)
### Soul Consume
- `proviorigins:decaykraken/weak_consume`
- `proviorigins:decaykraken/medium_consume`
- `proviorigins:decaykraken/max_consume`

These tags should contain items which hold souls, or can be reasonably assumed to do something along those themes. Each tag listed is for progressively rarer items.

## Soul Carry
- `proviorigins:decaykraken/soul_carry`
  - Soul lanterns should be placed here.

## [Faerie Moth](https://github.com/Provismet/Provi-Origins/tree/1.20/src/main/resources/data/proviorigins/tags/items/faemoth)
- `proviorigins:faemoth/light_sources`
  - Torches and lanterns should be placed here.
    - Already includes the `proviorigins:decaykraken/soul_carry` tag.

## [Lily of the Void](https://github.com/Provismet/Provi-Origins/tree/1.20/src/main/resources/data/proviorigins/tags/items/voidlily)
- `proviorigins:voidlily/grants_armour`
- `proviorigins:voidlily/grants_blindness`
- `proviorigins:voidlily/grants_corruption`
- `proviorigins:voidlily/grants_fire_resistance`
- `proviorigins:voidlily/grants_glow`
- `proviorigins:voidlily/grants_jump_boost`
- `proviorigins:voidlily/grants_night_vision`
- `proviorigins:voidlily/grants_regeneration`
- `proviorigins:voidlily/grants_saturation`
- `proviorigins:voidlily/grants_speed`
- `proviorigins:voidlily/grants_teleport`
- `proviorigins:voidlily/grants_thorns`
- `proviorigins:voidlily/grants_water_breathing`
- `proviorigins:voidlily/grants_weakness`
- `proviorigins:voidlily/grants_wither`

Any plant (not fungus, mushrooms are not plants) can be placed in these tags. By default, if the plant has a suspicious stew recipe then that effect should be used; otherwise, it depends on context and other properties of the plant in question.

Note: if the plant is supposed to poison or is otherwise void/End/lily-related, then `proviorigins:voidlily/grants_corruption` should be used.