# Settings

Keep setup and recovery available offline, including on companion pages.
Distinguish unsaved edits from the active gateway and sign-in state.

## Connect to Hermes

Once the user enters an HTTPS gateway, make **Connect to Hermes** the primary
action. [OAuth](../client.md#sign-in-with-oauth) needs no token copying.
Keep manual entry secondary. Never switch to it automatically after denial.

| Flow | User steps |
| --- | --- |
| Web or Android with registered callback | Sign in to Hermes, approve voice access and return via the registered callback. Use PKCE. |
| Device grant | Show or speak the verification address and short user code. Enter it on a phone or computer and approve in **Voice devices**. |

Bind the attempt to the gateway and verify callbacks before exchange.
Mask secrets. Keep credentials, device codes and callback data out of logs,
errors and history.

| State | Response |
| --- | --- |
| Waiting for approval | Offer Cancel. Respect [polling backoff](https://www.rfc-editor.org/rfc/rfc8628.html#section-3.5). Stop polling when the attempt ends. |
| Cancelled, replaced or gateway changed | Discard late results. Verify existing credentials survive. |
| Denied or expired | Explain why and offer **Try again**. For missing configuration, identify the gateway and link to [setup](https://github.com/Keryxion/hermes-converse/blob/main/specs/server.md#oauth-voice-credentials). |
| Approved | Name the gateway and prompt to Save if needed. Show **Connected** only after `ready`. |
| Rejected or revoked credential | Offer sign-in again without looping or losing history. Retry network outages without another sign-in. |

## Connection and voice

Show [confirmed assistant and device names](../client.md#2-the-start-frame-send-first).
Warn that renaming can change the conversation. Offer supported voice modes
and volume controls. Explain how to restore mic permission. Keep showing the
[working wake phrase](../client.md#the-wake-word) during downloads or failures.
Group local diagnostics with the collector and [opt-in tracing](../client_tracing.md#export).

## Model and reasoning

Follow [the catalog](../client.md#11-changing-the-chat-model-on-an-attached-voice-connection).
Offer only advertised choices with the required warning for unconfirmed levels.
Verify pending or refused changes preserve the confirmed selection and an
empty catalog leaves voice usable.
