# Bernhard Riemann, collected mathematical works — original text and English translation

Riemann's *Gesammelte mathematische Werke und wissenschaftlicher Nachlass* in the second edition (Leipzig: Teubner, 1892, edited by Heinrich Weber with Richard Dedekind), with the
*Nachträge* of 1902 (edited by Max Noether and Wilhelm Wirtinger). From the French edition (*Œuvres mathématiques de Riemann*, Paris 1898, translated by Léonce Laugel) it has the opening
pages with Charles Hermite's preface and Felix Klein's address, and pp. 125–128 for comparison. AI models transcribed the texts from the scans and translated them into English.

**Reader, version 3, 24 December 2026:** [PDF](pdf/Riemann_Collected_Works_Original_and_English.pdf) (1,026 pages) · [LaTeX source](tex/). On Hexagon the edition is
[2612.05001](https://hexagonmath.org/2612.05001); version 3 follows there when version 2 is public.

**For the phone:** [read](https://kokunoyumeto.github.io/mathematical-classics-epub/books/Riemann_Works_original_and_English.epub) (EPUB, 2.4 MB) · [to be read aloud](https://kokunoyumeto.github.io/mathematical-classics-epub/books/Riemann_Works_English_to_listen_to.epub) · [all books for the phone](https://kokunoyumeto.github.io/mathematical-classics-epub/)

The original stands first and the English after it. The contents lead to both languages, and a page number of the print in the margin opens the same place in the other language.
An appendix gives a guide to the notation, a glossary with references, the misprints of the print and the sources. The glossary is also here as a table: [glossary.tsv](glossary.tsv).

**The words, side by side.** The glossary of this book is not a list for it alone: the German, French and Latin words of all our books side by side ([German](https://github.com/KokunoYumeto/modern-latex-manuscripts/blob/main/glossaries/side-by-side/german.md) · [French](https://github.com/KokunoYumeto/modern-latex-manuscripts/blob/main/glossaries/side-by-side/french.md) · [Latin](https://github.com/KokunoYumeto/modern-latex-manuscripts/blob/main/glossaries/side-by-side/latin.md)) show where the same word occurs in several of our books, what each has for it, and why, where they differ. Since 29 December 2026 those tables are also the common lists from which our translations start: one English word for one meaning, and the authors' own words kept with a note. Where this book has another English word for the same meaning, its next version takes the common one: 2 words (Functionaldeterminante: Jacobian; in den kleinsten Theilen ähnlich: similar in the smallest parts). All our glossaries stand together in [one collection](https://github.com/KokunoYumeto/mathematical-glossaries), where you can [look up a word](https://kokunoyumeto.github.io/mathematical-glossaries/) in all of them.

## What is new in version 3

- **The whole English text is new now.** In version 2 only the passages in which somebody speaks had been translated again. The short paragraphs between the formulas and many footnotes still had the first
  English, which was accurate, but stiff, and beside the new text it stood out. These 1,041 paragraphs, and 62 pieces beside the running text (notes to headings, Riemann's outlines of three papers, texts
  beside figures, a table, the four pages from the French edition), are now translated again from the original as well. Only most headings and the words inside formulas are still those of the first version.
- **169 misprints of the print are marked,** 25 more than before. The translator had noticed forty places that were new to us; each was looked at in the scans and worked out.
- **Clifford's Riemann beside ours.** Two pages of the appendix put passages from William Kingdon Clifford's translation of the lecture on the hypotheses of geometry (*Nature*, 1873) next to
  the new English, and show what the translator was asked.
- The page numbers at the ends of long lines in the contents stand at the right margin.

**Since version 2:** the voices of Riemann, Dedekind, Weber, Klein and the others come through in the English. [Passages of the first and the new English beside the original](pdf/Riemann_First_and_Revoiced_English.pdf)
(16 pages) show what this means. The two say the same thing; where their wording differs, the difference is one of voice. Eleven errors of the transcription were corrected (Works pp. 185, 219, 238, 381, 395, 411,
456 and 493, supplements pp. 7 and 55, and the motto on the Paris title page), and every paper has one English title, wherever it is named.

## Completeness and checks

- The edition of 1892 and the supplements of 1902 are complete, in the original and in English.
- All of the new English was read beside the original, sentence by sentence. 73 changes of meaning had been planted for this reading; 70 of them were found. A program also counted the small words that carry a
  condition (only, at most, exactly, not, every) in both languages, because readers overlook one that is missing; nothing was lost.
- The list of misprints was tested: fifteen invented entries were mixed in, and a model that worked the places out threw out all fifteen.
- Sixteen pages of the German were read beside the scan sign by sign, twelve drawn at random and the four with the most primes. No word, sign, digit, index or prime was wrong there.
- The misprints of the German volumes were looked up in two or three copies of the print.
- The transcription as a whole has not been compared with the print a second time, and nobody has certified the mathematical arguments. Corrections are welcome through the
  [issues page](https://github.com/KokunoYumeto/riemann-collected-works/issues).

## How it was made

- Transcription: Claude Opus 5.5 (Anthropic) at effort xhigh, December 2026, about 10 cents a page.
- English: GPT-6.2 Sol (OpenAI) at reasoning effort max for the running text ($7.19); Claude Opus 5.6 (Anthropic) at effort max for the 62 pieces beside it. The first version, by GPT-6.2 Sol at reasoning
  effort ultra and GPT-6.3 Astra (OpenAI) at reasoning effort max, still stands in most headings and in the words inside formulas.
- Reading of the English beside the original: Claude Opus 5.6 at effort high (version 2) and at effort medium (what is new in version 3). Search for misprints: Claude Opus 5.6 at effort high.
  Pages about the authors, decisions on every finding, titles and revision of the reader: Claude Opus 5.6 at effort max.
- Glossary: GPT-6.2 Sol at reasoning effort ultra. Comparison of selected passages with the scans, and typesetting: GPT-6.3 Astra at reasoning effort max.
- Checks of the links, the layout and selected passages of version 1: Gemini 4 Neon (Google) at extra-high effort.
- Coordination: Floris Alderliefste.

How we work in general, with the instruction for the author's voice, is described in
[METHOD.md](https://github.com/KokunoYumeto/modern-latex-manuscripts/blob/main/editions/METHOD.md). The German follows the copy of the University of Toronto, the French that of the
University of Michigan, both at the Internet Archive.

## Building

Run `pdflatex main.tex` in `tex/` until the references settle (three to five runs).

## To translate it into another language

Start from `tex/orig.tex`. Build a glossary from standard works in the target language first. Translate the prose in parts of some fifty pages with that glossary, for example through a
batch API, and have the headings, the notes and the words inside formulas and tables translated too. A program can set the formulas aside and put them back, so that the model returns only
the words. Leave the mathematics, the page marks and the marks of misprints as they are. Give the new links a prefix of their own. Compile until the references settle, then compare each
part with the original and test the links.

## Rights

The texts are in the public domain in the European Union and in the United States. The transcription, the translation, the corrections and the typesetting were made by AI. Any rights we hold in them are dedicated to the public domain under
[CC0 1.0](LICENSE). The edition is published for educational, non-profit purposes, and we claim no rights we do not hold.

---

[Sponsor this work](https://github.com/sponsors/KokunoYumeto)
