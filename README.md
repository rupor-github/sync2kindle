<table>
<tr>
<td width="144" valign="middle"><img src="docs/sync2kindle.svg" width="144" alt="sync2kindle"/></td>
<td valign="middle"><h1>Simple sideloading tool for Kindle devices</h1></td>
</tr>
<tr>
<td align="center" valign="middle">
<a href="https://github.com/rupor-github/sync2kindle/releases"><img src="https://img.shields.io/github/release/rupor-github/sync2kindle.svg" align="middle" alt="GitHub Release"/></a>
</td>
<td valign="middle"><strong>Two-way sync over USB · Send books by e-mail</strong></td>
</tr>
</table>

### Purpose

`sync2kindle` is a command-line tool for keeping a local book collection and a
Kindle in sync. It works over a USB cable or sends books through Amazon's
Send to Kindle e-mail service.

Keep your books in a local directory, organized into author or genre
subdirectories if you like. Run one command to send new or updated books to
your Kindle. USB and MTP transfers preserve the directory structure and copy
page indexes and cover thumbnails where supported.

With USB and MTP, synchronization works both ways. Delete a book from your Kindle
after reading it, and the next sync removes the local copy too. Delete a local
book, and the next sync removes it from the Kindle. E-mail delivery only sends
books; it cannot check or remove anything on the device.

**Preview your first sync with `--dry-run` and keep backups.** To keep local copies
of books you delete from the Kindle, use `--ignore-device-removals`.

The tool keeps a separate history for each connection method, device, and target
directory. This lets you use the same collection with several Kindles, or sync
"fiction" and "nonfiction" on different schedules. The history also lets the tool
leave books added by other means alone rather than treating them as deleted
local books.

The goal is a simple, reliable daily routine: one command, no graphical interface,
and as few options as possible.

### Documentation

- [User guide](docs/guide.md), including a [quick start](docs/guide.md#quick-start)
- [Contributing guidelines](CONTRIBUTING.md)
- [Russian discussion forum](https://4pda.to/forum/index.php?showtopic=942250#)

### System Requirements

Available operating system and processor builds are listed on the
[releases page](https://github.com/rupor-github/sync2kindle/releases).
Operating system and hardware requirements depend on the Go version used to build
the release. See Go's [minimum requirements](https://go.dev/wiki/MinimumRequirements).

Go does not need to be installed to run prebuilt binaries. Full `s2k` builds on
Linux and macOS require `libmtp`; minimal `s2km` builds do not.

### Installation

Download the archive for your operating system and processor from the
[releases page](https://github.com/rupor-github/sync2kindle/releases) and unpack it.

Choose the build that fits your needs:

- **`s2k-*`:** The full build, with USB, MTP, e-mail, history, and configuration commands.
- **`s2km-*`:** The smaller, e-mail-only build, with history and configuration commands.

Use `s2k` for synchronization over a USB cable. If you only send books by e-mail,
either build will work. See the [quick start](docs/guide.md#quick-start) for your
first sync.

### Supported platforms and devices

- **USB:** Kindle devices that appear as USB mass storage. Tested with Paperwhite 2, Paperwhite 10th generation, and Voyage.
- **MTP:** Kindle devices that use MTP, including recent Scribe models, Paperwhite 12th generation, and Colorsoft. Tested with Paperwhite 12th generation.
- **E-mail:** Delivery through Amazon's Send to Kindle service, independent of the device's USB protocol.

Full `s2k` releases are available for Windows x64, Linux x64, and macOS x64/arm64.
Minimal `s2km` releases support additional platforms but provide no USB or MTP
synchronization; see the [releases page](https://github.com/rupor-github/sync2kindle/releases).

Full builds have been tested on Windows 11, Kubuntu 24.04, and macOS 26.6 on Apple
Silicon. macOS x64 builds are produced on GitHub's Intel runners but have not been
hardware-tested by the author.
