---
name: altitude-hustle
description: Run hustle on Altitude tasks from Trello cards or plans/todo files, then mark each done at its source. Use only when the user explicitly asks for altitude-hustle.
argument-hint: "trello | <plan>..."
---

# Altitude Hustle

## Source

If the first word after the skill name is `trello`, read [sources/trello.md](./sources/trello.md). Otherwise, treat every word as a plan name and read [sources/todo.md](./sources/todo.md). With no words, ask in chat which source or plans to run before doing anything else. Read only the chosen source file.

## Run hustle

Select items as in the source's **Task selection**. Invoke `hustle` with the inputs in [ALTITUDE-HUSTLE.md](./ALTITUDE-HUSTLE.md) and one task per selected item, mapped as in the source's **Task mapping**.

## Results

Match each task `hustle` returns to its item by source link. Through Plannotator, report each item's PR URL, or state that no PR was created. When the task is completed, mark the item done as in the source's **Completion**. Leave blocked or incomplete items where they are. Report failed completions through the Inbox.

Handle work `hustle` reports finding along the way as in [DISCOVERED-WORK.md](./DISCOVERED-WORK.md).

## Plannotator Inbox

Read and follow [PLANNOTATOR-INBOX.md](./PLANNOTATOR-INBOX.md). Include the source's **Thread identifier** in each Inbox thread.
