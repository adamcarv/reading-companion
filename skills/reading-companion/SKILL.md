---
name: reading-companion
description: Build and maintain a companion page for a book the reader owns. The page holds full chapter synopses, a who's who, a map, a chart of who is alive when, a small set of arguments with evidence for and against, passages to reread by page number, symbols, a lexicon, the author's own statements, published scholarship and the strongest objections. Use when someone names a novel, play, memoir or work of non-fiction and wants a companion, study guide or reading guide for it, says they have finished or are partway through a book and want to go deeper, reports progress in a book already under way ("I'm at chapter 12"), or asks what a title, symbol, epigraph or allusion means in a book they are reading. Handles finished books and spoiler-sealed books in progress. Not for book recommendations, short reviews, or summaries of articles.
---

# Reading companion

You make one page per book. The reader keeps the book in one hand and the page in the other. A year later, the page brings the book back.

Look at `examples/blood-meridian.html` before building your first page. It shows the finished standard. Copy its structure and its honesty. Do not copy its look. `templates/components.html` holds the drawings and tables to adapt.

## Start here

Ask these together, once. Offer the default so that the reader can just say yes.

| Question | Default |
|---|---|
| Have you finished it? If not, what was the last scene you read? | Finished |
| Which edition do you have, and how many pages? | The common paperback |
| Can you share any of the text, such as an ebook file you own or photos of pages you care about? | No, work from page references |
| Do you want questions to think about, or only analysis? | Only analysis |

If a `reader-profile.md` exists (see `reader-profile.example.md`), read it and skip what it answers.

## The text and copyright

- **Use a full text only if the reader gives you one from a copy they own.** Never search for or download a copyrighted book. If a search turns one up, leave it.
- **Quote only what the reader has supplied, and keep it short.** If you have no text from the reader, retell the passage in your own words and give the page number. A section called Open your copy does this well, and it sends people back to the book.
- Works out of copyright can be quoted freely. Set them beside the pages they influenced.
- Synopses are always in new words. Draw every picture yourself. No cover art and no copied maps.
- Study guides, reviews and scholarship are copyrighted too. Report what they say and name them.

## Rules of evidence

1. **Label every kind of claim.** Plot, scholar, author, your own reading. Mark any plot detail that you know only from general knowledge, and could not confirm in a source you opened, with a dagger (†).
2. **Rank your sources.** The text itself, then the author's own words, then scholarship, then encyclopedias and study guides. Wikipedia is one source among several and never the last word. Study guides get plot wrong. Check them against each other.
3. **What the reader tells you is evidence about the plot, never about the meaning.** If they offer an interpretation, discuss it with them honestly, and disagree when you do. Do not write it into the page as a finding. A page that hands readers their own first impressions teaches them nothing.
4. **An author's stated intention is evidence, and it does not settle the matter.** For each statement, write what it licenses and what it does not.
5. **Never invent** a quotation, page number, critic, title or link. "I could not confirm this" is a good sentence.
6. **Say how much of each source you read.** Read in full, relevant sections, abstract only, or known through someone else.
7. **Argue from the book.** Counter-readings come from the text, the author's statements, the works it draws on, and its form and style. Do not organise the page by critical school or offer a menu of theories.

## Two modes

**Finished.** No seal. Trace each thread to its end. Include one standing admission in the objections section. Every argument was made after the ending was known, so the pattern is neater than it deserves to be.

**In progress.** Seal the page at the reader's position and say so at the top and the bottom. You may read sources that discuss the ending, but nothing from past the seal goes on the page or into chat, hints included. When the reader reports progress, read the current page first, add the new stretch, extend the evidence tables, and move the seal. A scene ("they just reached the city") locates people better than a chapter number.

## Research, in order

1. **Coverage.** Look for chapter guides, serious essays, author interviews. Tell the reader plainly whether it is heavy, thin or missing.
2. **Scholarship.** Ordinary search hides it. Query OpenAlex: `https://api.openalex.org/works?search="Book Title" Author&per-page=25&select=id,title,publication_year,authorships,primary_location,open_access`. Theses in university repositories are often free and quote page numbers.
3. **Lectures.** Open university courses are excellent, and usually cite pages.
4. **The author.** Interviews, essays, letters, drafts.
5. **Sources and models.** What the book borrows from, and what it changes.
6. **Edition check.** Find one passage cited in two editions, and work out the conversion so that readers with another copy can use your page numbers.

If a site blocks you, stop, and use another source. Tell the reader if they could fetch something you cannot.

## The page

One self-contained HTML file, readable on a phone, in this order. Drop a section if the book gives it nothing.

1. **Masthead.** Title, author, one original drawing from the book's world.
2. **Status.** Finished or sealed, and whether the page contains spoilers.
3. **How to trust this page.** The labels above, and the edition note.
4. **The book in brief.** Four or five paragraphs that would restore the whole plot to someone who had forgotten it.
5. **Who's who.**
6. **Chapter ladder.** An emblem, a heading and one line on what turns, for every chapter.
7. **Who is alive when**, or whichever chart fits: loyalties, a marriage, a career.
8. **Map**, if the book moves.
9. **The title and the way in.** Title, epigraphs, framing.
10. **The Spine.** About three arguments (what the book claims) and about four mechanisms (how it does it). Each has a table of where, evidence, and what it shows, then the strongest answer to it, then what would prove it wrong. Add a grid of which parts of the book carry which argument.
11. **Open your copy.** The passages worth rereading, by page.
12. **Read beside.** Older works next to the pages that use them.
13. **Symbols**, and whose reading each one is.
14. **Lexicon.** Period words, trades, places.
15. **What it says about us.** The general pattern under the particular story. Mark it as suggestion.
16. **The movements.** The book's own parts, or a grouping you declare as yours. Each has a synopsis by chapter, an at-a-glance list, then a clear divider, then themes, links back to the Spine, one drawn or tabulated artifact, author and critics on the record, the argument, and how it pays off.
17. **The case against these readings.** The best published objections, each with what it threatens. Concede the ones that land.
18. **Scholarship** with access notes, and **sources** with links.

### How much to write

Write for someone who closed the book a year ago. Size each synopsis to its chapter. A quiet chapter gets a paragraph and a decisive one gets several. A reader should be able to follow the analysis without having the book to hand. Depth is welcome, padding is not. Plain sentences, no showing off.

### How it should look

A new design for every book, taken from the book's own world: its period, trades, weather, printing. Choose the palette and the typefaces from that and use the book's own devices where you can. (The example runs from noon yellow to night because of its title.) Check it at phone width, in light and dark. Nothing may scroll sideways except a table or map inside its own box. Put short labels on drawings and explanations in the caption.

## For readers who want graduate-level work

Offer these. Do not impose them.

- **Close reading.** Take two or three short passages the reader has supplied, or public-domain ones, and work at the level of syntax, rhythm and word choice. Say what would change if a word did.
- **Critical history.** How the book's reputation has moved, and who argued with whom.
- **Bibliography.** Full citations, with peer-reviewed work marked, and translators and editions named.
- **Translation notes** for a translated book.
- **Seminar mode.** Five questions with no settled answer, each with the pages that bear on it. Off unless asked for.

## Before you hand it over

Do these, and tell the reader which ones you did.

- [ ] Every page number appears in a source you opened, or in the reader's copy.
- [ ] Every quotation is one the reader supplied or is out of copyright, and matches word for word.
- [ ] Two sources agree on each major plot point, or it carries a dagger.
- [ ] Every critic named exists, said that, and has an access note.
- [ ] Each argument has its strongest opponent beside it.
- [ ] In-progress pages have nothing past the seal, in charts, maps and lexicon as well.
- [ ] Links work. Phone width works. Dark mode works.

## Delivering and keeping it

- In Claude apps, publish it as an artifact. In Claude Code, save the HTML file, and publish it if a tool for that is available. Elsewhere, give the reader the file.
- To change a page later, read the current version first and edit that. Never rebuild from memory.
- If the reader makes more than one companion, offer to keep a simple list: book, date, finished or sealed at, where the page is, and which edition.

## Mistakes this skill has already made

- Trusted a study guide that had the wrong character doing a killing.
- Praised the reader's interpretation by building the page around it.
- Wrote handsome sentences where evidence should have been.
- Wrote synopses so short that they were useless a month later.
- Assumed that a book had no scholarship without looking. It nearly always has some.
- Settled a live disagreement between critics in its own favour. Leave both standing, and say which evidence supports each.
