# Message composer

Text and speech share one conversation. Explain that **replies still play
aloud**. Sending text leaves mute, standby or an open voice activation as
it was. Follow [typed messages](../client.md#typed-messages) for queuing,
transcripts and playback.

## Layout and input

On a phone, show a large [Talk](talk-button.md) control and a smaller
**Write a message** action. Opening it focuses a one-line editor that grows to
four lines, then scrolls. Keep compact Talk and Send above the keyboard.
Hiding the keyboard or tapping or scrolling the transcript collapses the
editor and retains the draft. Opening it again restores the text.

A desktop window can keep the editor open. Enter sends and Shift+Enter
inserts a newline. Enter used to confirm an input method candidate only
confirms the candidate. Provide an explicit **Send** action on every layout.
Keep **Interrupt reply** separate.

## Submission

| Condition | Action and feedback |
| --- | --- |
| Empty or whitespace only | Disable or hide Send. |
| History or preview | No live submission. Preserve the live draft. |
| Connection unavailable | Keep the draft and explain how to reconnect. |
| Ready, including during a reply | Submit trimmed text once to the active conversation. Keep internal whitespace. |
| Waiting for local handoff | Prevent duplicate submission of this draft. |
| Socket accepted the frame locally | Clear only the submitted draft if unchanged. Wait for the normal transcript when enabled. |
| Handoff failed | Keep the draft and show the failure. |
| Delivery uncertain | Keep the draft and explain that retrying may duplicate the message. |

Never claim server receipt on a local handoff. Never send automatically on
reconnect. Keep drafts separate by destination. If a server changes while
sending, an old result cannot clear the new server's draft. Opening a
different conversation must never submit the previous draft.

## Checks

[Composer cases](composer.json) give the initial state, action, local result
and expected frames and draft. Run each independently against a
client with a test socket. The `microphone` expectation is the state immediately
after the action, before any server reply. A null result means no handoff.
Count frames at the local socket boundary. Simulate `failed` by refusing
the handoff before writing, and `unknown` by losing the local result after
one write. In the latter case reconnect and count frames across both sockets.
For `confirmCandidate`, use the candidate text as the draft and press Enter
while composition is active.

Also verify that a second press during handoff sends nothing extra, and that
typing more while the first result is pending preserves the new text.
