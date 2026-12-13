# Arya UI

Use the [design tokens](../DESIGN.md) and [naming rules](../branding.md).
Opening, updating or closing a view alone never sends a message or grants permission.

| Surface | Shared behavior |
| --- | --- |
| All devices | [State, mute and faults](../animations.md), [tones](../tones.md), [approvals](approvals.md) and [countdowns](countdowns.md) |
| Physical or touch controls | [Talk and mute](talk-button.md) where supported |
| Compact display | [Status indicator](../animations.md#square-status-indicator), wake decisions and alerts |
| Conversation screen | [Conversation](conversation.md) and [composer](composer.md) where text input is available |
| Setup or companion page | [Settings](settings.md) |

## Accessibility checks

- Test keyboard and assistive navigation, visible focus and status without color.
- At large type and narrow width, reflow or scroll so every action stays reachable above the keyboard.
- With Reduce Motion, keep real levels, mute and faults visible. Announce state changes once. Skip meter samples, liveness updates and ticking seconds.
- Localize labels and accessible action names together. Preserve names, wake phrases, user text and server messages.
