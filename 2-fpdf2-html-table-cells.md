Title: write_html: support several styles and links in the text of a table cell
Repository: py-pdf/fpdf2, into master
Branch: feat/html-table-cell-inline-tags

---

This removes the limitation described in #845, and fixes #1013. Both issues are closed, but the example of #1013 still gives black text on `master`.

`FPDF.write_html()` fails if only a part of the text of a table cell is bold, colored or a link. This is common in HTML that comes from an editor or a template:

```python
from fpdf import FPDF

pdf = FPDF()
pdf.add_page()
pdf.write_html("""<table><tr>
  <td><b>Desk</b> (oak)<br><i>SKU 1234</i></td>
  <td>See the <a href="https://example.com">assembly guide</a>, H<sub>2</sub>O</td>
</tr></table>""")
# master:  NotImplementedError: Unsupported nested HTML tags inside <td> element: <td>
# this PR: every part has its own style, and only "assembly guide" is a link
```

The text can now be split by `<a>`, `<b>`, `<br>`, `<code>`, `<del>`, `<em>`, `<font>`, `<i>`, `<s>`, `<span>`, `<strong>`, `<sub>`, `<sup>` and `<u>`. This also works with line breaks, all alignments, page breaks and text shaping, including Arabic and Hebrew.

**How:** `HTML2FPDF` collects the parts of the text with their style and link. If they differ, the table cell keeps them, and `FPDF.multi_cell()` gets them in a private parameter and turns them into fragments, as it does for Markdown. There is no new public API.

**Changes to documents that worked before:**

- If the whole text of a cell is in `<strong>`, `<em>`, `<u>`, `<s>`, `<sup>`, `<sub>` or `<font color="...">`, this was ignored. It now looks the same as outside of a table. Links in cells also get the link style, blue and underlined by default, and headings, `<blockquote>` and `<dt>` in cells get their color or bold text. The reference file of #1013 still had black text instead of the color of the `<font>` tag, so it is updated.
- A tag that is not closed in its cell no longer changes the text after the table.

Several blocks in one cell, such as two `<p>`, a list with several items or another `<table>`, still raise `NotImplementedError`. The row height is still the same for all font sizes. #1200 plans a larger change for table cells with text regions. This one is smaller and doesn't need it.

I compared 276 combinations of cell contents and tables with `master`. 167 of them worked before, and apart from the changes above, they give the same text, fonts, colors, positions and links.

**Checklist**:

- [x] A unit test is covering the code added / modified by this PR

- [x] In case of a new feature, docstrings have been added, with also some documentation in the `docs/` folder

- [x] A mention of the change is present in `CHANGELOG.md`

- [x] This PR is ready to be merged

By submitting this pull request, I confirm that my contribution is made under the terms of the [GNU LGPL 3.0 license](https://github.com/py-pdf/fpdf2/blob/master/LICENSE).

Assisted by Claude Code
