# Milestones

[&larr; back to the README](../README.md)

Each milestone has a **pass condition**, and the date is when that condition was first met. The
pass conditions of the `M` series, M5 aside, were set in the project's plan before the work on
them started; those of G1, the `R` and `L` series and M5 are worded here from the project's
record, some of them after the work. S1's is the definition the roadmap had before the work that
met it. That difference matters: a pass condition chosen afterwards tends to describe whatever
happened, and this list is meant to be checkable by someone who was not there.

A milestone being *done* means its pass condition was met at least once, on at least one
configuration. It does not mean the thing stayed working as later pieces changed around
it, and in a few cases it did not &mdash; where a later configuration lost something an
earlier milestone had, the note says so. Dates are US Pacific time.

The identifiers are in five series, because the goal was re-cut twice as the work showed what
was actually hard: `M` for the original route, `G` for graphics, `R` for the re-cut goal of a
root built only from macOS 27's own system volume, `L` for the steps from the login window to
the desktop on that root, and `S` for the stages of [the roadmap](roadmap.md). The series are
kept as they were rather than renumbered, so that earlier write-ups still refer to the same
things.

<!-- generated:chart-milestones:start -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="charts/milestones-dark.svg">
  <img alt="Milestone chart: tiles show each of the 28 milestones in the order set, by its state now (22 met); a step line counts milestones by the date each was first met (22 so far). Every milestone is also in the table of docs/milestones.md." src="charts/milestones-light.svg" width="880">
</picture>
<!-- generated:chart-milestones:end -->

<!-- generated:milestones-table:start -->
Milestones, in the order they were set. Dates are when the pass condition was first met, US Pacific time.

|  | Milestone | Pass condition | State | First met | Evidence | Notes |
|---|---|---|---|---|---|---|
| M0 | Harness control: macOS 26 x86 recovery boots under QEMU, KVM and OpenCore | Verbose kernel log on serial, root mounted, launchd running | done | 2026-10-26 | measured | &mdash; |
| M1a | Build a kernel collection around 27.0.1's x86_64 kernel | A collection holding 27's kernel and the requested kexts | done | 2026-10-26 | measured | &mdash; |
| M1 | Boot 27.0.1's x86_64 kernel | 27's kernel banner on serial, then root mount | done | 2026-10-26 | measured | Needed seven early-boot patches. |
| M1b | Map the commpage into user processes | launchd survives its first commpage read | done | 2026-10-26 | measured | &mdash; |
| M2 | 27's x86_64 frameworks under macOS 26's boot daemons | Multi-user boot and an ssh root shell | done | 2026-10-26 | measured | &mdash; |
| M3 | 27's own userland: 27's x86_64 dyld, shared cache and programs | A root shell, and sw_vers reads 27 | done | 2026-10-27 | measured | The cache had to be re-signed at 4 KiB hash pages. |
| G1 | A window on screen (hybrid image) | Recovery window, Disk Utility and the installer drawn and taking input | done | 2026-10-26 | measured | Software compositor; now with small on-disk edits. |
| R1 | A root built only from 27.0.1's own system volume | Boots with a Data volume to launchd's daemon phase | done | 2026-11-04 | measured | &mdash; |
| R2 | 27's own Sandbox kext, recompiled to x86_64, enforcing | Deny probes give native 27.0.1's results | done | 2026-11-04 | measured | &mdash; |
| R3 | A kernel built from Apple's published source boots 27.0.1 | loginwindow and ssh, no kernel patch | done | 2026-11-04 | measured | Self-built; not Apple's kernel. Met on the hybrid image (macOS 26's recovery volume with 27's files placed over it); the 27-only root had no graphical session then (it has since drawn a login window and more: milestones L1 to L9). |
| R4 | 27's own launchd as pid 1 and xpcproxy, recompiled | Boots to a running payload; the kernel's hash of pid 1 names the lift | done | 2026-11-08 | measured | The project's test bases, each one standalone disk image, carry both (2 test boots each of test bases 1 and 2). |
| R5 | 27's own amfid, logd, logd_helper and sandboxd in place of macOS 26's | Each stays up and does its job | in progress | &mdash; | measured | All four of 27's programs run in place of macOS 26's in the login boots, and test bases 3 and 4 carry them: amfid and sandboxd translated, logd and logd_helper recompiled. In the eight login boots read in full with all four, each ran as one process all boot, and the test messages sent were read back (8 boots). In one more boot amfid and sandboxd ran recompiled too, one process each to the end. Not met, because whether each does its whole job is not shown: amfid's checks are only partly tested (docs/gaps.md, B11), and whether all of sandboxd's answers are right has not been read (docs/gaps.md, B17). |
| R6 | Fold the furthest configuration into one disk image | The image boots with its placed files verified | not started | &mdash; | not measured | &mdash; |
| R7 | launchd's own sshd reachable from the host | Host logins to launchd's sshd job | not started | &mdash; | not measured | &mdash; |
| R8 | No macOS 26 piece left in the boot | logd, logd_helper, the nine kexts, kmutil and the APFS EFI driver all replaced | in progress | &mdash; | measured | Every piece the condition names is replaced in the default test base (test base 7), and boot.efi, which it leaves out, as well: a start-up loader of the project's own stands in for OpenCore, boot.efi and the APFS driver, and the platform extension of the project Anathema, with changes of this project's, for the nine kexts. Two logins with a restart between them worked that way on test bases 5, 6 and 7 (6 starts), with none of the nine kexts loaded and no line of boot.efi, the APFS driver or OpenCore in the log (docs/components.md). Kept open, because one file of macOS 26 is still in use after the login, its copy of the mouse pointer pictures (docs/gaps.md, B22), and some older boot set-ups still add its vmxnet3 network driver. Files of macOS 26 that nothing is known to use are still on the disk. The kernel's source and the source of the collection builder are Apple's of the macOS 26 generation; Apple has published none for 27. |
| M4 | A desktop on 27's own programs | loginwindow, then Finder, with no macOS 26 program in the session | in progress | &mdash; | measured | Not met. A desktop is reached and used for a small task (S1), but that no macOS 26 program runs in the user session has not been checked. None is known: the test bases from 3 on carry Apple's 27 builds where the bases before them had macOS 26's. One data file from macOS 26 is in use there: its copy of the mouse pointer pictures (docs/gaps.md, B22). Drawing is slow and has visible faults (docs/gaps.md, B22). |
| M5 | Graphics acceleration | A Metal device in the guest that a graphics chip draws for | not started | &mdash; | not measured | In trials, and in no test base, there is a Metal device in the guest, and the processor does its drawing (G2). That is no acceleration, so this milestone asks for a graphics chip. |
| L1 | 27's login window on the 27-only root | The login window drawn on screen on a test overlay of the 27-only root | done | 2026-11-23 | measured | Drawn in 2 of 2 boots of one set-up and 1 of 2 of another when nothing held the display awake: whether it appears looks like a race with the guest's display going to sleep (inferred from one boot's timing, in which SecurityAgent logged that it was showing its window one second before the screens slept). It was also drawn in each of the 134 later scored boots in which a login was typed. |
| L2 | A typed login authorized | A name and password typed at the login window, and the console login authorized | done | 2026-11-24 | measured | In the first 2 boots no session followed; authorized again in each of the 132 later scored login boots. |
| L3 | The user session starts | Processes of the logged-in user run after the login | done | 2026-11-24 | measured | Needed a translator fix for mapping short shared-memory objects (docs/translator-patches.md, Q2). 132 boots; in 54 of them, Q2's presence is inferred from the build's history. |
| L4 | The first-login User Account Updater completes | loginwindow reports that User Account Updater exited with success after the first login | done | 2026-11-24 | measured | Needed xpcproxy relinked with the newer link tools, so that accountsd could start (docs/boot-programs.md). 36 boots; not read in 31 others in which the session started, and read not to start at four later logins. Its Screen Time plug-in logged a failed call along the way in each of the first 14. |
| L5 | The Dock, Finder, SystemUIServer and Control Center start after the first login | All four running after the first login and still running, once each, at the last reading of the boot | done | 2026-11-24 | measured | With a per-user marker file that skips the first-login Setup Assistant (part of test bases 3 and 4; placed by the test on the set-ups before them); in the 2 boots in which Setup Assistant ran, the Dock, Finder and SystemUIServer never started (Control Center did). 35 boots; thirty-four others took fewer readings and are not counted in that. Over all login boots, the Dock was drawn in 124 of 127: at a first login from test base 3 after about 2 to 3 minutes on a nearly idle host (3 boots) and about 5 to 11 on a busier one (17 boots), on the set-ups before it mostly after about 10 to 55 (30 boots); at a later login on the same disk mostly within about half a minute to 2 minutes (68 boots of 70; in the other two the desktop did not come by itself, docs/gaps.md, B29). The rest, with the reasons where read: docs/gaps.md, B22. |
| L6 | A menu bar and a wallpaper drawn after the login | Both on screen in a frame taken after the first login | done | 2026-11-25 | measured | With the per-user marker that skips Setup Assistant (L5). First in the first completed login boot with the translator fix for app-sandboxed programs (docs/translator-patches.md, AA). 31 boots counted up to test base 4, seven of them later logins, and in one the wallpaper went white after some minutes; in 24 more a menu bar was drawn on a plain white desktop, the picture there for a moment at most. The cause is read: the default wallpaper is a film Apple's software compositor cannot draw. Test base 4 uses Apple's still picture instead (docs/gaps.md, B22). In ten short boots there was no menu bar, because their test left out a step that opens a log file the menu bar's program must write to. |
| L7 | A click reaches a control | A pointer click on a menu-bar item opens its menu | done | 2026-11-25 | measured | With the per-user marker that skips Setup Assistant (L5). The first was one click, on the Apple menu, which then showed its whole menu in the later frames (1 boot). In later boots clicks opened the Apple menu again (2 boots), a Finder window from the Dock's Finder icon (7 boots), a folder in Finder (at least 8 boots), About This Mac and Control Center (2 boots). An earlier click, on a display test overlay, changed nothing on screen. |
| L8 | A Finder window drawn after the login | A Finder window on screen after the first login | done | 2026-11-25 | measured | With the per-user marker that skips Setup Assistant (L5) and the translator fix that keeps WindowManager up (docs/translator-patches.md, AB). 57 boots counted up to test base 4, six of them later logins (in the last 49, that WindowManager ran with AB is inferred from the build it ran on): opened by a click on the Dock's Finder icon in 7, and from the keyboard in 50, in 15 of which the Dock was not drawn yet. At three earlier second logins the window left open before came back by itself, and a new one asked for from the keyboard did not appear, because the test pressed the keys before Finder was ready (read in the guest's logs; 3 boots, not counted here). Its first view, Recents, showed no items; the Applications folder listed its items by name, most icons drawn as placeholders for minutes (7 boots). |
| L9 | An app opens a window and takes typed text | An app started after the login opens a document window, and text typed into it appears there | done | 2026-11-25 | measured | With the per-user marker that skips Setup Assistant (L5). TextEdit, translated, opened from the Applications folder with the keyboard: its window appeared within 19 s in one boot and between about 19 and 63 s in the six others, and a word typed into it appeared (7 boots). In 41 later login boots TextEdit again opened a window and showed a typed word (48 boots in all). In four of them a note was also saved, and in two it was opened again (S1). |
| S1 | Stage 1, by the project's definition and in an automated test: a login, the desktop, and an app used (with limits: docs/milestones.md) | The definition on docs/roadmap.md: from a cold boot of the default test base a user logs in, reaches the desktop with the menu bar, the Dock and Finder drawn, and opens and uses an app; on more than one boot; drawn without a GPU | done | 2026-12-25 | measured | 2 boots from test base 3, the default then, with no file placed on it for the boot. In both, a note was typed in TextEdit, saved, closed, and, after TextEdit had been quit and started again, opened from its file and read back. An automated test did the typing and clicking; a test script running as root made the user account and opened a log file the menu bar's program needs; Setup Assistant was skipped; a double click on the saved file in Finder found no program to open it (mended since: docs/gaps.md, B28); drawing is slow and has visible faults. The kernel is the project's own build from Apple's source, some parts come from macOS 26, and many programs run translated or recompiled. In two earlier boots the note was typed and saved, and the test then asked Finder to open it, which failed; in a third the test stopped by its own fault; the way of opening it was changed to TextEdit's own File > Open before these two boots. |
| G2 | A desktop drawn by Apple's own window server for Apple silicon | After a typed login the wallpaper, the menu bar, the Dock and a Finder window are on the guest's screen, drawn by 27's arm64e window server on a Metal device | done | 2027-01-01 | measured | First in 1 boot, on a throwaway copy of test base 4; it is in no test base. One window server process drew everything, from the login window to the end. Apple's arm64e code runs through the translator and draws on the Metal layer of the project Anathema, with changes of this project's, and below it Mesa's lavapipe, which uses LLVM: the processor draws, no graphics chip. It was a trial: the test started this window server in place of the usual one early in the boot, and the translator changed four words of Apple's code in the program's memory. In a second start, on a copy of test base 6, it was the only window server from the start to the power-off, through two logins with a restart between them (docs/components.md, the graphics rows). How fast it would be in use was not tested. |

<sub>Generated from `data/milestones.json` by `scripts/render.py`. Data and generated tables: [CC0-1.0](../LICENSE-CC0) (public domain).</sub>
<!-- generated:milestones-table:end -->

## What the remaining ones need

The milestones still open are not all of the same size:

- **R5** is not finished engineering. All four programs run in place of macOS 26's in the login
  boots, and the test bases from 3 on carry them: in 3 and 4 `amfid` and `sandboxd` translated, `logd` and
  `logd_helper` recompiled. In the eight login boots with all four that were read in full, each
  ran as one process all boot. What is left is showing that each of them does its whole job
  ([gaps.md](gaps.md), B10, B11 and B17).
- **R6** is folding work: the pieces exist and have been seen running, and what is left
  is getting them into one disk image at the same time.
- **R7** needs a host login to `launchd`'s own `sshd` job, in place of the debug `sshd` the test
  payload starts. **R8** is nearly there: the default test base
  needs none of the pieces its condition names. What is left is macOS 26's copy of the mouse
  pointer pictures, and, in some older boot set-ups, its `vmxnet3` network driver.
- **M4** (a desktop on 27's own programs) asks for one thing that S1 does not: that no macOS 26
  program runs in the user session. None is known, and it has not been checked. How slowly
  and with what faults the desktop is drawn is a wall of its own ([gaps.md](gaps.md), B22).
- **M5** (graphics acceleration) needs a graphics chip to do the drawing. The Metal device the
  guest has in trials (G2) is drawn for by the processor. Its layer speaks Vulkan, so a driver
  for a graphics chip could take lavapipe's place (inferred; not tried). Nothing else here
  depends on it.
