readwright reads EPUB, FB2, DOCX, ODT, PPTX, XLSX, HTML, text, RTF, CSV, JSON, email and zip files with Python alone. For the formats below it calls a converter you install yourself; it never installs one. `rw.py formats` says which it found. Install only what you need, then open a new terminal.

| Program | Adds | Get it |
|---|---|---|
| Poppler (`pdftotext`) | PDF text | Windows: `winget install --id oschwartz10612.Poppler --exact`; macOS: `brew install poppler`; Linux: `sudo apt install poppler-utils` |
| MuPDF (`mutool`) | PDF text with sections from the PDF's own outline, and `page` images | <https://mupdf.com/releases> |
| calibre (`ebook-convert`) | MOBI, AZW, AZW3, PRC, PDB, LIT, DjVu, CHM; KFX with the KFX Input plugin | <https://calibre-ebook.com/download> or `winget install --id calibre.calibre --exact` |
| LibreOffice (`soffice`) | old DOC, XLS and PPT files | <https://www.libreoffice.org/download/> or `winget install --id TheDocumentFoundation.LibreOffice --exact` |
| antiword | old DOC files, without LibreOffice | your package manager (`sudo apt install antiword`) |
| pandoc | anything pandoc reads, through `--via pandoc` | <https://pandoc.org/installing.html> or `winget install --id JohnMacFarlane.Pandoc --exact` |
| markitdown | anything markitdown reads, through `--via markitdown` | `python -m pip install "markitdown[all]"` |

Links go to each project's own download page, read 2026-12-06. All of these were installed on the Windows 11 PC that checked this page, and `rw.py formats` reported each as found; the install commands themselves were not rerun. readwright also looks where the installers put these programs when they are not on the PATH (calibre's and LibreOffice's program folders, winget's folders, pip's user scripts folder), so a tool installed after the agent's terminal started is usually found anyway.

If something goes wrong, see [Troubleshooting](Troubleshooting).
