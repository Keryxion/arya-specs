# Countdowns

Show pending and ringing countdowns alongside the current voice state.
The [countdown contract](../client.md#10-countdowns) defines the clock,
sounds, reporting, offline behavior and deadlines.

| State | On screen | Action |
| --- | --- | --- |
| Counting | Remaining time and label when supplied | Update in place when the deadline changes. |
| Ringing | Persistent alert with each label and elapsed ringing time | Offer **Stop alarm** for one or **Stop all alarms** for several. |
| Snoozed | Return that item to counting | Remove it from the ringing list. |
| Ended | Remove the item | Dismiss the alert when the last ringing item ends. |

Use tabular digits. Announce the start of ringing once. Make the dismissal
target easy to find even while reading earlier messages. Dismissing locally
ends **all ringing countdowns** and leaves future ones intact. On a speaker
use the available button or tap. Keep microphone mute visible and unchanged.

## Check

Set two overlapping countdowns and a later third. Disconnect before the first
deadline. Verify both due items ring with [one sound](../client.md#several-at-once).
Dismiss locally and reconnect. Neither rings again when replayed. The third
keeps counting. Repeat with a server cancellation of just the first item and
verify the second continues ringing.
