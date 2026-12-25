# Vertov for Claude

Vertov is a screen recorder that gives every recording a share link, a transcript and a summary. This plugin connects Claude to your Vertov workspace and adds 16 skills for working with your recordings.

## What it does

- Reads a recording as a timestamped brief of what was shown and said, so you can say "fix the bug in this video" or "follow the steps in this recording".
- Finds the recording where something was said, with the exact quote and the moment.
- Writes bug reports, SOPs, meeting notes, handoffs, changelogs and step-by-step guides from a recording.
- Reviews a recording and gives timestamped feedback.
- Edits a video from a plain request, removes filler words and long pauses, and adds captions in another language. It shows you an edit before applying it.
- Shows who watched a video, and can remind the teammates who haven't.
- Records a narrated tutorial of your own web app, and records it again after the app changes.
- Uploads a video file, or copies one from a public address, and gives you its share link.

## Signing in

You need a Vertov account. There is a Free plan. Watch reports, reminders, caption translation and some edits need a paid plan or a trial. The first time Claude uses Vertov, your browser opens Vertov, where you sign in, pick a workspace and choose Allow. To disconnect later, open Settings in Vertov, then Agents, then Connected apps.

Say "Help me get started with Vertov" to begin.

## What it runs and connects to

The plugin is 16 instruction files and the address of one remote server, `https://vertov.app/mcp`, run by KMF Ventures. It has no hooks and no scripts, and it installs nothing.

Claude sends that server what a request needs, such as a search, the video to read, a file you choose to upload or the text of a comment. The server returns titles, summaries, transcripts, documents and share links from the workspace you chose, and only for videos you could already open there.

## What the tools can change

- **Publish:** uploading or copying a video creates a share page. Anyone with the link can watch it unless you or your workspace limit who can.
- **Send:** a comment is posted as you, and everyone who can watch the video sees it. A reminder emails teammates who haven't watched a video.
- **Edit and replace:** edits and clean-up change the video and can be undone. A new document or step-by-step guide replaces the earlier one of the same kind.
- **Record:** workspace owners and admins can record tutorials of their own verified web app. Those steps click and submit forms there, signed in with a demo account.

No tool deletes videos or changes who can see an existing one.

## AI-written documents

When you ask for a document from a recording, Claude can pass the request to Vertov, and Vertov has another AI model write it from the transcript. Vertov runs this step on its own servers and sends the transcript to its AI providers: Anthropic and OpenAI, or Mistral for paid workspaces on eu.vertov.app. Titles, summaries, chapters and guides are written the same way. What Vertov keeps, and for how long, is in the [privacy policy](https://vertov.app/privacy).

## Help

[Tool reference](https://vertov.app/docs/mcp) · [Support](https://vertov.app/support) · hello@vertov.app · [Terms](https://vertov.app/terms)
