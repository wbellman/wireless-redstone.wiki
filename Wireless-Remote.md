# Wireless Remote

A handheld transmitter that sends a short pulse.

## Crafting

```
.  P  .      P = Wireless Panel
.  S  .      S = Stick
```

## Using it

1. **Set its channel:** right-click a panel that has a channel. The remote copies it and shows
   "Remote set to …". (A panel with fewer than three dyes has no channel to copy.)
2. **Send a pulse:** right-click anywhere that isn't a panel. Every receiver on the channel
   outputs **strength 15 for one second** (20 game ticks).
3. After each press there is a **one-second cooldown**.

The tooltip shows the remote's channel, or how to set one if it has none. A remote without a
channel tells you to right-click a panel when you try to use it.

## Details

- The pulse comes from **your position**, in **your current dimension**. If the server sets a
  `maxRange`, receivers further than that from you don't respond. See [[Server Setup]].
- Remotes stack to 1.
- Pulses are not saved with the world; they only last their one second.
- Like a transmitter, a pulse adds to the channel: receivers output the strongest of the pulse
  and any transmitters on that channel.
