# Cutler · self-assessment against the AI Assistant Editor Standard v0.1

Assessed by the maker, Erik Lindgren, on build **623**, 30 November 2026. Final Cut Pro export unless noted. "Fixed" means fixed in the build and covered by tests; where it hasn't been re-checked on a real Mac or on the reporter's own footage, that's said.

| Rule | Status | Notes |
|---|---|---|
| R1 Editable timeline | **Partly** | Final Cut timeline on the original media, every cut adjustable. Square (1:1) source now keeps its shape and stills are fitted, not cropped (620). A recorder's lavalier track now lands inside the multicam clip (602). Neither is confirmed on a real Mac yet. Premiere Pro and DaVinci Resolve export are in beta. |
| R2 Reasons | **Partly** | Every row of the paper edit carries a reason. What was passed over is recorded only when the editor uses Compare takes or elects a take; the AI doesn't write alternatives itself yet. |
| R3 What it perceived | **Partly** | Unreadable files are listed with the reason on the scan card, and the AI's notes give counts (clips, clips with speech, segments described). A Finder alias is now named as an alias with what to do (615), but not followed. Missing: one per-clip coverage report (speech not transcribed, frames looked at), and unsure decisions are listed only when the editor asks. |
| R4 Footage stays | **Partly** | Media is read where it is and never copied or uploaded. Transcription runs on the Mac; picture analysis can run on the Mac (32 GB+). **Doesn't meet 4.2 yet:** transcripts and frame sheets are read by the AI the editor connects (Claude or ChatGPT), and the first-run screens don't say so before the first run. On the build list, not built yet. |
| R5 Last word, nothing destroyed | **Partly** | Changes in plain language apply row by row. A stopped paid analysis now resumes and keeps finished clips (600). **Misses 5.4 (a SHOULD):** each export gives the event and project new IDs, so Final Cut imports it as a new event with new multicam clips, and changes made to the earlier multicam don't carry over. |
| R6 Cuts respect speech | **Meets as built (615)** | Edges follow the words and keep the whole sentence; an in or out point inside a spoken word is refused. Not yet re-tested on the footage of the editor who reported it. |
| R7 Costs stated | **Meets as built (600)** | Estimate before a paid picture pass; a run stopped at its limit resumes without billing finished clips again. How close estimates are to real cost hasn't been measured yet. |
| R8 Learnable | **Partly** | The brief is saved with the project and every row has a reason; alternatives are rarely recorded (see R2). |

**Overall: doesn't meet v0.1 yet.** The MUST gaps are R4.2 (saying what leaves the Mac before the first run) and R3.1/R3.3 (a per-clip coverage report, and flagging unsure decisions without being asked). The SHOULD gap that costs editors most is R5.4 (stable multicam identity across exports). All are on the build list.
