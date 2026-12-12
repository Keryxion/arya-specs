# Arya specifications

Arya is a family of voice clients. A phone, a menu bar app and a speaker can
answer the same question. They should agree about when the microphone is open,
which device is answering and what happens when you interrupt.

| To implement… | Start here |
| --- | --- |
| A voice client or a compatible server | [Client protocol](client.md) · [Device audio](audio.md) |
| Sign-in without pasting credentials | [Connect to Hermes](ui/settings.md#connect-to-hermes) · [OAuth grants](client.md#sign-in-with-oauth) |
| Diagnostics across devices | [Client tracing](client_tracing.md) |
| Lights, meters and sounds | [Animations](animations.md) · [Tones](tones.md) |
| App identity and visual styles | [Branding](branding.md) · [Design tokens](DESIGN.md) |
| A conversation screen | [UI guide](ui/README.md) · [Conversation](ui/conversation.md) |
| Input and controls | [Talk](ui/talk-button.md) · [Composer](ui/composer.md) · [Settings](ui/settings.md) |
| Requests and alerts | [Approvals](ui/approvals.md) · [Countdowns](ui/countdowns.md) |

## Where a change belongs

Start a shared behavior change here. Describe it once, link the rule from
the relevant components and show how to check it. For instance, the
[typed frame](client.md#typed-messages) defines what happens on the socket.
The [composer](ui/composer.md) defines when Send is available and what happens
to the draft. A change to keyboard dismissal alone touches only the composer.

Link the specification PR from the affected server, client and test PRs.
Record the reviewed revision when validating a release. A spec describes
intended behavior. Check each implementation separately for support.

[Hermes Converse](https://github.com/Keryxion/hermes-converse/tree/main/specs)
owns server internals, server tracing, recording and the admin socket.
[arya-test](https://github.com/Keryxion/arya-test) checks the live protocol.
Each client owns its native views, permissions, persistence and device tests.

## Origin

The protocol, tracing, device audio, animations and tones come from
[Hermes Converse at 9aebc81](https://github.com/Keryxion/hermes-converse/tree/9aebc81f69e5dbbef7a93ed79f0196edd6d87655/specs).
See the [MIT license](LICENSE).
