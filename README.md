# Snickr

**Collaboration app · NYU Database Systems team project**

Snickr puts workspaces, channels, messages, and shared files in one web app. It handles the pieces that make a conversation useful later, including channel search, contextual notifications, image text, and voice transcription.

My teammate and I designed the relational schema and the backend architecture together, starting from the ER diagram in our report. On top of that shared design, I redesigned the application shell and chat UI, built the direct-message starter, refined the media and OCR workflows, and improved cross-platform setup and timestamp handling. The team built the surrounding collaboration system, including authentication, workspace administration, invitations, messages, and search.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white) ![Jinja](https://img.shields.io/badge/Jinja-B41717?style=flat&logo=jinja&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=flat&logo=javascript&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-663399?style=flat&logo=css&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white) ![psycopg2](https://img.shields.io/badge/psycopg2-4169E1?style=flat) ![Tesseract OCR](https://img.shields.io/badge/Tesseract%20OCR-3C3C3C?style=flat)

[System architecture](#system-architecture) · [Tech stack](#tech-stack)

![Snickr channel with workspace navigation, a conversation, and a message composer](public/assets/channel.webp)

*The channel view from my redesign, running against a fresh PostgreSQL database with fictional accounts and content.*

## My contributions

My teammate and I designed the schema and backend architecture together. The team built the Flask blueprints, authentication, invitations, messaging, search, and the first OCR and transcription paths. My individual work changed how the app looks and behaves around that core.

| Area | What I changed |
| --- | --- |
| Schema and backend architecture | Designed the ER model with my teammate, covering strong and weak entities, workspace and channel membership, invitations, notifications, and media, and the backend structure built on it. |
| Interface redesign | Replaced the dark theme across all 19 templates with a light glass design system, merged two navigation columns into one icon dock, widened the channel panel, and brought the channel header into the main conversation stage. |
| Direct-message starter | Added a workspace-member search endpoint and a sidebar search box. Selecting a member reuses the existing DM route, so it opens an existing conversation or creates the direct channel. |
| Media and OCR | Added pre-send voice transcription, custom voice playback, image upload status, and an OCR availability indicator. Kept open OCR panels and image positions stable during feed polling, and wrote a backfill script that runs OCR on existing image messages. |
| Document labels | Stored uploads under generated names while showing the sanitized original filename when a document has no caption. |
| Timestamps and search | Set PostgreSQL sessions to UTC, rendered exact-time tooltips in the viewer's timezone, and restored the channel search field after the new navigation covered it. |
| Cross-platform setup | Moved Whisper and Torch into an optional requirements file, added a runtime availability check with a clear unavailable response, and updated setup for macOS, native Linux, and WSL. |

## Product and interaction design

### Workspaces, channels, and direct messages

The workspace switcher stays separate from the channel list, so a person moving into a different project can tell which group owns the current conversation. The channel view gives the conversation the most room while keeping search, settings, and the composer available. Public, private, and direct channels have different discovery and membership behavior.

I added the direct-message starter to let a person find an existing workspace member and begin a conversation from the channel workspace. The server checks the workspace relationship and looks for an existing direct channel before creating another one. PostgreSQL also enforces the two-person limit on direct channels. Invitations keep an explicit pending, accepted, or declined state. An acceptance trigger inserts the channel membership when the invitation changes state.

![Snickr direct-message starter showing a result from the current workspace](public/assets/dm-starter.webp)

### Search as a way back into the conversation

The case-insensitive substring search runs across the channels the viewer has joined, ordered by the newest results. A result identifies the channel and points to the original message. The UI preserves the query in the URL so a search can be revisited. Opening a result uses the same channel view as ordinary conversation, with the matching message highlighted.

![Snickr search results pointing to messages in the design-review channel](public/assets/search.webp)

### Media and OCR

The message composer supports images, voice memos, and documents. The upload handler checks the media category and size, stores the file under a generated identifier, and creates a media record and message. When a document has no caption, its display label uses the sanitized original filename. Images go through Tesseract on a best-effort basis. Extracted text is stored with the message and can be expanded on demand in the conversation.

![Snickr image message with its extracted checklist text expanded](public/assets/ocr.webp)

*An original Snickr channel view showing a fictional exhibition checklist and its extracted text.*

Voice transcription is requested separately. The app imports Whisper lazily and reuses a saved transcript. Messaging, uploads, and image OCR stay available without the optional voice inference dependencies.

## System architecture

```mermaid
flowchart LR
    Browser["Browser · Jinja HTML, CSS, JavaScript"] --> Flask["Flask app factory"]
    Flask --> Channels["Workspaces, channels, messages, and search"]
    Flask --> Accounts["Accounts, invitations, notifications, and profiles"]
    Channels --> Postgres["PostgreSQL · members, messages, and tags"]
    Accounts --> Postgres
    Channels --> Storage["Local media · generated storage names"]
    Storage --> OCR["Tesseract · best-effort image text"]
    Storage --> Voice["Whisper · on-demand voice text"]
    OCR --> Postgres
    Voice --> Postgres
```

The app uses server-rendered Jinja for navigation and first paint, then JavaScript for interactive work such as posting messages, polling for updates, searching, voice recording, and opening notifications. Flask blueprints group corresponding routes by feature. The data access layer pools connections with psycopg2 and returns named records.

The relational model keeps workspace membership, channel membership, invitations, and message mentions separate. Message and upload handlers check channel membership before working with a conversation. Mention handling adds records for eligible recipients, while the notification drawer can take them back to the conversation.

## Relational design

My teammate and I began with the ER diagram below and the SQL queries for it, then extended the model into a full web application.

![Snickr entity-relationship diagram with users, workspaces, channels, messages, invitations, notifications, tokens, and media uploads](public/assets/er-diagram.webp)

*The ER diagram from our final report. Weak entities such as channels and invitations have double borders.*

 The channel-membership table references both the channel and its corresponding workspace membership. Removing workspace access cascades to the related channel memberships. Message authorship stays attached to historical messages.

The web application introduced a single message ID because search links, notification payloads, mention rows, and transcription endpoints all need to refer to the same message. Indexes on channel and author timestamps still serve the time-ordered views. A separate mention table lets notification and mention queries use recipient records directly.

| Change | Database responsibility |
| --- | --- |
| Channel invitation accepted | A trigger adds the channel member inside the invitation update transaction. |
| Participant added to a direct channel | A trigger enforces the two-person limit. |
| Participant leaves a direct channel | A trigger removes the direct channel. |
| Verification or password reset token used | The account update and token consumption run in one transaction. |

## Engineering decisions

| Decision | Design |
| --- | --- |
| A shared application shell | Use Jinja for the workspace, user navigation, notification drawer, and channel hierarchy. Keep interactive behavior in feature-level JavaScript. |
| Consistent cross-platform timestamps | Set PostgreSQL connections to UTC, normalize legacy timestamp values at the API boundary, and render precise hover timestamps in the viewer’s timezone. |
| Original document labels and unique storage keys | Use generated names for stored files while showing readable filenames or captions in the message. |
| Separate voice inference from installation | Install Whisper from an optional requirements file and load it only on transcription requests. The core Flask and OCR setup then works on macOS, native Linux, and WSL without a model runtime. |

## Tech stack

| Area | Tools |
| --- | --- |
| Server and templates | Python, Flask, Flask-WTF, Flask-Mail, Jinja |
| Browser | HTML, CSS, JavaScript, MediaRecorder |
| Persistence | PostgreSQL, SQL, psycopg2 |
| Media | Tesseract OCR, pytesseract, Pillow, optional Whisper, FFmpeg |
| Account flows | bcrypt, token-based email verification and password reset, Flask sessions |

## Verification

The team demo covered multiple workspace and account states, including stale invitations, mention notifications, private channel access, bookmarkable search, image OCR, and voice messages. Against a fresh PostgreSQL database, I checked sign-in, a bookmarkable search and message jump, refusal of a private channel and its message feed to a non-member, reuse of the same direct channel on a repeated request, and Tesseract extraction from the checklist image shown above.
