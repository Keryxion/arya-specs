# Settings

Make setup and recovery accessible before connecting. Group settings by what
the user is trying to change. On a speaker, the configuration surface can
be a companion page.

| Group | What the person can see or change |
| --- | --- |
| Connection | Gateway address, sign-in state, device name and assistant name. For multiple servers, show which one is active. |
| Voice | Talk or wake mode where available, microphone permission, active wake phrase and supported volume controls. |
| Diagnostics | Optional tracing, collector destination where configurable and any local diagnostic tools. |

## Connection and voice

Validate the destination before sign-in. Follow [authentication](../client.md#sign-in-with-oauth)
for the available sign-in method. Mask stored secrets and keep them out of
error messages. Distinguish edits from the active connection. Show the
[confirmed names](../client.md#2-the-start-frame-send-first) once ready.
Explain that changing the assistant or device name can change the conversation.

If microphone access is denied, explain how to restore permission. Keep
settings available. Show the [active phrase](../client.md#the-wake-word)
while a replacement downloads. If the switch fails, show which phrase still
works. Keep [tracing](../client_tracing.md#export) off unless enabled.

## Model and reasoning

Expose these choices from the conversation menu when offered. Follow the
[model contract](../client.md#11-changing-the-chat-model-on-an-attached-voice-connection).
Show the confirmed selection while a change is pending. Reflect a refusal
without silently selecting the requested value. Show only available options,
including the prescribed warning for unconfirmed reasoning levels.
An empty catalog leaves voice usable.

## Checks

Edit the server address without saving. Verify the active destination and
draft stay with the connected server. Refuse a model change and check the old
selection remains. Deny microphone access and verify a path back to Settings.
