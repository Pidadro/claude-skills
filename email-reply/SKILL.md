---
name: email-reply
description: "Check Gmail for emails that need replies and draft responses in the user's voice and tone. Use when user types /email-reply or asks to check emails and draft responses."
---

# Email Reply Drafter

Check the user's Gmail inbox, identify messages that need a response, and draft replies in their voice.

## Process

Work through these steps in order:

### 1. Establish the user's voice

Before drafting anything, check for a CLAUDE.md file in the current project directory. If one exists, read it for voice/tone instructions. If not, note that you will infer voice from the email thread context (match the user's prior emails in the thread when available, or default to: warm but concise, professional, direct, first-person).

### 2. Open Gmail

Use the browser tools to navigate to https://mail.google.com. If the user is not already logged in, ask them to log in and confirm when ready.

### 3. Scan the inbox

Look for emails that need a reply — specifically:
- Emails with a direct question addressed to the user
- Emails awaiting a decision or confirmation
- Emails from real people (not newsletters, automated alerts, or marketing)
- Threads where the user's email was the last received, not the last sent

Ignore: newsletters, automated notifications, promotional mail, threads where the user already replied last.

List what you find in a brief numbered summary before drafting anything. Ask the user to confirm which ones to draft replies for, or say "all of them" to proceed.

### 4. Draft replies

For each selected email:

- Read the full thread for context
- Draft a reply in the user's voice (see Step 1)
- Keep replies appropriately concise — match the length and formality of the original
- Address every question or point raised
- Sign off naturally (e.g., "Davis" or however they typically close)

Present each draft clearly labeled:

```
--- DRAFT: Reply to [Sender Name] ---
Subject: Re: [Subject]

[Draft body]
---
```

### 5. Confirm before sending

After presenting all drafts, ask the user:
- Which drafts to send as-is
- Which need edits (apply edits inline and confirm again)
- Which to discard

Do NOT send any email without explicit user confirmation for that specific message.

### 6. Send approved replies

For confirmed drafts, use the browser tools to open the reply compose window in Gmail, paste the draft, and send. Confirm each send with the user.

## Voice Guidelines (defaults if no CLAUDE.md)

- Warm but not effusive — no "Hope this finds you well!" openers
- Direct and clear — say what needs to be said without padding
- First-person, natural — sounds like a real person wrote it, not a template
- Match formality to the sender — more formal for professional contacts, relaxed for personal ones
- Sign with "Davis" unless context suggests otherwise

## What to Avoid

- Do not fabricate information the user hasn't provided
- Do not make commitments (meetings, deadlines, promises) without the user confirming the specifics
- Do not send any email without explicit per-message approval
- Do not summarize newsletters or marketing emails as needing replies
