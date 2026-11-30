# Four mistakes I made with AI coding agents, and the rules I work by now

I work with AI coding agents every day. On the print shop behind [cinematicstatephotography.com](https://cinematicstatephotography.com) they write code, review it and test it. I decide what gets built, and I merge every change. The build is described in the [case study](README.md).

This page covers four things that went wrong, because each rule I work by now came from one of them.

## 1. The agents built things nobody needed

The first large job I ran this way moved the product catalogue into the CMS. I wrote detailed plans and the agents followed them. About half of what was planned was later thrown away, and some of it had already been built. One feature took three pull requests, and I closed all three without merging.

The plans were the cause. I had written them as complete designs, and an agent treats a written plan as an instruction. One planning document had grown to 82 KB, which nobody rereads before starting work. Some plans were also out of date. In one session I found three false statements in them, and agents had already acted on all three.

The rules now:

- Each piece of work has to say what breaks today without it. "It would be better" goes to the backlog.
- A plan is a proposal until I approve that piece.
- Planning happens in a conversation with me. An agent working alone cannot ask a question, so it fills the gaps with guesses, and the result looks as finished as a real plan.
- The code is the authority. An agent checks what a plan says against the repository before acting on it.

## 2. Pull requests that added code nothing used

Agents like to split work into layers: the helper function first, then the code that calls it. One pull request of that kind added 191 lines and removed 2. I had it redone as a single change that worked from end to end. That version added 105 lines and removed 125, because connecting the new code was what made the old code removable.

The rules now:

- Every pull request delivers something that works in the running app.
- A pull request stays under 300 lines, tests included.

## 3. Tests that passed and proved nothing

Review of this project finds few problems in the code and many in the tests. Two examples:

- A permission rule read a value that the framework never passes to it. The test passed, because the test built its own arguments by hand and included that value. In the real admin screen the field would have been locked for every product. A review caught it before the merge.
- Another test replaced a library with a stand-in that had two of the library's methods. New code called a third. That path was never tested, and no failing test showed it.

The rules now:

- When code calls a library that a test replaces, the stand-in is checked against the library's own type definitions.
- Arguments that a framework passes are read from the framework's source, never written from memory.
- Before each pull request, a separate agent reads the tests and looks for these cases.

## 4. A migration that worked locally and failed in production

I added a table for print files with a hand-written migration. It ran cleanly on my machine. After the merge, the first real upload failed, because the CMS expected three columns that the migration had not created. Creating a table with missing columns raises no error. Only a query that reads them does. No data was lost, since the table was new, and a second migration added the columns.

The rules now:

- A migration is written from the types the CMS generates.
- Every new table gets one write and one read before the merge.
- Each migration is run up, down and up again locally.

## How the work runs now

Each role has a written contract, and I published the set as [mcstack](https://github.com/Adrianval96/mcstack). A change goes through these steps:

1. I approve one piece of work, with a definition of done that can be checked in the running app.
2. A developer agent writes it.
3. A reviewer and a security reviewer try to break it. They keep only the findings they can reproduce with a command.
4. A tester checks the deployed preview against the definition of done.
5. I merge.

A person decides at two points: approving the work and merging it. Rules that kept being broken are no longer written down as reminders. A script runs before every command, blocks any attempt to skip the commit checks, and asks me before a merge or a comment goes out in my name.

## What this does not show

The shop is not open to buyers yet, so none of this has been tested by real orders.
