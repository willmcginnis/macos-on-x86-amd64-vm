# How to read the tables

[&larr; back to the README](../README.md)


Every row of a progress table carries how strongly it is known. This is the most
important convention here:

| Label | Means |
|---|---|
| **measured** | seen in a boot or a test. The `n` column says how many boots or cases |
| **inferred** | a reading that follows from something measured, but that nobody has measured directly |
| **not measured** | unknown |

`n` is usually small. Many rows are **one boot of one configuration**, and several were
taken on a lab machine under heavy load; read each row's `n` before generalising. A single boot is enough to show that something
can work; it is not enough to show that it works reliably, and nothing here should be
read as the latter. Where a figure is a count of test cases rather than boots, the note
says so.

The two inventories (kernel-collection entries and `launchd` job labels) are not rated
row by row: each page, and the `meta` block of its JSON, says once what in it was
measured and what was inferred. For the `launchd` labels, where a program comes from and
whether a process existed are measured; which binary was executing is inferred from what
was placed on disk, except for `launchd` and `xpcproxy`.

The state words mean:

| State | Means |
|---|---|
| **done** | 27's own piece (or a piece needing no replacement) is in place and was seen working at least once |
| **in progress** | a stand-in is still used, or 27's piece runs but hits a known wall |
| **not started** | nothing runs yet |

In the translator patch tables, *done* means only that a patch is built and tested.

## The test bases

Many rows name a *test base*: a prepared disk image, one file each, that a boot starts from as a
fresh copy. Each holds macOS 27.0.1's own system volume and what the project puts beside it.
*The default test base* is test base 7. Statements that name an older base were measured on that
one and have not all been repeated.

| Test base | What it adds to the one before | Login boots from it |
|---|---|---|
| 1 | the recompiled `launchd` and `xpcproxy`, a fix for the registry stall (B18), and the translator with patch Q2 | none counted |
| 2 | a later translator, with R2 and Z | 28, each with the login's files placed on a copy |
| 3 | everything a login boot needs but the user account: a translator with AK, 27's own `amfid`, 27's `logd` and `logd_helper` and the icon agent recompiled, the lab edit for Swift's timers (B27), the marker that skips Setup Assistant | 24 |
| 4 | the user account and one finished first login, made by the test; a translator with AL; Apple's own Apple-silicon build of `lsd`, which keeps the list of what opens what (B28); a recompiled `loginwindow` and newer builds of 29 recompiled programs; Safari; mends for the wallpaper, the pointer and the title bars (B22). It is started with a virtual sound card. Its first boot missed two of the checks set for it, both about how things are drawn; the project judged them no reason to hold it back | 7 |
| 5 | 25 recompiled programs, new or built anew; a later translator, with AO to AS and a signed form of its App Sandbox library for 29 of Apple's programs; Apple's own Apple silicon builds of three search programs; the four-byte edit to Launch Services. It starts without macOS 26's APFS driver | 6, one of them after a restart |
| 6 | the project's own start-up loader in place of OpenCore and macOS 26's `boot.efi`; one open-source platform driver in place of the nine macOS 26 kexts; kernel 1.6.3; the recompiled Sandbox extension in a faster form; a later translator, with AT; two recompiled keyboard plug-ins | 8, in four starts with a restart in each |
| 7 | changed `launchd` job files that select the Apple silicon half for 48 of macOS's own background programs; a later translator, with AU to AW | 2, in one start with a restart |

The *display test overlays* of 17 older login boots are copies of an earlier image.
Another 42 login boots started from copies of
test base 3 (1) and test base 4 (41), and are not in the rows above. In nearly all of
them something new was under test. The B numbers are walls on [gaps.md](gaps.md); the letters are patches on
[translator-patches.md](translator-patches.md).
