# Contributing to the OpenSanta Project

Thanks for lending your voice! 🎅 This guide takes you from "I'd like to help" to a finished submission.
The finished script audio is under a minute, plus the spoken consent clip. Plan on a few minutes of recording, plus setup.

**Read first:** [CONSENT.md](CONSENT.md) (what you're agreeing to) · [AUDIO-SPEC.md](AUDIO-SPEC.md) (how to record) ·
[script/](script/) (the lines and the performance guide) · [UPLOAD-HELP.md](UPLOAD-HELP.md) (short help for the recording page)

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

Then fill in the short **[sign-up form](https://docs.google.com/forms/d/e/1FAIpQLSdr9l6LzlbWEXyVFLY41m7PMK26TCnzhuJvhzjXIORMIIx97g/viewform)**. It needs no Google sign-in and no files: just your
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
device until you tap Send. The page includes a mic check, consent, recording, and send. Short, screen-by-screen help is
in [UPLOAD-HELP.md](UPLOAD-HELP.md).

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


## 5. Script and packs
See [script/README.md](script/README.md) and [script/lines.tsv](script/lines.tsv).

- **Core set** (everyone): L013, L002, L014. Listen back to L002 and L013 and match that delivery for the rest of the session, and in later sessions.
- **Packs P01–P10:** 7 packs of 10 lines (P01, P02, P04, P05, P08, P09, P10) and 3 packs of 9 (P03, P06, P07). Each pack is a mix of sections.
- **Performance:** a kind, grandfatherly, classic American Santa. Warm and unhurried. Use your own Santa voice; don't imitate a famous Santa, an actor, or another contributor.

The full script is 100 lines. You do not record all 100. If you record in your own app instead of the recording page, follow the format and file-naming rules in AUDIO-SPEC.md. The recording page already handles format and names.

## 6. Audio spec (summary)
Full detail: [AUDIO-SPEC.md](AUDIO-SPEC.md).

| Setting | Target | Accepted |
|---|---|---|
| Format | WAV (PCM), uncompressed | No MP3/AAC/M4A/OGG |
| Sample rate | 48 kHz | 44.1 kHz (we'll resample) |
| Bit depth | 24-bit | 16-bit (what the recording page produces) |
| Channels | Mono | Stereo with identical channels (we'll fold down) |
| Peaks | −6 to −3 dBFS on the loudest words or laughs | Anything below 0 dBFS, if not clipped |
| Clipping | None. Any sample at 0 dBFS means re-record | |
| Noise floor | About −60 dBFS or quieter | Somewhat higher may pass QC case by case |
| Mic distance | 15–20 cm (6–8 in) for a mic | Phone: 20–30 cm (8–12 in), on a stand, not in your hand |
| Processing | None | No EQ, compression, limiting, reverb, noise reduction, or "enhance" |

Quiet room, same setup every time. Soft furnishings help. Turn off fans, AC or heating if you can, nearby fridge hum, and notifications.

## 7. Dataset quality checks
Maintainers run quality checks on intake and listen to your core set, as described above. You don't have to run any software before you send.

**What we check (automated and by ear):**

- **Format and sample rate.** WAV, PCM 16- or 24-bit, 48 kHz or 44.1 kHz, mono.
- **Clipping.** Full-scale samples mean a fail: lower the gain or step back, and re-record.
- **Level.** Peaks should land around −6 to −3 dBFS. Very loud or very quiet clips are flagged for a listen.
- **Noise.** A noisy room can fail or be flagged. Aim for a noise floor around −60 dBFS or quieter.
- **Silence and cut-off speech.** No speech, or a line that starts or ends mid-word, fails. We want a short bit of room silence at the start and end of each line.
- **Wrong line.** We listen, and we may also run an automatic transcript check. Read the script exactly; re-record mistakes instead of editing them.
- **Coverage.** We look for the spoken consent clip, the core set, and your pack (a long take can cover the pack, or the pack plus core).
- **Duplicate or non-own voice.** We only accept your own voice (or the narrow rights exception in CONSENT.md). We may compare your consent clip with your script recordings, by listening and/or with a speaker-verification tool, to confirm they're the same person. Those results aren't published.

**What happens if something doesn't pass:**

- **Fail** means the clip needs a fix, usually a re-record. It is not accepted as-is.
- **Warn** does not automatically reject the clip. A maintainer listens and decides.
- If something needs another take, or your clips can't be used in v1 (for example the accent rule), **we'll email you**.
- Your spoken consent clip stays private in either case, and is never used for training.
- **Any clip that fails quality checks or can't be used for the project is destroyed, not stored.**

## 8. Helping with code or docs
The site, recorder, and tools are in [github.com/opensantaproject/opensanta](https://github.com/opensantaproject/opensanta), under MIT. Please follow the [code of conduct](CODE_OF_CONDUCT.md). Questions: support@opensanta.org.

## Changing your mind
You can withdraw at any time. Contact **support@opensanta.org** with your contributor ID. Your recordings come out of future
dataset versions and future trainings. Versions already released can't be recalled (see CONSENT.md section 4).
