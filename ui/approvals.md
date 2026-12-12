# Approval request

An approval asks for one decision. Show a dedicated panel above the conversation
controls. A spoken question can be answered by voice. A device without a screen
follows the same [approval lifecycle](../client.md#approvals).

## Presentation

Show the supplied summary and the command as inert, selectable text. Wrap
long commands or allow scrolling to inspect the whole value. Keep choices
reachable at large type and with the keyboard open. Use the
[choice labels](../client.md#approvals) in the order offered. Omit unknown
choices. Never add a broader permission or select an answer by default.

| Event | Visible result |
| --- | --- |
| Request arrives | Show one panel for the approval ID. Announce its summary once. |
| User chooses | Send one response for that ID and disable the choices while waiting. |
| Resolution by voice or button, cancellation or expiry | Close the matching panel and restore focus to a relevant control. |
| Disconnect | Retire stale controls. Only a fresh server request can make the panel actionable again. |

If muted, let the person choose on screen without unmuting. Keep voice
status visible while the question plays. The server supplies the approval
[tone](../tones.md).

## Check

Offer only `once` and `deny`. Verify **Allow once** and **Deny** are the
only choices. Double-tap Allow once, disconnect and reconnect. Verify one
response in total. Resolve a reissued request by voice and check that no
stale button can send another answer.
