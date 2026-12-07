# PM Agent Team Guide

## Purpose

The PM agent is a chat-first way for the team to capture work updates and answer summary questions later.

In v1, the goal is simple:

- team members add meaningful work updates in chat
- the updates are stored with the logged-in user
- Kevin can ask what a person or the whole team worked on over a time window

This is not a board tool in v1. It is a persistent PM memory tool.

## Who Can Use It

The PM agent is limited to an allowlisted rollout group.

If you are in the rollout group, use the PM agent with the explicit command:

```text
/pmagent
```

Do not expect normal chat messages to route into PM automatically. In v1, PM usage should be explicit.

## End-To-End Flow

### 1. Log in

Sign in with your normal work account.

The system uses your authenticated identity to:

- attribute updates to you
- support person-specific summaries later
- show names like `Kevin Clarke` or `Abhishek Sirigi` in results when available

### 2. Add your update with `/pmagent`

Start every PM message with:

```text
/pmagent
```

Example:

```text
/pmagent I worked on PM rollout websocket trace cleanup today. It is blocked by inconsistent assistant logs.
```

### 3. The PM agent stores the update

When the update contains useful PM information, the system stores it in persistent PM memory.

That includes things like:

- work completed
- work in progress
- blockers
- dependencies
- next steps
- planning notes worth remembering

### 4. Ask questions later

Once updates are stored, the PM agent can answer questions such as:

- what did Kevin work on in the last 2 weeks
- what is blocked for the team in the last 7 days
- what has Abhishek done in the last month
- show all the updates for the last 2 weeks

## What To Put In An Update

A good PM update should say:

- what you worked on
- current status
- blocker if any
- what comes next if relevant

You do not need to use a rigid form, but clearer updates produce better summaries.

### Good Examples

New work:

```text
/pmagent I started fabric usage monitor cleanup for the platform team. It is in progress.
```

Ongoing work:

```text
/pmagent I continued API hardening for the PM rollout. It is still active.
```

Blocked work:

```text
/pmagent Websocket trace cleanup is blocked by inconsistent assistant logs.
```

Completed work:

```text
/pmagent I completed the service principal inventory refresh today.
```

Completed plus next step:

```text
/pmagent I finished websocket trace cleanup. Next I started deployment notes.
```

Multiple items in one update:

```text
/pmagent I worked on PM rollout API hardening and websocket trace cleanup today. API hardening is done and websocket trace cleanup is still in progress.
```

## What To Avoid

Avoid updates that are too vague, such as:

```text
/pmagent worked on it
```

```text
/pmagent made some progress
```

```text
/pmagent did that task
```

These are hard to summarize later because they do not say what the work was.

Also avoid using PM for casual chat or one-word reactions.

## Best Practice Format

The best simple format is:

```text
/pmagent I worked on <thing>. It is <status>. Blocker: <blocker>. Next: <next step>.
```

You do not need all four parts every time, but this pattern works well.

## How Team Members Should Use It

### Daily or near-daily habit

Each team member should add one or more PM updates whenever there is meaningful progress.

That means:

- when starting something new
- when status changes
- when blocked
- when unblocked
- when something finishes

### Prefer one clear update over many unclear ones

This is better:

```text
/pmagent I completed API hardening. Websocket trace cleanup is now blocked on logs.
```

than three separate vague messages.

### Use real names when talking about other people

If you mention someone else, use their real name or email if possible.

Examples:

```text
/pmagent Kevin Clarke is waiting on capacity export access.
```

```text
/pmagent Abhishek Sirigi completed the onboarding checklist.
```

## How Kevin Should Use It

Kevin should also use `/pmagent` for PM questions.

### Team rollups

```text
/pmagent Show all the updates for the last 2 weeks.
```

```text
/pmagent What is blocked for the team in the last 2 weeks?
```

```text
/pmagent What is in progress for the team in the last month?
```

### Person-specific summaries

```text
/pmagent What has Kevin Clarke done in the last 2 weeks?
```

```text
/pmagent What has Abhishek Sirigi worked on in the last 30 days?
```

```text
/pmagent What is Kiran Velimineti blocked on in the last 2 weeks?
```

### Time-window patterns supported in v1

The PM agent understands:

- `last n days`
- `past n days`
- `last n weeks`
- `past n weeks`
- `last n months`
- `past n months`

Examples:

```text
/pmagent Show all the updates for the past 10 days.
```

```text
/pmagent What has the team done in the last 3 weeks?
```

```text
/pmagent What is blocked in the past 2 months?
```

## How The System Works Internally

When you submit a PM update:

1. the message is attributed to your logged-in identity
2. the PM agent extracts durable work information
3. the raw update is stored
4. extracted PM memory is stored
5. canonical current work-item state is updated

This lets the system answer both:

- historical questions
- current-state questions

## What The Agent Is Good At In V1

- storing work updates over time
- remembering which user entered them
- summarizing team activity over time windows
- summarizing a single person’s work
- surfacing blockers

## Current V1 Limitations

- it is not a DevOps / Jira / Excel tracker in this version
- it does not require story numbers
- it may create slightly awkward current-state titles because it is inferring work items from natural language
- clearer updates produce better summaries
- PM usage should be explicit with `/pmagent`

## Recommended Team Habit

Use this simple pattern:

1. add updates during the week when meaningful changes happen
2. use `/pmagent` every time
3. include the work item name, status, and blocker if relevant
4. use real names when referring to other people
5. let Kevin use time-window summary prompts for weekly or biweekly rollups

## Quick Reference

Add an update:

```text
/pmagent I worked on <thing>. It is <status>.
```

Add a blocker:

```text
/pmagent <thing> is blocked by <blocker>.
```

Mark something complete:

```text
/pmagent I completed <thing>.
```

Ask for your own recent work:

```text
/pmagent What have I done in the last 2 weeks?
```

Ask for one person:

```text
/pmagent What has Kevin Clarke done in the last 2 weeks?
```

Ask for the whole team:

```text
/pmagent Show all the updates for the last 2 weeks.
```

Ask for blockers:

```text
/pmagent What is blocked for the team in the last 2 weeks?
```
