# Server Setup

## Who needs the mod

**Both the server and every player.** The Wireless Panel and Wireless Remote are new blocks and
items with their own models, so Fabric won't let a player without the mod join a server that has
it. The same jar works on both sides.

| | Server | Each player |
|---|---|---|
| Fabric Loader | ✔ | ✔ |
| Fabric API | ✔ | ✔ |
| Wireless Redstone | ✔ | ✔ (same version as the server) |

## Configuration

The server creates `config/wireless_redstone.json` with the defaults the first time it starts:

```json
{
  "maxRange": 0
}
```

| Key | Default | Meaning |
|---|---|---|
| `maxRange` | `0` | Maximum distance in blocks between a transmitter (or a player using a remote) and a receiver. `0` means unlimited. |

- The file is read when the server starts; restart the server after changing it.
- Negative values are treated as `0`.
- Players don't need a config file. In single player, the file is in your game folder's
  `config` folder.

## Things to know

- Channels are public: players can listen in on, or send on, any channel whose colors they know.
  See [[Channels]].
- The mod never force-loads chunks. See [[Range, Dimensions and Chunks]].
- Channel state is saved per world and per dimension.
