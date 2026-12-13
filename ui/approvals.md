# Approval request

Follow the [approval lifecycle](../client.md#approvals) on every device.
Keep voice status visible during the question. The server supplies the [tone](../tones.md).

| Event | Screen behavior |
| --- | --- |
| Request | Show one panel per ID above the controls. Announce the summary once. Wrap or scroll the inert, selectable summary and command. |
| Choices | Use the offered order and known labels only. Select nothing by default. Allow taps while muted. |
| Selection | Send one response for that ID and disable its choices while waiting. |
| Resolution, cancellation or expiry | Remove that panel and restore focus. |
| Disconnect | Disable stale actions until the server reissues the request. |

Offer only **Allow once** and **Deny**. Double-tap Allow once and reconnect.
Verify one response total. Answer a reissued request by voice and check that
no stale button can respond.
