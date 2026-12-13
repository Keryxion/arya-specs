# Arya identity

Use **Arya** for the app, launcher and setup. **Hey Arya** is the Apple store
listing and default wake phrase. The header names the configured assistant.
Only invite a wake when armed, using the exact [active phrase](client.md#the-wake-word).
For example, the Kitchen device can show **Sakura** and **Say “Hey Sakura” or tap Talk**
while the launcher still says **Arya**.

## Mark

A filled dot and one arc on its right, sky blue `#7DD3FC` on near-black
`#0F1115`. Preserve the proportions down to favicon size. Edit the originals
in the private `Keryxion/branding` repo. Use `arya/src.svg` for OS masking
and `arya/icon.svg` for a pre-rounded tile.

The launcher stays static. The [menu indicator](animations.md#device-adaptations)
uses [voice colors](animations.md#colors) to show state.
