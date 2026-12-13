# Message composer

[Typed messages](../client.md#typed-messages) share the voice conversation
and preserve microphone state. Tell users **Replies still play aloud**.

On phones, pair large [Talk](talk-button.md) with **Write a message**.
Focus the editor on open. Grow from one to four lines, then scroll. Keep compact
Talk and Send above the keyboard. Hiding the keyboard or tapping or scrolling
the transcript collapses the editor. Restore the draft on reopening.

Desktop can keep the editor open. Enter sends, Shift+Enter adds a line, and
Enter during input composition only confirms the candidate. Always offer
**Send** separately from **Interrupt reply**.

| Condition | Behavior |
| --- | --- |
| Blank, including whitespace | Hide or disable Send. |
| History or preview | Preserve the live draft. Block sending. |
| Offline or failed handoff | Keep the draft and explain how to recover. |
| Ready, even during playback | Send trimmed text once. Preserve internal whitespace. Block duplicate presses while pending. |
| Socket accepts | Clear only the unchanged draft for that destination. Await the normal transcript when enabled. Local acceptance cannot confirm server receipt. |
| Delivery uncertain | Keep the draft and warn that retrying could send a duplicate. |

Keep drafts separate by destination. Never auto-send on reconnect or switching conversations.

## Checks

Run each [case](composer.json) independently. Check the mic before any reply.
Count local socket writes. Null means no handoff. Refuse `failed` before writing.
For `unknown`, lose the result after one write and count across reconnect.
For `confirmCandidate`, press Enter with the draft still in composition.
Also check that a late result preserves edits and other servers' drafts.
