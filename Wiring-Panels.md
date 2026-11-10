# Wiring Panels

Where a panel reads its input and where it sends its output depends on how it is mounted.

| | Floor panel | Wall or ceiling panel |
|---|---|---|
| **Transmitter reads** | The block its arrow points at | The block it is mounted on, plus any redstone dust running into the panel |
| **Receiver outputs** | Into the block its arrow points at, strongly powering it (like a repeater's output) | Like a lever: strongly powers the block it is mounted on, and weakly powers the blocks around it |

## Floor panels: follow the arrow

A floor panel has a red arrow on its plate. **The arrow end is the only side that does
anything**, for both modes:

- A **transmitter** reads the block at its arrow end.
- A **receiver** powers the block at its arrow end.

The arrow points the way you were looking when you placed the panel. So:

- To place a transmitter, **look at the source** (a redstone block, a lever's block, the end of
  a dust line) and place the panel in front of it.
- To place a receiver, **look at the target** (a lamp, a door, a piston, a dust line) and place
  the panel in front of it.

A floor panel ignores its sides and its back, and a floor receiver does not power the block
underneath it.

## Wall and ceiling panels: like a lever

- A **transmitter** reads the block it hangs on. Power that block any way you like: a redstone
  block, a lever on another face, dust pointing into it.
- A transmitter also reads **redstone dust that runs straight into the panel itself**.
- A **receiver** strongly powers the block it hangs on (so that block powers its own
  neighbors, like a lever does) and weakly powers the blocks around the panel.

## Redstone dust

Dust only connects to a panel on a side where the panel actually reads or outputs:

- a floor panel: **only at its arrow end**;
- a wall or ceiling panel: from any side.

**If dust looks connected to a panel, it is.** If dust runs past a floor panel without bending
into it, that panel isn't reading or powering that dust; turn the panel so its arrow points at
the dust.

## Comparators and analog signals

Signals keep their strength (0–15). A transmitter fed by dust at strength 9 sends 9, and its
receivers output 9. Comparators read a receiver's output like any other redstone component.

## Timing and loops

- Every change takes **2 game ticks** (one repeater tick) from the transmitter's input to the
  receivers' output, at any distance.
- Feedback loops are safe. A receiver wired straight back into a transmitter on its own channel
  **latches**: once triggered it stays on until the loop is broken, for example by removing the
  transmitter or one of its dyes.
