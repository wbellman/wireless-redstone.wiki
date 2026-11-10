# Range, Dimensions and Chunks

## Range

Range is **unlimited** by default: a receiver hears a transmitter on its channel anywhere in the
same dimension. A server can set a limit with `maxRange` (see [[Server Setup]]). Distance is a
straight line between the transmitter (or the player holding a remote) and the receiver.

## Dimensions

Signals never cross dimensions. The same three colors in the Overworld, the Nether and the End
are three separate channels.

## Unloaded chunks

The mod **never force-loads chunks**, so it won't keep parts of the world running on its own.

- What each transmitter is sending is **saved with the world**. A transmitter in an unloaded
  chunk keeps holding its last value, so receivers in loaded chunks still see it.
- Nothing runs inside an unloaded chunk, so a transmitter there can't see its input change.
  If its input is different when the chunk loads again, it sends the new value right away.
- A receiver in an unloaded chunk does nothing until its chunk loads; then it **catches up** to
  the channel's current value straight away.

This is the same trade-off any redstone build makes: circuits only run where chunks are loaded.

## Cleaning up after removed transmitters

If a transmitter disappears without being broken normally — `/fill`, `/setblock`, a world
editor — its saved signal could linger on the channel. The mod checks for this: whenever a saved
transmitter's chunk is loaded, it confirms there is still a transmitter on that channel there,
and forgets the signal if not.
