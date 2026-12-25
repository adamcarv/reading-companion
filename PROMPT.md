# Copy-paste prompts

No account with Claude and nothing to install. Paste one of these into the chatbot you already use, change the first line, and send it.

**Which one?** Use the first if you are not sure. It works anywhere. Use the second if your chatbot can open web links. It gets the full instructions, and always the latest ones.

---

## 1. The self-contained prompt

```text
My book is: [TITLE] by [AUTHOR]. I have [finished it / read as far as: LAST SCENE I READ].
My edition: [publisher and number of pages, or "not sure"].

Make me a reading companion for it. I own the book. I want to understand it deeply now, and be able to bring it all back a year from now.

Rules
- If I have not finished, do not reveal or hint at anything after the scene I named.
- Look things up if you can search the web. Use the author's interviews, university lectures, scholarship and serious essays first, and study guides or Wikipedia only as a cross-check. If you cannot search, say so at the top.
- Never invent a quotation, page number, critic or source. If you are not sure of a plot detail, put (check) after it.
- Do not reproduce passages from the book. Retell them in your own words and tell me where to look in my copy.
- Say which statements are plot, which are the author's own words, which are a named critic's, and which are your own reading.
- If I give you my interpretation, treat it as an opinion to test. Tell me when you disagree. Do not flatter me.
- Argue from the text, the author's statements, the older works it draws on, and its style. Do not organise it by schools of theory.
- Plain English. No quizzes unless I ask.

Work in steps. Do one step, stop, and wait until I say "next".
1. What you found: how much good material exists, and the best five sources with links.
2. The book in brief (four or five paragraphs), who's who, and a table of every chapter with one line on what changes in it.
3. What the title and any epigraphs mean. Then three arguments the book makes and four techniques it uses. For each one give a table of evidence with chapters, the strongest objection, and what would prove it wrong.
4. Ten to fifteen passages worth rereading, with chapter and page if a source confirms the page, and what each one carries.
5. Symbols, a short lexicon, the older works to read beside it, and what the book suggests about people in general.
6. A full synopsis, a few chapters at a time, detailed enough for someone who has forgotten the book. After each group, its themes and how it connects to step 3.
7. The best case against your own readings, and a list of sources saying how much of each you actually read.

At the end, offer to put it all into one web page I can save, with a map or a chart of the characters if the book suits it.
```

---

## 2. The linked prompt

```text
Open this page and follow it as your instructions:
https://raw.githubusercontent.com/adamcarv/reading-companion/main/skills/reading-companion/SKILL.md

Before you start, tell me the first section heading after "Start here", so I know you really read it. If you cannot open the link, say so and stop.

My book is: [TITLE] by [AUTHOR]. I have [finished it / read as far as: LAST SCENE I READ].
My edition: [publisher and number of pages, or "not sure"].

Make my companion one section at a time and wait for me to say "next".
```

The right answer to the check is **The text and copyright**. Anything else means that the chatbot is guessing. Use the first prompt.

---

## Three things to watch for

1. **Made-up quotations.** Chatbots produce lines that sound like the author and are in no edition. Check anything in quotation marks against your copy.
2. **Wrong plot.** It happens most in long novels and with minor characters. Your copy is right.
3. **Agreement.** If it likes all your ideas, ask it: "What is the best argument against what I just said?"
