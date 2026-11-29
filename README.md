# E-Mail Guesser

E-Mail Guesser generates possible e-mail addresses from a first name, a surname and a domain. It comes in three versions: a Python script, a POSIX shell script and a standalone HTML page. The shell and HTML versions need no dependencies beyond standard system tools or a web browser.

---

## Files

- `emailguesser.py`: Python version for the terminal.
- `emailguesser.sh`: POSIX shell version for Linux and macOS.
- `emailguesser.html`: browser version that runs entirely on your machine.
- `LICENSE`: GPL-3.0.

---

## Requirements

- **Python version:** Python 3.
- **Shell version:** a POSIX shell (`sh`, `bash`, `zsh` and similar) plus the standard utilities `sed`, `grep`, `cut`, `tr`, `sort`, `paste`, `wc` and `date`. These ship with Linux and macOS. `xdg-open` is used on Linux to open saved files if it is installed.
- **HTML version:** any modern browser with JavaScript enabled.

---

## Input

The Python and shell versions accept the same input in three ways:

- **Comma-separated:** `John, Doe, example.com`
- **Space-separated:** `John Doe example.com`
- **One value per prompt:** press Enter without typing anything, then enter the first name, surname and domain on separate lines.

The domain may include a leading `@`, which is removed automatically. The HTML version uses three separate fields instead.

---

## Output

The Python and shell versions ask you to choose `C` to print the results to the console or `F` to save them to a file. Saved files are named `emails_HH-MM_DD_MM_YY.txt`, for example `emails_14-30_10_01_25.txt`. On macOS the shell version opens the file automatically, and on Linux it uses `xdg-open` where available.

The HTML version has **Generate**, **Copy** and **Download** buttons. Downloads use the same file naming scheme. The Copy button relies on the browser clipboard API, which some browsers restrict for local files. If it fails, select the results and copy them manually.

---

## Usage

### Python

```
python emailguesser.py
```

### Shell

```
chmod +x emailguesser.sh
./emailguesser.sh
```

You can also run it without changing permissions with `sh emailguesser.sh`.

### HTML

Open `emailguesser.html` in your browser. No server or installation is needed. Enter the details and click **Generate**.

---

## Example

```
$ python emailguesser.py
Enter the first name, surname, and domain (comma-separated or space-separated) or press Enter to input separately:
John, Doe, example.com
Do you want to display the results in the console or save to a file? (C/F): C
```

The results are common variations of the name at the domain, such as `John.Doe@example.com`, `J.Doe@example.com` and `JDoe@example.com`.

---