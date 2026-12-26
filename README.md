# Living portfolio

A skill for AI coding tools that writes a portfolio case study from your real project, and keeps it up to date as the
product changes.

For designers, product managers, engineers, founders and anyone else who builds digital products.

## Install

```bash
npx skills add husain-bolt/living-portfolio
```

You need [Node.js](https://nodejs.org) and an AI tool that supports skills, such as Claude Code or Codex. No Node.js? Copy
the `skills/living-portfolio` folder into your tool's skills folder (for Claude Code: `~/.claude/skills/`).

## Use

Open your project in your AI tool and say:

> Use living-portfolio to create my portfolio

1. It reads your documents and, if you have one, your Git history.
2. It asks only what it could not find, one question at a time.
3. It writes one Markdown file, `docs/portfolio.md`, that you can share on GitHub or paste into Notion or your own site.
4. It offers to add a rule so your AI tool adds a row with every commit.

Say **"update my portfolio"** at any time to catch up on changes that were missed. No Git? That works too: the skill uses
your documents and your answers.

## What you get

- **The story:** summary, facts table, the problem, key decisions, and sections that fit your role.
- **The product history:** one row per change, with the problem it solved or the value it added.

An extract from the portfolio that inspired this skill, for a tennis club's app:

> ### Making the cash book impossible to forget
>
> **Insight.** When payments and accounts are kept separately, they drift apart, and trust goes with them.
>
> **Decision.** Ticking "Paid" writes the cash book entry automatically. Undoing it removes the entry.
>
> **Outcome.** Collecting money and doing the accounts became one action.
>
> | Date | Release | Problem solved or value added |
> | --- | --- | --- |
> | 6 Sep | Mobile layout for every page | Makes the app usable where the club actually uses it |
> | 20 Sep | Join by picking your name | Ends repeated typing and duplicate members |
> | 11 Dec | To-do home and one-tap Paid | Makes fee collection a one-handed task |

## Honest and private

- It is told never to invent a reason, a number or a result. What nobody knows is left out.
- It is told to leave out personal data, secrets and open security holes, and to disguise company and client projects.
- It writes files on your computer only. It does not commit, upload or publish.

AI can make mistakes. **Read your portfolio before you share it**, and check your contract before sharing client work.

## Licence

[MIT](LICENSE)
