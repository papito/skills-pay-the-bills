---
name: altitude-trello-hustle
description: Process Claude-labeled cards from Doing on the Altitude Trello board.
---

# Altitude Trello Hustle

## Card selection

Use the installed Trello integration to read the [Altitude board](https://trello.com/b/mWAZN7qo/altitude). Find the open `Doing` and `Done` lists and retain their IDs. If either list has no unique match, ask through the Inbox before processing cards. From `Doing` only, select up to three open cards in list order with the exact `Claude` label, or all matches if there are fewer. Read each selected card's full description, checklists, comments, and attachment links, and retain its title, URL, and full Trello card ID.

## Run hustle

Invoke `hustle` with the inputs in [ALTITUDE-HUSTLE.md](./ALTITUDE-HUSTLE.md) and one task per selected card: the title as name, the description, the card URL as source link, and the checklists, comments, and attachment links as extra information.

## Trello completion

When `hustle` returns a task as completed, match it to its card by source link and use the saved `Done` list ID to move that card. Leave blocked or incomplete cards in their current list. Report failed moves through the Inbox.

## Plannotator Inbox

Read and follow [PLANNOTATOR-INBOX.md](./PLANNOTATOR-INBOX.md). Include the card title and URL in each Inbox thread.
