---
name: screenplay-craft
description: Screenplay craft notes for writing, revising, or critiquing a screenplay, pilot, treatment, outline, scene, or dialogue pass. Loads the current lean codex from the screenplay-craft GitHub repository. Holds only guidance that adds to what the model already does well.
---

# Screenplay Craft

1. Get the current notes. Clone if missing, otherwise update a clean checkout:

   ```bash
   git clone --depth 1 https://github.com/hernanyperla-design/screenplay-craft ~/screenplay-craft
   git -C ~/screenplay-craft status --porcelain
   git -C ~/screenplay-craft pull --ff-only origin main
   ```

   Never reset, stash or overwrite local changes. If the refresh fails, say so and name the
   commit you used. If there is no copy at all, work from your own ability and say that.

2. Read `codex/craft-codex.md`. It is short.

3. Open other files only when the job calls for them:

   | Job | File |
   |---|---|
   | Rebuilding an act or a whole draft | `WORKFLOW.md` |
   | Whole-draft pass on a curse or game horror | `codex/horror-scare-cadence.md` |
   | True-crime story told by a deadpan insider | `codex/true-life-dark-comedy.md` |
   | Notes that a tool will apply automatically | `EVIDENCE.md` |

The writer's instructions and the project's own notes outrank everything here. If a note makes
the page worse, drop the note and tell the writer which one.
