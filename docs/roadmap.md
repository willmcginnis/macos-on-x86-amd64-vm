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

**The goal of this stage.** macOS 27.0.1 booting under KVM to a desktop someone can use. It
is not reached yet. Every program on the system runs in one of five ways:

| Way | What runs | Example |
|---|---|---|
| Apple's x86-64 build, natively | Apple's own 27.0.1 program, unchanged. Of 27.0.1's 911 `launchd` job files, 604 name a program that still ships an x86-64 build (measured) | `accountsd`, `notifyd`, `configd` |
| Translated | Apple's arm64e program, unchanged, run through the open-source Maclator translator by an exec route in the project's kernel | `loginwindow`, `WindowServer`'s launcher, `amfid` |
| Lifted | Apple's arm64e program recompiled ahead of time to an x86-64 program that calls Apple's x86-64 libraries | `launchd` (pid 1), `xpcproxy` |
| Borrowed from macOS 26 | An x86-64 build from macOS 26 (Tahoe), where 27.0.1 has none or the swap to 27's is still pending | nine kexts, the boot loader's APFS driver, the tool that builds the kernel collection |
| Built by the project | The kernel, from Apple's published xnu source (macOS 26.5's), and a few small pieces | the kernel; a small stand-in for `mount` |

Which program uses which way, row by row: [boot-programs.md](boot-programs.md) and
[launchd-labels.md](launchd-labels.md).

**What done means for stage 1** (the project's working definition): from a cold boot of the
default test base, a user logs in and reaches the desktop, with the menu bar, the Dock and
Finder drawn, and can open and use an app; on more than one boot, not once; drawn without a
GPU (software rendering), as bring-up was always meant to be.

**Where it stands.** The steps reached so far are on the progress page,
[Where it stands](progress.md#where-it-stands), each with its date and `n`. In
short: the login window is drawn, a typed login is authorized, the user session starts and
the first-login User Account Updater completes. The first-login Setup Assistant showed no
pane when it ran (2 boots); it is now skipped by a per-user marker the test places, so a
first login through Setup Assistant is not shown. With it skipped, the Dock, Finder,
SystemUIServer and Control Center start (28 boots), and a menu bar and a wallpaper are drawn
(19 boots). With a translator fix (AB) WindowManager stays up (24 boots; in the last 16, AB's
presence is inferred from the build WindowManager ran on), a Finder window
opens (25 boots) and TextEdit opens a window and takes a typed word (23 boots). Drawing is
still slow or incomplete ([gaps.md](gaps.md), B22): at a first login the Dock was mostly seen
between about 10 and 55 minutes after it, or not at all (1 of 33 boots). At a second login on
the same disk it came within about 1 to 2 minutes (3 boots, two of them on a busy host). These boots run on display
test overlays, except login boots on overlays of the default test base: the figures above
include all 23 of those, five of them short ones that took few readings. In the first two the Dock came only after 35 minutes, by about 50,
and the load was much higher. The load's cause is read, and with a diagnostic setting that
removed it the Dock came within 15 minutes (1 boot); the translator change meant to fix
it was booted there and lowered the load, but the Dock still came after about 38 and 43
minutes (2 boots), and after about 42, 27, 27, 49, 21, 18, 24, 11, 14, 38, 94, 85 and 21 with the changes after it (13 boots; the host was busy with other work in the last four); one daemon there still aborts for want of a model identity, which is
pending the owner, so the set-up has not been moved there. Disk use
through a login with every program on the fix for the translator's shared-cache data is not
shown (B23).

**How close stage 1 is, and so the first guide.** Each part of the definition above
(measured, `n` as given):

The boot counts below are those of the progress page's step table.

| Part of the definition | State |
|---|---|
| From a cold boot of the default test base | **Not met.** No login boot of the default test base as it stands has done it: the login boots run on test overlays, of that base (23 login boots) or separate display test overlays. On overlays of that base the set-up drew a menu bar, a Dock and a Finder window and took text in TextEdit during the test's use of the desktop in 4 boots: one with a diagnostic setting for three daemons, and three on later translator builds with Apple's 27 `amfid` put back and the translator's mapping of saved translations switched on, two of them with the lab edit to Apple's Swift runtime file as well. In the others they did not all come together then: in most the Dock came after about 24 to 54 minutes, or later on a busy host, and in one, with the lab edit to Apple's Swift runtime file, it came after about 18, but in the frames read it is partly covered by a white area whenever the Finder window is in front |
| A user logs in | **Met**: a typed login authorized in 40 boots (17 on the display test overlays, 23 on the default test base) and the session started in 38. A second login on the same disk worked in each of the 3 boots that tried it. Setup Assistant ran in 2 and showed no pane; the test set a per-user marker that skips it in the boots that reached the desktop steps, so a first login through it is not shown |
| The menu bar, the Dock and Finder drawn | **Met in 10 boots**: a menu bar, a Dock and a Finder window all on screen during the test's use of the desktop; in the two earlier login boots on the default test base, frames after 35 minutes show the late Dock (in one, beside the Finder window). The Dock was late in others, and missing in 1 |
| Open and use an app | **Partly.** TextEdit opened a window and took a typed word (23 boots), and Calculator opened (3 boots); nothing more was tried in either |
| On more than one boot | **Met on the display test overlays**: a menu bar, a Dock, a Finder window and a word typed into TextEdit came together during the test's use of the desktop in 5 boots there; on the default test base, in 4, none in the base's default set-up (above), two of them with the same set-up |
| Drawn without a GPU | **Met**: there is no Metal device in the guest |

## Stage 2: the longer tail

**What it is.** Replacing what stage 1 leans on, so that the boot needs neither macOS 26
pieces nor Apple's x86-64 user space. In this order of priority; parts can run in parallel
where they do not compete:

1. **The remaining macOS 26 pieces.** A known list: the x86 boot loader (`boot.efi`, which
   27.0.1 does not ship), nine kexts, the tool that builds the kernel collection, and the
   boot loader's APFS driver; some boot set-ups also still add macOS 26's `vmxnet3` network
   driver ([gaps.md](gaps.md), G-39); and the default test base still carries macOS 26's
   `amfid`; on the display test overlays used for login boots Apple's 27 build is back, named for a
   translator build carrying patch S, and stays up (4 login boots, and 13 on overlays of the default test base; B11). Recompiled builds of
   27's `logd` and `logd_helper` replaced macOS 26's in one login boot (1 boot) and become the
   login boots' default once a second boot shows the same. What each of the others needs:
   - the real-time clock kext: 27.0.1's Kernel Debug Kit has an x86-64 build of it, so this
     one is a swap;
   - the kernel-collection builder: a way to build an x86 kernel collection without macOS
     26, since 27's own `kmutil` refuses to build one for x86-64;
   - the APFS driver: 27's APFS container carries no x86 EFI driver; one boot reached
     `launchd` with none, reading `boot.efi` and the kernel collection from a FAT partition
     of the boot loader's disk (1 boot, with a control; not adopted);
   - the other eight kexts have no 27 x86-64 build, and the ACPI, APIC, HPET and EFI runtime ones
     have no arm64e counterpart to translate either. One way now exists outside this project:
     Anathema ([UPSTREAMS.md](../UPSTREAMS.md)) has written an MIT-licensed platform extension
     for the ACPI, interrupt, clock and NVRAM work, and does without the rest. An adapted build
     of it links against this project's kernel; it has not been booted here.

   None of these is in the way of the two current stage 1 blockers (inferred: neither
   blocker involves one).
2. **The dependence on Apple's x86-64 libraries.** [gaps.md](gaps.md), G-52, which is
   *pending the owner*. Below.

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

Lifting continues where it pays today (pid 1, programs on hot paths, early boot), as a
layer over the translator. Every lifted program is built from Apple's unchanged arm64e
program, so the plan is that each can fall back to running translated; the fallback worked
for three programs in a side test of one login boot, and a boot with every program
translated has not been run (safeguards below); it protects against the library
cache going away only once step 1 exists.

Not known in stage 2: what Apple's post-27 subset keeps; whether the x86 kernel in the
Kernel Debug Kit, the kit's x86 kexts and the x86 xnu source keep coming; how fast a fully
translated system runs; and what a lifted program that imports an arm64e-only framework
would do (none has been met so far).

## Safeguards, and their state today

| Practice | State |
|---|---|
| Every lifted program stays runnable under the translator, checked by a boot with only translated programs, in which each program has to do its job, not only start | **Not in place.** On the default test base, the original of at least one lifted program (`xpcproxy`) is not kept beside it. No translated-only test boot has run. In a side test of one login boot, the Apple originals of three lifted programs (`launchctl`, `cc_fips_test`, `dirs_cleaner`) ran under the translator with the same results as the lifted builds (1 boot) |
| At each new macOS release or beta, before it is adopted, read what it still ships for x86: the programs' x86-64 builds, the x86-64 library cache and its count, `dyld`'s x86-64 build, whether every library the lifted programs import is still there (an unchanged count can hide a missing one), the Kernel Debug Kit's x86 kernels and kexts, and the x86 xnu source | **Run on 27.3 (26C62), which is not adopted.** It still ships what this project leans on: an x86-64 library cache of 3,964 libraries (12 of the private ones in 27.0.1 are gone), `dyld`'s x86-64 build, 605 of 916 `launchd` job files with an x86-64 program, the same libraries for the 16 lifted programs as 27.0.1 (one of them, for one program, is missing in both; single functions were not checked), and the Kernel Debug Kit's x86 kernel and 333 x86 extensions. The kit no longer has `AppleRTC`'s x86-64 build, so that one has to come from 27.0.1's. Apple has published no xnu source for 27 yet. Of the on-disk edits, the finders for the two display edits still work; the one for the Swift edit refuses, as Apple has moved that library into another file |
| A translator with no x86-64 user space (stage 2, step 1) | **Not started.** When it starts is the owner's decision |

## What would change this plan

- **A macOS release or beta that drops or shrinks** the x86-64 library cache, a program's
  x86-64 build, the Kernel Debug Kit's x86 kernels or kexts, or the x86 xnu source: the
  library-dependency work becomes urgent. The release check above is how it would be
  noticed.
- **Apple's post-27 subset keeps the whole cache**: that work becomes insurance rather than a
  requirement.
- **A stage 1 blocker that turns out to need a stage 2 replacement first**: that replacement
  moves ahead.
- **The upstreams.** The translator's changes through AJ are kept on three public
  branches of the project's own fork; the login boots use a later local build, AK with
  its fix. Each change that fits upstream is still offered there. How much lives
  upstream follows how upstream review goes. QEMU stays the base unless the quarterly
  base check in [UPSTREAMS.md](../UPSTREAMS.md#base-check) says otherwise.
- **The owner's decisions**: when the translator work of stage 2 starts, and the order
  itself.

There are no how-to guides here today; dated, best-effort guides are planned once stage 1
is done.
