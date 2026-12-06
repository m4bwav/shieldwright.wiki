Errors a missing or wrong prerequisite gives, and their fixes.

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **`SyntaxError` when `sw.py` starts.** The Python is older than 3.9. Install a newer one.
- **`No such file or directory` for `sw.py`.** Give the full path to the script inside the plugin folder, or `cd` to that folder first.

## GitHub CLI

- **`'gh' is not recognized`** or **`gh: command not found`** from `sw.py gh`. See [Install GitHub CLI](Install-GitHub-CLI). Open a new terminal after installing.
- **`gh auth status` says you are not logged in.** Run `gh auth login`.

## Other

- **`device checks are Windows only for now`.** `sw.py device` runs on Windows only.
- **gitleaks is not used.** It is optional. `sw.py repo` uses it when `gitleaks` is on the PATH (`winget install gitleaks` on Windows; see <https://github.com/gitleaks/gitleaks#installing>), and its built-in rules otherwise.
