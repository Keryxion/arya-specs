# Arya identity

Use **Arya** for the app name, launcher and setup instructions. **Hey Arya**
is the default wake phrase and the Apple store listing name. A person can
talk to an assistant with a different name.

| Surface | What to show |
| --- | --- |
| App icon and launcher | Arya |
| Conversation heading | The configured assistant name |
| Wake invitation | The active [wake phrase](client.md#the-wake-word), with its exact case, only when armed |
| Connection settings | Distinguish the server, assistant and device names |

For example, a device named Kitchen can show **Sakura** in its header and
**Say “Hey Sakura” or tap Talk** in standby. Changing the phrase leaves
the app icon and name alone.

## Mark

The Arya mark is a filled dot with a single arc to its right. Use sky blue
`#7DD3FC` on near-black `#0F1115` for the app tile. Keep the supplied spacing
and proportions. Use the full artwork where the OS applies a mask and the
rounded tile where the image supplies its own corners.

Keryxion maintains the original artwork in the private `Keryxion/branding`
repository under `arya/` (`src.svg` and `icon.svg`). Make artwork changes
there. Keep the mark recognizable at menu and favicon sizes.

The [menu indicator](animations.md#device-adaptations) can show live state
through the dot and arc. The launcher icon stays static. Use the
[voice colors](animations.md#colors) when conveying state.
