# ScoreBoard for Mac

Write, play and print sheet music. Start with a blank Piano/Vocal score or open a copy of an existing Finale file. Save your work locally as a ScoreBoard project.

## Downloads

This repository hosts ScoreBoard release notes and Mac downloads. Version 1.0 is in testing. No public build is available yet.

When a release is available, download the DMG and its matching SHA-256 file from [Releases](https://github.com/rblihovde/ScoreBoard/releases). Check the supported Macs and macOS versions in the release notes. Open the disk image, drag ScoreBoard into Applications, eject the image and open ScoreBoard from Applications.

## Feedback

Include your ScoreBoard build, macOS version, Mac model, steps to reproduce the issue and the result you expected. Use a small example you can share publicly. Keep private scores, invoices, time logs and client information out of public reports.

## Verify the download

In Terminal, change to the folder containing the DMG and its matching checksum. Run `shasum -a 256 -c filename.dmg.sha256`, replacing the example filename with the downloaded checksum filename. The result should say `OK`. If verification fails or macOS cannot verify the developer, stop and report the build number and error. Leave Gatekeeper enabled.
