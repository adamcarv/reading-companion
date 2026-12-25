# Reading companion

Make an illustrated study page for any book you own. It retells the whole plot so that you can bring the book back a year later, sets out what the book is arguing and how, shows the evidence, and gives the best case against its own readings.

**Visit [the library](https://adamcarv.github.io/reading-companion/).** The first book on the shelf is [Blood Meridian by Cormac McCarthy](https://adamcarv.github.io/reading-companion/skills/reading-companion/examples/blood-meridian.html).

## Three ways to use it

### Copy and paste, with any chatbot

Open [PROMPT.md](PROMPT.md), copy a prompt, fill in your book, and send it. Nothing to install.

### The Claude app

1. Download [reading-companion.zip](https://github.com/adamcarv/reading-companion/releases/latest/download/reading-companion.zip). Leave it zipped.
2. In Claude, open Settings, find Skills, and upload the file. Code execution needs to be turned on, and custom skills need a paid plan.
3. Start a chat and say: "Make a reading companion for Middlemarch. I've finished it."

### Claude Code

```bash
claude plugin marketplace add adamcarv/reading-companion
```

```bash
claude plugin install reading-companion@reading-companion
```

## What you get

- The book in brief, a who's who, and a synopsis of every chapter
- A ladder of the chapters, a chart of who is alive when, and a map where the book travels
- About three arguments and four techniques, each with evidence, the strongest objection, and what would prove it wrong
- Passages to reread in your own copy, by page
- Symbols, a lexicon, the older works behind the book, and what the author has said about it
- An honest list of sources that says how much of each was read

If you are partway through a book, say where you are. The page is sealed at that point and grows as you read.

## What it will not do

- **Reproduce the book.** It retells the story in new words and sends you to the page. It uses the full text only if you supply it from a copy you own.
- **Tell you that you are right.** It treats your interpretations as opinions to be tested.
- **Pretend to certainty.** Details that it could not confirm are marked. AI makes mistakes about books, and your copy always wins.

## Make it yours

Copy [reader-profile.example.md](skills/reading-companion/reader-profile.example.md) to `reader-profile.md` in the same folder and edit it. The rules live in [SKILL.md](skills/reading-companion/SKILL.md), in plain English. Change what you like. The parts for drawings and tables are in [components.html](skills/reading-companion/templates/components.html).

Only install skills from people you trust, this one included. It is short, so read it first.

## Licence

[MIT](LICENSE), for the instructions, templates, drawings and commentary here. The books discussed belong to their authors and publishers.
