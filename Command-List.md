<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `rw.py` 0.76.1, printed from the tool's own help.

| command | what it does |
|---|---|
| [`info`](#info) | format, size, metadata, sections, words, tokens |
| [`toc`](#toc) | numbered sections with titles and word counts |
| [`outline`](#outline) |  |
| [`read`](#read) | text of chosen sections |
| [`grep`](#grep) | regex search with section and paragraph context |
| [`quotes`](#quotes) | check each quote appears in the text (after normalising quotes, dashes, hyphens, case) |
| [`facts`](#facts) | findings file for a long read: add, supersede, retract, open, close, check, show |
| [`rank`](#rank) | sections (or paragraphs) ranked by BM25 for a few topic words: which to read first |
| [`note`](#note) | the endnote a marker like \[39\] points at (notes restart per chapter) |
| [`image`](#image) | write a picture marked \[image omitted: NAME\] to a file, to look at a table or formula set as an image |
| [`terms`](#terms) | a glossary's headwords, one per line with the start of each definition |
| [`dump`](#dump) | whole text to a file with section markers |
| [`ocr`](#ocr) | OCR a scanned PDF or image-only EPUB once; info, toc, read and grep then use the text |
| [`page`](#page) | render PDF pages to PNG files, to look at plates, tables or a doubtful text layer |
| [`formats`](#formats) | supported formats and installed tools |

## info

Format, size, metadata, sections, words, tokens

<details><summary>Usage and options</summary>

```text
usage: rw.py info [-h] [--member MEMBER] [--via {pandoc,markitdown}] [--no-cache] [--json] file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --member MEMBER       file inside a zip archive (name, suffix or number from toc)
  --via {pandoc,markitdown}
                        convert with an installed external tool instead
  --no-cache            do not reuse cached conversions
  --json
```

</details>

## toc

Numbered sections with titles and word counts

<details><summary>Usage and options</summary>

```text
usage: rw.py toc [-h] [--member MEMBER] [--via {pandoc,markitdown}] [--no-cache] [--json]
                 [--limit LIMIT] [--ids] [--hide REGEX] [--match REGEX] [--depth DEPTH] [--code]
                 [--group] [--chapters]
                 file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --member MEMBER       file inside a zip archive (name, suffix or number from toc)
  --via {pandoc,markitdown}
                        convert with an installed external tool instead
  --no-cache            do not reuse cached conversions
  --json
  --limit LIMIT
  --ids                 also print each section's id (file#fragment, page, sheet)
  --hide REGEX          leave out sections whose title matches (Exercises, audio tracks); numbers
                        stay the same
  --match REGEX         keep only sections whose title matches, with the numbers read --section
                        takes (instead of grep -n on a saved toc, whose line numbers are not
                        section numbers)
  --depth DEPTH         only sections at indent depth N or less (1 = parts and chapters); word
                        counts include the sections below
  --code                also show how many of each section's words are code blocks (EPUB, HTML,
                        Markdown): pick prose sections before reading
  --group               PDF with no outline: fold pages that share a running head into page ranges
                        (chapters)
  --chapters            one page per section (scans, OCR): list chapters from the Chapter N
                        headings on the pages
```

</details>

## outline

<details><summary>Usage and options</summary>

```text
usage: rw.py toc [-h] [--member MEMBER] [--via {pandoc,markitdown}] [--no-cache] [--json]
                 [--limit LIMIT] [--ids] [--hide REGEX] [--match REGEX] [--depth DEPTH] [--code]
                 [--group] [--chapters]
                 file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --member MEMBER       file inside a zip archive (name, suffix or number from toc)
  --via {pandoc,markitdown}
                        convert with an installed external tool instead
  --no-cache            do not reuse cached conversions
  --json
  --limit LIMIT
  --ids                 also print each section's id (file#fragment, page, sheet)
  --hide REGEX          leave out sections whose title matches (Exercises, audio tracks); numbers
                        stay the same
  --match REGEX         keep only sections whose title matches, with the numbers read --section
                        takes (instead of grep -n on a saved toc, whose line numbers are not
                        section numbers)
  --depth DEPTH         only sections at indent depth N or less (1 = parts and chapters); word
                        counts include the sections below
  --code                also show how many of each section's words are code blocks (EPUB, HTML,
                        Markdown): pick prose sections before reading
  --group               PDF with no outline: fold pages that share a running head into page ranges
                        (chapters)
  --chapters            one page per section (scans, OCR): list chapters from the Chapter N
                        headings on the pages
```

</details>

## read

Text of chosen sections

<details><summary>Usage and options</summary>

```text
usage: rw.py read [-h] [--member MEMBER] [--via {pandoc,markitdown}] [--no-cache]
                  [--section SECTION] [--title TITLE] [--chapter CHAPTER] [--max-chars MAX_CHARS]
                  [--offset OFFSET] [--each-chars N] [--from REGEX] [--until REGEX]
                  [--at-para AT_PARA] [--out OUT] [--out-dir OUT_DIR] [--format {txt,md}]
                  [--with-next] [--compact] [--max-words MAX_WORDS] [--strip-boilerplate]
                  [--skip-code] [--max-row-words N] [--drop-repeated] [--drop-captions]
                  [--drop-images] [--min-para-words N] [--drop-epigraphs]
                  [--lang {de,en,es,fr,it,nl,pt}] [--headings] [--quiet]
                  file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --member MEMBER       file inside a zip archive (name, suffix or number from toc)
  --via {pandoc,markitdown}
                        convert with an installed external tool instead
  --no-cache            do not reuse cached conversions
  --section, -s SECTION
                        N, N-M, N- or N,M (numbers from toc); repeat to add more
  --title, -t TITLE     regex matched against section titles and ids (case-insensitive)
  --chapter CHAPTER     N, N-M or N,M: sections by the chapter number printed in their titles, not
                        toc positions
  --max-chars MAX_CHARS
                        cap on characters printed (default 25000)
  --offset OFFSET       start this many characters into the selection
  --each-chars N        with several sections: cap each one at N chars (a resume line per cut
                        section); --max-chars still caps the total
  --from REGEX          print each selected section from its first match on, skip sections without
                        one ('Key takeaways' across chapters); case-sensitive, (?i) to ignore
                        case; ^ and $ match at lines
  --until REGEX         print each selected section up to, not including, its first match (after
                        --from's match when both are set); a section without one prints whole.
                        Case and ^ $ as --from
  --at-para AT_PARA     with --section: start at this paragraph (numbers from grep)
  --out OUT             write the selection to this file instead of stdout
  --out-dir OUT_DIR     write each selected section to its own file in this folder (NNN-title.txt)
                        and list their sizes
  --format {txt,md}
  --with-next           also read the section after each selected one
  --compact             no blank line between paragraphs (offsets then count the compact text;
                        pass it again with --offset)
  --max-words MAX_WORDS
                        show at most this many words of each section (batch reads)
  --strip-boilerplate   drop lines repeated on most pages (PDF footers, page numbers, running
                        headers)
  --skip-code           drop code blocks (<pre> or a code-classed div in EPUB and HTML, fenced
                        Markdown; not PDF) and say how many words went
  --max-row-words N     read only: cut table rows over N words and mark the cut (books that set
                        chat replies or samples in tables)
  --drop-repeated       drop short paragraphs that recur in 30% or more of sections, verbatim or
                        with the same last four words (image credits, copyright notices)
  --drop-captions       drop paragraphs that start like a caption (Figure 3-1. or Table 2.4:):
                        long figure captions --min-para-words keeps
  --drop-images         remove [image omitted: NAME] marker lines (a book with many figures)
  --min-para-words N    drop body paragraphs under N words: figure labels and notation debris in
                        OCR text
  --drop-epigraphs      drop quotations of 80 words or fewer followed by a dash attribution line
                        of 8 words or fewer (both paragraphs)
  --lang {de,en,es,fr,it,nl,pt}
                        on a multilingual edition keep the paragraphs whose common words favour
                        this language; a footer says how many went
  --headings            list only the headings of the selected sections, indented by level, with
                        paragraph numbers for --at-para and the words under each
  --quiet, -q           no [readwright: ...] advice lines (cut footers stay)
```

</details>

## grep

Regex search with section and paragraph context

<details><summary>Usage and options</summary>

```text
usage: rw.py grep [-h] [--member MEMBER] [--via {pandoc,markitdown}] [--no-cache] [--json]
                  [--quiet] [-C CONTEXT] [-A AFTER] [-i] [--case-sensitive] [-F] [--max MAX]
                  [--per-section N] [--width WIDTH] [--count] [--section SECTION] [--title TITLE]
                  [--format {txt,md}] [--strip-boilerplate] [--skip-code]
                  [--lang {de,en,es,fr,it,nl,pt}]
                  file pattern

positional arguments:
  file
  pattern

options:
  -h, --help            show this help message and exit
  --member MEMBER       file inside a zip archive (name, suffix or number from toc)
  --via {pandoc,markitdown}
                        convert with an installed external tool instead
  --no-cache            do not reuse cached conversions
  --json
  --quiet, -q           no [readwright: ...] advice line (the match count stays)
  -C, --context CONTEXT
                        paragraphs of context
  -A, --after AFTER     paragraphs after each hit, shown up to --width (the code block after the
                        prose that names it)
  -i, --ignore-case     match any case (the default when the pattern is all lower case)
  --case-sensitive      match case exactly even for an all-lower-case pattern
  -F, --fixed           pattern is a plain string
  --max MAX             paragraphs shown (default 20)
  --per-section N       at most N paragraphs from each section, so one busy section does not take
                        every hit
  --width WIDTH         characters shown per matching paragraph
  --count               only counts per section
  --section, -s SECTION
                        as for read; repeat to add more
  --title, -t TITLE
  --format {txt,md}     read format the printed offsets count in
  --strip-boilerplate   as for read; use it on both so paragraph numbers agree
  --skip-code           as for read: search prose only; use it on both so paragraph numbers agree
  --lang {de,en,es,fr,it,nl,pt}
                        as for read; use it on both so paragraph numbers agree
```

</details>

## quotes

Check each quote appears in the text (after normalising quotes, dashes, hyphens, case)

<details><summary>Usage and options</summary>

```text
usage: rw.py quotes [-h] [--member MEMBER] [--via {pandoc,markitdown}] [--no-cache] [--json]
                    [--from QFILE]
                    file [quote ...]

positional arguments:
  file
  quote                 quotes to check

options:
  -h, --help            show this help message and exit
  --member MEMBER       file inside a zip archive (name, suffix or number from toc)
  --via {pandoc,markitdown}
                        convert with an installed external tool instead
  --no-cache            do not reuse cached conversions
  --json
  --from QFILE          file with one quote per line
```

</details>

## facts

Findings file for a long read: add, supersede, retract, open, close, check, show

<details><summary>Usage and options</summary>

```text
usage: rw.py facts [-h] [--text TEXT] [--ref REF] [--book BOOK] [--tolerance TOLERANCE] [--strict]
                   [--member MEMBER] [--via {pandoc,markitdown}] [--json]
                   {add,supersede,retract,open,close,check,show} factsfile [id]

positional arguments:
  {add,supersede,retract,open,close,check,show}
  factsfile             JSONL findings log (append-only)
  id                    finding (F3) to supersede or retract, question (Q2) to close

options:
  -h, --help            show this help message and exit
  --text TEXT           the finding, question, retraction reason or answer
  --ref REF             where the finding rests: §N ¶P (section, paragraph as quotes and read
                        number them)
  --book BOOK           with check: resolve every ref (and quoted span) against this file; with
                        add: record it in the log
  --tolerance TOLERANCE
                        with check: also accept a quote up to N paragraphs after the cited one
                        (default 0)
  --strict              with check: exit 3 when a finding has no quote to verify (UNCHECKED)
  --member MEMBER       as for read
  --via {pandoc,markitdown}
                        as for read
  --json
```

</details>

## rank

Sections (or paragraphs) ranked by BM25 for a few topic words: which to read first

<details><summary>Usage and options</summary>

```text
usage: rw.py rank [-h] [--member MEMBER] [--via {pandoc,markitdown}] [--no-cache] [--json]
                  [--paras] [--sentences] [--context CONTEXT] [--body] [--top TOP] [--width WIDTH]
                  [--k1 K1] [--b B] [--section SECTION] [--title TITLE] [--strip-boilerplate]
                  file query [query ...]

positional arguments:
  file
  query                 topic words; stop words and plural or -ing endings are folded

options:
  -h, --help            show this help message and exit
  --member MEMBER       file inside a zip archive (name, suffix or number from toc)
  --via {pandoc,markitdown}
                        convert with an installed external tool instead
  --no-cache            do not reuse cached conversions
  --json
  --paras               rank paragraphs instead of sections
  --sentences           rank paragraphs and show each one's best-scoring sentence as printed,
                        between >> <<, with --context sentences either side
  --context CONTEXT     sentences shown either side with --sentences (default 1)
  --body                leave out everything from a NOTES, BIBLIOGRAPHY or INDEX section on
  --top, --limit TOP    results shown (default 10)
  --width WIDTH         characters of each paragraph shown with --paras
  --k1 K1               BM25 term-frequency saturation (1.2 to 2.0)
  --b B                 BM25 length normalisation (0 none, 1 full)
  --section, -s SECTION
                        as for read; repeat to add more
  --title, -t TITLE
  --strip-boilerplate   as for read
```

</details>

## note

The endnote a marker like \[39\] points at (notes restart per chapter)

<details><summary>Usage and options</summary>

```text
usage: rw.py note [-h] [--member MEMBER] [--via {pandoc,markitdown}] [--no-cache]
                  --section SECTION [--width WIDTH]
                  file number

positional arguments:
  file
  number

options:
  -h, --help            show this help message and exit
  --member MEMBER       file inside a zip archive (name, suffix or number from toc)
  --via {pandoc,markitdown}
                        convert with an installed external tool instead
  --no-cache            do not reuse cached conversions
  --section, -s SECTION
                        the section the marker was read in
  --width WIDTH         characters shown
```

</details>

## image

Write a picture marked \[image omitted: NAME\] to a file, to look at a table or formula set as an image

<details><summary>Usage and options</summary>

```text
usage: rw.py image [-h] [--out-dir OUT_DIR] file name

positional arguments:
  file
  name

options:
  -h, --help         show this help message and exit
  --out-dir OUT_DIR  folder to write it in
```

</details>

## terms

A glossary's headwords, one per line with the start of each definition

<details><summary>Usage and options</summary>

```text
usage: rw.py terms [-h] [--member MEMBER] [--via {pandoc,markitdown}] [--no-cache]
                   [--section SECTION] [--width WIDTH]
                   file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --member MEMBER       file inside a zip archive (name, suffix or number from toc)
  --via {pandoc,markitdown}
                        convert with an installed external tool instead
  --no-cache            do not reuse cached conversions
  --section, -s SECTION
                        glossary section(s); default: those titled Glossary
  --width WIDTH         definition characters shown
```

</details>

## dump

Whole text to a file with section markers

<details><summary>Usage and options</summary>

```text
usage: rw.py dump [-h] [--member MEMBER] [--via {pandoc,markitdown}] [--no-cache] [--out OUT]
                  [--format {txt,md}]
                  file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --member MEMBER       file inside a zip archive (name, suffix or number from toc)
  --via {pandoc,markitdown}
                        convert with an installed external tool instead
  --no-cache            do not reuse cached conversions
  --out OUT
  --format {txt,md}
```

</details>

## ocr

OCR a scanned PDF or image-only EPUB once; info, toc, read and grep then use the text

<details><summary>Usage and options</summary>

```text
usage: rw.py ocr [-h] [--pages PAGES] [--dpi DPI] [--batch BATCH] [--force] file

positional arguments:
  file

options:
  -h, --help     show this help message and exit
  --pages PAGES  only these pages, N or N-M (added to what is already kept)
  --dpi DPI      render resolution (default 200)
  --batch BATCH  pages per render-and-OCR round; progress is saved after each (default 25, 5 with
                 Unlimited-OCR-2)
  --force        redo pages already OCR'd
```

</details>

## page

Render PDF pages to PNG files, to look at plates, tables or a doubtful text layer

<details><summary>Usage and options</summary>

```text
usage: rw.py page [-h] [--dpi DPI] [--out-dir OUT_DIR] file pages

positional arguments:
  file
  pages              N, N-M or N,M

options:
  -h, --help         show this help message and exit
  --dpi DPI          render resolution (default 60)
  --out-dir OUT_DIR  folder to write them in
```

</details>

## formats

Supported formats and installed tools

<details><summary>Usage and options</summary>

```text
usage: rw.py formats [-h] [--json]

options:
  -h, --help  show this help message and exit
  --json
```

</details>
