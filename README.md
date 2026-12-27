# Vertov for Claude

Vertov is a screen recorder that gives every recording a share link, a transcript and a summary. This plugin connects Claude to your Vertov workspace and adds 16 skills for working with your recordings.

## What it does

- Reads a recording as a timestamped brief of what was shown and said, so you can say "fix the bug in this video" or "follow the steps in this recording".
- Finds the recording where something was said, with the exact quote and the moment.
- Writes bug reports, SOPs, meeting notes, handoffs, changelogs and step-by-step guides from a recording.
- Reviews a recording and gives timestamped feedback.
- Edits a video from a plain request, removes filler words and long pauses, and adds captions in another language. It shows you an edit before applying it.
- Shows who watched a video, and can remind the teammates who haven't.
- Records a narrated tutorial of one web app that your workspace has proved it owns, and records it again after the app changes.
- Uploads a video file, or copies one from a public address, and gives you its share link.

## Signing in

You need a Vertov account. There is a Free plan. Watch reports, reminders, caption translation and some edits need a paid plan or a trial. The first time Claude uses Vertov, your browser opens Vertov, where you sign in, pick a workspace and choose Allow. To disconnect later, open the Agents section in Vertov, then Connected apps.

Say "Help me get started with Vertov" to begin.

## What it runs and connects to

The plugin is 16 sets of written instructions and a connection to one remote server: Vertov's own, run by KMF Ventures. It runs no code on your computer.

Claude sends that server what a request needs, such as a search, the video to read, a file you choose to upload or the text of a comment. The server returns titles, summaries, transcripts, documents and share links from the workspace you chose, and only for videos you could already open there.

## What the tools can change

- **Publish:** uploading or copying a video creates a share page. Anyone with the link can watch it unless you or your workspace limit who can.
- **Send:** a comment is posted as you, and everyone who can watch the video sees it. A reminder emails teammates who haven't watched a video.
- **Edit and replace:** edits and clean-up change the video and can be undone. A new document or step-by-step guide replaces the earlier one of the same kind.
- **Record:** workspace owners and admins can record tutorials of their own verified web app. Those steps click and submit forms there, signed in with a demo account. The limits are below.

No tool deletes videos or changes who can see an existing one.

## What the tutorial recorder can and cannot do

The recorder makes tutorial videos. It is not a general web browser for Claude.

- **One app only:** a workspace adds one web app, and Vertov records it only after the workspace proves it owns that app's domain.
- **No other sites:** Vertov's server refuses every page outside that app. A step that would leave it is blocked, and the recording stops.
- **A short list of steps:** open a page of the app, click, type text, choose an option, scroll, press a basic key such as Enter, and wait. It cannot run code.
- **A demo account:** it signs in with the demo account that a workspace owner or admin saved in Vertov. Claude never receives those sign-in details.
- **Your approval:** Claude shows you the steps and the narration, and asks before it records.

Copying a video from a public address only copies that one video file into your library. It does not sign in, click or type anywhere.

## AI-written documents

When you ask for a document from a recording, Claude can pass the request to Vertov, and Vertov has another AI model write it from the transcript. Vertov runs this step on its own servers and sends the transcript to its AI providers: Anthropic and OpenAI, or Mistral for paid workspaces in Vertov's EU region. Titles, summaries, chapters and guides are written the same way. What Vertov keeps, and for how long, is in Vertov's privacy policy, which this listing links to.

## Help

The tool reference and the support page are linked from this listing and from the Vertov website.
