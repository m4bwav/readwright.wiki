Errors a missing or wrong prerequisite gives, and their fixes.

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **`SyntaxError` when `rw.py` starts.** The Python is older than 3.10. Install a newer one.
- **`No such file or directory` for `rw.py`.** Give the full path to the script inside the plugin folder, or `cd` to that folder first.

## Converters

- **`rw.py` says a PDF, MOBI or DOC needs a tool.** The converter for that format is missing. See [Optional tools](Optional-Tools), then run `rw.py formats` to confirm it is found.
- **A book is reported as DRM-protected.** readwright does not open DRM-protected books or password-protected Office files. Use a copy without DRM.
- **`read` refuses and prints the table of contents.** The text is longer than `--max-chars` (25,000 by default). Pick sections with `--section` or `--title`.
