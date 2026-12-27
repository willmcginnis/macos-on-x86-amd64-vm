# Roadmap

The goal: macOS 27 as a virtual machine guest on
ordinary x86-64 hardware, under QEMU and KVM on Linux. What this page adds is the order the
work is done in, and what each stage leans on.

The project works in two stages. **Stage 1 is something that works**, built from whatever
works today, including x86 code from Apple that the project means to stop depending on
later. **Stage 2 is the longer tail**: replacing what stage 1 leans on. Leaning on that code
during stage 1 is the plan, not a departure from the goal.

Every claim here carries how it is known, as in the rest of the repository: *measured*
means seen in a boot or a test, with `n`; *inferred* means reasoned and not measured.

## Stage 1: working first

**The goal of this stage.** macOS 27.0.1 booting under KVM to a desktop someone can use. It is
reached by the definition below, with the limits stated there. Every program on the system runs
in one of five ways:

| Way | What runs | Example |
|---|---|---|
| Apple's x86-64 build, natively | Apple's own 27.0.1 program, unchanged. Of 27.0.1's 911 `launchd` job files, 604 name a program that still ships an x86-64 build (measured) | `accountsd`, `notifyd`, `configd` |
| Translated | Apple's arm64e program, unchanged, run through the open-source Maclator translator by an exec route in the project's kernel | the Dock, Finder, `WindowServer`'s launcher, `amfid` |
| Lifted | Apple's arm64e program recompiled ahead of time to an x86-64 program that calls Apple's x86-64 libraries | `launchd` (pid 1), `xpcproxy`, `loginwindow` |
| Borrowed from macOS 26 | An x86-64 build from macOS 26 (Tahoe), where 27.0.1 has none or the swap to 27's is still pending | nine kexts, the boot loader (`boot.efi`) and its APFS driver |
| Built by the project | The kernel, from Apple's published xnu source (macOS 26.5's), and a few small pieces | the kernel; a small stand-in for `mount` |

Which program uses which way, row by row: [boot-programs.md](boot-programs.md) and
[launchd-labels.md](launchd-labels.md).

**What done means for stage 1** (the project's working definition): from a cold boot of the
default test base, a user logs in and reaches the desktop, with the menu bar, the Dock and
Finder drawn, and can open and use an app; on more than one boot, not once; drawn without a
GPU (software rendering), as bring-up was always meant to be.

**Where it stands: reached, by this definition.** In two cold boots a typed login reached the
desktop, and TextEdit was used for a small task: a note was typed, saved and closed, and after
TextEdit had been quit and started again it was opened from its file and read back. Each boot
started from a fresh copy of a prepared disk image, test base 3 ([what each test base
holds](reading-guide.md#the-test-bases)), with no file added for the boot.

The definition does not ask for everything a reader may expect from the words:

- An automated test did the typing and clicking.
- In those two boots a test script running as root made the user account and opened a log file
  the menu bar's program needs. From test base 4, the default now, the desktop came with no help
  from inside the guest (1 boot); the account on it was made by the test in the boot that
  prepared it.
- Setup Assistant is skipped by a marker file on the disk, so a first login through it is not
  shown.
- Three earlier boots with this task did not finish it. In one the test stopped by its own
  fault. In two the note was saved, and the test then asked Finder to open it, which failed
  ([gaps.md](gaps.md), B28); after that the step was changed to TextEdit's own File > Open. In
  both successful boots a double click in Finder still found no program to open the file. That
  is mended since, and a double click opened a text file in 6 later boots.
- Drawing is slow and has visible faults ([gaps.md](gaps.md), B22).
- The kernel is the project's own build, some parts come from macOS 26, and many programs run
  translated or recompiled. Replacing those is stage 2.
- Nothing is said about hours of use, or other apps. A later login on the same disk reached the
  desktop in 10 of 12 boots ([gaps.md](gaps.md), B29).

Each part of the definition (measured, `n` as given; the counts are those of the progress
page's [step table](progress.md#where-it-stands)):

| Part of the definition | State |
|---|---|
| From a cold boot of the default test base | **Met**, with no file placed for the boot (9 login boots from test base 3, the two above among them, and 1 from test base 4; the other boots from test base 4 had something put in for a test) |
| A user logs in | **Met**: a typed login authorized in 76 boots, and the session started in 74. The account is made by the test, and Setup Assistant is skipped |
| The menu bar, the Dock and Finder drawn | **Met**: all three on screen together in 37 boots, the two above among them |
| Open and use an app | **Met** in the two boots above: a note typed, saved, closed and opened again in TextEdit. It is one app and one small task. In 48 boots TextEdit took typed text |
| On more than one boot | **Met**: the whole sequence in 2 of the 2 boots that tried it in this form |
| Drawn without a GPU | **Met**: there is no Metal device in the guest |

## Stage 2: the longer tail

**What it is.** Replacing what stage 1 leans on, so that the boot needs neither macOS 26
pieces nor Apple's x86-64 user space. In this order of priority; parts can run in parallel
where they do not compete:

1. **The remaining macOS 26 pieces.** A known list: the x86 boot loader (`boot.efi`, which
   27.0.1 does not ship), nine kexts, and the boot loader's APFS driver; some boot set-ups also
   still add macOS 26's `vmxnet3` network driver ([gaps.md](gaps.md), G-39). Apple's 27 `amfid`,
   `logd` and `logd_helper` have taken the place of macOS 26's in test bases 3 and 4, and macOS
   26's `kmutil` is no longer needed: the kernel collection is built on Linux from the source
   Apple publishes for it. Test base 4 also holds macOS 26's copy of one data file, the mouse
   pointer pictures. What each of the others needs:
   - the real-time clock kext: 27.0.1's Kernel Debug Kit has an x86-64 build of it, so this
     one is a swap;
   - the APFS driver: 27's APFS container carries no x86 EFI driver; one boot reached
     `launchd` with none, reading `boot.efi` and the kernel collection from a FAT partition
     of the boot loader's disk (1 boot, with a control; not adopted);
   - the other eight kexts have no 27 x86-64 build, and the ACPI, APIC, HPET and EFI runtime
     ones have no arm64e counterpart to translate either. One way now exists outside this
     project: Anathema ([UPSTREAMS.md](../UPSTREAMS.md)) has written an MIT-licensed platform
     extension for the ACPI, interrupt, clock and NVRAM work, and does without the rest. A build
     of it with changes of this project's took the place of all nine kexts in one start, and a
     login, a restart and a second login worked (1 start; [components.md](components.md#kexts)).
     It is to be repeated before the driver is taken into use.

2. **The dependence on Apple's x86-64 libraries.** [gaps.md](gaps.md), G-52. The owner has
   decided to go all the way: the finished system needs none of them. Below.
3. **What Apple made for Intel below the programs.** By the same decision the kernel extensions
   and the boot loader follow in the end. The kernel is already built from Apple's published
   source. The extensions are the larger part: Apple's x86-64 ones are to be replaced by
   recompiled arm64 ones, one at a time, as the Sandbox extension has been, or by ones built
   from published source. So far this is a study; of it only the Sandbox extension and the
   platform driver above have been built.

### The x86-64 library dependency, stated plainly

macOS 27 still ships an x86-64 user space so that Apple's Rosetta can run Intel programs on
Apple silicon: an x86-64 shared library cache of 3,918 libraries in 27.0.1, and an x86-64
build of `dyld`. Every way of running user-space programs listed above (native, lifted
and translated) needs it **as built today**:

- Apple's native x86-64 programs load their libraries from it.
- Lifted programs bind every library call to Apple's x86-64 builds of those libraries.
  Lifting more programs makes more of the boot depend on the full set.
- Translated programs need it too, though far less of it: the translator is itself an
  x86-64 program that starts on Apple's x86-64 `dyld` and `libSystem`. In two boots, a
  translated process was seen to map x86-64 `libSystem` files from Apple's Rosetta
  component (measured, n = 2 boots); whether translated processes also map the x86-64
  shared cache itself has not been settled (the file listings taken cannot answer it: they
  do not show the shared region as a file, even for a native process).

The translator's own use of `libSystem` has already caused one defect: `libSystem`'s
start-up ran for the translator as well as for the program, in the same process, so in the
four app-sandboxed session agents diagnosed the sandbox was asked for twice and the second
request was refused ([gaps.md](gaps.md), B24). Patch AA, in progress, removes the translator's
request for the programs given it so far (among them the five agents, TextEdit and a test program); the translator's start-up still runs in every translated process. Apple's Rosetta runtime is a static program that
loads no libraries (read on 27.0.1), which is the shape step 1 below is after.

Apple has said that Rosetta stays available as a general-purpose tool through macOS 27, and
that after that only a subset, aimed at older games, will be kept
([Apple's page](https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment)).
What that subset will keep is not known. The target is macOS 27, which ships all of it, so
nothing is broken today; but as built, no way of running user-space programs here would
survive a release that drops it.

The planned answer, in order:

1. a translator that needs no x86-64 user space at all (no x86-64 `dyld`, no `libSystem`);
2. a test boot with no x86-64 user-space code: the x86-64 cache and `dyld`'s x86-64 build
   moved aside, every program translated;
3. a boot that translates even the programs that still ship an x86-64 build.

Recompiling goes on beside it, since it is what the project is for ([approach.md](approach.md)).
A recompiled program calls Apple's x86-64 libraries as built today, so it does not shorten this
list by itself. Every lifted program is built from Apple's unchanged arm64e program, so the plan
is that each can fall back to running translated; the fallback worked for three programs in a
side test of one login boot, and a boot with every program translated has not been run
(safeguards below); it protects against the library cache going away only once step 1 exists.

Not known in stage 2: what Apple's post-27 subset keeps; whether the x86 kernel in the
Kernel Debug Kit, the kit's x86 kexts and the x86 xnu source keep coming; how fast a fully
translated system runs; and what a lifted program that imports an arm64e-only framework
would do (none has been met so far).

## Safeguards, and their state today

| Practice | State |
|---|---|
| Every lifted program stays runnable under the translator, checked by a boot with only translated programs, in which each program has to do its job, not only start | **Not in place.** The default test base keeps Apple's originals of `launchd` and `xpcproxy` beside the lifted ones. No translated-only test boot has run. In a side test of one login boot, the Apple originals of three lifted programs (`launchctl`, `cc_fips_test`, `dirs_cleaner`) ran under the translator with the same results as the lifted builds (1 boot) |
| At each new macOS release or beta, before it is adopted, read what it still ships for x86: the programs' x86-64 builds, the x86-64 library cache and its count, `dyld`'s x86-64 build, whether every library the lifted programs import is still there (an unchanged count can hide a missing one), the Kernel Debug Kit's x86 kernels and kexts, and the x86 xnu source | **Run on 27.3 (26C62), which is not adopted.** It still ships what this project leans on: an x86-64 library cache of 3,964 libraries (12 of the private ones in 27.0.1 are gone), `dyld`'s x86-64 build, 605 of 916 `launchd` job files with an x86-64 program, the same libraries for the 16 lifted programs as 27.0.1 (one of them, for one program, is missing in both; single functions were not checked), and the Kernel Debug Kit's x86 kernel and 333 x86 extensions. The kit no longer has `AppleRTC`'s x86-64 build, so that one has to come from 27.0.1's. Apple has published no xnu source for 27 yet. Of the on-disk edits, the finders for the two display edits still work; the one for the Swift edit refuses, as Apple has moved that library into another file |
| A translator with no x86-64 user space (stage 2, step 1) | **Not started.** It is decided that it will be built |

## What would change this plan

- **A macOS release or beta that drops or shrinks** the x86-64 library cache, a program's
  x86-64 build, the Kernel Debug Kit's x86 kernels or kexts, or the x86 xnu source: the
  library-dependency work becomes urgent. The release check above is how it would be
  noticed.
- **Apple's post-27 subset keeps the whole cache**: that work becomes less urgent. The finished
  system is to do without it all the same.
- **The upstreams.** The translator's changes through AN are kept on a public branch of the
  project's own fork; AO to AT are local. Each change that fits upstream is still offered there.
  How much lives upstream follows how upstream review goes. QEMU stays the base unless the
  quarterly base check in [UPSTREAMS.md](../UPSTREAMS.md#base-check) says otherwise.
- **The owner's decisions**: the order itself, and what counts as good enough on the way.

There are no how-to guides here today; dated, best-effort guides are planned later.
