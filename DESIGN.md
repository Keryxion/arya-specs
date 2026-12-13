---
name: Arya
colors:
  ink: "#090E13"
  panel: "#131A1F"
  text: "#F2F5F4"
  secondary: "#8B989B"
  primary: "#63D6C0"
  cyan: "#5AC8E6"
  amber: "#F0A04B"
  danger: "#F0625A"
typography:
  title:
    fontFamily: Georgia
    fontSize: 19px
    fontWeight: 600
  reply:
    fontFamily: Georgia
    fontSize: 16px
    lineHeight: 1.4
  body:
    fontFamily: system-ui
    fontSize: 16px
    lineHeight: 1.4
  action:
    fontFamily: system-ui
    fontSize: 14px
    fontWeight: 600
rounded:
  sm: 8px
  md: 12px
  lg: 18px
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
components:
  talk:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.ink}"
    typography: "{typography.action}"
    rounded: "{rounded.lg}"
  message:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.text}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  assistant-name:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.cyan}"
  approval-heading:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.amber}"
  deny:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.danger}"
  composer:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.text}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: "{spacing.md}"
  approval:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
---

# Arya conversation design

Use native controls. Map pixels to logical units and adapt spacing to safe areas,
hit targets, contrast preferences and [text scaling](ui/README.md#accessibility-checks).

## Colors

Set light text on ink. Use mint for the primary action and user label, cyan
for the assistant label, secondary for hints, amber for approvals and danger
for denial or errors. The [indicator](animations.md#colors) and [mark](branding.md#mark)
have distinct palettes.

## Typography

Use native serif for titles and replies (Georgia on desktop), system sans for
user text and controls, monospace for commands and tabular digits for time.
Wrap long text and allow selection.

## Components

Give [Talk](ui/talk-button.md) visual priority in voice mode. Label both speakers
on message panels. Distinguish [drafts](ui/composer.md) and actionable
[approvals](ui/approvals.md) from sent messages.
