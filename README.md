# DSStalker

A [Satchel](https://www.curseforge.com/minecraft/mc-mods/satchel) mod for Minecraft 1.20.1 on Forge.

## Requires

Satchel 0.3.x. The jar ships in the
[Frontier Mode releases](https://github.com/amkeyte/FrontierMode/releases).

## Building

```
cd forge-1.20.1
./gradlew build
```

The first build downloads Satchel from that release page into `forge-1.20.1/depmods/`.
The jar lands in `forge-1.20.1/build/libs/`.

## Layout

| Folder | Holds |
| --- | --- |
| `shared/` | code and resources common to every line |
| `forge-1.20.1/` | the Forge 1.20.1 Gradle project |

## License

MIT, see [LICENSE](LICENSE).
