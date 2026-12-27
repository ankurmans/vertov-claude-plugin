---
name: update-tutorials
description: "Record a Vertov app tutorial again after the product changed, keeping the same link, embeds and comments if the user wants. Use when the user says the UI changed, a tutorial or demo video is out of date, or after shipping a change that a recorded tutorial shows."
---

# Update a tutorial after a change

1. Find the tutorial: the user's link, or `list_videos` with its title. You need the job id of the earlier run; `get_tutorial_job` shows its state and which steps were verified.
2. If the change moved or renamed things, call `inspect_app_page` on the affected pages first. The earlier steps may no longer match; if so, plan the new steps and record a new tutorial instead.
3. Repeating a run replays the same steps in the app with its demo account, so it can change data there again. Ask for approval.
4. Ask whether the new video should replace the old one. With `replace: true` it keeps the same link, embeds and comments, and the old version is kept as a revision. Otherwise it makes a new video.
5. Call `rerecord_tutorial` with the earlier job id, then follow the new job with `get_tutorial_job` until it finishes.
6. Give the video link and any step that was not verified on screen.

Workspace owners and admins only.

## Rules

- This works only on the app that the workspace added to Vertov and proved it owns.
- If a tool returns an error, tell the user what it said in plain words and what they can do next.
