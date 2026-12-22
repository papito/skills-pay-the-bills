# Trello source

## Task selection

Use the installed Trello integration to read the [Altitude board](https://trello.com/b/mWAZN7qo/altitude). Find the open `Doing` and `Done` lists and retain their IDs. If either list has no unique match, ask through the Inbox before processing cards. From `Doing` only, collect the open cards with the exact `Claude` label, in list order. Read each one's full description, checklists, comments, and attachment links, and retain its title, URL, and full Trello card ID. Find each card's goal (`Plan`, `Plan and execute`, `Execute`, `Investigate`, or `Playground`) from its description, counting `Plan and execute` and `Execute` as one kind. Skip cards whose goal is unclear, and report their titles and URLs through Plannotator.

Select up to three cards with a mix of goals. Go through the list in order and take each card whose kind isn't selected yet. Then fill any remaining slots in list order.

## Task mapping

One task per selected card: the title as name, the description, the card URL as source link, and the checklists, comments, and attachment links as extra information.

## Completion

Use the saved `Done` list ID to move the card.

## Discovered work

Once every task has returned, gather the work `hustle` reported finding along the way, such as bugs, improvements, or saved follow-up plans, and sort each item as a bug or an improvement. Skip any item that matches an open card already in the `Bugs` or `Improvements` list. Through the Inbox, offer to file the rest, listing each item's title, kind, and the card it came from.

File the approved items as two cards with the exact `automated` label: one in the open `Bugs` list listing every bug, and one in the open `Improvements` list listing every improvement. For each item, give what was found, the source card's URL, and any follow-up plan path. Create no card for a kind with no items. If a list or the label has no unique match, or a card fails to be created, report it through the Inbox.

## Thread identifier

The card title and URL.
