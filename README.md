# Makén design automation

An n8n workflow that runs a queue of design edits against the Makén project in Google Stitch, checks every result with Gemini, and keeps only the ones that pass. Built in December 2026\.

## The problem

The Makén site is designed in Google Stitch. The project holds more than 100 screens, and many of them are iterations of the same hero. Changing one thing, such as a subheadline, means running the same loop by hand: type the change prompt, wait for Stitch to redraw the screen, look at the image, decide whether it is right, and repeat if it is not.

Two things make that loop expensive. Stitch does not return the same result twice for the same prompt, so an edit that worked yesterday can come back broken today, and every single result has to be checked by eye. And the loop leaves no record: by the time a screen is finished, nothing says how many attempts failed, what the failures looked like, or which prompt produced the version that was kept.

Multiply that by one section, then by a project of 100+ screens, and most of the time goes into watching and re-checking instead of designing.

![Manual loop compared with the automated loop](images/manual-vs-workflow.png)

## Why automate instead of doing it by hand

The checking cannot be removed. Stitch is unreliable, so something has to look at each result. The real choice is who looks, and how.

- Doing it by hand means one person sitting through every attempt. That is the part that does not scale, and it stops the moment you look away.  
- Automating turns "look at the image and decide" into a written criterion per item, the `done_when` field. A written criterion is repeatable: the same check runs on item 1 and on item 40, and someone else can read it and disagree with it. A glance cannot be reviewed.  
- The queue makes the work interruptible. A section can be described once and left running, instead of needing a fresh sitting per screen.  
- It gives failures a place to live. That record is not built yet (see What is still open), but the queue plus the per item result is the structure it needs.

What automation does not do is make Stitch faster. Each edit still takes as long as Stitch takes. The time it gives back is the watching, checking and retyping, not the drawing.

## How the workflow works, node by node

| \# | Node | What it does |
| :---- | :---- | :---- |
| 1 | Start | Manual trigger. |
| 2 | Get projects | MCP call to Stitch. Returns the project id. |
| 3 | Get screens | MCP `list_screens`. Lists every screen in the project. |
| 4 | Queue (Code) | Builds the work list. Each item carries `screenId`, `change` (the one edit to make) and `done_when` (the sentence the result is judged against). |
| 5 | Loop Over Items | Batch size 1, so each screen goes through the chain on its own. |
| 6 | Apply change | MCP call to `edit_screens`. Sends `projectId`, a prompt built from the item's `change`, and `selectedScreensIds` as a one element array built from `screenId`. |
| 7 | Extract image link (Code) | Reads the edit response and pulls out the new screen id and the image download URL. |
| 8 | Download image (HTTP Request) | Fetches the image bytes. |
| 9 | Make image file (Code) | Turns the base64 body into a binary image so later nodes treat it as an image. |
| 10 | Analyze an image (Gemini 3.5 Flash Lite) | Sends the image and `done_when`, and asks for exactly two lines: `VERDICT: YES` or `NO`, then `REASON:` one short sentence. |
| 11 | Verdict (Code) | Parses the response into `verdict` and `reason`, defaults an unrecognized verdict to `NO` and a missing reason to an empty string, creates a timestamped `n8n-YYYYMMDD-HHMMSS.jpg` filename, and keeps the image attached. |
| 12 | IF verdict \= YES → Google Drive | Only `YES` results reach the upload node, which uses the generated filename. The Drive upload is wired but not verified end to end. |
| 13 | Back to Loop Over Items | The last node returns to the loop, which starts the next item. |

Two things learned while wiring it, both worth keeping:

- `edit_screens` returns a new screen with a new id, and the image URL comes back inside its own response. A separate `get_screen` call is not needed, and the original screen is not modified in place.  
- The MCP node's default timeout of 60 seconds is too short. Stitch edits ran longer, the node failed with `MCP error -32001 Request timed out`, and raising the timeout to 300000 ms fixed it. That is a real property of the loop: one edit can take minutes.

## What was verified, and how

- The whole chain ran end to end on one screen: queue item, `edit_screens`, new image, download, Gemini verdict, back to the loop. The edit returned a new screen with a new image, and the loop carried that image through to the judge.  
- The gate discriminates. The same image was judged twice. Against the true criterion ("the hero shows a single-line subheadline under the main headline, with no three-line paragraph there") Gemini returned `VERDICT: YES`. Against a deliberately false criterion ("is there a red button in the hero section?") it returned `NO`, and named what it saw instead: the Get started button is black with white text. A judge that only ever agrees is worth nothing, so this was the test that mattered.  
- The verdict format holds. The parser reads `VERDICT` and `REASON`; if it cannot find a valid `YES` or `NO`, it defaults to `NO` rather than passing the result.

![The evaluation gate returning YES on a correct result and NO on a wrong one](images/gate.png)

## What is still open

- **Logging every attempt.** Right now a failing item leaves nothing behind: no row saying which screen failed, what Gemini said, or how many attempts it took. This is the next thing to build, and it is what turns the loop into evidence.  
- **Saving passing images to Drive.** The upload node sits after the verdict gate, so only YES results would be kept, but the Google Drive OAuth credential was still being set up and that step has not run end to end.  
- **Cost per run in Stitch credits.** Not measured. The workflow does not count edits, and no credit figure is quoted here because none was read from Stitch.  
- **A real batch.** Everything above ran on one or two items. A full section, unattended, with failures recorded, has not been run.  
- **Time saved.** Projected, not measured. The projection rests on how long manual revision was taking: prompt, wait, look, judge, retry. There is no end to end timing of manual versus automated work on the same set of screens, and no percentage is claimed. Any figure quoted before that measurement would be a guess.

## How to reuse it

- The workflow is one JSON file exported from n8n (three dot menu, then Download). Credentials are not inside it: n8n stores those separately. Do not commit keys.  
- Import the JSON into any n8n instance, then reconnect three things: the Stitch MCP credential, the Gemini credential, and, once it exists, the Google Drive credential.  
- Change the project id in the MCP nodes to the project you want to edit.  
- Replace the Queue node's items. Each item needs exactly three fields: `screenId`, `change`, `done_when`. `done_when` is the one that decides whether the whole thing works, so write it as a sentence someone could disagree with ("the hero shows X and no Y"), never as a feeling ("looks better").  
- Keep batch size 1\. Bigger batches push several edits through at once and hit the MCP timeout.  
- Set the MCP node timeout to 300000 ms before the first run.  
- Leave out of the queue any screen that must not be touched. The loop only edits the items it is given.  
- It runs on n8n Community, self hosted or on GitHub Codespaces. Community has no per user limit, which matters if a small team shares one instance.