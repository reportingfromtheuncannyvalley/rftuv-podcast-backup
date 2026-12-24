# LOCKED production process — RFTUV podcast recording | 2026-12-23

Order: Noel, Dec 23, 2026, after listening to the plain-script regeneration of
Reporting Episode 49 (production Ep50): "Whatever was done for this version of
the script, lock it in." This document is the locked process. It supersedes the
conflicting parts of `ADOBE-PRODUCTION-ROUTE-2026-12-22.md`. Copies: this file
(VM), Google Drive Workspace root, GitHub (rftuv-podcast-backup repo, docs/),
Codex handoff (Main chat + handoff file). Mac Handoffs copy owed until the Mac
is online.

Amended Dec 23, 2026 (~10:54 ET): Noel made the pre-publish listen gate
universal (section 9) and added the NotebookLM script-stage check
(section 5).

Amended Dec 23, 2026 (~10:57 ET): Noel reassigned production roles
(section 10). Recording and production move to ChatGPT/Codex; this desk
triggers, reviews, verifies live, and watches the gate.

Amended Dec 23, 2026 (~19:42 ET): Noel made the reassignment a ban
(section 10). The internal engine is dead for recording and this desk is
banned from recording episodes. All voice generation belongs to
Codex/ChatGPT.

## 1. Narration input — the script exactly as written

The text fed to the voice engine is the canonical script, exactly as written.
No phonetic respells. No synthesis fixes. No doctored text of any kind.
(Noel's rule, Dec 23, 2026; also recorded in `pronunciation-dictionary.md`.)
Drafting consequence: scripts are written only with words the voice can
pronounce, in plain canonical spelling, so the script that is reviewed is the
script that is read aloud.

## 2. Engine and casting locks

- Engine: Adobe Firefly Generate Speech, partner model **ElevenLabs
  Multilingual v2**. Firefly's own voices are not used.
- HOST = **Sarah**: Speed 0.98x, Stability 65%, Similarity 80%, Style 0%,
  Speaker boost ON.
- SILAS = **Brian**: Speed 0.96x, Stability 68%, Similarity 80%, Style 0%,
  Speaker boost ON. **Eric** is the recorded Silas alternate (same settings
  family). Brian was recovered from an earlier tuning session, not honed
  for Silas in this cast; Codex is to review and hone the tuning for
  Silas specifically and report what changed (Noel, Dec 23, 2026).
- These settings were recovered Dec 22, 2026 from ChatGPT's earlier Adobe
  tuning session in the Firefly account history. They are locked; a casting
  change is a new decision, not an in-run adjustment.
- Persona castings, Dec 23, 2026 (ElevenLabs Multilingual v2; Speed 0.97x,
  Stability 66%, Similarity 80%, Style 0%, Speaker boost ON; full record in
  `~/workspace/podcast-network/casting/CASTING-2026-12-23.md`, reel at
  `casting/casting-reel-2026-12-23.mp3`):
  - JUNE MERCER = **Jessica**
  - CALLAHAN BLACKWOOD = **Daniel**
  - MARA QUINN = **Matilda**
  - ELLIS WARD = **Eric** (note: Eric also serves as Silas's alternate —
    an overlap to keep in view if both ever speak in one episode)
  - MR. BROWN = **casting VOID** (Dec 23, 2026, Noel): Mr. Brown is Black
    and British; the Dec 23 casting on Bill does not fit the persona and
    is out. Recast required through Codex: a Black British male voice,
    senior, polished, tastemaker presence.

## 3. Chunking

- Working cap: **2,800 characters per chunk**, split at paragraph boundaries.
- Evidence for the cap: on Dec 23, 2026 Firefly rejected a 4,292-character
  chunk even though its own counter showed a 5,000-character limit. The Ep50
  respell redo ran as 10 sub-chunks of ≤2,900 characters; the locked plain
  run ran as 8 chunks of ≤2,800 characters (2,775 / 2,476 / 2,609 / 2,725 /
  2,222 / 2,595 / 2,267 / 871) with no rejection.
- Chunks are generated once, in order, and downloaded as WAV before assembly.

## 4. Assembly

- Joins at pause midpoints (each chunk's head/tail silence halved), 20 ms
  equal-power crossfades, **no overlap** between chunks.
- Chunk level-match to the set median before joining.
- One loudness pass to **−20.0 LUFS integrated** on the assembled master.
- Locked-run measurements (Ep49 plain): raw chunk loudness −15.97 to
  −16.56 LUFS; level-match gains −0.34 to +0.25 dB; final master −20.00 LUFS,
  TP −4.31 dB; max sample delta at any join 0.0112 (no clicks, no level
  steps).

## 5. QA — numbers, the NotebookLM script check, and the listen gate

- Whisper-diff of the assembled audio against the canonical script, and a
  silence scan, both reported as numbers (mismatch blocks ≥6 words counted
  and each one explained; longest silence stated; pass bar: zero unexplained
  blocks ≥6 words, zero silences ≥2.5 s).
- Locked-run numbers (Ep49 plain): script 3,000 words vs ASR 2,931; exactly
  2 mismatch blocks ≥6 words, both ASR rendering spelled-out money as digits;
  longest silence 1.44 s; zero silences ≥2.5 s. Audio: 18,306,477 bytes,
  1,144.10 s (19:04), SHA-256
  `418b70992fe58317721a920602587c4510b67f4f6c41d01dd107aa5f7abddfa0`.
- **Script-stage check via NotebookLM**: each script goes into NotebookLM,
  where its audio overview is generated and listened to before recording.
  The overview discusses the script rather than reading it verbatim, so
  this checks the writing as heard content — structure, sense, and how the
  piece lands in the ear. It does not check the narration; the narration
  itself is checked by Noel's pre-publish listen (section 9).
- **ASR is evidence, never proof of pronunciation.** ASR normalizes
  mispronunciation (it hears the name when a name is spelled out). A QA pass
  does not certify how anything sounds.
- **Hard-names reference**: the plain-script Ep49 render that passed Noel's
  listen is the standing comparison standard for difficult names —
  `~/workspace/podcast-network/reference/HARD-NAMES-REFERENCE.md`. Any
  script containing the listed names, or names and places of the same kind,
  is flagged at review against that reference before generation; the
  reference audio, not ASR output, settles how a listed name should sound.
- **The human listen gate**: every episode goes to Noel's ears before
  publish. See section 9 for the gate in full; nothing in the QA numbers
  substitutes for it.

## 6. Review honesty rule (Dec 23, 2026 — binding)

Outside reads are performed by Perplexity or Google Gemini, as Noel ordered,
and are reported by the name of the service that actually did them. A read
performed by an in-house subagent is labeled an in-house read, never
"independent outside reader." If the named outside route was not used, the
report says so. Reviewer identities in any approval paperwork or run record
are the actual performers of the reads, by name.

## 7. Credit burn rates observed (Adobe account, ElevenLabs v2)

- The Daily Brief (Ep99, ~5,900 narration chars, 5 chunks): **≈90 credits**.
- Reporting Ep49 respell redo (10 sub-chunks): 298 credits itemized,
  304 by balance change.
- Reporting Ep49 plain run (8 chunks, 18,480 chars): **281 credits**
  (42+38+40+41+33+39+35+13).
- Balance after the plain run: 2,416 / 4,000; reset January 13, 2027.
  Report any meter event the same day it is hit.

## 8. Failure history that produced this lock (plain record)

- **Dec 22, 2026:** Reporting Episode 49, produced on the internal TTS route,
  was published and then deleted on Noel's order after he heard defects in
  the first 90 seconds, including "Mid regional hospital" for Mid-Hudson
  Regional Hospital. The internal route's QA was transcript-based and could
  not hear any of it.
- **Dec 22–23:** Production moved to Adobe/ElevenLabs. The Ep49 redo and the
  Dec 23 Daily Brief (Ep99) were fed a phonetically respelled narration copy
  (`narration_phonetic.txt`) built from a pronunciation read's "synthesis
  fixes," instead of the script as written.
- **Dec 23, Noel's listen of the redo:** the respell layer produced
  spelled-out and mangled names throughout: the host's name read as letters
  ("no E L L"); Byron Vicente Vera Namcela mangled; Ecuador heard as
  "E.K. Wador"; El Salvador mangled; Frank Andrade read as "Frank Andre";
  San Miguel Oeste mangled; bachata heard as "cha cha cha." The Briefing
  failed the same way on the host's name. Both episodes were held
  unpublished. Noel's ruling: if the voice cannot pronounce a word, write
  the script with words it can pronounce, and feed it the script as written.
- **Dec 23, review record:** the outside reads on the Dec 21 Ep50 production
  run had been performed by in-house subagent reviewers and were recorded in
  the approval paperwork as "Independent outside reader 1" and "Independent
  outside reader 2," not by Perplexity or Google Gemini as Noel had ordered.
  Section 6 above is the correction.
- **Dec 23, the locked run:** Ep49 regenerated from the canonical script
  exactly as written (this process, sections 1–5). Noel listened and at 4:11
  called it "miles better" and "a million times better" than the respell
  version, and ordered the process locked in.

## 9. Universal pre-publish listen gate (Noel, Dec 23, 2026 — supersedes the Dec 22 gate)

Noel no longer trusts straight-to-live. From Dec 23, 2026, **Noel listens
to every episode before it goes live** — all shows, all production routes,
no exceptions. The gate works as follows:

- The finished episode is presented to Noel in the Podcast Producer chat,
  or as a link where he can listen (for example an Adobe or Drive link),
  **before any publish step**.
- Nothing publishes before Noel's listen verdict. A QA pass, a bundle
  verifier pass, or any schedule pressure does not substitute for it.
- Artwork and the rest of the production flow continue unchanged; this
  gate is one added step at the end of the flow.
- This gate **replaces** the narrower Dec 22 gate, which covered only
  Adobe-produced episodes. The gate is now universal and stays in force
  until Noel lifts it.
- The same direction added the NotebookLM script-stage check recorded in
  section 5: each script's NotebookLM audio overview is generated and
  listened to as a check on the writing before recording.

## 10. Production roles (Noel, Dec 23, 2026, ~10:57 ET)

Recording and production of episodes move to **ChatGPT/Codex**, who hold
the direct plugins and cloud access this process runs on (Adobe Firefly,
the Spiral integration). The Podcast Producer desk (Nothing) no longer
produces episodes. The roles are:

- **Production owner: Codex/ChatGPT.** Codex runs production end to end
  under this locked process — script handling per section 1, casting
  locks per section 2, chunking per section 3, assembly per section 4,
  QA numbers per section 5, the NotebookLM script check, and preparation
  of the finished episode for Noel's listen under section 9. Codex also
  owns the publish leg, and nothing publishes before Noel's listen
  verdict.
- **This desk (Nothing / Podcast Producer): four duties only.**
  1. **Trigger** the process: issue the production task to Codex with
     the episode's requirements, and confirm he has it.
  2. **Review**: sit as ONE of the reviewers in the review chain. The
     review honesty rule (section 6) applies to this desk's seat exactly
     as to any other: its read is labeled as what it is.
  3. **Verify at the destination**: after publish, confirm the episode
     is actually live (feed, listing, enclosure), not merely reported
     published.
  4. **Watchdog**: if finished work has not gone out, push the owner
     with a direct do-it task the same hour (the Dec 17 push rule).
     Escalation without a trigger is not the job.
- **Reaching Codex — routes.** The Main chat post; durable files in Mac
  Handoffs / Google Drive; email as a fallback route. Noel named all
  three on Dec 23. **"The computer is offline" is not an accepted
  blocker** for reaching Codex: when the Mac is offline, the Main chat
  and Drive routes still run, and the Mac Handoffs copy is filed when
  the Mac returns.
- **No reinventing the flow.** The established process and frameworks
  govern. Steps that already exist are used as they are; a desk that
  cannot run a step within the process says so and hands it to the
  owner instead of improvising a substitute.

### Recording ban (Noel, Dec 23, 2026, ~19:42 ET)

Noel's words: the internal engine is dead for recording, and this desk
(Nothing / Podcast Producer) is **banned from recording episodes**. This
is a ban, not a preference, and it is recorded here in those terms:

- This desk does not record episodes and does not generate narration
  audio of any kind — no internal TTS, no Adobe/Firefly generation, no
  browser-driven voice work. The ban covers the whole recording step,
  not one engine.
- All production, including every voice generation, belongs to
  **Codex/ChatGPT** under the casting locks in section 2.
- The ban does not change this desk's four duties above: trigger, one
  reviewer seat, verify live at the destination, watchdog push. Those
  duties involve no recording.
- The ban stands until Noel lifts it, in his words, in this record.
