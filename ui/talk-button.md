# Talk and microphone controls

Keep the primary control in a stable location, including with the
[editor](composer.md) open. Choose its label from the microphone action
available now. A thinking or speaking indicator alone cannot tell you
whether audio is streaming.

| Situation | Control | Result |
| --- | --- | --- |
| Setup missing | Set up Arya | Open [Settings](settings.md). |
| Connecting | Talk unavailable | Keep the target in place until ready. |
| Ready in standby | Talk | Tap to open hands-free listening. |
| Recognized hold | Release to send | Use [push to talk](../client.md#push-to-talk) and commit once on release. |
| Listening hands-free | Stop listening | Commit captured speech and return to standby. Allow the reply to finish. |
| Muted | Unmute | Return to standby when permitted. Talk cannot override mute. |

Make a tap available to keyboard and assistive users. A recognized hold
consumes its release. Ignore key repeat and finish the gesture once even
if the pointer leaves the button or focus is lost. Mute takes effect
immediately, including during a hold.

## Separate actions

- **Send now** commits the current utterance during hands-free capture.
- **Interrupt reply** cancels the active work or playback. Follow the
  [turn-ending table](../client.md#handling-turn_donenext_action).
- **Mute** stops microphone capture and wake detection. Show a persistent
  microphone-off indication. Replies can still play. Reflect the
  [actual device state](../client.md#12-mute-and-volume) after a remote
  change or a blocked unmute.

## Checks

Hold Talk, drag outside and release. Verify one commit and no extra tap.
During a reply with an open activation, select Stop listening and verify
the audio finishes. Repeat with Interrupt reply and verify the queued audio
is discarded. Mute during playback and verify that the meter follows only
the reply, then goes still.
