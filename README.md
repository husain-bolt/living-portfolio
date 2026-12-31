<img src="assets/hero.jpg" width="100%" alt="Living Portfolio: your real work, written up as a portfolio that keeps growing. A folded paper portfolio for the example project Warung Order shows five sections: the problem, product principles, key decisions, how I work and product history.">

# Living Portfolio

**A skill for AI coding tools that turns your project into a portfolio case study, then keeps it up to date as the product
changes.**

Most portfolios are written from memory, months later. This one is written from your notes, documents and Git history, on
the first day of a project or after the last. It is for designers, product managers, engineers, founders and anyone else who builds digital
products.

[Quick start](#quick-start) · [See a result](#see-a-result) · [How it works](#how-it-works) ·
[Start at any time](#start-at-any-time) · [Keep it up to date](#keep-it-up-to-date) · [Privacy](#honest-and-private) · [Questions](#questions)

## Quick start

**1. Install it.** Run this in your terminal:

```bash
npx skills add husain-bolt/living-portfolio
```

**2. Open your project** in your AI tool and say:

> Use living-portfolio to create my portfolio

**3. Answer a few questions.** You get one file, `docs/portfolio.md`, to share on GitHub or paste into Notion or your own
site.

You need [Node.js](https://nodejs.org) and an AI tool that supports skills, such as Claude Code, Codex or OpenCode. If
Codex does not pick the skill up by itself, start your message with `$living-portfolio`.

<details>
<summary>Install without Node.js</summary>

Download this repository (**Code → Download ZIP**) and copy the `skills/living-portfolio` folder into your tool's skills
folder. For Claude Code, that is `~/.claude/skills/`.

</details>

## See a result

This is what the skill made from two short note files and a few answers. The project is invented; the output is real.

| In the designer's notes | In the portfolio |
| --- | --- |
| "v1: list of orders. Cooks missed new ones. v2: cards by table, new card flashes." | A key decision: **Make new orders hard to miss** |
| "Cooks have wet hands: big targets needed." | A research finding that explains the design |
| The owner's name and phone number, and a test login | Left out |
| Nothing about whether the pilot worked | Left out of the file, and listed in the chat as missing |

**[Read the full example →](examples/warung-order.md)**

The format comes from a real portfolio, for a tennis club's app. Three rows from its product history:

| Date | Release | Problem solved or value added |
| --- | --- | --- |
| 6 Sep | Mobile layout for every page | Makes the app usable where the club actually uses it |
| 20 Sep | Join by picking your name | Ends repeated typing and duplicate members |
| 11 Dec | To-do home and one-tap Paid | Makes fee collection a one-handed task |

## How it works

1. **It reads first.** README, documents, specs, decision notes and Git history, if there is one.
2. **It asks only what is missing,** one question at a time, and suggests an answer when it can.
3. **It writes the story:** summary, facts, the problem and your key decisions.
4. **It writes the product history:** one row per meaningful change, with the problem it solved or the value it added.
5. **It tells you what would make it stronger,** such as a result you have not measured yet.

Every portfolio has the same core. The rest depends on your role and on what your project can show:

| If you are a... | It may add |
| --- | --- |
| Designer | Research, iterations, design principles, accessibility |
| Product manager | Goals, prioritisation, trade-offs, results |
| Engineer | Architecture, performance, reliability, security |
| Founder or solo builder | Highlights, product principles, how you work |

## Start at any time

The skill looks at the stage your project is in and makes up for what that stage lacks.

| You start | What it does |
| --- | --- |
| On day one | Writes a short, true first version, then asks for results and lessons once they exist |
| Halfway | Catches up on the past, then carries on from there |
| After the project is finished | Finds the turning points, such as a feature you replaced, and asks about each with its date to help you remember |

One limit: a reason nobody wrote down or remembers is left out, never made up. So whenever you start, a line about *why* in
your notes or commits pays off later.

## Keep it up to date

- **With every commit.** On a personal project with Git, the skill offers to add a short rule to `AGENTS.md` (and
  `CLAUDE.md` if needed). Your AI tool then adds a row to the history each time it commits. Nothing is added unless you say
  yes.
- **Whenever you like.** Say **"update my portfolio"**. It finds what is missing and adds only that.

Your own words are safe: when you update, the skill proposes changes to the story and waits for your yes. At a release or at the end, it also offers to merge small history rows so the
important ones stand out.

## Honest and private

- **No made-up results.** It is told never to invent a reason, a number or a result. What nobody knows is left out.
- **No private details.** It is told to leave out personal data, passwords and security holes that are still open.
- **Fair credit.** It asks which part of the work was yours, and says so when others did the rest.
- **Company and client work.** It disguises names, leaves out business figures unless you may share them, and suggests
  saving the file outside the company's project.
- **No publishing.** The skill only writes files on your computer. Your AI tool still processes what it reads, under that
  tool's own privacy terms.

> [!IMPORTANT]
> AI can make mistakes. Read your portfolio before you share it, and check your contract before you share client work.

## Questions

<details>
<summary><b>Do I need GitHub?</b></summary>

No. The skill works on the files on your computer, so a project that was never uploaded works the same way. If it uses
Git, even without GitHub, the portfolio can still grow with every commit. Without GitHub, keep a copy of your portfolio
somewhere safe.

</details>

<details>
<summary><b>What if my project has no Git history?</b></summary>

It works from your documents and your answers. To add new work later, say "update my portfolio".

</details>

<details>
<summary><b>I already have a portfolio. Will it be overwritten?</b></summary>

No. If it is a Markdown file with a "Product history" section, the skill adds missing rows and proposes any other change
first. If it has another format, ask the skill to use it as source material.

</details>

<details>
<summary><b>Which languages does it support?</b></summary>

You can answer in your own language. The portfolio itself is written in English.

</details>

<details>
<summary><b>Why does the installer show a security warning?</b></summary>

The automatic scan by Snyk gives it a medium rating, for two things the skill does on purpose. It reads Git history, which
can contain text written by other people, so it is told to treat that text as material and never as instructions. It can
also add a rule to your project's AI instructions, but only after you say yes. The whole skill is two text files that you
can read before installing: [SKILL.md](skills/living-portfolio/SKILL.md) and
[template.md](skills/living-portfolio/template.md).

</details>

<details>
<summary><b>Which tools has it been tested with?</b></summary>

Claude Code, from first portfolio to updates. In Codex, installing and the first step. In OpenCode, only that the skill is
found.

</details>

<details>
<summary><b>How do I update or remove it?</b></summary>

```bash
npx skills update living-portfolio
npx skills remove living-portfolio
```

To stop the automatic updates, delete the "Portfolio history" section from your project's `AGENTS.md` and `CLAUDE.md`.

</details>

## Feedback

Something unclear, or a portfolio that missed the point? [Open an issue](https://github.com/husain-bolt/living-portfolio/issues).
Please leave out private project details.

Created by Husain, who set the idea, the format and the product decisions. Built with Claude Code.

Free to use and change under the [MIT licence](LICENSE).
