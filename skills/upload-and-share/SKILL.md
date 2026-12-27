---
name: upload-and-share
description: "Upload a video file to Vertov, or copy one from a public address, and return its share link with a transcript and summary to follow. Use when the user wants to share a video, host a screen recording, get a link for an MP4 or WebM file, or move a video into a Vertov space."
---

# Turn a video into a share link

## Add the video

- **A file in the chat, up to about 15 MB:** call `upload_video` with the file, its format, its length if known and a short title.
- **A public address of an MP4 or WebM file:** use the Vertov tool that copies a video from a public address, with that address and a title. It returns the share link at once; the copy, transcript and summary finish in the background.
- **A larger file:** ask the user to upload it in Vertov, then carry on from its share link.
- **Anything else:** ask for a file or a public address.

Add the video once. Never start the same upload twice.

## File it

If the user names a team space, call `list_spaces` and pass that space's id as `space_id`. Otherwise the video goes to their library.

## Report

1. Give the share link. Say that anyone with the link can watch it unless the workspace limits videos to members, and that they can change that from the video's Share menu.
2. Call `get_video` once. If it is ready, add a one-line summary. If not, say the transcript and summary appear in a minute or two and offer to check again.

## Rules

- Upload only what the user asked to share.
- If a tool returns an error, tell the user what it said in plain words and what they can do next.
