# Conversation

Pin the [status indicator](../animations.md#square-status-indicator), assistant
and voice state. Show actual mic status even during a reply. On narrow screens
Mute can move to the header. Keep [model choices](settings.md#model-and-reasoning)
in More. Scroll the transcript independently of alerts and controls.

```text
[status] Arya · Standing by      History   More
----------------------------------------------
You    What is on my calendar?            9:41
Arya   The dentist at nine.               9:41
       Lunch with Sam.
                Jump to latest
----------------------------------------------
[approval or ringing alert, when present]
[Mute]          [Talk]         [Write a message]
```

| Situation | Presentation |
| --- | --- |
| Setup or connection | Offer **Set up Arya**. Show the destination and progress during retries. Keep text readable. |
| Empty | Invite Talk or show the armed wake phrase. A larger indicator can fill the space. |
| Wake decision | Follow [message and expiry rules](../animations.md#wake-decision-text). |
| Failure | Explain the issue, offer Retry or Settings and keep drafts and history accessible. |
| History | Distinguish read-only archives from the live conversation. Return to live to send. |
| [New conversation](../client.md#commands) | Switch only on confirmation. Keep countdowns active. |

## Transcript

Label each speaker. Append [pieces](../client.md#user-and-assistant-transcripts)
in order, preserving whitespace. Skip empty closing rows. Mark **Interrupted**
and warn that some text may never have played.

- Scroll up mid-reply. New pieces, turns and keyboard changes must preserve position.
  **Jump to latest** resumes following at the end.
- Reconnect mid-reply. [Replay](../client.md#catching-up) replaces partial text
  once and silently, before live updates.
- Disable transcripts. Keep status, approvals and controls without empty rows.
