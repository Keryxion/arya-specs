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

## Overview

Keep the current voice state and the next action easy to find. Let the reader
scan who said what, even with the sound down. These are defaults for full
conversation screens. Use native controls and adapt sizes for text scaling,
input method, available space and system contrast settings.

## Colors

Place light text on ink, with panels for individual turns and input.
Mint marks the main action and the user's name. Cyan marks the assistant's
name. Use secondary for hints, amber for permission requests and danger for
denial or errors. Always pair color with text, shape or an icon. The
[status indicator](animations.md#colors) and [app mark](branding.md#mark)
have their own palettes.

## Typography

Use the platform's serif face for the title and assistant replies, and its
system sans for user text and controls. Georgia is the desktop reference.
Use monospaced text for displayed commands and tabular figures for time.
Wrap long text and allow selection. Preserve space for larger accessibility
sizes by reflowing actions onto additional rows.

## Layout

Use the spacing scale for gaps within controls, between turns and at the
screen edges. Map CSS pixels to platform logical units, respecting native
minimum hit areas. Keep the [conversation](ui/conversation.md) readable
above the keyboard, with the header and active controls within reach.

## Components

Use the message surface for both speakers, with a visible speaker label.
Give [Talk](ui/talk-button.md) the strongest emphasis in voice mode. Keep
the [composer](ui/composer.md) distinct from a sent message. Use a separate
[approval](ui/approvals.md) panel so a transcript can never look actionable.
Follow [motion and Reduce Motion](animations.md#device-adaptations) for
the live indicator.
