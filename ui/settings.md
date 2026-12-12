# Settings

Make setup and recovery accessible before connecting. Group settings by what
the user is trying to change. On a speaker, the configuration surface can
be a companion page.

| Group | What the person can see or change |
| --- | --- |
| Connection | Gateway address, sign-in state, device name and assistant name. For multiple servers, show which one is active. |
| Voice | Talk or wake mode where available, microphone permission, active wake phrase and supported volume controls. |
| Diagnostics | Optional tracing, collector destination where configurable and any local diagnostic tools. |

## Connect to Hermes

Make **Connect to Hermes** the primary setup action after the person enters
an HTTPS gateway. Use [OAuth](../client.md#sign-in-with-oauth). A person
can finish setup without copying, pasting or seeing a bearer token.
Keep manual credential entry secondary where supported. Never switch to
it automatically after a denial.

| Client | What the person does |
| --- | --- |
| Web or app with a registered browser callback | Open the Hermes authorization page, sign in and approve voice access. Return to the app through its registered callback. Use the authorization code flow with PKCE. |
| Device using the device grant | Open the returned verification address on a phone or computer. Enter the short user code and approve the device in **Voice devices**. Show the address and user code on the setup surface or speak them on a screenless device. |

Keep **Waiting for approval** cancellable. For device authorization, follow
[the polling interval and backoff](https://www.rfc-editor.org/rfc/rfc8628.html#section-3.5).
Stop polling when the attempt ends. On denial or expiration explain what
happened and offer **Try again**. If linking is unavailable, identify the
gateway and direct the operator to [dashboard and callback setup](https://github.com/Keryxion/hermes-converse/blob/main/specs/server.md#oauth-voice-credentials).

Bind each attempt to the chosen gateway. Discard stale results after cancel,
a destination change or a replacement attempt. Validate the browser callback
before exchange. Keep credentials, device codes and callback data out of
diagnostics and history. Only the short user code is for the person to enter.

After approval, show which gateway authorized voice access. If settings
require Save, make that next step explicit. Show **Connected** only after
`ready`. For rejected or revoked credentials, offer **Connect to Hermes**
again and keep local history intact. A network outage alone should retry
the connection without asking the person to sign in again.

## Connection and voice

Mask stored secrets and keep them out of error messages. Distinguish edits from the active connection. Show the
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

Complete each supported sign-in flow without entering a token. Cancel a
pending request, then deliver its result. Verify it cannot replace the
existing credential. Revoke access from the dashboard and check that the
client offers sign-in again without a reconnect loop.

Edit the server address without saving. Verify the active destination and
draft stay with the connected server. Refuse a model change and check the old
selection remains. Deny microphone access and verify a path back to Settings.
