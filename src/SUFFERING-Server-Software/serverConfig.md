# Server configuration

The server is configured through `config.yaml` in the server directory.

The file is created automatically the first time the server starts. Restart
the server after changing a configuration value.

> [!IMPORTANT]
> The SUFFERING Server uses UDP. Forward the configured UDP port on your
> router or firewall.

```yaml
# SUFFERING server configuration
# If you don't know what a config does it is probably not for you to touch, buddy.
# Please restart the server after editing this file.

# UDP port the server listens on (forward UDP, not TCP)
port: 25666

# Simulation ticks per second
tick_rate: 20

# Maximum number of connected players
max_players: 20

# Message of the day
motd: "SUFFERING Server"

# Enable Lua mods, loaded from the mods/ folder. Disabled by default.
# Mods run in a sandbox, but only install mods from sources you trust.
enable_mods: true
```

## Options

| Option | Description | Default | Valid range |
| --- | --- | --- | --- |
| `port` | UDP port used by the server | `25666` | `1–65535` |
| `tick_rate` | Simulation updates per second | `20` | `1–1000` |
| `max_players` | Maximum number of connected players | `20` | `1` or greater |
| `motd` | Message of the day | `SUFFERING Server` | Any text |
| `mods_enabled` | Modloader enabled or disabled | `false` | `true` or `false` |

> [!WARNING]
> The server exits with an invalid configuration error if `port`, `tick_rate`,
> or `max_players` is outside its valid range.
