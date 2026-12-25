# Upstreams

The projects this work builds on, the projects working on something close to it, and this
project's open items with them. Every number is a reading, with the date it was read; none
of it is a judgement of a project or of the people who run it.

The activity tables and the state of our items were read through GitHub's public API,
read-only (QEMU's commits from its GitHub mirror, its issues from GitLab); the fork branches'
commit counts were read through GitHub's comparison of the two repositories:

| Reading | Read on |
|---|---|
| The activity tables | 2026-12-22, 07:05 to 07:20 UTC (11:05 to 11:20 PM on 2026-12-21, US Pacific) |
| What Anathema, Anthem, WSM, reims-vgpu, Liberator, hao, hao-runtime and x86sim say they do (their own pages) | 2026-12-21 |
| What the other projects say they do (their own READMEs) | 2026-11-24 |
| The state of our own open items, and Maclator's main branch | 2026-12-25 |
| The fork branches' commit counts | 2026-12-21 |

## How each column was read

- **Commits 30 / 90 / 365 d**: commits on the default branch whose committer date is within
  that many days of the read. Merge commits count.
- **Committers, last year**: distinct GitHub logins, else author e-mail addresses, among the
  last 365 days' commits. One person with two identities counts twice.
- **Releases**: GitHub releases, with the latest one's version and date. Tags are given
  where a project tags without making releases.
- **Response sample**: up to 10 of the newest issues and pull requests opened 14 to 120 days
  before the read (2 to 120 days where marked); how many
  got a first comment, review, merge or close from anyone other than the person who opened
  it (bots excluded), and the median time to it. Anyone counts, not only maintainers.
- **Licence**: GitHub's licence field; where GitHub reports one it does not recognise, the
  licence file if it was read. Dates in the activity tables are UTC; those of our own items are
  US Pacific time.

## What we build on

| Project | What we use it for | Commits 30 / 90 / 365 d | Committers, last year | Releases (latest) | Response sample | Licence | Source |
|---|---|---|---|---|---|---|---|
| QEMU | the hypervisor front end, with KVM | 437 / 2,692 / 10,485 | 607 | no GitHub releases; v11.2.0 (2026-12-16) and v11.1.4 (2026-11-28) as tags | not read: GitLab's per-issue notes need a login. Of the first 100 GitLab issues opened from 2026-10-23 (the last on 2026-11-09), 81 had a note and 28 were closed | GPL-2.0 and others | [gitlab.com/qemu-project/qemu](https://gitlab.com/qemu-project/qemu) (mirror: [github.com/qemu/qemu](https://github.com/qemu/qemu)) |
| EDK2 (OVMF is its `OvmfPkg`) | the guest's UEFI firmware | 275 / 663 / 2,162 (`OvmfPkg`: 26 / 64 / 233) | 232 | 37 (edk2-stable202611, 2026-11-23) | 8 of 10, median 37 h | not read (GitHub reports none it recognises) | [github.com/tianocore/edk2](https://github.com/tianocore/edk2) |
| OpenCorePkg | the boot loader | 44 / 66 / 127 | 17 | 63 (1.0.8, 2026-09-27) | 10 of 10, median 40 h; its issue tracker, 3 of 10, median 94 h | BSD-3-Clause | [github.com/acidanthera/OpenCorePkg](https://github.com/acidanthera/OpenCorePkg), issues in [acidanthera/bugtracker](https://github.com/acidanthera/bugtracker) |
| OSX-KVM | the OVMF firmware build the guests use | 0 / 0 / 4 | 4 | 0 | 1 of 9, median 208 h | none detected by GitHub | [github.com/kholia/OSX-KVM](https://github.com/kholia/OSX-KVM) |
| Maclator | the user-space translator for Apple's arm64e programs | 0 / 32 / 32 (32 in all; the repository was created 2026-09-30) | 6 | 0 (no tags) | 2 of 10, median 92 h | MIT | [github.com/linuxkid473/maclator](https://github.com/linuxkid473/maclator) |

Apple's published xnu source, which the project's kernel is built from, is not in the
table: it is published as source drops, not developed in the open.

### Our open items

| Where | Item | Opened | State |
|---|---|---|---|
| Maclator | [pull request #12](https://github.com/linuxkid473/maclator/pull/12): an unreadable path name returns EFAULT instead of crashing | 2026-11-08 | merged 2026-11-10 |
| Maclator | [pull request #16](https://github.com/linuxkid473/maclator/pull/16): the same for an unreadable sysctl name or MIB | 2026-11-23 | open; one follow-up comment of ours, 2026-11-23 |
| Maclator | [pull request #17](https://github.com/linuxkid473/maclator/pull/17): the same for an unreadable code-signing `fcntl` structure | 2026-11-23 | open |
| Maclator | [pull request #18](https://github.com/linuxkid473/maclator/pull/18): reading an executable mapping's Mach-O header without crashing | 2026-11-23 | open |
| Maclator | [pull request #19](https://github.com/linuxkid473/maclator/pull/19): EFAULT or E2BIG instead of crashing on bad `posix_spawn` or `execve` arguments | 2026-11-23 | open; its description revised by us, 2026-11-24 |
| Maclator | [pull request #22](https://github.com/linuxkid473/maclator/pull/22): answering the runtime's own sysctl names (builds on #16) | 2026-11-23 | open; a commit of ours added (the names stay usable in a forked child) and its description revised, 2026-11-24 |
| Maclator | [issue #20](https://github.com/linuxkid473/maclator/issues/20): each translated launch keeps its own slid copy of the shared cache; would sharing it be welcome? | 2026-11-23 | open |
| Maclator | [issue #21](https://github.com/linuxkid473/maclator/issues/21): store-release ordering on x86; would a small fence fix be welcome? | 2026-11-23 | open |
| Anathema | [issue #182](https://github.com/summythq/anathema/issues/182): its modern virtio devices need a patched QEMU; a one-byte change to Apple's PCI driver did the same job on a stock one in this project's guest (1 boot) | 2026-12-15 | open |

At the latest read none of the eight open items had a review or comment from anyone else, the
five pull requests still merged cleanly, and Maclator's main branch had no commit after
`2d2f5b3e`. The repository's earlier merged pull requests were merged between 6 hours and
19 days after they were opened.

The translator changes this project runs, up to patch AJ and including ones not offered upstream
yet, are on three public branches of its fork; the login boots now use a later local build (AK).
The first branch: [willmcginnis/maclator, branch
`queue/boot-tested-2026-11-24`](https://github.com/willmcginnis/maclator/tree/queue/boot-tested-2026-11-24)
(64 commits on Maclator's current main, with internal comments removed: the changes behind the
project's default test bases, among them one root-owned store of slid shared-cache data for
every user (R2) and the fix for guest memory (Z), which are in the previous default test base;
the fix for app-sandboxed programs (AA); the fix that keeps WindowManager up (AB); the change
that lets the kernel start a translated program's arm64-only children as themselves (AC, with
five changes from its reviews; all five in
[docs/translator-patches.md](docs/translator-patches.md)); the change that builds each program
image's saved translation at most once, one builder at a time for each store (AD); and some
smaller fixes to the translation cache, the translator's imitation of kernel events and their
tests). A second public branch,
[`engine-combined-integration-exec-time-environment-20261202-reviewed`](https://github.com/willmcginnis/maclator/tree/engine-combined-integration-exec-time-environment-20261202-reviewed),
adds 69 commits to that one (133 on Maclator's current main): the change that passes the
kernel's code-signing values on to translated programs (AE), mapping saved translations from
their files (AF), registers of translated threads for inspection tools (AG), five small fixes
(AH) and the environment a translated program gets at exec (AI). A third,
[`engine-invalidation-epoch-and-mach-message-routes-20261203-reviewed`](https://github.com/willmcginnis/maclator/tree/engine-invalidation-epoch-and-mach-message-routes-20261203-reviewed),
adds 32 commits to the second (165 on Maclator's current main): dropping a program's old
translations when its code changes (AJ). None of this is offered upstream yet. Builds of the
branches have been booted on test overlays of the 27-only root; which, where and when:
[docs/translator-patches.md](docs/translator-patches.md#where-the-patches-live-and-what-has-gone-upstream).

## Others working on something close

What each project says it does is from its own pages: by its own account, not measured here.
This project has run three of them, Liberator, hao-runtime and Anathema (below).

| Project | What it says it does | Commits 30 / 90 / 365 d | Committers, last year | Releases (latest) | Response sample | Licence | Source |
|---|---|---|---|---|---|---|---|
| Liberator | runs macOS 27 on PCs that start with OpenCore and have an NVIDIA card; it says macOS 27 has been started this way on one desktop PC | 10 / 80 / 80 (repository created 2026-11-12) | 1 | 7 prereleases (v3.0.0-beta.12, 2026-12-16) | 3 of 10, median 18 h (2 to 120 days) | PolyForm Noncommercial 1.0.0 | [github.com/nullmoth/liberator](https://github.com/nullmoth/liberator) |
| 1401 | macOS on PCs; the base Liberator starts from | 16 / 688 / 688 (created 2026-10-07) | 6 | 5 (v3.4.1, 2026-12-09) | not sampled | not read (GitHub reports none it recognises) | [github.com/nullmoth/1401](https://github.com/nullmoth/1401) |
| hao (hao-patcher) | macOS 27.2.1 on a 2012 Intel MacBook Pro; its image for other machines is marked experimental | 1,481 / 3,000 / 3,000 (created 2026-11-10) | 1 | 0 (1 tag) | 2 of 10, median 46 h (2 to 120 days) | MIT | [github.com/lythka/hao](https://github.com/lythka/hao) |
| hao-runtime | an arm64 and arm64e translator for Intel Macs, used by hao | 227 / 636 / 636 (created 2026-11-10) | 1 | 1 (v0.0.1-beta.1, 2026-11-22) | 0 of 1 (2 to 120 days) | MIT | [github.com/lythka/hao-runtime](https://github.com/lythka/hao-runtime) |
| Anathema | macOS 27.3 on x86-64 PCs and in QEMU: its own UEFI loader starts Apple's x86-64 kernel, about 1,000 arm64e programs are recompiled ahead of time, and an installer sets it up (below) | 1,186 / 1,211 / 1,211 (created 2026-11-22) | 15 | 0 (has tags) | 9 of 10, median 0.9 h (2 to 120 days) | MIT | [github.com/summythq/anathema](https://github.com/summythq/anathema) |
| Anthem | makes and runs QEMU and KVM machines for Anathema on Linux, with a patched QEMU 11.1.4; early, by its own word | 88 / 88 / 88 (created 2026-12-14) | 1 | 1 (v0.1.0, 2026-12-17) | 0 of 8 (2 to 120 days) | GPL-2.0 | [github.com/destinal/anthem](https://github.com/destinal/anthem) |
| WSM | Mac applications on Windows through a macOS 26 virtual machine; macOS 27 is experimental there and is built with Liberator | 31 / 31 / 31 (created 2026-12-02) | 5 | 10 (v0.2.9, 2026-12-20) | 7 of 10, median 1.2 h (2 to 120 days) | Apache-2.0 | [github.com/mxhm11cr/WSM](https://github.com/mxhm11cr/WSM) |
| reims-vgpu | a virtual GPU for macOS guests under QEMU; on x86-64 its drivers are for macOS 26.4 and later, and it reports a contributor's x86-64 macOS 27 desktop on Windows, not run by its own team | 2,607 / 6,925 / 10,147 (created 2026-07-26) | 51 | 7 (2026-12-14.9260837) | 9 of 10, median 5.5 h | GPL-2.0 or later, or LGPL-3.0 or later | [github.com/steelbrain/reims-vgpu](https://github.com/steelbrain/reims-vgpu) |
| rebar | arm64 macOS programs on x86-64 Macs | 0 / 112 / 112 (created 2026-11-04; no commits after 2026-11-08) | 1 | 9 (v0.8.0, 2026-11-08) | 0 of 3 (2 to 120 days) | MIT | [github.com/OverlordDev/rebar](https://github.com/OverlordDev/rebar) |
| GoldenGate-VM | macOS 27 for Apple silicon under QEMU's emulation of an Apple-silicon virtual Mac, on x86 | 0 / 3 / 3 (created 2026-10-31) | 1 | 0 | not sampled | GPL-2.0 | [github.com/JeanxPereira/GoldenGate-VM](https://github.com/JeanxPereira/GoldenGate-VM) |
| hackmate-goldengate | macOS 27 on an emulated Apple-silicon machine under QEMU | 0 / 10 / 57 (created 2026-09-18) | 2 | 0 | not sampled | none detected by GitHub | [github.com/hackmatelabs/hackmate-goldengate](https://github.com/hackmatelabs/hackmate-goldengate) |
| GoldenAlcatraz | macOS 27 x86 kernel patches for AMD processors | 0 / 2 / 2 (created 2026-11-12) | 1 | 0 | not sampled | none detected by GitHub | [github.com/dssoftx/GoldenAlcatraz](https://github.com/dssoftx/GoldenAlcatraz) |
| graft | a kext that routes kernel functions for other kexts in macOS virtual machines | 3 / 41 / 41 (created 2026-11-10) | 1 | 6 (v0.4.1, 2026-12-16) | not sampled | not read (GitHub reports none it recognises) | [github.com/steelbrain/graft](https://github.com/steelbrain/graft) |
| mos-qemu | an Apple paravirtual GPU device for QEMU on Linux | 0 / 0 / 215 | 1 | 1 (v0.5, 2026-04-19) | not sampled | GPL-2.0 | [github.com/MattJackson/mos-qemu](https://github.com/MattJackson/mos-qemu) |
| OpenCore Legacy Patcher | newer macOS on older Intel Macs (real hardware, not virtual machines) | 17 / 86 / 106 | 4 | 96 (3.0.0-rc.5, 2026-10-28) | 2 of 7, median 119 h | not read (GitHub reports none it recognises) | [github.com/dortania/OpenCore-Legacy-Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher) |
| quickemu | a QEMU launcher, macOS guests among others | 166 / 173 / 313 | 26 | 46 (4.9.10, 2026-11-29) | 10 of 10, median 0.5 h | MIT | [github.com/quickemu-project/quickemu](https://github.com/quickemu-project/quickemu) |
| Docker-OSX | macOS under KVM in containers | 0 / 0 / 0 | 0 | 0 | 0 of 6 | GPL-3.0 | [github.com/sickcodes/Docker-OSX](https://github.com/sickcodes/Docker-OSX) |
| macOS-Simple-KVM | macOS under KVM | 0 / 0 / 0 | 0 | 0 | not sampled | none detected by GitHub | [github.com/foxlet/macOS-Simple-KVM](https://github.com/foxlet/macOS-Simple-KVM) |
| UTM | a QEMU front end for macOS hosts; macOS guests on Apple silicon | 0 / 339 / 575 | 34 | 136 (v5.0.9-2, 2026-11-18) | 4 of 10, median 1.3 h | Apache-2.0 | [github.com/utmapp/UTM](https://github.com/utmapp/UTM) |
| Darling | a Darwin user space on Linux (x86-64, and arm64 on arm64 hosts) | 5,603 / 7,666 / 7,744 | 54 | 14 (v0.1.20260608, 2026-06-09) | 0 of 10 (2 to 120 days) | GPL-3.0 | [github.com/darlinghq/darling](https://github.com/darlinghq/darling) |
| vphone-cli | tooling for Apple virtual devices | 531 / 2,072 / 2,491 (created 2026-02-26) | 90 | 94 (3.2.0, 2026-12-21) | not sampled | MIT | [github.com/Lakr233/vphone-cli](https://github.com/Lakr233/vphone-cli) |
| darwin-vm | Darwin virtual machine research | 0 / 4 / 14 (created 2026-08-27) | 1 | 0 | not sampled | MIT | [github.com/jprx/darwin-vm](https://github.com/jprx/darwin-vm) |

### Anathema, the closest to this project

What follows is what its own pages say. This project has tried it once ([below](#tried-in-this-projects-lab)).

- **How far it is.** It targets the final macOS 27.3 (26C62). The pull request that added its
  graphical installer records a whole installation in a QEMU and KVM guest in 13 minutes 34
  seconds, the desktop 235 seconds after the installed disk's first start, and 142 seconds after
  the second ([#364](https://github.com/summythq/anathema/pull/364)). Its progress page also
  lists real PCs: a Dell that reached the desktop on this release, a second Dell that reached
  the desktop login, and a Ryzen PC that reached the desktop on the release candidate. Its
  README says a complete install and reboot on a PC is still unverified. Here the Dock appeared
  about 14 to 15 minutes after the guest was started, in two boots on a nearly idle host; that
  includes the test's own wait at the login window. The two projects timed different things on
  different hosts.
- **What it does the same way.** It uses Apple's x86-64 frameworks and library cache where
  macOS 27 still ships them, and recompiles arm64e programs to x86-64: about 1,000 of them.
  Here most arm64e programs are translated while they run, and about 30 are recompiled.
- **What it does differently.** It starts Apple's own 27.3 kernel with its own loader; this
  project uses OpenCore and a kernel it builds from Apple's macOS 26.5 source. It has replaced
  or dropped the extensions this project borrows from macOS 26 (a build of its platform
  extension was booted here in their place, and the trial was not passed;
  [docs/components.md](docs/components.md#kexts)), and says its guest needs no macOS 26 file.
  Its README says signature, entitlement and sandbox checks remain relaxed and asks for
  disposable accounts and passwords only. Here Apple's 27 Sandbox extension, recompiled,
  enforces, and Apple's `amfid` runs, though its checks are only partly tested and the lab
  guests trust the lab's own signing key.
- **Where the two have met.** Both found that macOS 27 waits for ever on QEMU's modern virtio
  devices, because of the order in which QEMU lists a device's PCI capabilities. Anathema
  documents a change to QEMU for it; the one-byte change this project tested in its guest (1
  boot) is issue #182, above.

### Tried in this project's lab

Each was tried for comparison, in throwaway guests: hao-runtime in one boot, Liberator in one
installation over several boots, Anathema in one installation and three starts. One try says what can work in that set-up; it says nothing
about how well a project works where it is meant to run.

- **Liberator**, Beta 6, in a KVM guest of macOS 26.7.3 under OpenCore. Its preflight
  check refused the guest because it has no supported NVIDIA card, which is what its
  documentation says it needs. With two configuration changes of ours to the guest, its
  preparation completed; on a later boot, after its first-login setup had been completed in
  an earlier boot, the macOS 27.2 it installed started to a desktop that answered clicks
  (n = 1). Liberator does not say it supports virtual machines, and this is not a
  claim that it does. Notes for its author: [docs/notes-for-liberator.md](docs/notes-for-liberator.md).
- **hao-runtime**, started by hand from the command line on this project's 27.0.1 guest.
  It ran a small arm64 and arm64e test program and a notification and audit probe
  correctly, and kept one of Apple's daemons running for the 120 s it was watched (n = 1).
  Its built-in tables are for macOS 27.2.1, and it said so when run on 27.0.1.
  Daemons started by `launchd`, logins and the desktop were not tried.
- **Anathema**, its unmodified installer in one KVM guest. The installation finished at the
  first try, and the macOS 27.3 it installed reached a desktop in both starts that used the
  host's own processor model: Finder, TextEdit, System Settings and Safari were seen drawn, and
  the second start brought the open windows back (n = 1 for each start). A start with the
  processor model this project's guests use stopped early in the kernel; that model was this
  project's choice, not Anathema's.

## Design references

Projects whose design this work reads, or whose tools it uses in tests. Several translate
in the opposite direction.

| Project | What it is | Commits 30 / 90 / 365 d | Committers, last year | Releases (latest) | Response sample | Licence | Source |
|---|---|---|---|---|---|---|---|
| FEX-Emu | x86 programs on arm64 | 144 / 441 / 2,122 | 47 | 71 (FEX-2612.1, 2026-12-11) | 9 of 10, median 0.1 h | MIT | [github.com/FEX-Emu/FEX](https://github.com/FEX-Emu/FEX) |
| box64 | x86-64 Linux programs on other processors | 353 / 658 / 2,003 | 54 | 22 (v0.4.4, 2026-08-02) | 8 of 10, median 0.6 h | MIT | [github.com/ptitSeb/box64](https://github.com/ptitSeb/box64) |
| remill | lifts machine code, AArch64 among others, to LLVM IR | 0 / 2 / 43 | 10 | 46 (v6.0.1, 2026-04-21) | 5 of 8, median 0.1 h | Apache-2.0 | [github.com/lifting-bits/remill](https://github.com/lifting-bits/remill) |
| Unicorn | a CPU emulator library; this project's lifter tests run against it | 0 / 0 / 2 (its dev branch: 0 / 19 / 50) | 2 | 29 (2.1.4, 2025-09-09) | 0 of 10 | GPL-2.0 | [github.com/unicorn-engine/unicorn](https://github.com/unicorn-engine/unicorn) |
| touchHLE | runs old iPhone OS apps on other systems, with an ARM-to-x86 JIT | 0 / 18 / 542 | 12 | 8 (v0.3.0, 2026-10-01) | 7 of 10, median 1.1 h | MPL-2.0 | [github.com/touchHLE/touchHLE](https://github.com/touchHLE/touchHLE) |
| x86sim | Apple's iOS, iPadOS, watchOS, tvOS and visionOS simulators on x86-64 Linux, their arm64 code translated | 2,508 / 3,260 / 3,260 (created 2026-10-28) | 31 | 60 (v0.18.0, 2026-12-19) | 1 of 10, median 8.5 h | GPL-3.0 or later | [github.com/x86sim/x86sim](https://github.com/x86sim/x86sim) |
| ipsw | Apple firmware and Mach-O research tool | 249 / 582 / 1,521 | 25 | 1,033 (v3.1.763, 2026-12-16) | 10 of 10, median 6.3 h | MIT | [github.com/blacktop/ipsw](https://github.com/blacktop/ipsw) |
| Asahi Linux documentation | Apple platform internals | 1 / 21 / 75 | 26 | 0 | not sampled | not read (GitHub reports none it recognises) | [github.com/AsahiLinux/docs](https://github.com/AsahiLinux/docs) |

## Base check

Once a quarter, best effort, this section asks whether QEMU is still the right base for the
work, and is replaced in place with the answer. Earlier answers are in this file's git
history.

| Answer given | Next check due by |
|---|---|
| 2026-11-24 | 2027-02-16 |

Not yet done as a review of its own. What was read for it: QEMU's activity, in the table
above. The other projects above that run macOS 27 in a virtual machine on x86 use QEMU too:
Anathema and Anthem with KVM and an x86-64 kernel, WSM on Windows, and GoldenGate-VM and
hackmate-goldengate by emulating an Apple-silicon machine with the arm64 kernel. No
hypervisor other than QEMU was evaluated. QEMU stays the base.

## How this page is kept

- Refreshed best effort, about weekly or every 28 days, when the work brings it up; there is
  no schedule.
- Each refresh is one commit that rewrites the numbers and the read dates in place. The git
  history of this file is its changelog.
- Only measured columns. A project's description is what its own README says.
