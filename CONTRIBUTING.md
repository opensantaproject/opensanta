# Contributing to the OpenSanta Project

Thanks for lending your voice! 🎅 This guide takes you from "I'd like to help" to a finished submission.
The finished script audio is under a minute, plus the spoken consent clip. Plan on a few minutes of recording, plus setup.

**Read first:** [CONSENT.md](CONSENT.md) (what you're agreeing to) · [AUDIO-SPEC.md](AUDIO-SPEC.md) (how to record) ·
[script/](script/) (the lines and the performance guide)

---

## 1. Check you can contribute
- **Your own voice only.** Every clip must be you, recorded for this project. (A narrow exception for audio you hold
  all rights to, with the speaker's written consent, is in CONSENT.md section 1.)
- **18 or older.** Self-declared, through the consent form checkbox and your spoken consent clip.
- **General American accent for v1.** It's about one consistent classic American Santa, not about any accent being
  wrong. See [script/README.md](script/README.md#accent-v1).
- **Phones are fine** if you follow the phone tips in AUDIO-SPEC.md: uncompressed WAV or lossless export, auto gain and
  noise suppression off where you can.

**Never submit:** scraped or ripped audio (YouTube, TV, films, podcasts, games, social media), Santa-hotline or phone-call
recordings, stock or "royalty-free" site audio (Pixabay, Uppbeat, Envato, and similar), anyone else's voice without
their written consent, impersonations of real people, or AI-generated or cloned audio. Details are in CONSENT.md section 2.

## 2. Sign up and get your pack
First read [CONSENT.md](CONSENT.md) (what you're agreeing to). If any part of it doesn't sit right with you, don't
contribute.

Then fill in the short **sign-up form** at **[SIGNUP FORM LINK]**. It needs no Google sign-in and no files: just your
name or handle, a contact email, and the eligibility checkboxes. The moment you submit, you're assigned, and emailed
within a minute or so:
- a **contributor ID**, like `C0042`
- a **pack** (`P01`–`P10`). We hand out the **least-covered pack first**, so every pack gets enough voices.
- your personal link to the **recording page**, with your ID and pack already filled in:
  `https://opensanta.org/record/?id=<ID>&pack=<PACK>`

Your ID, pack, and recording link arrive by email. Check spam if they don't show up.

You always record the **core set** (3 lines, the same for everyone) plus your pack (10 lines, or 9 in three of the packs). That's 13 script lines, or 12 if your pack has 9.
Finished and want to do more? Ask for another pack.

## 3. Record on the recording page (no sign-in)
Open your link at [opensanta.org/record/](https://opensanta.org/record/). There's no sign-in. Your voice stays on your
device until you tap Send. The page includes a mic check, consent, recording, and send.

1. **Mic check:** in a quiet room, allow the microphone and record the short test if you want. Follow
   [AUDIO-SPEC.md](AUDIO-SPEC.md): mic 15–20 cm away (phone 20–30 cm), no effects. Peaks should land around −6 to
   −3 dBFS with no clipping. The page will warn you if a clip is too loud or too quiet.
2. **Consent:** read the terms, check the consent box, and record the spoken consent clip in your **normal voice, not
   your Santa voice**. That ties your consent to the files you send. There is no separate signed text file to save or
   send. The wording is in CONSENT.md; the page shows it for you.
3. **Your lines:** record the **core set** first — the three lines with `core` in the `pack` column of
   [script/lines.tsv](script/lines.tsv): L013 ("Ho ho ho!"), L002 ("Merry Christmas!"), and L014
   ("Ho ho ho! Merry Christmas!"). Then listen back to L002 and L013. That's your reference delivery for the rest of the
   session and later ones. Then record **your pack:** every line with your pack number. Read each line as written,
   including reindeer names.

The page offers **one long take** (recommended): tap start once and read through the lines. Before each line, say its
line ID (for example "L013"), read the line in your Santa voice, pause about 2 seconds, then tap Next line while
recording keeps running. You can also record **one line at a time** (record and stop per line). In line-by-line mode,
one line is enough to go to Review and send.
Either way, read exactly what's written. Re-record mistakes instead of editing them.
See the reference performance guide in [script/README.md](script/README.md).

4. **Review and send:** listen back, then tap Send. Keep the screen open until you see the thank-you page. If the
   upload stalls, tap Send to finish. Nothing already sent is sent twice. Your files go to the project's **private**
   Google Drive, which only maintainers can see.

The project runs quality checks on intake and will listen to your core set. If something needs fixing, or your clips
can't be used in v1 (for example the accent rule), we'll tell you.

Any clip that fails quality checks or can't be used for the project is destroyed, not stored.

You don't have to run any software before you submit. Maintainers use [tools/qc_check.py](tools/qc_check.py) on intake;
if you want to check your own files first, you can run it too.

## 4. Backup: name files and upload them yourself
Skip this if you use the recording page — it names the files and sends them for you.

If you record in your own app, put your clips in one folder named after your ID:

```
C0042/
  C0042_consent.wav        spoken consent clip (kept private)
  C0042_P10_longtake.wav   one long take per pack (recommended): <contributorID>_<pack>_longtake.wav
  C0042_L001.wav           or one file per script line: <contributorID>_<lineID>.wav
  C0042_L013.wav
  ...
```

Then send them through the **upload form** at **[FORM LINK]**. **You'll need to sign in to a Google account.** Google
requires this for file uploads. A free account works.

1. Check the required **consent and rights boxes**. This confirms your consent covers these exact files.
2. Check that your contributor ID and pack are filled in, then upload your **spoken consent clip** plus either
   **one long-take file** (recommended; and any core-set files you recorded separately) or your **13 script clips**
   (12 if your pack has 9 lines). A one-line clip recorded to the audio spec is well under 10 MB; a long take is larger
   but should still fit. The upload form takes up to 10 files.
3. Submit. **Heads up:** the form records the email address of the Google account you're signed in with, along with your
   upload. We use it only to contact you about your submission. Your files go to the project's **private** Google Drive,
   which only maintainers can see.

## Changing your mind
You can withdraw at any time. Contact **support@opensanta.org** with your contributor ID. Your recordings come out of future
dataset versions and future trainings. Versions already released can't be recalled (see CONSENT.md section 4).
