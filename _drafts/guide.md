  1. Create a file in _posts/

  Name it YYYY-MM-DD-short-url-slug.md (lowercase, hyphens instead of spaces).
  For example:

    _posts/2026-12-29-on-spacetime.md

  This automatically becomes https://ozgur-coban.github.io/2026/12/29/on-spacetime/.

  2. Add the 4-line header (front matter) at the very top

    ---
    title: "on spacetime"
    date: 2026-12-29 17:30:00 +0300
    ---

    Start writing your post here in plain Markdown...

  • The date must be in the past (or now) in +0300—Jekyll skips posts with a future timestamp until that time passes.
  • You don't need layout: post or math: true; _config.yml adds those automatically to every file in _posts/.

  3. Writing Markdown features

  • Inline math: $E = mc^2$ or $ds^2 = g_{\mu\nu} dx^\mu dx^\nu$
  • Block math (on its own lines with a blank line above and below):
    $$
    G_{\mu\nu} = \frac{8\pi G}{c^4} T_{\mu\nu}
    $$
  (If a post has no math and uses literal dollar signs like $10 and $20, add math: false to the top header block.)
  • Code block: wrap in triple backticks with the language name (```python ... ```).
  • Blockquote: start lines with > .
  • Footnotes: put [^1] in the text and [^1]: your footnote text anywhere below.
  • Images: drop the image into assets/images/ (e.g. assets/images/brain.png) and write:
    ![short description](/assets/images/brain.png)