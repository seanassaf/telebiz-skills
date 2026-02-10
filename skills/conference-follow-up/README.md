# conference-follow-up

Automatically identify and follow up with people you met at a conference.

## What it does

This skill scans your recent Telegram DMs to find conference contacts, generates personalized follow-up messages, and sends them with your approval.

## Usage

**Automatic** - Claude detects when you want to follow up after an event:
```
Follow up with people I met at Consensus
Reach out to my conference contacts from last week
Find my recent networking chats
```

**Direct invocation**:
```
/conference-follow-up
```

## How it works

1. **Scans recent DMs** (default: past 7 days) for conference-related conversations
2. **Flags contacts** based on signals like "great to meet you", shared photos, event mentions
3. **Shows you the list** for review - add or remove contacts before sending
4. **Generates follow-up messages** using a friendly template with your project info
5. **Sends messages** with 3-second delays between each, tracking delivery

## Message template

```
Hey [Name],

It was great meeting you at [Conference Name]!

Here's some more info about what we're building - [Your project link]

Would love to chat sometime soon and catch up!

[Your Name]
```

You can customize the message before sending.

## Telebiz MCP setup

To register as a native Telebiz skill:

```
Skill type: tool
Context: When the user asks to follow up with conference contacts, reconnect with people they recently met, or send post-conference messages
```

## Safety

- Never sends messages without your explicit approval
- Shows the full contact list and message preview first
- Respects Telegram rate limits (3s delay between sends)
- Reports back with a summary of all sent messages
