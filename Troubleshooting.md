# Troubleshooting

Start by pressing **F3** and looking at each panel: the right side of the screen shows its
`mode`, `power` and `lit` values, which usually point straight at the problem.

## The transmitter's gauge stays empty

- **Floor transmitter:** it only reads the block **its arrow points at**. If your source is
  behind it or beside it, break the panel and place it again while looking at the source.
  See [[Wiring Panels]].
- **Wall or ceiling transmitter:** it reads the block it hangs on, and dust running into the
  panel. Make sure that block is actually powered (dust has to point into a block to power it).

## The redstone dust doesn't connect to the panel

Dust only connects where a panel reads or outputs: the **arrow end** of a floor panel, or any
side of a wall or ceiling panel. Turn the floor panel so its arrow points at the dust.

## Both panels light up green, but the receiver's output does nothing

The channel is working; the output is going somewhere other than you expect.

- **Floor receiver:** it only powers the block **its arrow points at** — not the block under
  it, and not its sides or back.
- **Wall or ceiling receiver:** it powers the block it hangs on, and the blocks around it.
- **Copper Bulbs toggle.** A Copper Bulb changes state each time it is powered, rather than
  staying lit while powered. Use a Redstone Lamp if you want "on while the signal is on".

## Neither green light comes on

- Both panels need **all three** dyes, in the **same order**. Compare the pips.
- Check that one panel is a transmitter (red bulb) and the other a receiver (dish).
- They must be in the **same dimension**.
- On a server with `maxRange`, they must be close enough. See [[Server Setup]].

## The receiver is stuck on

- Is another transmitter on the same channel still powered, perhaps one you've forgotten or
  someone else's? A channel carries its strongest signal. See [[Channels]].
- Is the receiver feeding a transmitter on its own channel? That loop latches on by design;
  break the loop to turn it off. See [[Wiring Panels]].

## The remote does nothing

- It needs a channel first: right-click a panel with it. The tooltip shows its channel.
- After each press there's a one-second cooldown.
- See [[Wireless Remote]].

## Still stuck?

[Open an issue](https://github.com/wbellman/wireless-redstone/issues) with your versions, a
screenshot (with F3 open on the panel if you can) and what you expected to happen.
