# ScoreBoard 1.0 for Mac

Write, play and print a score, edit linked parts, and save your projects locally. This first release also includes an invoice editor with Local 802 presets, custom rates, an hourly timer, PDF invoices and CSV exports.

## Install build 38

[Download the signed and notarized DMG](https://github.com/rblihovde/ScoreBoard/releases/download/v1.0.0/ScoreBoard-1.0.0-38-arm64.dmg) · [SHA-256 checksum](https://github.com/rblihovde/ScoreBoard/releases/download/v1.0.0/ScoreBoard-1.0.0-38-arm64.dmg.sha256)

**Apple silicon only (M-series).** Tested on one Mac running macOS 26.6.2. The app targets macOS 14 and later. Other Macs and macOS versions remain unverified. Intel Macs are unsupported.

1. Open the DMG and drag ScoreBoard into Applications.
2. Eject the disk image. Open ScoreBoard from Applications.
3. Choose **File → New Score → Ensemble → Piano/Vocal (Voice & Piano)** or press ⌘O to open a copy of a Finale .mus or .musx file.
4. Press ⌘S to save a .scoreboard project on your Mac. Autosave starts off. Keep your originals and save regularly.

## What to try

Enter a melody, chords, lyrics and both piano hands. Edit a note in the linked Voice part, then check it in Full Score. Quit and reopen the project. Listen to playback and check the printed score and parts.

Finale import is one-way. Compare your results with the original, especially regenerated part layouts, lyrics, slurs, page turns, repeats and tempo changes. Proofread before performing or printing a full set. Paper output and listening on other systems still need testing.

Use the built-in sounds first. Opening the ARIA Player editor has caused a crash. Kontakt 8 and Clix may start silent. Save before trying third-party instruments. Confirm billing rates and terms for your engagement before sending an invoice.

## Feedback

[Open an issue](https://github.com/rblihovde/ScoreBoard/issues) with the build, macOS version, Mac chip, steps, expected result, actual result and whether it still happens after reopening. For Finale imports, include the file extension and Finale version if known. Share only material you have permission to post. Keep unpublished scores, time logs, invoices and client information private.

## Verify the download

With both files in the same folder, open Terminal there and run `shasum -a 256 -c ScoreBoard-1.0.0-38-arm64.dmg.sha256`. The result should say `OK`. If verification fails or macOS cannot verify the developer, stop and report the error. Leave Gatekeeper enabled.
