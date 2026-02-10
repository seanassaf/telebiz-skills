# conference-attendee-finder

Find people attending a specific conference by searching across your Telegram group chats.

## What it does

This skill systematically searches your Telegram groups for mentions of a conference and compiles a structured list of attendees with their contact details, project info, and the context in which they mentioned the event.

## Usage

**Automatic** - Claude detects when you're looking for conference attendees:
```
Who's going to ETH Denver?
Find people attending Consensus 2026
Search for Token2049 attendees
```

**Direct invocation**:
```
/conference-attendee-finder Consensus Hong Kong
```

## Output format

The skill produces a structured attendee list:

```
Conference: ETH Denver 2026
Total Contacts Found: 12

1. Name: Jane Smith
   Handle: @janesmith
   Project: DeFi Protocol
   Context: "See you all at ETH Denver next week!"
   Found in: Crypto Builders Group

2. ...
```

## How it works

1. Confirms the conference name and variations with you
2. Searches all your Telegram group chats for conference mentions
3. Identifies attendees based on direct mentions, logistics talk, scheduling, and hashtags
4. Collects name, handle, project, context, and source group for each person
5. Presents the list for your review

## Telebiz MCP setup

To register as a native Telebiz skill:

```
Skill type: tool
Context: When the user asks to find people attending a conference, search for conference attendees, or get a list of conference participants
```

## Rate limits

The skill includes built-in rate limit management:
- 2-3 second delays between group searches
- 30 second pause if rate limited
- Progress updates every 5-10 groups
