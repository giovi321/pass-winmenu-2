<p align="center">
  <img src="resources/icon.svg" alt="Pass Winmenu 2" width="120" />
</p>

<h1 align="center">Pass Winmenu 2</h1>

<p align="center">
  <a href="https://github.com/giovi321/pass-winmenu-2/actions/workflows/ci.yml"><img src="https://github.com/giovi321/pass-winmenu-2/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/giovi321/pass-winmenu-2/actions/workflows/release.yml"><img src="https://github.com/giovi321/pass-winmenu-2/actions/workflows/release.yml/badge.svg" alt="Release"></a>
  <a href="LICENCE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/.NET-8-blue" alt=".NET 8">
  <img src="https://img.shields.io/badge/platform-Windows%2010%2F11-green" alt="Windows 10/11">
</p>

## Project status: no longer maintained

This repository is archived and read-only. Version 2.5.2 is the last release; no further features,
fixes or security updates will be published.

The reason is passkeys. The `pass` storage format, and most of the clients built on it, have no
support for passkeys (WebAuthn/FIDO2 credentials). As more sites move to passkeys, a `pass`-based
manager covers a shrinking share of logins, so I have stopped developing this one.

The existing releases stay available on the [releases page](https://github.com/giovi321/pass-winmenu-2/releases)
and keep working with any `pass` store. The code is MIT-licensed: fork it if you want to continue it.
Issues and pull requests are closed.

> **Security-audited.** The 2.4.0 release went through a full security review; all confirmed findings are fixed. See [SECURITY-REVIEW.md](SECURITY-REVIEW.md) for the report and [SECURITY.md](SECURITY.md) to report a vulnerability.

If you've ever wished your `pass` store felt as quick on Windows as it does in a terminal, this is for you.

Pass Winmenu 2 keeps your passwords the way the Linux [pass](https://www.passwordstore.org) tool does:
GPG-encrypted files in a folder, synced however you like. On top of that it adds a fast, keyboard-driven
menu, a fingerprint unlock that saves you from typing your GPG passphrase fifty times a day, and a dark,
fully themeable UI that looks like it belongs on Windows 11.

It sits quietly in the tray. Press `Ctrl Alt P`, type a few letters, hit `Enter` — the password is
decrypted and typed into whatever you were doing.

Based on [pass-winmenu](https://github.com/geluk/pass-winmenu) by Johan Geluk. It keeps the original's
idea and its `pass`-compatible storage format, and adds Windows Hello unlocking, a field viewer, TOTP
support, and a complete dark theme. Maintained by [giovi321](https://github.com/giovi321/pass-winmenu-2).

## Quick start

1. Download the latest build from the [releases page](https://github.com/giovi321/pass-winmenu-2/releases)
   and unzip it anywhere.
2. Run `pass-winmenu.exe`. It sits in the tray; press `Ctrl Alt P` to open the menu.

That's it. The exe is self-contained — the .NET 8 Desktop Runtime is bundled, so there is nothing else
to install. You'll still need GPG itself, from [Gpg4win](https://www.gpg4win.org/) or GnuPG for Windows,
and Windows 10 or 11.

The download isn't code-signed, so the first time you run it Windows SmartScreen may show "Windows
protected your PC." Click **More info**, then **Run anyway**. That's expected for an unsigned open-source
app; the source and the workflow that built the exe are both in this repo.

The app reads a `pass-winmenu.yaml` next to the exe and creates one on first run. If you've never used
`pass` before, you also need a GPG key and a password store, covered in [First-time setup](#first-time-setup).

## What it does

- **Keyboard-first access to your pass store.** A searchable menu opens at your cursor; type to filter,
  `Tab` to move, `Enter` to decrypt. The password is copied, typed into the active window, or both.
- **Windows Hello unlock.** Enrol once and your GPG passphrase is released by a fingerprint, face, or PIN
  instead of a pinentry prompt — wrapped by a TPM-backed Hello key, never stored in the clear.
- **A field viewer for every entry.** See username, URL, notes, and custom fields at a glance. The
  password stays masked until you reveal it; any field copies with a click.
- **TOTP codes.** Store a TOTP secret in an entry's metadata and `Ctrl Alt T` types the current six-digit
  code into the active window — no second app for two-factor.
- **Password generation, two ways.** Random character passwords, or XKCD-style passphrases
  ("correct horse battery staple") from the EFF word list, with a live length slider and configurable
  separators, capitalisation, and special characters.
- **Git sync built in.** Pull and push your store from the tray, with ahead/behind/diverged badges on the
  icon. Uses LibGit2Sharp or your native git, your choice.
- **A dark, config-driven theme everywhere.** Every window, the tray menu, and the title bars derive
  their palette from `interface: style:` in your yaml — one source of truth, live re-theming on save.
- **Careful with your secrets.** Clipboard entries are excluded from Windows clipboard history and cloud
  sync, auto-cleared after a timeout and on exit, and plaintext temp files are permission-locked and
  always deleted. See [Security](#security).
- **A companion CLI.** `pw list`, `pw show`, `pw enroll` for when you are in a terminal anyway.

## Usage

Press `Ctrl Alt P` to open the menu. Type to search, move with `Tab`, and hit `Enter` to decrypt the
selected entry. GPG asks for your passphrase through pinentry, or through Windows Hello if you've turned
that on. The decrypted password then goes to your clipboard, gets typed into the active window, or both,
depending on your hotkey settings.

To look through a file field by field, use the **View Entry Details** action (`Ctrl Alt O` by default,
or the tray menu). Each field shows its value, the password is masked until you reveal it, and a click
copies the value you want.

The tray menu also lets you add, edit, rename, and delete password files; renames and deletions are
committed to git like any other change.

For accounts with two-factor authentication, `Ctrl Alt T` generates the current TOTP code and types it
into the active window. See [Two-factor codes (TOTP)](#two-factor-codes-totp).

## Windows Hello unlock

Turn it on in `pass-winmenu.yaml` under `gpg.biometrics`:

```yaml
gpg:
    biometrics:
        enabled: true
        credential-name: pass-winmenu-gpg
```

Then enrol once: right-click the tray icon, open **More Actions**, and pick **Set up Windows Hello unlock**
(or run `pw enroll` from a terminal). Enter your GPG passphrase once and it's stored, unlocked from then on
with a Hello gesture.

How often you're asked is governed entirely by **gpg-agent's own passphrase cache**, so there's a single
source of truth instead of two timers fighting each other. Before each decryption pass-winmenu probes
gpg-agent's cache: if the passphrase is still cached (within gpg-agent's `default-cache-ttl` /
`max-cache-ttl`), the password is released silently with no prompt; if the cache is cold, you get a Hello
prompt. **Declining the prompt cancels the decryption** — it never falls back to a cached password. To be
asked more or less often, change gpg-agent's cache lifetimes (see `gpg.gpg-agent.config.keys`, which
pass-winmenu can manage for you, or edit `gpg-agent.conf` directly).

How it actually protects the passphrase: it's encrypted with AES-256-GCM under a key derived from a
signature made by a TPM-backed Windows Hello key (`KeyCredentialManager`), so the blob can only be
decrypted after a real Hello gesture. The weaker `UserConsentVerifier` API is deliberately not used. The
encrypted blob sits next to your config as `biometric.blob`.

Be honest with yourself about the trade-off. Your GPG passphrase now lives on the machine (TPM-wrapped)
rather than only in your head. That defends against a stolen disk and against a keylogger watching pinentry.
It does not defend against malware running as you once you've unlocked, or someone walking up to your
unlocked session. It's the same bargain your browser makes when it gates saved passwords behind Windows
Hello, and it's off by default. If GPG later rejects the stored passphrase (say you changed it) or your
Hello key gets reset, the app drops the enrolment, asks you to set it up again, and falls back to a normal
pinentry prompt in the meantime.

## Two-factor codes (TOTP)

Pass Winmenu 2 can produce the current six-digit TOTP (time-based one-time password) for an account and
either type it into the active window or copy it to the clipboard. Store the shared secret in the password
file's metadata, on its own line, as either a bare secret:

```
TOTP: JBSWY3DPEHPK3PXP
```

or a full otpauth URL (handy when you paste it straight from a provider's "manual entry" details):

```
OTPAUTH: otpauth://totp/Example:you@example.com?secret=JBSWY3DPEHPK3PXP&issuer=Example
```

The default config binds **`Ctrl Alt T`** to the `generate-totp-code` action, which types the code where
your cursor is: trigger it, pick the file, and the code is typed into whatever window was focused. To copy
it to the clipboard instead, set `type-totp-code: false` and `copy-to-clipboard: true` on that hotkey (the
tray menu's **Generate TOTP Code** entry always copies). The code is whatever is valid at that moment, so
use it before its 30-second window rolls over.

## Password generation

The "Add password" dialog generates passwords two ways, set in `pass-winmenu.yaml` under
`password-store.password-generation.style`:

- `random` (the default): random characters from the character groups you enable.
- `xkcd`: a passphrase of random dictionary words, like the [XKCD comic](https://xkcd.com/936/).

The XKCD options live under `password-generation.xkcd`:

```yaml
password-generation:
    style: xkcd
    xkcd:
        word-count: 4
        separator: '-'
        random-number-separator: false
        capitalisation: first   # none | first | upper | random
        min-word-length: 4
        max-word-length: 9
        include-number: false
        # word-list-file:       # optional custom list; defaults to the built-in EFF list
```

What each option does:

| Option | What it does | Example |
|---|---|---|
| `word-count` | How many words. More words means stronger but longer; each built-in word adds about 12.9 bits. | `4` gives four words |
| `separator` | Text between words. Use `''` for none. Ignored when `random-number-separator` is on. | `'-'` gives `Correct-Horse-Battery-Staple` |
| `random-number-separator` | Wraps every word with a random digit, one before each word and one at the end. Overrides `separator` and `include-number`. | `8word1balcony9colony0` |
| `capitalisation` | `none` (lower), `first` (Title Case), `upper` (ALL CAPS), or `random` (each word entirely upper or lower). | `random` gives `CORRECT horse BATTERY staple` |
| `min-word-length` / `max-word-length` | Only use words in this length range. The built-in list runs 3 to 9 letters. | `4` to `9` |
| `include-number` | Tacks a random two-digit number on the end, for sites that demand a digit. Ignored when `random-number-separator` is on. | `Correct-Horse-Battery-Staple-42` |
| `word-list-file` | Your own word list, one word per line. Blank uses the built-in list. | |

Turn on `random-number-separator` together with `capitalisation: random` and you get passwords like
`8WORD1balcony9COLONY0`.

The built-in list is the [EFF large diceware word list](https://www.eff.org/dice) (7776 words), used under
CC BY 3.0. Point `word-list-file` at your own list to override it.

### Length slider

The generate dialog has a **length slider** (8–64) that controls the total password length live as you
drag it. For `random` style it sets the exact character count; for `xkcd` style the number *and* length of
words adapt automatically to approximate the chosen length (the label shows the realised length and word
count). The slider starts at `password-generation.length` and applies to the current session only — it
never rewrites your yaml.

### Special characters

Some services demand a special character even when it adds nothing. A **toggle** in the generate dialog
appends them on top of the generated password, and you configure exactly what it does under
`password-generation.special-characters`:

```yaml
password-generation:
    special-characters:
        enabled: false          # default state of the in-window toggle
        characters: '!@#$%^&*'  # pool to draw from
        count: 1                # how many to add
        placement: end          # end | start | random
```

| Option | What it does | Example |
|---|---|---|
| `enabled` | Whether the dialog toggle starts on. | `true` |
| `characters` | The pool drawn from when adding characters. | `'!'` always adds `!` |
| `count` | How many characters to add. | `1` |
| `placement` | `end` (append), `start` (prepend), or `random` (insert at random positions). | `end` gives `password!` |

For the classic "just put a `!` at the end" case, set `characters: '!'`, `count: 1`, `placement: end`.

## Security

The 2.4.0 release was preceded by a full, systematic security review of the codebase — process invocation,
secret handling, cryptography, configuration parsing, update checking, and the CI/CD supply chain. All nine
confirmed findings were fixed; the complete report with evidence and remediation notes lives in
[SECURITY-REVIEW.md](SECURITY-REVIEW.md). Highlights of how the app treats your secrets today:

- Clipboard entries carrying a password or TOTP code are **excluded from Windows clipboard history (Win+V)
  and cloud clipboard sync**, auto-cleared after a configurable timeout, and cleared on app exit.
- The GPG passphrase travels via stdin, never the command line, and is zeroed from memory after use; logs
  never contain decrypted content.
- External editing writes plaintext to a temp file with **owner-only permissions**, always deleted
  afterwards — even on errors.
- git, GPG, PowerShell, and Explorer are launched by absolute path, and git remote names are validated,
  closing PATH-hijacking and argument-injection paths from a malicious repository or config.
- `gpg-agent.conf` management is restricted to a whitelist of benign options.
- Release builds are produced by a pinned, minimal-permission GitHub Actions workflow from this exact
  source tree.

Found something? Please report it privately via [SECURITY.md](SECURITY.md).

## Configuration

There are two config files, and the difference trips people up:

- `pass-winmenu/embedded/default-config.yaml` in the source tree is the reference. It documents every
  option and gets compiled into the exe. Read it when you want to know what a setting does or copy a new one.
- `pass-winmenu.yaml` next to `pass-winmenu.exe` is your personal copy, and the one the app actually reads.
  It's created from the reference the first time you run the app, so it won't grow new options on its own;
  copy those across by hand. To start fresh, delete it and restart, then put your store path back.

The colours under `interface: style:` drive the whole UI, not just the selection menu: every dialog, the
tray menu, and the title bars derive their palette from the configured background and accent (`[accent]`
means the Windows accent colour). Config edits re-theme open windows immediately; the tray menu picks up
new colours after a restart.

## First-time setup

Skip this if you already use `pass`.

### A GPG key

If you don't have a key yet, start the app, right-click the tray icon, and choose **Open shell** for a
PowerShell window. Then:

```
gpg --gen-key
```

The passphrase you set here is what decrypts your passwords, so make it a good one.

### A password store

Pick a folder for your passwords (the default is `%USERPROFILE%\.password-store`):

```
mkdir $HOME\.password-store
```

Put the email address or key ID of your GPG key in a `.gpg-id` file at the root of the store:

```
echo "myemail@example.com" | Out-File -Encoding utf8 $HOME\.password-store\.gpg-id
```

If you chose a different folder, set `password-store.location` in `pass-winmenu.yaml` and restart.

### Across devices

The store is just files, so sync it however you like (Git, Syncthing, Dropbox, and so on). For Git:

```
cd $HOME\.password-store
git init; git add -A; git commit -m "Initialise password repository"
git remote add origin https://github.com/yourusername/password-store.git
git push --set-upstream origin master
```

### On a second machine

Export your secret key where it already works, copy it over, import it, and trust it:

```
gpg --export-secret-key -a youremailaddress@example.com > private.key   # source machine
gpg --import private.key                                                # target machine
gpg --edit-key youremailaddress@example.com                             # then: trust -> 5 -> save
```

Then clone your store and point `pass-winmenu.yaml` at it.

## Command line (`pw`)

A companion command-line tool, `pw`, comes with it:

- `pw list` lists passwords.
- `pw show password <path>` prints a password.
- `pw show all <path>` prints a whole file.
- `pw show key <key> <path>` prints one field.
- `pw enroll` sets up Windows Hello unlock.

## Tech stack

| Component    | Technology |
| ------------ | ---------- |
| App          | C#, WPF + WinForms on .NET 8 (`net8.0-windows10.0.19041.0`) |
| Encryption   | GPG (Gpg4win / GnuPG), via stdin passphrases |
| Windows Hello| `KeyCredentialManager` (TPM-backed) + AES-256-GCM + DPAPI |
| Git sync     | LibGit2Sharp or native git |
| Config       | YAML (YamlDotNet), single `pass-winmenu.yaml` |
| CLI          | `pw`, System.CommandLine |
| Tests        | xUnit + Moq + Shouldly |
| Distribution | Self-contained single-file exe via GitHub Actions |

## Build from source

You need the .NET 8 SDK. The project targets `net8.0-windows10.0.19041.0` because the Windows Hello APIs
live in the Windows 10 SDK.

```
dotnet build pass-winmenu.sln -c Release
```

Or open `pass-winmenu.sln` in Visual Studio. To produce the self-contained single-file exe that releases
ship:

```
dotnet publish pass-winmenu/pass-winmenu.csproj -c Release -r win-x64 -p:SelfContained=true
```

## Repository layout

| Path | What it is |
|------|------------|
| `pass-winmenu/` | The tray application (WPF, .NET 8). |
| `pass-winmenu/src/` | The application code, grouped by area: `Actions`, `Biometrics`, `Configuration`, `ExternalPrograms/Gpg`, `Hotkeys`, `Jobs`, `Notifications`, `PasswordGeneration`, `PasswordManagement`, `UpdateChecking`, `Utilities`, `WinApi`, `Windows`. |
| `pass-winmenu/embedded/` | Resources baked into the exe: `default-config.yaml` (the reference config), `wordlist.txt` (the EFF list for XKCD passphrases), and the tray icons. |
| `commandline/` | The `pw` command-line tool. |
| `pass-winmenu-tests/` | Unit tests (xUnit). |
| `resources/` | The icon SVGs and `generate_icons.py`, which regenerates the `.ico` files in `pass-winmenu/embedded/`. Used only during development. |
| `pass-winmenu.sln` | The solution. |

## Credits and licence

Pass Winmenu 2 is a fork of [pass-winmenu](https://github.com/geluk/pass-winmenu) by Johan Geluk, who
deserves the credit for the original. This fork is maintained by [giovi321](https://github.com/giovi321)
and uses the same licence as the [original project](https://github.com/geluk/pass-winmenu).

Want it on another platform? See https://www.passwordstore.org/#other.
