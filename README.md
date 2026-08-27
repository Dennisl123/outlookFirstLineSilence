# Outlook First Line Silence

An NVDA add-on that keeps Outlook message opening quiet. When you open an Outlook message, it suppresses the automatic inspector title, dialog/document container announcement, and initial line of the message. It leaves normal Outlook navigation and user-requested speech alone.

The add-on also preserves Outlook Send/Receive progress announcements while the message-opening speech is being suppressed.

## Requirements

- NVDA 2026.1 or later (tested with NVDA 2026.2)
- Microsoft Outlook, including supported Outlook message-inspector windows

## Install

1. Download `outlookFirstLineSilence-1.0.3.nvda-addon` from the repository.
2. Open the downloaded file, approve installation in NVDA, and restart NVDA when prompted.

## What it changes

When an Outlook message inspector opens, the add-on briefly blocks only NVDA's automatic speech for that opening sequence:

- The message-window title.
- The dialog or document container announcement.
- The first line NVDA would otherwise announce automatically.

Pressing a key ends any short remaining suppression window immediately. Reading commands, navigation, and other normal Outlook speech are not intended to be muted.

## Options and customization

There are no user-facing settings or gesture assignments in version 1.0.3. Install the add-on to enable it; disable or remove it in NVDA's Add-on Store to turn it off.

For developers, the two timing constants at the top of `globalPlugins/outlookFirstLineSilence/__init__.py` control the internal, short-lived suppression gate:

- `_IN_CALL_GATE` is the maximum duration of the active document-entry hook.
- `_TRAILING_GATE` is the brief follow-on period after entry.

Changing these values changes how long automatic opening speech may be blocked and is not needed for normal use. Repackage the add-on after any source change.

## Source layout

- `manifest.ini` — NVDA add-on metadata and compatibility requirements.
- `globalPlugins/outlookFirstLineSilence/__init__.py` — the global plugin implementation.
- `doc/en/readme.html` — the in-NVDA add-on documentation.

## Credits

The implementation was derived from the verified document-entry and Outlook progress behavior in Mute Browse Mode 3.6.57 by Josh Kennedy.
