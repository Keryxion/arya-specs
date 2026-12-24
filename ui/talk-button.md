# Talk and microphone controls

Keep Talk in place when the [editor](composer.md) opens. Label controls by
the available action. A reply can play with the microphone on or off.

| Situation | Control | Result |
| --- | --- | --- |
| Setup missing | Set up Arya | Open [Settings](settings.md). |
| Connecting | Talk unavailable | Enable when ready. |
| Standby | Talk | Tap for hands-free listening. Support keyboard and assistive activation. |
| Holding | Release to send | [Commit once](../client.md#push-to-talk), even on focus loss or release outside. Ignore key repeat and suppress the tap. |
| Hands-free | Send now | Commit the current utterance. |
| Open activation | Stop listening | Commit speech and return to standby. Let the reply finish. |
| Active work or playback | Interrupt reply | [Cancel](../client.md#handling-turn_donenext_action) and discard queued audio. |
| Microphone enabled | Mute | Stop capture and wake detection immediately, even during a hold. Replies continue. |
| Muted | Unmute | Return to standby if permitted. Talk may work [while muted](../client.md#handling-turn_donenext_action) but never unmutes. |

Show [actual mute](../client.md#12-mute-and-volume) persistently, including after
remote changes or a blocked unmute. Mute mid-reply and verify the meter follows
only playback, then goes still.
