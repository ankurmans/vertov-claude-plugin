---
name: who-watched
description: "See who watched a Vertov recording, how much of it they watched and which teammates haven't, or get a digest of plays across the user's recent videos; then remind the people who haven't watched, after the user agrees. Use when the user asks who watched, how a video is doing, for view stats, or to nudge teammates to watch."
---

# See who watched

## One video

1. Find the video: use a pasted link, or call `list_videos` and ask if two could match.
2. Call `get_watch_report` with the video. Report plays, the average share watched, who watched and how much, and which teammates haven't watched yet.

## Recent videos

Call `get_watch_report` with no video and `days` set to the period the user wants (7 by default). Workspace owners and admins can add `workspace: true` to include everyone's videos. Write a short digest, most-watched first.

## Remind the rest

1. Show the user who would get an email, and ask for their approval.
2. Call `remind_unwatched` with the video and the approved teammate ids. Each person gets at most one reminder a day.
3. Say who was reminded, who was not, and why.

Watch reports and reminders are part of Insights, a paid feature with a 14-day trial. Only the video's owner or a workspace manager can read a video's report. If the tool refuses, say why in plain words.

## Rules

- Never email anyone without the user's yes in this conversation.
- If a tool returns an error, tell the user what it said in plain words and what they can do next.
