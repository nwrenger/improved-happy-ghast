# Improved Happy Ghast

[![modrinth](https://img.shields.io/modrinth/v/improved-happy-ghast.svg)](https://modrinth.com/datapack/improved-happy-ghast)
[![modrinth](https://img.shields.io/badge/dynamic/json?url=https://api.modrinth.com/v2/project/improved-happy-ghast&label=downloads&query=$.downloads&color=#00AF5C)](https://modrinth.com/datapack/improved-happy-ghast)
[![modrinth](https://img.shields.io/modrinth/game-versions/improved-happy-ghast.svg)](https://modrinth.com/datapack/improved-happy-ghast)

Allows players to create a **not-wandering**, **faster**, **smaller**, **silenced** Happy Ghast, get **damage alerts** and even **summon** it back in survival using items.

> Makes the Happy Ghast usable again while staying balanced and survival-friendly.

## Installation

After adding the data pack/mod to your world or server, you should be able to open the about panel, which is fully controllable with the mouse:

```mcfunction
/function improved_happy_ghast:about
```

![about_panel](showcase/about_panel.png)

## Configuration

Open the configuration panel by the following command:

```mcfunction
/function disable_dimensions:config
```

![config_panel](showcase/config_panel.png)

From here you can enable/disable various features and adjust their settings. The following things to keep in mind:

- Setting Max Distance to `-1` will disable the max distance limit
- For already modified ghasts, enabling/disabling features and modifying their settings doesn't take effect
- For the Summoning Back feature, the enabling/disabling will always directly take effect

## Usage

The above-mentioned improvements can be done by **right-clicking** and hereby **mounting** the Happy Ghast with **certain items** in the **mainhand** of the player. As a confirmation, the player will see particles and hear a subtle sound cue. To **revert** these changes, just repeat the mentioned steps again.

## Behavior Adjustments

Happy Ghasts also keep their riders underwater instead of forcing a dismount.

## Disable Wandering

**Item**: Brush

> **Right-clicking and applying**
>
> ![brush-ghast](showcase/brush-ghast.png)

> **Not following snowballs and not-wandering**
>
> ![noai](showcase/noai.png)

## Increasing Speed

**Item**: Cookie

> **Right-clicking and applying**
>
> ![cookie-ghast](showcase/cookie-ghast.png)

> **Faster, measured in-game speed at ~10b/s**
>
> ![fast](showcase/fast.png)

## Reducing Size

**Item**: Brown Mushroom

> **Right-clicking and applying**
>
> ![mushroom-ghast](showcase/mushroom-ghast.png)

> **Compared to a normal one on the right**
>
> ![smol](showcase/smol.png)

## Silencing

**Item**: Honey Bottle

> **Right-clicking and applying**
>
> ![bottle-ghast](showcase/bottle-ghast.png)

> **Now silent**
>
> ![silent](showcase/silent.png)

## Summoning Back

**Item**: Goat Horn

> **Right-clicking and applying**
>
> ![horn-ghast](showcase/horn-ghast.png)

> **Summoned to your side, even across dimensions, via a Bound Horn**
>
> ![summoned](showcase/summon.png)

## Damage Alerts

**Item**: _None_ (always active)

> **While riding**
>
> ![riding-hurt](showcase/riding-hurt.png)

> **While away as tamed owner**
>
> ![tamed-hurt](showcase/tamed-hurt.png)

## Contributing & Issues

I warmly welcome:

- Bug reports
- Feature requests
- Pull requests

Please open issues or PRs on [GitHub](https://github.com/nwrenger/improved-happy-ghast/issues).

## License

This project is licensed under the **LGPLv3 License**. See [LICENSE](https://github.com/nwrenger/improved-happy-ghast/blob/main/LICENSE) for details.
