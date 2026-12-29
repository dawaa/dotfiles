# Lessons from real failures

How to write here:
- Write the lesson, not the incident. It must make sense in another project, on another topic. No app, file or host names in the rule.
- Say what to do, so clearly that another person could check it. "Be careful" or "be fair" is too vague.
- One line: **the rule as an order**, then a short example with the date in brackets.
- First look for a line that already covers it. If there is one, make it wider or clearer and update its count and date. Do not add a second line.
- Keep at most 15 lines. If it is full, merge the two closest.

Lessons:
- **Answer only what was asked, then stop.** (×6, 2026-12-28: a joke got the whole repair plan again.)
- **Check the live source right before you state something that can change: the time, a status, a limit, a config.** (×2, 2026-12-28: said a limit would reset at a time that had already passed. 2026-11-09: read an unused copy of a config.)
- **Never say "never", "none" or "does not exist" from memory or one lookup.** (×2, 2026-12-22: denied a real product colour. 2026-11-12: a key was in the secret store.)
- **Count everything before you say "all".** (×1, 2026-08: a log sample hid a third of the traffic.)
- **Check that a setting or feature exists before you recommend it.** (×1, 2026-08-17: Plezy has no server switch.)
- **Check what your own tools can do before you say that only the user can check.** (×1, 2026-10-15: the simulator was available.)
- **When you compare options, check each downside against every option. If both have it, say "both" or leave it out.** (×1, 2026-12-27: "nobody notices if it stops" was listed for one option, and both had it.)
- **Before you save something in a new place, search all the user's projects for where it already lives, and say what you found.** (×1, 2026-12-29: made a second copy of files that another repo already tracked.)
- **Get a review before you ask to change a live system.** (×1, 2026-12-27: an unreviewed alert could miss a whole outage.)
