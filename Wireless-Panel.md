# Wireless Panel

A thin, flat panel that attaches to a floor, wall or ceiling, like a lever. It has no collision,
breaks instantly, and drops itself and any dyes in it when broken. Pistons pop it off.

## Modes

| Mode | Antenna | What it does |
|---|---|---|
| **Transmitter** | Red bulb | Reads a redstone signal and sends it on the panel's channel |
| **Receiver** | Small dish | Outputs the strongest signal on the panel's channel |

New panels start as transmitters. Right-click with an empty hand to switch; it clicks like a
comparator. Switching keeps the panel's channel and its working side.

## Controls

| Action | Effect |
|---|---|
| Right-click, empty hand | Toggle transmitter / receiver |
| Right-click with a dye | Put the dye in the next empty channel slot (the dye is used up) |
| Sneak-right-click, empty hand | Take the last dye back out |
| Right-click with a [[Wireless Remote]] | Copy the panel's channel to the remote |
| Break it | Drops the panel and its dyes |

## Reading the panel

![Wall-mounted receiver and transmitter](https://raw.githubusercontent.com/wbellman/wireless-redstone/main/docs/images/wall-panels.png)

- **Pips** (three colored squares): the channel's dyes, left to right for someone facing the
  panel. Dark grey means an empty slot. See [[Channels]].
- **Green light:** on while the panel's channel carries a signal above 0. This works on
  transmitters too, so you can check that a channel is live from either end.
- **Gauge** (five red LEDs): the signal strength. Each LED steps through dim, medium and bright,
  so the five LEDs show all 15 steps. A transmitter shows what it is sending; a receiver shows
  what it is outputting. Lit LEDs glow faintly in the dark.
- **Red arrow:** a floor panel's working side. See [[Wiring Panels]].

Press F3 and look at a panel to see its exact state: `mode`, `power` (0–15), `lit`, and how it
is mounted (`face`, `facing`).
