# ScoreBoard 1.0.1 for Mac

Write, play and print a score, edit linked parts, and save your projects locally. The app also includes an invoice editor with Local 802 presets, custom rates, an hourly timer, PDF invoices and CSV exports.

## What changed in 1.0.1

- **Left tool palette.** All 75 Lite tools use the familiar three-column layout. Main, Shapes, Special and Simple appear in that order. Eleven Studio tools follow, including Note Mover, Ossia and MIDI Passage. Choose **View → Main Tool Palette** to show the palette.
- **Note entry.** In Simple Entry, click between notes to insert, click a notehead to replace it, or click after the last note to append. In Speedy Entry, click the gap and press a duration key. Insertion uses available time and plain trailing rests in the active layer. It stops if the new note would displace protected music or overflow the bar.
- **Spacing.** New scores use Balanced spacing. Opposing stems on different beats can share the gap between staves. Crowded passages can open just the affected gap. To try the new defaults on a copy of an older project, choose **Score → Page Layout → Vertical spacing → Reset to measured spacing**. Check the linked parts and run **Score → Check Engraving** before printing.

## Install build 39

[Download the signed and notarized DMG](https://github.com/rblihovde/ScoreBoard/releases/download/v1.0.1/ScoreBoard-1.0.1-39-arm64.dmg) · [SHA-256 checksum](https://github.com/rblihovde/ScoreBoard/releases/download/v1.0.1/ScoreBoard-1.0.1-39-arm64.dmg.sha256)

**Apple silicon only (M-series).** Tested on one Mac running macOS 26.6.2. The app targets macOS 14 and later. Other Macs and macOS versions remain unverified. Intel Macs are unsupported.

1. Save and back up your projects, then quit the previous version. Open the DMG and drag ScoreBoard into Applications. Choose Replace if prompted.
2. Eject the disk image. Open ScoreBoard from Applications.
3. Choose **File → New Score → Ensemble → Piano/Vocal (Voice & Piano)** or press ⌘O to open a copy of a Finale .mus or .musx file.
4. Press ⌘S to save a .scoreboard project on your Mac. Autosave starts off. Keep your originals and save regularly.

## What to try

Enter a melody, chords, lyrics and both piano hands. Edit a note in the linked Voice part, then check it in Full Score. Quit and reopen the project. Listen to playback and check the printed score and parts.

Finale import is one-way. Compare your results with the original, especially regenerated part layouts, lyrics, slurs, page turns, repeats and tempo changes. Proofread before performing or printing a full set. Paper output and listening on other systems still need testing.

Use the built-in sounds first. Opening the ARIA Player editor has caused a crash. Kontakt 8 and Clix may start silent. Save before trying third-party instruments. Confirm billing rates and terms for your engagement before sending an invoice.

## Recovery

If a session is interrupted, choose **File → Recover Unsaved Score…** and save the recovery copy under a new name. Reopen it and check your score and parts before replacing anything. The [previous installer](https://github.com/rblihovde/ScoreBoard/releases/tag/v1.0.0) remains available. Use a backup made before the update if you go back to 1.0.

## Feedback

[Open an issue](https://github.com/rblihovde/ScoreBoard/issues) with the build, macOS version, Mac chip, steps, expected result, actual result and whether it still happens after reopening. For Finale imports, include the file extension and Finale version if known. Share only material you have permission to post. Keep unpublished scores, time logs, invoices and client information private. For sensitive reports, ask for a private contact without posting details.

## Verify the download

The [build 39 release](https://github.com/rblihovde/ScoreBoard/releases/tag/v1.0.1) has the following SHA-256 digest for the DMG.

`143d0ad5343cf062f8facfe8bea6e6819759435b1bbe91b34e231f0db3fdf816`

With both files in the same folder, open Terminal there and run `shasum -a 256 -c ScoreBoard-1.0.1-39-arm64.dmg.sha256`. The result should say `OK`. If verification fails or macOS cannot verify the developer, stop and report the error. Leave Gatekeeper enabled.
