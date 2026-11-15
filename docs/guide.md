# sync2kindle user guide

## Table of Contents

- [Introduction](#introduction)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Basic Usage](#basic-usage)
- [How synchronization works](#how-synchronization-works)
- [History](#history)
- [Configuration](#configuration)
- [E-mail Delivery](#e-mail-delivery)
- [Covers and page numbers](#covers-and-page-numbers)
- [Troubleshooting](#troubleshooting)

## Introduction

**sync2kindle** (`s2k`) keeps books in a local directory and on your Kindle in sync.
You run it from a terminal whenever you want to send new books or synchronize
changes. It can also send books through Amazon's Send to Kindle e-mail service.

**USB and MTP sync can delete books on either side.** If you delete a previously
synced book from the Kindle, the next sync deletes the local copy. Deleting a
local book removes the device copy too. Keep backups and preview changes with
`--dry-run`, especially when using a new configuration.

### Supported Connection Methods

Both `mtp` and `usb` use a USB cable. Choose the command based on how your Kindle
appears on your computer:

- **`mtp`:** For Kindles that use Media Transfer Protocol (MTP), including recent
  Scribe models, Paperwhite 12th generation, and Colorsoft.
- **`usb`:** For Kindles that appear as a mounted drive, including Kindle 3/4,
  Paperwhite 2, Paperwhite 10th generation, and Voyage.
- **`mail`:** For wireless delivery through Amazon's Send to Kindle e-mail service.
  This sends books but cannot read or remove device content.

### Key Features

- Send new and updated books, and synchronize deletions over USB or MTP.
- Preserve your author and genre subdirectories on the device.
- Copy cover thumbnails and page indexes where supported.
- Preview changes before applying them.
- Keep separate histories for multiple devices and target directories.
- Save settings in a YAML configuration file.
- Create a diagnostic report when something goes wrong.

### Supported Book Formats (USB/MTP)

The default configuration recognizes:

- `.mobi` — Mobipocket books
- `.azw3` — Kindle Format 8 books
- `.azw8`, `.kfx` — KFX books
- `.pdf` — PDF documents

Files are copied as they are; s2k does not convert them. The Kindle must support
the book's format.

### Supported Formats (E-mail Delivery)

s2k allows these extensions for e-mail delivery:
`.doc`, `.docx`, `.html`, `.htm`, `.rtf`, `.txt`, `.jpeg`, `.jpg`, `.gif`, `.png`,
`.bmp`, `.pdf`, and `.epub`.

Amazon's current format and delivery limits still apply. Set `book_extensions`
to the formats you want to send; the default list is intended for USB/MTP and
does not include EPUB. See [E-mail delivery](#e-mail-delivery) for a working example.

### Supported Kindle Devices

USB synchronization has been tested with Paperwhite 2, Paperwhite 10th generation,
and Voyage. MTP synchronization has been tested with Paperwhite 12th generation.
See the [README](../README.md#supported-platforms-and-devices) for tested computer
platforms.

<details>
<summary>USB identifiers recognized by s2k (for troubleshooting)</summary>

These are the vendor and product IDs reported by the device, not settings you
need to enter:

| USB vendor:product ID | Device family | Command |
|-----------------------|---------------|---------|
| `1949:0002` | Kindle | `usb` |
| `1949:0004` | Kindle 3/4/Paperwhite | `usb` |
| `1949:9981` | MTP Kindle models, including Scribe/Paperwhite 12/Colorsoft | `mtp` |

</details>

## Installation

1. Open the [releases page](https://github.com/rupor-github/sync2kindle/releases).
2. Choose the archive for your operating system and processor.
3. Unpack it into a convenient directory.

Release archives are named after the binary they contain:

- `s2k-*` archives contain the full build with `mtp`, `usb`, `mail`, `history`, and `dumpconfig` commands.
- `s2km-*` archives contain the minimal build with only `mail`, `history`, and `dumpconfig` commands.

Choose `s2k` if you want to sync over a USB cable. Either build can send e-mail.
In e-mail, history, and configuration examples below, you can replace `s2k` with
`s2km` if you use the minimal build.

Go does not need to be installed. See [System Requirements](../README.md#system-requirements)
for operating system and hardware requirements.

**Additional software:**

- **Windows:** No additional libraries are needed.
- **Linux, full build:** Install `libmtp` using your distribution's package manager.
- **macOS, full build:** Install `libmtp`, for example with `brew install libmtp`.
- **Minimal build:** No `libmtp` is needed, but USB and MTP commands are not included.

The examples assume the executable is on your `PATH`, so you can run it as `s2k`
from any directory. Otherwise, use its full path. To run it from the directory
where you unpacked it, use `./s2k` on Linux/macOS or `.\s2k.exe` in Windows
PowerShell. On Linux/macOS, use `chmod +x s2k` if it is not executable.

## Quick Start

Start with a small directory of books and keep a separate backup. With no
configuration file, s2k reads books from the current directory and uses
`documents/mybooks` on the Kindle.

### Sync books to a Kindle via MTP (newer devices)

Connect the Kindle with a USB cable. Open a terminal in your book directory and
preview the changes:

```sh
s2k mtp --dry-run
```

Read the planned actions. If they look right, run the same command without
`--dry-run`:

```sh
s2k mtp
```

### Sync books to a Kindle via USB (older devices)

Connect the Kindle and wait until your computer mounts it as a drive. In your
book directory, preview the changes before applying them:

```sh
s2k usb --dry-run
```

If the planned changes look right, apply them:

```sh
s2k usb
```

If you want to keep local copies of books deleted from the Kindle, add
`--ignore-device-removals` to your sync command. Those books will be copied back
to the device.

### Send books via e-mail

First create `kindle-mail.yaml` using the [e-mail setup example](#setup). Then:

```sh
s2k -c kindle-mail.yaml mail --dry-run
```

After reviewing the book list, send the books:

```sh
s2k -c kindle-mail.yaml mail
```

The preview does not send messages or test your SMTP login.

### Create a configuration file

```sh
s2k dumpconfig myconfig.yaml
```

Edit `source` and `target` in that file, then use it:

```sh
s2k -c myconfig.yaml mtp --dry-run
```

For USB/MTP, `--dry-run` does not copy or delete books or record a sync step.
It can still write logs, create a new history database, and prepare temporary
files. It is a preview of book changes, not a guarantee that nothing is written
to your computer.

## Basic Usage

### Command Line Syntax

```
s2k [global options] command [command options]
```

### Global Options

- `--config FILE, -c FILE` - Read settings from a YAML file.
- `--debug, -d` - Create a diagnostic report. This is not a dry run; see [debug mode](#enable-debug-mode).
- `--version, -v` - Print version information.
- `--help, -h` - Show help.

### Commands

The full `s2k` binary includes all commands below. The minimal `s2km` binary
includes only `mail`, `history`, and `dumpconfig`.

Put global options such as `-c` and `--debug` before the command, and command
options such as `--dry-run` after it. Use `s2k --help` or `s2k mtp --help` to see
the available options.

#### mtp

Synchronize a local book directory with a Kindle connected using MTP.

```
s2k mtp [options]
```

**Options:**

- `--ignore-device-removals, -i` - Keep local books deleted from the device and copy them back to it.
- `--dry-run` - Show planned book changes without applying them.

For example, to keep your local collection intact:

```sh
s2k mtp --ignore-device-removals
```

Local deletions still remove previously synced device copies.

Connect your Kindle before running the command. If several supported devices
are connected, set `device_serial` in your configuration to choose one.

#### usb

Synchronize a local book directory with a Kindle mounted as a drive.

```
s2k usb [options]
```

**Options:**

- `--ignore-device-removals, -i` - Keep local books deleted from the device and copy them back to it.
- `--dry-run` - Show planned book changes without applying them.
- `--unmount, -u` - Try to unmount or eject the Kindle after the sync. Ignored during a dry run.

Wait until the Kindle is mounted before running the command.

Unmounting depends on your operating system and may fail if another application
is using the Kindle. Linux requires administrator privileges for `--unmount`;
you can use your desktop's eject action, `eject`, or `udisksctl` instead.
Confirm that the device is safe to disconnect before unplugging it.

#### mail

Send new or updated local books through Amazon's Send to Kindle e-mail service.

```
s2k mail [options]
```

**Options:**

- `--dry-run` - Show which books would be sent, without sending messages or recording a sync step.

This command cannot inspect the Kindle or delete books from it. It uses local
files and history to decide what to send. You need SMTP settings and an approved
sender address; see [E-mail delivery](#e-mail-delivery).

**Do not use `--debug` to test delivery.** In debug mode, messages are saved in the
report instead of sent, but the run can still update history. See
[debug mode](#enable-debug-mode) before using it with `mail`.

#### history command

Inspect saved sync history without synchronizing books. Running `s2k history`
is the same as running `s2k history list`.

```
s2k history
s2k history <subcommand> [options]
```

Run `history list` to find the short ID for a database. Every other history
subcommand accepts `--db ID` to filter by the start of a database filename.
Without a filter, they inspect all history databases.

##### history list

Show each database's ID, file path, last sync step, device, target, and connection
method. A **step** is a saved record of a sync run.

```sh
s2k history list
```

##### history steps

Show saved steps, including when they ran, the source and target paths, and the
number of files and directories recorded.

```sh
s2k history steps
s2k history steps --db a1b2c3d4
```

##### history objects

Show the files and directories recorded in a step, including their paths,
sizes, modification times, and content hashes.

```sh
s2k history objects
s2k history objects --db a1b2c3d4 --step 3
```

Use `--step N` (or `-s N`) to choose a step. If omitted, the latest step is shown.

##### history diff

Show files added, removed, or changed between two steps. By default, compare
the last two steps.

```sh
s2k history diff
s2k history diff --db a1b2c3d4 --from 2 --to 5
```

- `--from N` chooses the starting step. If used alone, compare it with the latest step.
- `--to N` chooses the ending step. If used alone, compare it with the preceding step.

##### history stats

Summarize a step: file and directory counts, total size, date range, file formats,
and thumbnail counts.

```sh
s2k history stats
s2k history stats --db a1b2c3d4 --step 3
```

Use `--step N` (or `-s N`) to choose a step. If omitted, the latest step is shown.

##### history orphans

Find databases that may no longer be needed. A database is flagged if it has no
recorded steps, its last source directory is missing, or its last sync was more
than 180 days ago. This command only reports; it does not delete databases.

```sh
s2k history orphans
s2k history orphans --db a1b2c3d4
```

#### dumpconfig

Write the default settings, or the settings a command would actually use, as YAML.

```
s2k dumpconfig [options] [DESTINATION]
```

**Options:**

- `--dry-run` - Output the active settings: built-in defaults with your `--config` overrides applied.

**Arguments:**

- `DESTINATION` - File to write. If omitted, print to the terminal. An existing file is overwritten.

Here `--dry-run` chooses which settings to show; it does not prevent writing the
destination file. Without it, the output is the commented default configuration
template. With it, the output is the active configuration, with passwords hidden.
Do not replace your working configuration with this output without restoring its
password.

## How synchronization works

s2k compares your local books, the books on the Kindle, and the saved history.
History tells it whether a missing book is new on one side or was deleted from
the other.

For USB and MTP, the usual results are:

| What changed | What the next sync does |
|--------------|-------------------------|
| You added a local book | Copy it to the Kindle. |
| You changed a local book | Replace the device copy. |
| You deleted a previously synced local book | Delete the device copy. |
| You deleted a previously synced book from the Kindle | Delete the local copy, unless `--ignore-device-removals` is set. |
| A book exists only on the Kindle and is not in history | Leave it alone. |
| A previously synced book is missing from both sides | No file action is needed. |
| A previously synced book is present on both sides and unchanged locally | Leave it alone. |

### Key Behaviors

- **Your folder structure is preserved.** For example, `Author/Book.azw3` in your
  source becomes `documents/mybooks/Author/Book.azw3` with the default target.
- **Local content changes are detected.** s2k compares local file hashes with
  history, not just file dates. It does not copy device-only books or changes
  made to device copies back to your computer.
- **A matching path can be overwritten.** If a local book is new to history but
  a file already exists at its device path, s2k replaces it with the local copy.
  Use a dedicated target directory and preview your first sync.
- **An empty source is not a command to erase the Kindle.** If no matching local
  books are found, s2k stops with an error rather than deleting the whole target.

E-mail delivery works differently: it sends new or changed local books, based on
history, but cannot check or delete device copies.

### Companion files

s2k also copies matching page index files (`.apnx`) and supported cover
thumbnails. When removing a book, it removes those associated files where found.
It can also remove local parent directories left empty by the deletion.

It does not synchronize all Kindle-generated data, such as reading progress
and annotations. See [Covers and page numbers](#covers-and-page-numbers) for details.

### History Database

Each connection method, device, and target directory has its own history file,
stored in the `history` directory. The default is `.s2k/history` inside your home
directory. These are SQLite databases, but you do not need database software to
use them.

For e-mail delivery, the sender and recipient addresses identify the history
instead of a physical device and directory.

Keep using the same source directory for a given device and target. Changing
`source` does not create a separate history: books missing from the new source
can be treated as local deletions. Preview any such change with `--dry-run`.

## History

Use the `history` commands to inspect past syncs without changing books.
For the full command reference, see [`history`](#history-command).

### Choosing a history database

History filenames are long identifiers derived from the connection method,
device, and target. `s2k history list` shows a shorter, eight-character ID for
each one.

Use `--db ID` to filter by the start of a database filename. A short filter can
match more than one database; use a longer prefix if needed.

### Typical Workflow

1. Run `s2k history list` and find the database for your device and target.
2. Run `s2k history steps --db a1b2c3d4` to see its saved steps.
3. Run `s2k history diff --db a1b2c3d4` to compare the last two steps.
4. Run `s2k history stats --db a1b2c3d4` for a summary of the latest step.

Replace `a1b2c3d4` with the ID from the first command. If you use a custom history
directory, include the same `-c` configuration option you use for syncing.

`s2k history orphans` can help find old or unused databases. Do not delete history
casually: without it, s2k cannot recognize past device deletions and may copy
local books back to the Kindle.

## Configuration

### Configuration File Structure

Configuration files use YAML: a text format with a setting name and value on
each line. You only need to include settings you want to change. For example,
save this as `fiction.yaml`:

```yaml
source: /home/user/Books/Kindle
target: documents/fiction
```

Replace the source path with your book directory, then preview a sync:

```sh
s2k -c fiction.yaml mtp --dry-run
```

On Windows, a source path can look like `C:/Users/YourName/Books/Kindle`.
Forward slashes avoid YAML's special handling of backslashes in double quotes.
Relative paths are resolved from the directory where you run s2k, not from the
configuration file's directory.

### Configuration Options

#### Core Settings

- **`source`:** Your local book directory. It must exist. The default, `.`, means
  the directory where you run s2k. Subdirectories are included.
- **`target`:** For USB/MTP, a path relative to the Kindle's storage root, such as
  `documents/fiction`. Do not include a drive letter, mount point, or `@`.
  Default: `documents/mybooks`. For e-mail, use the Kindle's e-mail address instead.
- **`history`:** Where to keep history databases. Default: `.s2k/history` inside
  your home directory.
- **`device_serial`:** Choose a particular connected Kindle by its serial number.
  If omitted, s2k selects the first supported device it finds. Ignored for e-mail.

#### Book and Thumbnail Extensions

- **`book_extensions`:** Which files to treat as books.
  Default: `[.mobi, .azw3, .azw8, .kfx, .pdf]`.
- **`thumb_extensions`:** Which files to recognize as device thumbnails.
  Default: `[.jpg]`.

Include the leading dot and match the letter case of your filenames. Setting
an extension does not convert the file or add support for it on the Kindle.
For e-mail, choose from the [allowed formats](#supported-formats-e-mail-delivery).

#### Thumbnail Settings

```yaml
thumbnails:
  width: 330
  height: 470
```

These dimensions, in pixels, control the cover images s2k prepares. Extraction
is supported for `.mobi`, `.azw3`, and `.kfx` books marked as ebooks (`EBOK`), not
personal documents (`PDOC`). Thumbnails are copied only when the device's
thumbnail directory is accessible. E-mail delivery does not use this setting.

#### SMTP Settings (E-mail Delivery)

SMTP is the service s2k uses to send e-mail through your mail provider.
These settings are under `smtp:`:

- **`from`:** Your sender address. It must be approved in your Amazon account.
- **`server`:** Your provider's SMTP server. Default: `smtp.gmail.com`.
- **`port`:** The SMTP port. Default: `587`.
- **`user`:** Your SMTP login name, often your e-mail address.
- **`password`:** Your SMTP password or app password. Hidden in logs and
  configuration dumps.

See the [complete e-mail example](#setup) below. Keep configuration files with
passwords private.

#### Logging Configuration

```yaml
logging:
  console:
    level: normal
  file:
    destination: sync2kindle.log
    level: debug
    mode: overwrite
```

For both console and file output, `level` can be:

- `none` — No log messages.
- `normal` — Progress messages, warnings, and errors.
- `debug` — All messages, including technical details.

The file `mode` can be:

- `append` — Add each run's messages to the existing log.
- `overwrite` — Replace the previous log at the start of each run.

The example shows the defaults: normal terminal output and a detailed log file
containing only the latest run.

#### Debug Reporting

```yaml
reporting:
  destination: sync2kindle-report.zip
```

`--debug` creates a ZIP report at this path. It can contain detailed logs,
configuration, history, thumbnails, and saved e-mail messages. The program logs
the actual report location. See [debug mode](#enable-debug-mode) for precautions.

### Configuration Loading

s2k starts with built-in defaults. If you pass `-c myconfig.yaml`, settings in
that file replace the defaults; omitted settings keep their default values.
The file is not loaded automatically just because it is in the current directory.
Unknown setting names are rejected, so spelling mistakes produce an error rather
than being silently ignored.

### Getting Default Configuration

```sh
s2k dumpconfig default.yaml
```

This creates a commented template with all settings and their default values.
Choose a new filename if you want to keep an existing configuration.

### Getting Active Configuration

```sh
s2k -c myconfig.yaml dumpconfig --dry-run
```

This shows the settings s2k would use, including your overrides and resolved
paths. Passwords are hidden, so this output is for inspection, not a
ready-to-use replacement for a configuration containing credentials.

### Tips for everyday use

- **Use a separate config for each device and target.** Names such as
  `kindle-pw12-fiction.yaml` make the intended destination clear.
- **Keep each source and target pairing stable.** Do not point the same target
  at unrelated source directories without reviewing the planned deletions.
- **Start small.** Try a few books before syncing a large collection. Separate
  target directories can make large libraries easier to manage.
- **Preview changes.** Use `--dry-run` after changing settings.
- **Keep backups.** Sync history does not contain backup copies of your books.
- **Protect credentials.** Keep configuration files containing passwords private.

## E-mail Delivery

E-mail delivery sends books through your mail provider to Amazon's Send to Kindle
service. Amazon then delivers them to your Kindle over the network.

### Setup

1. Find your Kindle's Send to Kindle address in
   [Manage Your Content and Devices](https://www.amazon.com/hz/mycd/myx).
2. Add your sender address to the approved Personal Document E-mail List in your
   Amazon account.
3. Save a configuration such as the following as `kindle-mail.yaml`. Replace the
   addresses, password, and source directory with your own values. This example
   uses Gmail; other providers have different SMTP settings.

```yaml
source: /home/user/Books/Kindle
target: "your-kindle-name@kindle.com"
book_extensions: [.epub, .pdf]

smtp:
  from: "your.email@gmail.com"
  server: smtp.gmail.com
  port: 587
  user: "your.email@gmail.com"
  password: "your-gmail-app-password"
```

For Gmail, use an [app password](https://support.google.com/accounts/answer/185833),
not your normal account password. Keep this file private.

Preview the book list:

```sh
s2k -c kindle-mail.yaml mail --dry-run
```

When you are ready to send, run the command without `--dry-run`.
A dry run checks settings and the local book list, but does not contact the
SMTP server. A successful send means your mail server accepted the message;
it does not confirm that Amazon delivered the book.

### Limitations

- **Send only.** s2k cannot see books on the Kindle, detect deletions, or remove
  device copies when you delete local files.
- **History-based decisions.** Unchanged books already recorded in history are
  not sent again.
- **Books only.** Cover thumbnails, page indexes, and directory structure are
  not sent.
- **Amazon's rules apply.** Use an [allowed format](#supported-formats-e-mail-delivery)
  and stay within Amazon's current message and attachment limits.
- **Debug mode does not send.** It saves messages for inspection and can still
  update history; see [debug mode](#enable-debug-mode).

### EPUB Metadata

For EPUB files, s2k uses the book's title in the e-mail subject if it can read the
title from the file. Otherwise, it uses the filename, as it does for other formats.

## Covers and page numbers

### Cover thumbnails

For `.mobi`, `.azw3`, and `.kfx` files marked as ebooks (`EBOK`), s2k tries to:

1. Extract the cover image.
2. Resize it to the configured dimensions (default: 330 × 470 pixels).
3. Copy it to the device's `system/thumbnails` directory.

This helps the Kindle display covers for books copied over a cable. It is not
available for personal documents (`PDOC`), `.azw8` files, or e-mail delivery.
The device's thumbnail directory must be accessible.

If a cover cannot be extracted, the book is still copied unchanged. Cover
extraction does not add or remove encryption.

<details>
<summary>Technical details of supported cover formats</summary>

- **MOBI/AZW3:** Covers are read from the book's EXTH metadata.
- **KFX:** Covers can be read from raw Amazon Ion binary containers and
  unencrypted KFX envelopes, either uncompressed or LZMA-compressed. This
  includes compressed output from fb2cng. Encrypted books and compression
  inside the inner containers or entities are not supported for cover extraction.

</details>

### Page Index Files (.apnx)

An `.apnx` file lets the Kindle show page numbers for a book. s2k copies an
existing index when it copies the book; it does not generate one.

For `Book.azw3`, it looks for:

```text
Book.apnx
Book.sdr/Book.apnx
```

Matching indexes are also removed when the book is removed. A `.sdr` directory
may contain other Kindle data, but s2k does not copy or delete its entire
contents as part of page-index handling.

## Troubleshooting

### Enable Debug Mode

Use `--debug` (or `-d`) to collect a report when investigating a problem. Keep
the same configuration and options as the command you are investigating:

```sh
s2k --debug -c myconfig.yaml mtp --dry-run
```

The default report is `sync2kindle-report.zip` in the current directory. Its path
can be changed with `reporting.destination`. Check the logged location if it is
not where you expected.

**Debug mode is not a dry run:**

- With `mtp` or `usb`, copying and deletion still happen unless you add `--dry-run`.
- With `mail`, messages are saved in the report instead of sent. Without
  `--dry-run`, history can still be updated as though the books were handled,
  so a later normal run may skip them. A debug run does not test SMTP delivery.
- With both `--debug` and `--dry-run`, you get a report without applying book
  changes or recording a sync step.

**Review the report before sharing it.** It can include configuration, history,
device identifiers, book names, local paths, cover images, and saved e-mails
with book attachments. SMTP passwords are hidden in dumped configuration, but
the archive can still contain private data. Share only material you have
permission to share; if necessary, reproduce the problem with a small,
shareable collection.

### Common Issues

#### No Device Found

**Problem:** "no supported device found"

Check the following:

- Use a USB cable that supports data, not just charging, and check that your
  computer recognizes the Kindle.
- Use `mtp` for an MTP Kindle, or `usb` for one mounted as a drive.
- For `usb`, wait until the drive is mounted.
- For MTP on Linux/macOS, check that `libmtp` is installed. On Linux, device
  permissions may also need to be adjusted through udev rules.
- Check the [recognized devices](#supported-kindle-devices).
- If several devices are connected, check `device_serial` in your configuration.

#### No Books Found

**Problem:** "no books in the source path"

- Check that `source` points to your book directory. With no configuration, it
  is the directory where you ran s2k.
- Check `book_extensions`. The defaults are `.mobi`, `.azw3`, `.azw8`, `.kfx`,
  and `.pdf`; EPUB must be added explicitly for e-mail.
- Match filename extensions exactly, including letter case.

#### E-mail Delivery Fails

**Problem:** "unable to send e-mail"

- Check your SMTP server, port, username, and password.
- For Gmail, use an [app password](https://support.google.com/accounts/answer/185833),
  not your normal account password.
- Check that the sender is approved in your Amazon account.
- Use the exact Send to Kindle address shown in your Amazon account.
- If the command succeeds but the book never arrives, check for an Amazon
  rejection or verification message.
- Remember that neither a dry run nor a debug run tests SMTP delivery.

#### USB Unmount Fails

**Problem:** Device won't unmount with `--unmount` flag

- Close applications using the Kindle, including file manager windows.
- Wait for file transfers to finish, then use your operating system's eject
  action if `--unmount` failed.
- On Linux, you can also use `eject` or `udisksctl`.
- Do not unplug the Kindle until it is safe to disconnect.

#### Configuration Not Working

**Problem:** Settings seem ignored

- Pass the file explicitly with `-c myconfig.yaml` before the command.
- Use spaces, not tabs, for YAML indentation.
- Read configuration errors in the terminal or log. Unknown setting names are rejected.
- Inspect the active settings with `s2k -c myconfig.yaml dumpconfig --dry-run`.
- Check relative paths against the directory where you run the command.
- Do not paste a configuration containing credentials into an online validator.

#### Unexpected File Removals

**Problem:** Books are being removed locally that you want to keep

Stop and review a dry run before syncing again. Restore any needed books from
your backup.

- Use `--ignore-device-removals` if you want to keep local books deleted from
  the Kindle. They will be copied back to the device.
- Check that `source`, `target`, and `device_serial` still refer to the intended
  collection and device.
- Read [how synchronization works](#how-synchronization-works) before changing
  history or switching source directories.

### Getting Help

Open an [issue](https://github.com/rupor-github/sync2kindle/issues) with the
reviewed debug report and a description of what you expected and what happened.
Include the Kindle model, connection method, firmware version if relevant, and
any steps the report cannot explain.

The report already contains most technical details, so you do not need to
repeat them. If no report was created, include `s2k --version`, your operating
system, the command, relevant settings with secrets removed, and the error message.

See [Reporting bugs](../CONTRIBUTING.md#reporting-bugs) for the full checklist.

### Log Files

By default, the terminal shows progress, warnings, and errors. More detail goes
to `sync2kindle.log` in the current directory. The file is overwritten on each
run, so save a copy before running again if you need it.

Change these settings under [`logging`](#logging-configuration). Use
`s2k --version` to check your installed version and the
[release notes](https://github.com/rupor-github/sync2kindle/releases) for
version-specific changes.
