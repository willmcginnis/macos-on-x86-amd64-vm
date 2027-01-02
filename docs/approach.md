# What is being attempted

[&larr; back to the README](../README.md)


macOS 27.0.1 is an Apple-silicon release. Its installer and its boot path are built for
arm64e. But Apple has not finished removing x86-64 from the operating system: most of
the frameworks still carry an x86-64 slice, and 27.0.1's Kernel Debug Kit still ships an
x86-64 kernel. What is missing is the boot path &mdash; `launchd`, `amfid`, `logd`,
`sandboxd`, `kernelmanagerd`, `WindowServer`'s launcher and many daemons are arm64e-only:
of the 421 `launchd` job labels listed in [docs/launchd-labels.md](launchd-labels.md),
122 run a program that 27.0.1 ships without an x86-64 slice (117 distinct programs).

## What kind of project this is

It is a **recompilation** project, in the manner of
[N64Recomp](https://github.com/N64Recomp/N64Recomp) and the game ports built with it: Apple's
arm64 programs are taken apart and rebuilt ahead of time as native x86-64 programs, function by
function, by general tools rather than by hand. Apple's logic stays; the instructions change.

It is not an emulator: no Apple silicon machine is imitated, the guest is an ordinary x86-64
virtual machine, and its kernel is an x86-64 one. It is not high-level emulation, and it is not
Wine or [Darling](https://github.com/darlinghq/darling) either: those write their own versions
of a system's libraries, where here Apple's own system runs with Apple's own libraries. The
translator, which turns arm64 code into x86-64 code while a program runs or shortly before,
carries what is not recompiled yet. It is a help on the way and not the aim. Today it still
carries most of the arm64-only programs of a login; the counts are on
[progress.md](progress.md#how-the-programs-run-today).

In the finished system no piece is to be one that Apple made for Intel: none of its x86-64
programs and libraries, and in the end none of its x86-64 kernel extensions, nor its x86-64 boot
loader. Nor is one to come from an older macOS. Until then such pieces are used, and count as
interim ([roadmap.md](roadmap.md)).

## The three ways

The project closes that gap three ways, and most of the tables in this record are really about
which of the three each piece is using today:

1. **Apple's own x86-64 code**, where 27.0.1 still ships it, used as Apple shipped it
   apart from the few edits listed in
   [docs/translator-patches.md](translator-patches.md#edits-to-apples-files).
2. **Recompiling** Apple's arm64e build to x86-64, function by function, and linking it
   against 27's own x86-64 libraries. The project calls this *lifting*. Where a
   user-space row gives a count of functions that pass, the recompiled functions were run
   against Apple's originals under emulation from the same starting state; not every
   recompiled program has such a count, and for the kernel extension only some functions are checked that way
   ([docs/components.md](components.md#tools)).
3. **Translation**: running Apple's arm64e program as itself. The project's own kernel hands
   such a program to an open-source translator when it is started. The program keeps its own
   Apple identity (an arm64-only program that a translated program starts itself keeps it only
   on translator builds carrying patch AC: [docs/gaps.md](gaps.md), B26); only the instructions
   are someone else's problem.

Where a piece has none of the three yet, a part from macOS 26 (Tahoe) stands in, or a
small piece of the project's own or of another open-source project does, and that is recorded as *in progress* rather than done. Replacing
every one of those stand-ins is the remaining work.
