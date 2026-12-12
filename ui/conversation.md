# Conversation

Keep the active assistant, microphone state and controls in reach while
the person reads earlier messages. The middle region scrolls independently.

```text
[status] Arya                  History   More
         Standing by
---------------------------------------------
You                                      9:41
What is on my calendar?

Arya                                     9:41
The dentist at nine.
Lunch with Sam.

               Jump to latest
---------------------------------------------
[approval or ringing alert, when present]
[Mute]          [Talk]        [Write a message]
```

## Header and actions

Pin the [compact indicator](../animations.md#square-status-indicator) with
the active assistant and a short status label. Give History and the action
menu accessible names. Mute can move to the header on narrow screens.
Keep [model and reasoning selection](settings.md#model-and-reasoning) in
the menu. Keep [approvals](approvals.md) and [ringing alerts](countdowns.md)
reachable even when the reader has scrolled away from the newest turn.

| Situation | Presentation |
| --- | --- |
| Setup incomplete | **Set up Arya** opens [Settings](settings.md). |
| Connecting or reconnecting | Show progress and the destination. Keep existing text readable. |
| No messages | Invite Talk or show the active wake phrase when armed. A larger indicator can fill the empty area. |
| Wake decided | Follow [wake decision text](../animations.md#wake-decision-text), including its expiry. |
| Voice activity | Show listening, thinking or speaking with the actual microphone status alongside it. A muted reply can still be speaking. |
| Failure | Give a short explanation and a recovery action such as Retry or Settings. Keep drafts and history accessible. |

## Transcript

Show turns in reading order with a speaker label per message. Preserve
[transcript text and status](../client.md#user-and-assistant-transcripts).
Append pieces to the matching reply, preserving spaces and line breaks.
The empty closing frame adds no blank row. Label interrupted text
**Interrupted** and explain that some prepared text may never have played.

Follow incoming text while at the end. Scrolling up holds the reader's
position through incoming pieces, keyboard changes and new turns. Offer
**Jump to latest** until the reader returns to the end.

Apply [catch-up](../client.md#catching-up) before live updates. Replace a
partial reply with its replay. Keep archived conversations read-only and
visually distinct from the live one. Return to the live conversation to send.
For [New conversation](../client.md#commands), retain the old view on failure
and switch on confirmation. Keep active countdowns.

## Checks

1. Scroll up during a reply. Append two pieces, then select Jump to latest.
   The same reply appears once, with its original whitespace.
2. Reconnect mid-reply. Partial replay replaces the old text without sound.
   Only new live speech can play.
3. Turn transcripts off. A voice exchange still shows status, approvals and
   [voice controls](talk-button.md), without empty message rows.
