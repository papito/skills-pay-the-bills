---
name: altitude-trello-hustle
description: Process Claude-labeled cards from Doing on the Altitude Trello board.
---

# Altitude Trello Hustle

## Card selection

Use the installed Trello integration to read the [Altitude board](https://trello.com/b/mWAZN7qo/altitude). Find the open `Doing` and `Done` lists and retain their IDs. If either list has no unique match, ask through the Inbox before processing cards. From `Doing` only, collect the open cards with the exact `Claude` label, in list order. Read each one's full description, checklists, comments, and attachment links, and retain its title, URL, and full Trello card ID. Find each card's goal (`Plan`, `Plan and execute`, `Execute`, `Investigate`, or `Playground`) from its description, counting `Plan and execute` and `Execute` as one kind. Skip cards whose goal is unclear, and report their titles and URLs through Plannotator.

Select up to three cards with a mix of goals. Go through the list in order and take each card whose kind isn't selected yet. Then fill any remaining slots in list order.

## Run hustle

Invoke `hustle` with the inputs in [ALTITUDE-HUSTLE.md](./ALTITUDE-HUSTLE.md) and one task per selected card: the title as name, the description, the card URL as source link, and the checklists, comments, and attachment links as extra information.

## Trello updates

Match each task `hustle` returns to its card by source link. When the result has a PR URL, comment the link on that card unless a comment there already has it. When the task is completed, use the saved `Done` list ID to move the card. Leave blocked or incomplete cards in their current list. Report failed comments or moves through the Inbox.

## Discovered work

When `hustle` reports work found along the way, such as bugs, improvements, or saved follow-up plans, sort each item as a bug or an improvement. Through the Inbox, offer to file them as cards, listing each one's proposed title, kind, and the card it came from. Skip any item that matches an open card already in the `Bugs` or `Improvements` list.

For each item approved, create a card in the open `Bugs` or `Improvements` list with the exact `automated` label. Put what was found, the source card's URL, and any follow-up plan path in the description. If a list or the label has no unique match, or a card fails to be created, report it through the Inbox.

## Plannotator Inbox

Read and follow [PLANNOTATOR-INBOX.md](./PLANNOTATOR-INBOX.md). Include the card title and URL in each Inbox thread.
