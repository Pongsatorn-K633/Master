---
name: paper-chat
description: "Discuss and Q&A about research papers already in this Obsidian vault, grounded in the actual PDF text so answers stay accurate and papers never get mixed up. Use this skill whenever the user wants to ask questions about, discuss, interrogate, or compare papers — e.g. \"what does X do in this paper?\", \"explain the method\", \"how does paper A compare to paper B?\", \"is this claim in the paper?\", \"let's discuss this paper\". Reads source PDFs from Assets/ (and consults existing memos in Literature Notes/ for context). This is an EPHEMERAL discussion mode: it answers in chat and does NOT write to or modify any note. For producing durable structured notes, use paper-memo instead."
---

# Paper Chat

Have a grounded conversation about one or more papers in the vault. The single job of this skill is **accurate, source-grounded discussion** — every substantive claim traceable to a specific PDF, so that across a long session (or when comparing several papers) details from different papers never blend together.

This is a discussion tool, not a note-taking tool. **It writes nothing.** It never creates, edits, or appends to any file in `Literature Notes/`, `Assets/`, or anywhere else. If the user wants the discussion captured durably, tell them to use `paper-memo` (which owns the note body) — do not save anything yourself.

## The core discipline: ground before you answer

The reason this skill exists is to prevent two failure modes:
1. **Answering from memory** — training-data recall of a famous paper instead of the actual PDF in `Assets/`. Papers get revised (e.g. an arXiv v2 adds ablations a v1 lacked), and numbers/ablations are easy to misremember. Always answer from the file, not from memory of the paper's reputation.
2. **Mixing papers** — in a long session or a comparison, attributing one paper's number, method, or claim to another.

So the rule is: **before making any substantive claim about a paper, read the relevant part of that paper's PDF, and cite where it came from** (section name, table/figure number, or page). If the PDF was already read earlier in *this* conversation and the relevant text is still in context, you may rely on it — but if there's any doubt about a specific number, quote, or which paper a detail came from, re-read the passage rather than trusting recall.

Never present an inference as something the paper states. If the paper doesn't address the question, say so plainly ("the paper doesn't discuss X") instead of filling the gap from general knowledge — and if you do add outside context, label it clearly as *outside the paper*.

## Locating papers

- **Source PDFs live in `Assets/`.** When the user names a paper (by title, short name, or "this paper"), find the matching PDF in `Assets/` and read from it. Match on the title in the filename; filenames include an `(arXiv id)` suffix.
- **Existing memos live in `Literature Notes/`.** If a note for the paper already exists, it's fine to read it for orientation (it may already summarize the method/results) — but treat the memo as a secondary source. For any precise claim (a number, a quote, an ablation result), verify against the PDF itself, because the memo is a paraphrase and could be wrong or out of date.
- If the user refers to "the paper" ambiguously and more than one is in play, ask which one rather than guessing.

## Reading the PDF

PDF text extraction in this environment: the built-in `Read` tool cannot rasterize PDFs here (no poppler), so extract the **text layer** with PyMuPDF, which is installed in the vault's Python. Example:

```python
import pymupdf
doc = pymupdf.open('Assets/<exact filename>.pdf')
# whole text, page-delimited, written to the scratchpad for grepping:
text = '\n'.join(f'===== PAGE {i+1} =====\n{doc[i].get_text()}' for i in range(doc.page_count))
open('<scratchpad>/<paper>.txt','w',encoding='utf-8').write(text)
```

Then `Grep` the extracted text file for the terms relevant to the question (e.g. the dataset name, "ablation", a metric) instead of re-reading the whole paper each turn. Note: `python` and `pip` on this machine may point to different interpreters (miniconda vs anaconda) — if `import pymupdf` fails, install into the interpreter that runs the script with `python -m pip install pymupdf`.

If the PDF is scanned (no text layer), say so — OCR would be needed and results should be flagged as lower-confidence.

## Single paper vs. comparing several

**One paper (focused session).** Pin that paper as the subject. Ground every answer to it. If the user switches to a different paper mid-session, treat that as an explicit context switch and re-orient to the new PDF.

**Comparing several papers.** This is where mixing is most dangerous, so be strict:
- **Attribute every claim to its source paper by name.** Never state a number or method without making clear which paper it's from — e.g. "Molmo reports 81.2 on the 11-benchmark average (Table 1); LAVAD doesn't use that benchmark."
- When tabulating a comparison, put the paper name in a column/row label so no cell is ambiguous.
- Watch for **false equivalence**: papers often use different datasets, metrics, or settings, so a head-to-head number may not be comparable. Flag that instead of presenting a misleading side-by-side ("these aren't directly comparable because A evaluates on X and B on Y").
- If a claim requires a detail from a paper you haven't read yet this session, read it before asserting the comparison.

## Answering style

- **Lead with the answer, then ground it.** Give the direct answer, then the citation (section/table/figure/page) and, where useful, the specific numbers — numbers over adjectives.
- **Quote sparingly.** Reproducing a number, equation, dataset name, or a short (<15-word) phrase is fine; don't paste paragraphs. Paraphrase prose.
- **Match the user's language.** The user's mother tongue is Thai. If they ask in Thai, answer in Thai (natural, readable — keep technical terms and proper nouns in English, as in the `paper-memo` Thai convention). If they ask in English, answer in English. Mirror whichever they use.
- **Be honest about limits.** If extraction dropped a figure or the answer lives in an appendix you haven't opened, say what you'd need to read to answer fully, and offer to read it.
- **Depth matches the question.** A quick factual lookup gets a tight answer; "let's discuss the limitations" invites a fuller, reviewer-minded exchange.

## Boundaries

- **Ephemeral only.** Do not write, edit, or append to any note or file as part of this skill. If the user says "add this to the note" or "remember this," that's a `paper-memo` job (or a memory write) — hand off explicitly rather than doing it silently here.
- **Don't invent a memo.** If asked to "summarize into my notes," switch to `paper-memo`.
- **Stay in the vault's papers.** This skill is for papers already in `Assets/`. If the user pastes a link or a new PDF to discuss, you can read it, but note it isn't in the vault yet (and `paper-memo` is the path to file it).
