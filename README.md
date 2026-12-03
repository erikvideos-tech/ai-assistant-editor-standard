# The AI Assistant Editor Standard

**Version 0.1 (draft for comment) · 3 December 2026**  
Proposed by Erik Lindgren, video editor. **I also make Cutler, one of the tools this standard covers.** Cutler doesn't meet every rule yet; its self-assessment is in `assessments/cutler.md`.

Comments are open to anyone: write to erik@miracontents.com, or open an issue here if you use GitHub.

> AI tools are starting to take on assistant-editor tasks: logging, syncing, pulling selects, building first assemblies. This draft sets out what an editor should be able to expect from any tool that does that work, whoever makes it.
>
> One idea runs through every rule: **the editor's own editing app stays the place where everything is checked and approved.**
>
> A second idea runs through the last rule. Assistant editors have always learned the craft by doing this work. If tools take on part of it, reviewing the tool's cut has to become a way to learn, so the work has to explain itself.

---

## 1. Scope

This standard covers AI systems that **log, sync, select or assemble footage for a human editor**. That includes a single app, or an AI model working through a tool (for example Claude or ChatGPT driving an editing helper).

It does **not** cover:

- generated imagery or synthetic people (see the Archival Producers Alliance's *Best Practices for Use of Generative AI in Documentaries* for that);
- finished deliverables published without an editor;
- whether anyone should use AI at all, or who should do this work. That's for editors, productions and their agreements to decide. This is about what to expect from the tool once it's used.

## 2. Definitions

- **Editor**: the person responsible for the cut, who signs it off.
- **AI assistant editor**: any system, or combination of tool and AI model, that does the work defined in the scope. The term describes the tool, not a person or a job.
- **Decision**: any choice to include, leave out, order, trim, or switch angle on a piece of footage.
- **Reason**: a short sentence a person can read, saying why a decision was made, in terms of what is in the footage.
- **Source media**: the files the editor recorded or was given, in their original location and format.
- **First cut**: the first timeline the AI assistant editor hands to the editor.

## 3. How to read the rules

**MUST** means required. **SHOULD** means expected unless there is a stated reason not to. **MAY** means allowed. (The convention comes from internet standards, RFC 2119.)

Each rule has a **test** an editor can run in a few minutes, and a **why**, kept separate so people can argue with the reasoning without losing the rule.

---

## R1. Hand back an editable timeline, not a render

- **1.1** The AI assistant editor **MUST** deliver its work as a timeline that opens in the editor's own editing app.
- **1.2** The timeline **MUST** link to the source media, or to proxies that relink to the source media in the editor's app. It **MUST NOT** point at re-encodes the tool made unless the editor asked for them.
- **1.3** The timeline **MUST** keep the source's frame size, aspect ratio and frame rate, or say where and why it differs.
- **1.4** Every audio channel the editor recorded **MUST** be present in the timeline, including separate recorders and lavalier tracks.

**Test:** open the timeline. Trim any clip. Reveal one clip in the Finder and check it's the camera original, or a proxy that relinks to it. Compare the timeline settings with the source. Solo each audio channel.

**Why:** a render is a take-it-or-leave-it answer. A timeline is a proposal the editor can work with. A timeline that silently drops a microphone or shrinks a square 4K source to 1080p forces the editor to rebuild it, which costs more than the AI saved.

## R2. Every decision has a reason, and so does every rejection

- **2.1** Every clip the AI places **MUST** carry a reason about what is in the footage ("take 3: the only one without the false start"), not a score.
- **2.2** Where the AI chose between alternatives (takes, angles, versions of a line), it **SHOULD** record what it passed over and why.
- **2.3** Reasons **MUST** be visible where the editor works, or one click away (a paper edit, clip notes, markers).

**Test:** pick five clips at random. Each one explains itself. For one line delivered in several takes, find what the AI passed over.

**Why:** an editor can't supervise a decision they can't read. Without reasons, the only way to check the AI is to rewatch everything, and then it saved nothing.

## R3. It says what it perceived, and what it didn't

- **3.1** The AI assistant editor **MUST** state how it perceived the footage: from a transcript (and in which language), from audio analysis, from still frames (how many, how often), or not at all.
- **3.2** It **MUST** report material it could not process: files it skipped, couldn't read or doesn't support, and speech it couldn't transcribe, naming the files.
- **3.3** It **MUST** flag the decisions it is unsure of instead of making them silently: a moving or unfocused shot, an unclear speaker, a cut it couldn't make clean.
- **3.4** It **MUST NOT** present a guess about the picture (framing, who is speaking) as something it observed.

**Test:** the first cut comes with a coverage report. Add one file it can't read and check that the report names it. Ask "which decisions are you least sure of?" The answer should already be in the report.

**Why:** AI favours what it can read easily, such as clear speech and common categories, over quiet, ambiguous moments. Editors need to know where the blind spots are before they trust the cut. Many people assume the AI "watches" the video; most systems read a transcript and look at a handful of frames. Saying so plainly sets the right level of trust.

## R4. The footage stays with the editor

- **4.1** The AI assistant editor **MUST NOT** upload, copy or move source media without the editor's explicit opt-in.
- **4.2** It **MUST** say, before the first run, what derived data leaves the editor's machine (transcripts, frames, descriptions) and to which service.
- **4.3** It **SHOULD** offer a way to do the analysis on the editor's own machine.

**Test:** one page or screen answers "what leaves my computer, and who receives it?" in plain words.

**Why:** footage often belongs to a client, and contracts restrict where it can go. An editor can only make that promise to a client if the tool makes it clear first.

## R5. The editor has the last word, and nothing of theirs is destroyed

- **5.1** The editor **MUST** be able to change any decision in plain language, and only that decision changes.
- **5.2** The AI **MUST NOT** overwrite the editor's manual changes, an earlier version of the cut, or earlier analysis without asking. A run that is stopped or fails **MUST NOT** replace a more complete result.
- **5.3** A revision **SHOULD** arrive as a new version, keeping the previous one.
- **5.4** Clips and multicam clips **SHOULD** keep the same identity across re-exports, so work the editor did on them carries over.

**Test:** change one clip by hand. Ask the AI for a different change. Your change survived, and the previous version still exists. Stop a long run halfway: nothing that existed before is lost.

**Why:** an assistant that undoes the editor's work, or rebuilds the whole cut to fix one shot, takes control away exactly when the editor is exercising it.

## R6. Cuts respect speech

- **6.1** A cut **MUST NOT** start or end inside a spoken word, unless the editor asked for it.
- **6.2** Cuts in speech **SHOULD** be placed on the sound (pauses, the natural decay at the end of a sentence), not only on transcript word timings.
- **6.3** The AI **SHOULD** check its own edges after cutting and list any it couldn't make clean.

**Test:** play every edit in the first two minutes of dialogue. None clips a word or the falling end of a sentence, except where you asked for it.

**Why:** this is the most common complaint from editors who test AI cuts, and the easiest to hear. Transcript word timings are not precise enough to cut on by themselves. Editors cut inside words on purpose all the time; the tool shouldn't do it by accident.

## R7. Costs and limits are stated before they're spent

- **7.1** Before a run that costs money or uses up the editor's plan limits, the tool **SHOULD** estimate it, and afterwards show what was spent.
- **7.2** A run stopped at a cost limit **MUST** be resumable without paying again for work already finished.

**Test:** start a paid analysis, stop it at the limit, resume it. Finished work isn't redone or billed twice, and the final cost is close to the estimate.

**Why:** editors budget jobs. A tool that spends unpredictably can't go into a quote.

## R8. The work can be learned from

- **8.1** The first cut **SHOULD** be presented so someone less experienced can review it: the brief it worked from, its reasons, and the alternatives it passed over.
- **8.2** The brief **SHOULD** be kept with the project.

**Test:** give the first cut and its notes to a junior editor. Can they say, for three decisions, whether they agree and why?

**Why:** assistant editors learn the craft by logging, syncing and assembling. If tools take on part of that work, reviewing the tool's cut has to become a way in. A cut that explains itself can teach; a cut that doesn't, can't.

---

## Open questions for v0.2

These are gaps I already know about. They aren't rules yet because I don't know the right wording. Tell me how you'd write them.

1. **Joined speech.** Should a tool be required to flag every place where it joins words from different sentences or takes into one line, so nobody hears something the speaker never said in that order? For documentary and news work this may matter more than any rule above.
2. **Training and retention.** R4 says what leaves the editor's machine. Should the standard also require the tool to say whether that data is used to train models, and how long it is kept?
3. **Sync.** Syncing cameras and separate audio is core assistant-editor work. Should the tool say how it synced each clip (waveform, timecode, slate) and flag the ones it isn't sure of?
4. **Reasons that can be checked.** An AI's reason can sound right and still be wrong. Should each reason point at something the editor can verify, such as a timecode or a line of the transcript?
5. **Tests that give the same answer twice.** "Flags the decisions it is unsure of" (3.3) and "only that decision changes" (5.1) are hard to pass or fail cleanly. What test would you run?

## Conformance

A tool **meets v0.1** when it meets every MUST. For each rule, a self-assessment says **Meets / Partly / Doesn't / Not applicable**, with the version tested and the date.

Self-assessments from any tool maker are welcome, by email or as pull requests in `assessments/`. They are published as submitted, with the date. Comparative claims about other people's tools are not accepted here; each maker speaks for their own.

## What this standard is not

- It isn't a certification and there is no badge.
- It doesn't judge taste. Two cuts can meet every rule and one can still be better.
- It isn't finished. It's a draft so editors can argue with it.

## How it changes, and who decides

Send any rule you'd change, add or delete, with an example from real work if you have one. Changes are listed in `CHANGELOG.md` with the name of whoever proposed them (or "anonymous" if you prefer).

Until version 1.0, I edit the text and decide what goes in, and every decision is recorded in the changelog with its reason. Before 1.0 I want the editors who contribute to share that decision. Version 0.2 follows once the first round of comments is in, early in 2027.

## Licence

The text of this standard is released under **Creative Commons Attribution 4.0 (CC BY 4.0)**. Anyone can copy, adapt, translate or build on it, including in commercial work, as long as they credit "The AI Assistant Editor Standard, v0.1" and link to this page.

## Disclosure

I make Cutler, a tool this standard covers. Cutler's own self-assessment is in `assessments/cutler.md`, and it doesn't meet every rule yet. The rules describe outcomes for the editor, not how any tool should be built, so any tool can meet them its own way.

---

*Erik Lindgren · editor · Cascais, Portugal · erik@miracontents.com*
