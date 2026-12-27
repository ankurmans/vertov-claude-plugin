---
name: record-app-tutorial
description: "Record a narrated tutorial or product demo video of the one web app that the user's workspace added to Vertov and proved it owns, using the app's demo account. Use when the user asks for a product demo, a tutorial video, an onboarding video or a how-to video of their app. Works on that app only, never on another website. For workspace owners and admins."
---

# Record a tutorial of your app

The app must be added and verified in Vertov, in the Agents section under Your app, with a demo account. If a tool says it isn't, tell the user where to add it and stop.

## Plan the steps

1. Ask what the tutorial should show and who it is for, if the user hasn't said.
2. Call `inspect_app_page` for each page the tutorial visits, starting at the first page of the app. Take button, link and field names from the accessibility tree it returns. Never invent a target.
3. Write the steps: a goal, one or two sentences of narration, the actions and what must be on screen after. Keep it under about two minutes.
4. Show the user the steps and narration. Recording clicks and submits forms in their app, which can change data there, so it runs only on the demo account. Get their yes before recording.

## Record

1. Call `record_tutorial` with a title and the approved steps.
2. Follow the job with `get_tutorial_job` until it finishes. Check every half minute or so, and report progress if it takes a while.
3. When it is done, give the video link and say which steps were verified on screen. If a step failed, show the failure, fix that step with `inspect_app_page`, and ask before recording again.

The video is saved with workspace-only access. Sharing it more widely is the user's choice from the video's Share menu.

## Rules

- Use these tools only to make a tutorial video of the verified app. Vertov refuses every page outside it, so if the user asks for another website, say that this can't be done.
- Run only steps the user approved, on the demo account.
- If a tool returns an error, tell the user what it said in plain words and what they can do next.
