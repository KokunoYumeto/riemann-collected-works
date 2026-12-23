# Bernhard Riemann, collected mathematical works — original text and English translation

Riemann's *Gesammelte mathematische Werke und wissenschaftlicher Nachlass* in the second edition (Leipzig: Teubner, 1892, edited by Heinrich Weber with Richard Dedekind), with the
*Nachträge* of 1902 (edited by Max Noether and Wilhelm Wirtinger). From the French edition (*Œuvres mathématiques de Riemann*, Paris 1898, translated by Léonce Laugel) it has the opening
pages with Charles Hermite's preface and Felix Klein's address, and pp. 125–128 for comparison. AI models transcribed the texts from the scans and translated them into English.

**Reader, version 2, 23 December 2026:** [PDF](pdf/Riemann_Collected_Works_Original_and_English.pdf) (1,023 pages) · [LaTeX source](tex/). The same edition is
[2612.05001 on Hexagon](https://hexagonmath.org/2612.05001).

The original stands first and the English after it. The contents lead to both languages, and a page number of the print in the margin opens the same place in the other language.
An appendix gives a guide to the notation, a glossary with references, the misprints of the print and the sources.

## What is new in version 2

- **The English is unstiffened and revoiced.** The first English version, of 20 December, was accurate, but often stiff, and it did not always sound like the people who are speaking. The
  running text, about three quarters of the words, was translated again from the original, so that the voices of Riemann, Dedekind, Weber, Klein and the others come through. The two
  versions say the same thing. Where their wording differs, the difference is one of voice; it does not mean that the first version was wrong.
  [Passages of both versions beside the original](pdf/Riemann_First_and_Revoiced_English.pdf) (16 pages) show what this means.
- **144 misprints of the print are marked** with a small circle. The original keeps them, the English has the reading that is meant, and a list at the end of the book gives the reasons.
- Eleven errors of the transcription are corrected: Works pp. 185, 219, 238, 381, 395, 411, 456 and 493, supplements pp. 7 and 55, and the motto on the Paris title page.
- Every paper has one English title, wherever it is named.

## Completeness and checks

- The edition of 1892 and the supplements of 1902 are complete, in the original and in English.
- All of the revoiced English was read beside the original, sentence by sentence. 42 changes of meaning had been planted for this reading; 40 of them were found.
- Sixteen pages of the German were read beside the scan sign by sign, twelve drawn at random and the four with the most primes. No word, sign, digit, index or prime was wrong there.
- The misprints of the German volumes were looked up in two or three copies of the print.
- The transcription as a whole has not been compared with the print a second time, and nobody has certified the mathematical arguments. Corrections are welcome through the
  [issues page](https://github.com/KokunoYumeto/riemann-collected-works/issues).

## How it was made

- Transcription: Claude Opus 5.5 (Anthropic) at effort xhigh, December 2026, about 10 cents a page.
- English: GPT-6.2 Sol (OpenAI) at reasoning effort max for the running text ($5.03), at reasoning effort ultra for the short passages between formulas, the headings and the tables;
  restored passages by GPT-6.3 Astra (OpenAI) at reasoning effort max.
- Reading of the English beside the original, and the search for misprints: Claude Opus 5.6 (Anthropic) at effort high. Pages about the authors, decisions on every finding, titles and
  revision of the reader: Claude Opus 5.6 at effort max.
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
