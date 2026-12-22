# Trello source

## Task selection

Use the installed Trello integration to read the [Altitude board](https://trello.com/b/mWAZN7qo/altitude). Find the open `Doing` and `Done` lists and retain their IDs. If either list has no unique match, ask through the Inbox before processing cards. From `Doing` only, collect the open cards with the exact `Claude` label, in list order. Read each one's full description, checklists, comments, and attachment links, and retain its title, URL, and full Trello card ID. Find each card's goal (`Plan`, `Plan and execute`, `Execute`, `Investigate`, or `Playground`) from its description, counting `Plan and execute` and `Execute` as one kind. Skip cards whose goal is unclear, and report their titles and URLs through Plannotator.

Select up to three cards with a mix of goals. Go through the list in order and take each card whose kind isn't selected yet. Then fill any remaining slots in list order.

## Task mapping

One task per selected card: the title as name, the description, the card URL as source link, and the checklists, comments, and attachment links as extra information.

## Completion

Use the saved `Done` list ID to move the card.

## Thread identifier

The card title and URL.
