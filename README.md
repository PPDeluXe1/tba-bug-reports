# TBA bug reports

Public bug-report guidance and issue tracking for TBA.

## Report from TBA

The **v0.1.14.0 test build** adds text-only reporting in the in-game menu:

1. Choose **Report a bug**, directly below **Load State**.
2. Describe what happened and what you expected.
3. Choose **Review report** and read the exact description that will be published.
4. Choose **Send** when you are ready to make that text public.

**No GitHub account is required for the in-app flow.** A dedicated reporting bot
creates the issue. The report includes your exact description, a random report ID
and a checksum of the text used to recognize duplicate submissions.

Reports contain **no attachments or automatically collected game, device or build
metadata**. The app does not attach save states, save files, pictures, ROMs or BIOS
files. If a game name, app version or reproduction steps would help, type those
details into your description yourself.

Your description is public. Review it for names, contact details, account data,
credentials and other private information before sending. Do not include passwords,
access tokens or proprietary game/BIOS data.

## What makes a useful report

Please describe:

- What you were doing immediately before the problem.
- What happened and what you expected instead.
- Steps that reproduce it, if known.
- The game, TBA version and device, when relevant and safe to share.

Keep the report to text. A short, specific example is more useful than sensitive
files or account information.

## Beta status

The text-only relay is connected. Fixed synthetic tests have verified the client
and a Konkr in-app submission, including exact-text review, pending report
persistence, controller activation and receipt history. These bounded checks do
not establish general TBA release readiness or service availability under load.

You may also open an issue directly through this repository's **Issues** tab.
Submitting that way requires a GitHub account; the in-app flow does not.

## Repository scope

This repository contains bug-report guidance and public issue discussions. TBA
application code, emulator-core code, Expanded View code and application releases
are outside this repository's scope.
