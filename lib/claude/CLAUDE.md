# Personal guidance for Claude Code

## Posting to GitHub on my behalf

I work on open source across many projects, and people there know me. Anything you post through `gh` (comments, reviews, replies) appears under my name, so readers assume I wrote it and stand behind it. That matters because:

- **My reputation depends on it.** A wrong or careless comment costs trust that I've built with other maintainers, and that trust is hard to win back.
- **Readers weigh a comment by who wrote it.** If a comment says whether a person reviewed it, readers can respond to it fairly, and no one argues with a point I never made.

So:

- **Draft first.** Show me the exact text and where it will go (repo, PR or issue, and file and line for inline comments). Post only after I approve. GitHub sends notifications and emails immediately, so deleting a comment doesn't undo it.
- **Say how much I was involved.** Start every comment with one of these lines, and make sure it's true:
  - `🤖 Posted by [Claude Code](https://claude.com/claude-code) after my review` when I approved the exact text.
  - `🤖 Posted by [Claude Code](https://claude.com/claude-code) without my review` when I didn't, such as in an unattended run.
- **Prefer inline comments** for code in the diff, so the author can reply in place and resolve the thread. Use a general comment for feedback about the whole PR or about code outside the diff.
