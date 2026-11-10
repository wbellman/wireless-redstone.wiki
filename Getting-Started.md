# Getting Started

## Install

1. Install [Fabric Loader](https://fabricmc.net/use/) for Minecraft 26.3.
2. Put [Fabric API](https://modrinth.com/mod/fabric-api) and the Wireless Redstone jar in your
   `mods` folder.
3. Playing on a server? The server needs both mods too, and so does every player. See
   [[Server Setup]].

## Craft two Wireless Panels

```
.  T  .      T = Redstone Torch
.  Q  .      Q = Nether Quartz
I  I  I      I = Iron Ingot
```

## Send your first signal

1. **Place a transmitter.** Look at a redstone block (or any power source) and place a panel on
   the floor in front of it. The panel's red arrow points at what you were looking at, and a
   floor transmitter reads the block its arrow points to.
2. **Place a receiver.** Somewhere else, look at a Redstone Lamp and place the second panel in
   front of it. Right-click the panel with an empty hand to make it a receiver; its antenna
   changes from a red bulb to a dish.
3. **Give both the same channel.** Right-click each panel with three dyes: for example red,
   then lime, then blue. The colors and the order must match.
4. **Watch it work.** Both panels' green lights turn on, both gauges fill, and the lamp lights.
   The receiver follows the transmitter 2 game ticks later.

Wall and ceiling panels work like levers instead; see [[Wiring Panels]].

## Next steps

- Hang panels on walls and ceilings: [[Wiring Panels]]
- Make a remote control: [[Wireless Remote]]
- Something not lighting up? [[Troubleshooting]]
