Title: Make text drawn with several glyphs per character copyable
Repository: py-pdf/fpdf2, into master
Branch: feat/shaped-text-actualtext

---

Fixes #2270

With text shaping, many fonts draw one letter with several glyphs: a base shape and its dots in Noto Naskh Arabic and Noto Nastaliq Urdu, and split vowels in Hindi or Khmer. The PDF looks right, but copying or searching the text gives spaces and control characters inside of words, because the extra glyphs have no character of their own.

Such glyphs are now wrapped in a marked content sequence with their original characters, `/Span <</ActualText ...>> BDC ... EMC`. If only one glyph of a letter has a width, it gets the text, and the marks on it get an empty one. This is done per letter and not per word, as the extractors that I tried reverse Arabic words otherwise.

Words that are extracted correctly, before and after:

| Font | Words | MuPDF | Poppler (`pdftotext`) |
| --- | --- | --- | --- |
| Noto Naskh Arabic | 19 | 0 → 19 | 4 → 19 |
| Noto Nastaliq Urdu | 21 | 5 → 21 | 6 → 20 |
| Noto Sans Devanagari | 15 | 14 → 15 | 14 → 15 |
| Amiri | 19 | 18 → 18 | 18 → 19 |

- The text looks the same. I compared 48 rendered pages with the ones of `master`.
- Text without such glyphs is written as before. Three reference files of the shaping tests contain some, so they are updated.
- `/ActualText` needs PDF 1.5, so the version of the document is raised to it if needed.
- pypdf does not read `/ActualText`, so its `extract_text()` does not improve.

**Checklist**:

- [x] A unit test is covering the code added / modified by this PR

- [x] In case of a new feature, docstrings have been added, with also some documentation in the `docs/` folder

- [x] A mention of the change is present in `CHANGELOG.md`

- [x] This PR is ready to be merged

By submitting this pull request, I confirm that my contribution is made under the terms of the [GNU LGPL 3.0 license](https://github.com/py-pdf/fpdf2/blob/master/LICENSE).

Assisted by Claude Code
