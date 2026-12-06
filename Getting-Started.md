New to this? Do these in order, skipping any you already have.

1. Python 3.10 or later. Skip if `python --version` prints 3.10 or later; otherwise see [Install Python](Install-Python).
2. Optional: a converter for PDF, MOBI, AZW3 or old Office files ([Optional tools](Optional-Tools)). Skip it for EPUB, DOCX, HTML and text.
3. The plugin, as below.

Stuck? See [Troubleshooting](Troubleshooting).

## Install

From the README (not run for this wiki):

<!-- snippets: skip (install commands change the agent setup) -->
```sh
git clone https://github.com/m4bwav/readwright
claude plugin marketplace add ./readwright
claude plugin install readwright@readwright
```

Other agents that read Agent Skills can link or copy `skills/readwright` into their skills folder.

## First run

Check what this machine can read:

```sh
python skills/readwright/scripts/rw.py formats
```

The last line lists the converters it found. On the PC that checked this page (Windows 11, 2026-12-06), with every optional tool installed:

```text
tools: pdftotext=yes, pdfinfo=yes, pdffonts=yes, mutool=yes, ebook-convert=yes, soffice=yes, antiword=yes, pandoc=yes, markitdown=yes
```

Then ask your agent something like "what happens in chapter 3 of book.epub?". It runs `rw.py toc` first, then reads only that chapter.
