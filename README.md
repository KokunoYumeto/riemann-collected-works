# Bernhard Riemann, collected mathematical works — original text and English translation

Riemann's *Gesammelte mathematische Werke und wissenschaftlicher Nachlass* in the second edition (Leipzig: Teubner, 1892, edited by Heinrich Weber with Richard Dedekind), with the
*Nachträge* of 1902 (edited by Max Noether and Wilhelm Wirtinger). From the French edition (*Œuvres mathématiques de Riemann*, Paris 1898, translated by Léonce Laugel) it has the opening
pages with Charles Hermite's preface and Felix Klein's address, and pp. 125–128 for comparison. AI models transcribed the texts from the scans and translated them into English.

**Reader, 20 December 2026:** [PDF](pdf/Riemann_Collected_Works_Original_and_English.pdf) (1,023 pages) · [LaTeX source](tex/). The same edition is
[2612.05001 on Hexagon](https://hexagonmath.org/2612.05001).

The original stands first and the English after it. The contents lead to both languages, and a page number of the print in the margin opens the same place in the other language.
An appendix gives a glossary with references and a guide to the notation.

## Completeness and checks

- The edition of 1892 and the supplements of 1902 are complete, in the original and in English.
- The two languages were compared with each other by separate readings of the model that translated. Selected passages were compared with the scans, among them entries of the tables of contents.
- The text has not been read against the scans line by line from beginning to end, and nobody has certified the mathematical arguments. Corrections are welcome through the
  [issues page](https://github.com/KokunoYumeto/riemann-collected-works/issues).

## How it was made

- Transcription: Claude Opus 5.5 (Anthropic) at extra-high effort, December 2026.
- English: GPT-6.2 Sol (OpenAI) at reasoning effort ultra; restored passages by GPT-6.3 Astra (OpenAI) at maximum effort.
- Comparison of the languages and glossary: GPT-6.2 Sol at reasoning effort ultra. Comparison of selected passages with the scans, editing and typesetting: GPT-6.3 Astra at maximum effort.
- Checks of the links, the layout and selected passages: Gemini 4 Neon (Google) at extra-high effort.
- Coordination: Floris Alderliefste.

The German follows the copy of the University of Toronto, the French that of the University of Michigan, both at the Internet Archive.

## Building

Run `pdflatex main.tex` in `tex/` until the references settle (three to five runs).

## To translate it into another language

Start from `tex/orig.tex`. Make a glossary from standard works in the target language first. Give a translation model short sections together with that glossary, for example through a
batch API, and have the prose in displays, tables and notes translated too. Keep the formulas, labels, citations and page marks. Give the new links a prefix of their own. Compile
until the references settle, then compare the two texts and test the links.

## Rights

The texts are in the public domain in the European Union and in the United States. The transcription, the translation, the corrections and the typesetting were made by AI. Any rights we hold in them are dedicated to the public domain under
[CC0 1.0](LICENSE). The edition is published for educational, non-profit purposes, and we claim no rights we do not hold.

---

[Sponsor this work](https://github.com/sponsors/KokunoYumeto)
