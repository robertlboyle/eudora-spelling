# Classic Eudora Spelling Importer

Classic Eudora (versions 6 and 7) kept the words you taught its spell checker, with Add to Dictionary
and Ignore All, and your "always change this word to that one" pairs, in text files in its folder.
This small Windows program adds them to **Windows' own spelling dictionary**, so Word, Outlook, Edge,
[Eleonora](https://software.planet.net/eleonora.html), and every other program using Windows' spell
checker stops flagging them.

Download the signed program (64-bit and 32-bit): https://software.planet.net/misc-tools/

## Using it

- **Double-click it**: choose classic Eudora's folder (the one with `eudora.ini`, `In.mbx`, and the
  `.tlx` files), see what it found and how much is new to Windows, pick the dictionary, and add them.
- **In a command window**: it's a command. Run it with nothing after it for the full manual.

```powershell
.\eudora-spelling.exe "C:\Program Files (x86)\Qualcomm\Eudora" --dry-run
.\eudora-spelling.exe D:\OldMail\Eudora --language en-GB
.\eudora-spelling.exe C:\Eudora --typos --json
```

Options: `--language TAG`, `--list-languages`, `--typos`, `--dry-run`, `--json`, `--quiet`, `--gui`.
Exit codes: 0 done, 1 no classic Eudora spelling files in the folder, 2 the command line wasn't
understood, 3 the folder can't be read, 4 Windows has no spell checker for that language, 5 Windows
refused a word.

## What it reads and writes

- **Reads** `uignore.tlx` (your words), `UCHANGE.TLX` and `usuggest.tlx` (your pairs), and with
  `--typos` `AUTOCORR.TLX` (the typo list classic came with), in the folder named and the folders right
  inside it. It never changes anything there.
- **Writes** through Windows' Spell Checking API (Windows 8 and later): the words into the user
  dictionary for the chosen language (`ISpellChecker::Add`; a word Windows already knows is skipped),
  the pairs into its autocorrect list (`ISpellChecker::AutoCorrect`).
- It doesn't go online and sends nothing anywhere.

To take words out again: `%APPDATA%\Microsoft\Spelling\<language>\default.dic` (words) and
`default.acl` (pairs) are plain text files; delete a line, or the file.

## Building

Needs [Rust](https://rustup.rs) and Visual Studio's Build Tools (C++ workload) on Windows.

```powershell
cargo build --release                                   # 64-bit: target\release\eudora-spelling.exe
rustup target add i686-pc-windows-msvc
cargo build --release --target i686-pc-windows-msvc     # 32-bit
```

Its only library is Microsoft's [`windows`](https://crates.io/crates/windows) crate. On other
systems it builds but only says it runs on Windows.

## License

Free to use, change, and share, under your choice of the [MIT](LICENSE-MIT) or
[Apache 2.0](LICENSE-APACHE) license. Copyright Planet Networks. No warranty and no support, but
reported bugs are fixed quickly where we can: software@planet.net.
