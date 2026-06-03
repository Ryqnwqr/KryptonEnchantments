# Krypton Enchantments

A **server-side** Fabric mod for Minecraft **1.21.11** that adds custom enchantments to dedicated servers. Players only need the vanilla client—no mod installation on the client.

## Requirements

- Java 21+
- A Fabric dedicated server with [Fabric Loader](https://fabricmc.net/use/server/) and [Fabric API](https://modrinth.com/mod/fabric-api)

## Development

```bash
./gradlew build
```

The built JAR is in `build/libs/`.

### Run a local test server

```bash
./gradlew runServer
```

## Project layout

| Path | Purpose |
|------|---------|
| `src/main/java` | Server logic, enchantments, events |
| `src/main/resources` | `fabric.mod.json`, mixins, data |

## License

This project uses the CC0 1.0 Universal license (see [LICENSE](LICENSE)).
