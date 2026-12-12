# Arya UI

Start with the surfaces the device provides. A speaker can have a ring,
a settings page on another device and no conversation screen.

| Surface | Shared behavior |
| --- | --- |
| Every voice device | [State, mute and fault priority](../animations.md), [tones](../tones.md), [approval lifecycle](approvals.md), [countdown alerts](countdowns.md) |
| Buttons or touch controls | [Talk and mute](talk-button.md) for the actions available |
| Compact display | [Status indicator](../animations.md#square-status-indicator), wake decision text, mute and alert information |
| Conversation screen | [Conversation](conversation.md), [composer](composer.md) where text input is available, [approval choices](approvals.md) and [countdown list](countdowns.md) |
| Configuration surface | [Settings](settings.md), including setup hosted on a companion device |

Use the [design tokens](../DESIGN.md) and [naming rules](../branding.md).
Adapt navigation, input gestures, safe areas and presentation to each platform.
The [client contract](../client.md) defines wire behavior. A view reflects
the current session and sends explicit user actions. Opening, updating or
closing a view alone never sends a message or grants permission.

## Accessibility checks

- Navigate by keyboard or assistive controls. Every icon has an action name,
  the current state is readable without color, and focus is visible.
- At large type and narrow width, reach every choice, the primary action and
  dismissal controls with the keyboard open. Reflow or scroll when needed.
- With Reduce Motion on, verify that mute and faults remain obvious and real
  level readings still work. Announce meaningful state changes once. Keep
  meter samples, repeated liveness and ticking seconds out of live announcements.
- Localize visible labels and accessible names together. Preserve names,
  wake phrases, user text and server-provided messages.
