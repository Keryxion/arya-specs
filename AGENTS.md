# Editing Arya specifications

- Read the [index](README.md). Give each rule one home. Link to its heading
  from other specs and preserve anchors used by client and server repos.
- Write observable behavior from the client's point of view. Include concrete
  JSON for wire changes. Keep server internals in Hermes Converse.
- Show conditional behavior in a table or transitions in Mermaid. Include a
  check that distinguishes success from a plausible failure on affected devices.
- Keep proposals and rollout history in pull requests. Identify affected
  implementations and conformance checks in the PR. Use synthetic examples.
- Check relative links and anchors, parse JSON examples and fixtures, and run
  `npx @google/design.md@0.5.0 lint DESIGN.md` when changing visual tokens.
