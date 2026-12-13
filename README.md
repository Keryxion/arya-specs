# Arya specifications

Shared behavior for voice clients, from phones and desktop apps to speakers.

| Implementing | Start here |
| --- | --- |
| Voice and audio | [Client protocol](client.md) · [Device audio](audio.md) · [Tracing](client_tracing.md) |
| Sign-in | [Connect to Hermes](ui/settings.md#connect-to-hermes) · [OAuth grants](client.md#sign-in-with-oauth) |
| Device feedback | [Animations](animations.md) · [Tones](tones.md) |
| App identity | [Branding](branding.md) · [Design tokens](DESIGN.md) |
| Screens and controls | [UI guide](ui/README.md) · [Conversation](ui/conversation.md) · [Settings](ui/settings.md) |

## Where a change belongs

Define shared behavior here. For example, [typed messages](client.md#typed-messages)
describe the wire format and the [composer](ui/composer.md) covers drafts.
Link the spec PR from each implementation and record the revision tested.

[Hermes Converse](https://github.com/Keryxion/hermes-converse/tree/main/specs)
owns server internals, server tracing, recording and the admin socket.
[arya-test](https://github.com/Keryxion/arya-test) checks the live protocol.
Clients own native views, permissions, storage and device tests.

The [original contracts](https://github.com/Keryxion/hermes-converse/tree/9aebc81f69e5dbbef7a93ed79f0196edd6d87655/specs)
came from Hermes Converse under the [MIT license](LICENSE).
