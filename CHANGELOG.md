# Changelog

Notable changes to this record. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions are
[semantic](https://semver.org/) &mdash; for a record of measurements, a **major** change
means a claim was withdrawn or a state went backwards, a **minor** change means new rows
or new pages or new results in existing rows, and a **patch** change means corrections and
wording.

Dates are US Pacific time. The underlying work happened over a longer period than this
file covers; the dates in [docs/milestones.md](docs/milestones.md) are the history, and
this file records only changes to the published record.

## [5.1.0] &mdash; 2027-01-02

New on record: macOS's own protection of system files is open in the test guests. Test base 7 is
the default. It selects the Apple silicon build for 48 background programs; in its first login 26
started, and all 19 seen running used that build. Apple's window server for Apple silicon drew
everything through two logins. The login boots are counted anew.

### Added

- `docs/gaps.md`: G-88, System Integrity Protection is open although macOS reports it as on. A
  guest started another way refused root in the protected folder that was tried, but in one of
  two tries its kernel stopped, in the recompiled Sandbox extension. It is among the limits on
  `README.md` and `docs/progress.md` too.
- `docs/reading-guide.md`: test base 7, and the login boots from test bases 5 to 7.
- `docs/components.md`: the kernel's choice of a program's Apple silicon half.
- `docs/boot-programs.md`: TextEdit translated and recompiled, compared.
- `docs/translator-patches.md`: patches AU to AW, and kernel version 1.7.0.
- `docs/progress.md`: the first steps toward macOS 27.3.1.
- `UPSTREAMS.md`: xpatch, with two merged pull requests; darwin-pi5's six kernel tests.

### Changed

- The step table. Eight rows count all scored login boots through the first start of test base
  7: the login window and the typed login 134, sessions 132, the Dock drawn in 124 of 127, later
  logins 68 of 70, the Apple menu 3 and 32 more, a Finder window 77, a document by a double
  click 21. The other rows stop at test base 4.
- The rows for the window server and the Metal device: a second start, with what is drawn wrong.
- The wrong guess about a queue's owner: this project's kernel behaves as Apple's does and loses a
  request by it. darwin-pi5 found it first, and its test shows it here (2 starts).
- Patches AO to AT, the boot loader, the platform kexts and kernel 1.6.3: more starts.

## [5.0.0] &mdash; 2027-01-01

Apple's own window server for Apple silicon drew a whole desktop after a login, on a Metal device
for which the processor draws (1 boot, a trial). The default test base starts without macOS 26's
boot loader and kernel extensions. A fault of the project's own kernel is found and mended. 48 of
50 of macOS's background programs passed a trial of their Apple silicon halves, at the login
window.

### Added

- Milestone G2: a desktop drawn by Apple's own window server for Apple silicon.
- `README.md`: that step, with its limits.
- `docs/components.md`: a row for that window server.
- `docs/reading-guide.md`: test bases 5 and 6. Test base 6 is the default. Their boots are not in
  the counts of the step table yet.
- `docs/boot-programs.md`: a row for the 50 background programs.
- `docs/translator-patches.md`: kernel version 1.6.3.
- `UPSTREAMS.md`: two more rows of what macOS 27 asks of Apple's published kernel source, with
  darwin-pi5's part in them; and what this project uses of Anathema.

### Changed

- The pass condition of M5 (graphics acceleration) asks for a graphics chip now, where it asked
  for a Metal device: the guest has one in trials, and it accelerates nothing.
- R8: every piece its condition names is replaced in the default test base. It stays open for one
  data file of macOS 26.
- The rows for the platform kexts, the real-time clock, the boot loader, `boot.efi` and its APFS
  driver. What a stand-in does is *in progress*, whoever wrote it. So the boot loader goes from
  *done* to *in progress*, now that the project's own does the work of `boot.efi` too, and that
  makes this a major version.
- Four rows of what macOS 27 asks of the kernel: from written to in use.
- Patches AO to AT: from tests on a Mac to boots. FaceTime, Contacts, Books and Maps no longer end
  where they did.

## [4.12.0] &mdash; 2026-12-28

Two more differences between Apple's published kernel source and macOS 27, both found by
darwin-pi5, and what was read about them in Apple's kernels.

### Added

- `UPSTREAMS.md`: three rows in the table of what macOS 27 asks of Apple's published kernel source:
  the privilege of `work_interval_ctl`, three more of its operations, and the close-on-fork mark in
  `fcntl`.

## [4.11.0] &mdash; 2026-12-27

A login, a restart and a second login worked with none of the nine macOS 26 kernel extensions, with
one open-source driver in their place (1 start). 27 more recompiled programs passed a login boot.
It is now shown that Apple's push daemon holds up other programs, and the login that hung. The
kernel collection is built without macOS 26's `kmutil`. The pages say more plainly what this
project is, a recompilation project, and how much is recompiled so far. Seven more login boots are
counted.

### Added

- `README.md` and `docs/approach.md`: what kind of project this is, and what it is not.
- `docs/progress.md`: how the programs of one login run, by number.
- `UPSTREAMS.md`: eleven more projects, what was learned from them, and a table of what macOS 27
  asks of Apple's published kernel source.
- `docs/components.md`: the eight system calls macOS 27 adds, compared with Apple's two kernels.
- `docs/boot-programs.md`: a row for the 27 programs.
- `docs/translator-patches.md`: patches AO to AT, built and tested, not booted; and the edit to
  Launch Services.
- `docs/gaps.md`: G-80 to G-87.

### Changed

- The step table and every page that quotes it: typed logins 76, sessions 74, User Account Updater
  36, the four session programs 35, the Dock drawn in 66 of 69, later logins 10 of 12, menu bar and
  wallpaper 31, WindowManager up 29, a Finder window 57, TextEdit 48, a document by a double click
  6, `sandboxd` with 27's `amfid` up in 24, `logd` and `logd_helper` 8.
- B9 is closed: the collection builder is replaced, by another route than 27's own tools.
- B29: from inferred to shown. The guest is to present Apple's own virtual Mac.
- The public translator branch holds AM and AN now, and with them the mend for `RBIT`.
- The roadmap: the finished system is to need nothing Apple made for Intel.

### Fixed

- `README.md` still said that Finder cannot open a saved file. It opens documents since 4.10.0.
- `boot.efi` was listed as edited on disk. The boot loader before it changes it in memory at each
  start.
- B29 named the wrong asker for the login that hung: the user's own copy of `mdmclient` waits for
  the push daemon itself.
- B22 gave one cause for Preview's white window. There are at least two.

## [4.10.0] &mdash; 2026-12-26

A double click in Finder opens a document, and the login boots start from a disk that has been
logged in to once, where the login window comes after 147 seconds and the Dock about a minute
after the password (1 boot). A recompiled Dock ran for nearly two hours after a login, with a
white "forbidden" sign over 18 icons. The translator could give a wrong result without any error, in the
instruction `RBIT` and in seven rarer cases; that is mended in local builds, not yet on the public
branch or in the default test base. Eleven more login boots are
counted; in one, a second login, the desktop never came.

### Added

- `docs/reading-guide.md`: the test bases, numbered 1 to 4, and what each holds. Test base 4 is new
  and the default.
- `docs/gaps.md`: B29, Apple's push daemon keeps ending and other programs wait for it, inferred to
  be behind four apps without content and the hung second login.
- `docs/translator-patches.md`: patches AL, AM and AN.
- `docs/progress.md`: a row in the step table for a document opened by a double click.
- `docs/boot-programs.md`: a row for `lsd`.

### Changed

- B28 is closed: Apple's own arm64e `lsd` runs under the translator.
- The step table and every page that quotes it: typed logins 69, sessions 67, User Account Updater
  35, the four session programs 34, the Dock drawn in 60 of 62, menu bar and wallpaper 25,
  WindowManager up 28, a Finder window 52, TextEdit 44, `sandboxd` with 27's `amfid` up in 22.
- The wallpaper, the mouse pointer and the title bars are mended in test base 4, but for a grey
  block over Finder's side bar (B22).
- `loginwindow` runs recompiled in test base 4.
- G-73: eight of Apple's apps tried with a signed library; iPhone Mirroring is out of reach.
- The recompiling tools: 256,344 functions tested; 92 of 111 programs and libraries built, loaded on
  a Mac and through the function tests, outside a boot.
- The open-source driver in place of the nine macOS 26 kexts: 48 of 50 checks, not passed.
- The project's public translator branch holds AE to AL now; `UPSTREAMS.md` describes one branch.

## [4.9.0] &mdash; 2026-12-25

The first stage is reached, by the project's own definition: in two boots of an automated test a
typed login reached the desktop, and TextEdit was used to write a note, save it, and open it
again after TextEdit had been quit. A test script running as root made the user account and
opened a log file the menu bar's program needs; Setup Assistant was skipped; Finder could not
open the saved file; drawing is slow and faulty; and the kernel is the project's own build, with
some parts from macOS 26 and many programs translated or recompiled. Eighteen more login boots
are counted.

### Added

- Milestone S1, the first stage, with its pass condition.
- `docs/gaps.md`: B28, Finder finds no program for a document, with the cause.
- `docs/progress.md`: two new rows in the step table (a note saved and opened again; Safari).
- `docs/components.md`: a row for sound; one boot of an open-source driver in place of the nine
  macOS 26 kexts, whose trial was not passed.
- `docs/boot-programs.md`: Safari, ten more recompiled programs, one boot with a recompiled
  `loginwindow`, and one with a recompiled Dock that did not work.

### Changed

- "The default test base" is now the login boots' new base, which holds the whole set-up. The one
  these pages called current before is the previous default test base.
- The roadmap's part-by-part table for the first stage: every part met.
- The step table and every page that quotes it: typed logins 58, sessions 56, User Account
  Updater 32, the four session programs 31, the Dock drawn in 50 of 51, menu bar and wallpaper
  20, WindowManager up 27, a Finder window 42, TextEdit 34, `sandboxd` with 27's `amfid` up in 19.
- Wall B22 is about slow and faulty drawing, with the causes read so far. Its long account of the
  older set-ups is gone from the wall; the readings are under Earlier results on the progress page.
- `iconservicesagent`, `logd` and `logd_helper` run recompiled in the default test base.
- The recompiling tools: 106 of the 108 arm64-only programs of a login, and 66,492 functions
  tested.

### Fixed

- B27 and G-68 said that the choice between the two fixes for Swift's timers waits for the owner.
  It does not: the lab edit stays for now, as unfinished work.
- The missing menu bar in the short boots, and the Finder window that did not come at a second
  login, were faults of the test.

## [4.8.0] &mdash; 2026-12-23

Seven more login boots, five of them short ones: a second login on the same disk is quick,
27's own logging daemons ran through a login boot, and the broken translator build is repaired.
The recompiling tools now get through 98 of the 108 arm64-only programs of a login; most of the
recompiled builds have not been booted.

### Added

- `docs/progress.md`: a second login on the same disk (3 boots, two of them on a busy host), with
  the Dock within about 1 to 2 minutes of the password; two new rows in the step table, for
  that and for 27's `logd` and `logd_helper`.
- `docs/progress.md`: one login boot with 27's `logd` and `logd_helper`, recompiled, in place of
  macOS 26's.
- `docs/progress.md` and `docs/boot-programs.md`: one boot with a recompiled icon agent, whose
  Dock came early with empty icons, and the cause.
- `docs/components.md`: the recompiling tools run over 108 arm64-only programs, and their output
  compiled with gcc; 4,059 functions tested against an emulator; exceptions and whole libraries,
  shown on a Mac.
- `docs/gaps.md`: G-79, errors in recompiled programs, and the login window losing the keyboard
  on a very busy host (B21).
- `UPSTREAMS.md`: Anathema, tried once in the lab.

### Changed

- The step table on `docs/progress.md`, and every page that quotes it: typed logins 40, sessions
  38, User Account Updater 29, the four session programs 28, the Dock drawn in 32 of 33,
  WindowManager up 24, a Finder window 25, TextEdit 23, and `sandboxd` with 27's `amfid` up in 16.
- Patch AK: booted with its fix (5 boots, three of them short), and now the login boots' build.
- Wall B27: the Swift readings taken held in seven boots with the lab edit.

### Fixed

- G-17 said that narrow results were harmless where they occur. One kind was not: it is what
  emptied the icons.

## [4.7.0] &mdash; 2026-12-21

Four more login boots, two more translator changes, the other projects re-read, and a longer
list of known gaps. The step table counts the boots.

### Added

- `docs/progress.md`: two boots with three changes put together (translator patch AJ, the
  mapping of saved translations, and the lab edit to Apple's Swift runtime). The Dock came
  after about 11 and 14 minutes, and every functional row read held.
- `docs/progress.md`: one boot with AJ alone, in which every functional row held, and one with a later
  local build (AK), which keeps two forms of a saved translation apart and in which `sandboxd`
  exited at every start.
- `docs/progress.md`: a missing wallpaper, seen so far only in boots with the Swift edit;
  Calculator and iPhone Mirroring opened by command; and what is built and not booted.
- `docs/translator-patches.md`: patches AJ (on a third public branch of the fork) and AK
  (local).
- `docs/gaps.md`: 26 more records (G-53 to G-78), most of them differences from a real Mac
  that are still to be closed, under a new label, *unfinished work*.
- `docs/roadmap.md`: the check of what a new macOS release still ships for x86, run on 27.3.
- `UPSTREAMS.md`: a section on Anathema, rows for Anthem, WSM, reims-vgpu and x86sim, and this
  project's issue #182 at Anathema.

### Changed

- `UPSTREAMS.md`: every activity figure read again, and Anathema's row, which described an
  approach that project has left.
- The step table on `docs/progress.md`, and every page that quotes it: typed logins 33,
  sessions 31, User Account Updater 27, the four session programs 26, the Dock drawn in 25 of
  26, menu bar and wallpaper 19, WindowManager up and a Finder window 22, TextEdit 21, and
  `sandboxd` with 27's `amfid` up in 14.
- Wall B27: the Swift readings taken held in five boots with the lab edit. Which fix stays is still
  undecided.
- Known gaps: G-06, G-38, G-46 and G-47 are fixed; G-08, G-09, G-16, G-40, G-41 and G-49 are
  no longer in use; notes on others brought up to date, some with counts over the 20 programs
  recompiled so far.

### Fixed

- `docs/milestones.md` (R5, R8) and `docs/gaps.md` (B10) now say that the login boots still
  run macOS 26's `logd` and `logd_helper`.

## [4.6.0] &mdash; 2026-12-03

Two more login boots: one with the translator's mapping of saved translations switched on,
and a second boot with the lab edit to Apple's Swift runtime file for wall B27. The step
table counts both. Each is one boot; the second shares its set-up with the boot before it
with that edit.

### Added

- `docs/progress.md`: the boot with the mapping of saved translations (patch AF) switched on.
  Translated programs, `launchd` daemons among them, mapped their saved translations from
  their files with no code-signing refusal or kill; a small program's memory footprint was
  33 MB mapped against 167 MB copied; every functional row held. Memory over the whole boot
  was not compared.
- `docs/progress.md`: the second boot with the Swift edit. The Swift rows held again, so that
  finding stands on 2 boots; the Dock came after about 18 minutes, against about 49 in the
  first, and what it waited on in both is read as far as the logs go. No wallpaper was seen
  in any frame read.

### Changed

- Wall B27 (`docs/gaps.md`): confirmed in two boots with the lab edit. Which fix stays is
  still undecided.
- Patch AF (`docs/translator-patches.md`): booted with its mapping switched on (1 boot).
- The step table on `docs/progress.md`, and every page that quotes it: typed logins 29,
  sessions 27, User Account Updater 23, the four session programs 22, the Dock drawn in 21 of
  22, menu bar and wallpaper 18, WindowManager up and a Finder window 18, TextEdit 17, and
  `sandboxd` with 27's `amfid` up in 11.
- The translator patch rows Q2, AB and AE to AI, B11, B17, B21, B22 and B25, the
  boot-program, milestone, roadmap and feature-matrix notes, and items I and J of
  `docs/notes-for-liberator.md` count the new boots.

### Fixed

- `docs/milestones.md` (R5) and `docs/boot-programs.md`: the counts of login boots with
  27's `amfid` and `sandboxd` up on the display test overlays now include the measuring boot
  there (4, not 3), and R5 now says that login boots on overlays of the default test base ran
  Apple's 27 `amfid`.

## [4.5.0] &mdash; 2026-12-03

One more login boot, with a lab edit to Apple's Swift runtime file for wall B27. The step
table counts it. It is one boot of its set-up.

### Added

- `docs/translator-patches.md`, on-disk edits to Apple files: the lab edit to Swift
  concurrency's deadline conversion (two sites in the arm64e shared cache), booted once.
- `docs/progress.md`: the boot with that edit. Swift timed waits in translated programs took
  their real length: `searchpartyd` no longer loops, used 12.8 seconds of processor time where
  it had used 3,148, and started all 23 of its internal services; no crash report named the
  Swift concurrency library; every functional row the boot before had shown working held; Siri started.
  The Dock was drawn about 49 minutes after the login, by a second Dock process (another guest
  shared the host, so timings are not compared). The whole-boot count of timeout lines for
  each program was not read.

### Changed

- Wall B27 (`docs/gaps.md`): from read in code to confirmed in one boot with the lab edit, its
  evidence now *measured*. Which fix stays, that edit or the translator presenting Apple
  silicon's clock rate to translated code, is undecided.
- The step table on `docs/progress.md`, and every page that quotes it: typed logins 27,
  sessions 25, User Account Updater 21, the four session programs 20, the Dock drawn in 19 of
  20, menu bar and wallpaper 17, WindowManager up and a Finder window 16, TextEdit 15, and
  `sandboxd` with 27's `amfid` up in 9.
- The translator patch rows AE to AI, B11, B17, B22 and B25, and the boot-program, milestone
  and feature-matrix notes count the new boot.

## [4.4.0] &mdash; 2026-12-03

One more login boot, the first with translator patch AI. The step table counts it. It is
one boot of its set-up.

### Added

- `docs/progress.md`, `docs/gaps.md` (B22), the translator patch rows AE to AI and the
  milestone, boot-program and feature-matrix notes: with AI booted in the combined build,
  translated test jobs run by `launchd` read *managed*, `airportd` ran as one process all boot instead of
  exiting at every run, with no memory-limit crossing over the whole boot; in the comparison
  windows the crash reporter and the memory-exception reporter were started far fewer times;
  and every functional row the boot before had shown working held (1 boot). Still seen: the
  Dock drawn about 27 minutes after the login (another guest shared the host, so timings are
  not compared), and `searchpartyd`'s high processor use.
- `docs/translator-patches.md`: a build of the second public branch's whole code booted.
- `docs/notes-for-liberator.md`: item J, the four daemons that stopped in libmalloc, now
  that a fix of ours is booted; the row for them under "Seen, with no fix of ours" is gone.

### Changed

- The step table on `docs/progress.md`, and every page that quotes it: typed logins 26,
  sessions 24, User Account Updater 20, the four session programs 19, the Dock drawn in 18 of
  19, menu bar and wallpaper 16, WindowManager up and a Finder window 15, TextEdit 14, and
  `sandboxd` with 27's `amfid` up in 8.

### Fixed

- `docs/gaps.md` (B18) and milestones R8 and L7 quoted older counts: a Finder window from the
  Dock in 7 boots, Apple's 27 `amfid` back in 4 boots on the display test overlays and in 4 on
  overlays of the default test base, and a folder opened in Finder in at least 8 boots.

## [4.3.0] &mdash; 2026-12-02

Two more login boots, five new translator patch rows and one new wall. The step table now
counts every scored login boot. Every new boot is one boot of its set-up.

### Added

- Translator patches AE to AI (`docs/translator-patches.md`): the kernel's code-signing values
  handed on to translated programs, saved translations mapped from their files (off by
  default), translated threads' registers for inspection tools, five small fixes to the crash
  and save paths, and the environment a translated program gets at exec. AE to AH were booted
  (AE in 2 login boots, AF to AH in 1; AF built in but off); AI is built and tested, not booted.
  All five are on a second public branch of the fork, linked from `UPSTREAMS.md`.
- Wall B27 (`docs/gaps.md`): timed waits in translated programs that use Swift concurrency can
  fire at once (inferred), read in Apple's binaries and the translator's source, not yet in a
  boot.
- `docs/progress.md`, `docs/gaps.md` (B11, B17, B22, B25), the boot-program, feature-matrix and
  milestone notes: the four daemons that stopped at start now run (2 login boots); a combined
  translator build held every functional row the boot before had shown working, while three load and
  crash-reporting readings fell outside their expected ranges (1 boot); what is still
  wrong in those boots (`airportd`, `spindump`, `searchpartyd`, the Dock).

### Changed

- The step table on `docs/progress.md`, and every page that quotes it, now counts the six
  login boots it had not included: typed logins 25, sessions 23, User Account Updater 19, the
  four session programs 18, the Dock drawn in 17 of 18, menu bar and wallpaper 15, WindowManager
  up and a Finder window 14, TextEdit 13, and `sandboxd` with 27's `amfid` up in 7.
- `UPSTREAMS.md`: our open items and Maclator's main branch re-read (unchanged, no reply from
  anyone else); the fork's second branch added.

## [4.2.0] &mdash; 2026-12-02

New results from four login boots and one boot without the borrowed APFS firmware driver,
a new translator patch row, and a page on what *Apple v. Corellium* decided, linked from
the statement. Dates in running prose moved into table cells or went. Every new boot is
one boot of its set-up.

### Added

- `docs/progress.md`, `docs/gaps.md` (B11, B17, B22), the boot-program, feature-matrix and
  milestone notes: on an overlay of the current default test base, Apple's 27 `amfid` and
  `sandboxd` ran as one process all boot with no crash report (1 boot); why `airportd`
  exits (a translated `launchd` job reads *not managed*); what the Dock waits on in a
  measuring boot (a reply owed by the user's icon-services agent) and `spindump`'s repeated,
  reportless runs; a boot that reached `launchd` with no APFS firmware driver (1 boot,
  with a control; not adopted); and three translator changes built and reviewed, not yet
  booted or pushed.
- Translator patch AD (each saved translation built at most once, one builder for each
  store, a fault ended by its signal): on the fork's public branch, booted in 2 login boots.
- `docs/what-corellium-decided.md`: what the case the statement cites decided and did not,
  from the court records, with sources; linked from the README's statement.
- A *Measured* column in the progress page's inventory table, and a *Read on* table in
  `UPSTREAMS.md` and a table of the fork branch's booted builds in
  `docs/translator-patches.md`, holding the dates that were in running prose.

### Changed

- The README's statement: the trial court's case is cited as *Apple Inc. v. Corellium,
  LLC* and the appeal as *Apple Inc. v. Corellium, Inc.*, and it says that no claim under
  Apple's licence was brought.
- `UPSTREAMS.md`: our open items there and Maclator's main branch re-read (unchanged, no
  reply from anyone else); the fork's branch is 64 commits on Maclator's main.
- `scripts/render.py` 1.3.0 and `scripts/charts.py`: the README's milestone block and the
  inventory chart's captions and alternative text no longer carry dates; the dates are in
  `docs/milestones.md` and the inventory table.

## [4.1.0] &mdash; 2026-12-02

The notes for Liberator's author are rewritten as a list of the places where this
project's macOS 27 work overlaps Liberator's, each with how to check for it and what this
project uses for it, and they add what was measured running Liberator's Beta 6 release in
a KVM guest, a setup Liberator does not officially support. No figure on the other pages
changed.

### Added

- `docs/notes-for-liberator.md`: items A to I, among them the first login waiting behind
  the post-login Setup Assistant (on Liberator's release in our guest and on our own
  route), the public fork commits this project uses for the sandbox, entitlement and
  memory-limit items, and the boot-loader setting it uses for the model name; a table of what was seen with no fix of ours; a
  section on Liberator's Beta 6 in a KVM guest; a section of leads; and a short note at the
  top that Liberator does not officially support virtual machines.

### Changed

- `docs/notes-for-liberator.md`: a new title; the two DriverKit findings and the
  login-window and MenuBarAgent notes are kept, with their counts unchanged; the page no
  longer names a revision of the project's private notes.
- `README.md`: the page list describes the notes page as it now is.

## [4.0.2] &mdash; 2026-12-02

The pages say what is true now: the "as of" lines, the dated update notes and the
`since <date>` notes are gone from the pages, the data notes and the charts, and when
each thing changed is left to the git history and this file. Dates that belong to a
result stay: when a milestone was first met, when a boot ran, a list was measured or a
page was read, and the dates of upstream releases and of this project's items upstream.
No figure, state or claim changed.

### Changed

- `scripts/render.py` 1.2.1 and `scripts/charts.py`: the status table and the chart
  captions no longer print an "as of" date; the launchd-label and kernel-collection
  inventories still say when they were measured.
- [docs/maintaining.md](docs/maintaining.md) says how later updates keep to this.

## [4.0.1] &mdash; 2026-11-26

A wording cleanup of the README's page list and of a few sentences and data notes on other
pages, and a shorter 3.4.0 entry below; no figure, state or claim changed.

## [4.0.0] &mdash; 2026-11-26

`sandboxd` and 27's own `amfid` stay up through login boots; a translated program's
arm64-only helper is started as itself; the translator from the fork's public branch was
booted; on the default test base the load and the late Dock are read, and a daemon's aborts
are traced to a model identity missing from the guest's firmware description. Every boot is one boot of its
set-up. Major, because one measured claim of 3.3.0 to 3.4.0 is withdrawn (below).

### Added

- Translator patch AC: when the kernel started a translated program as itself, the
  translator hands its arm64-only children's starts to the kernel, keeping the old
  re-launch in several named cases (2 login boots). On the fork's public branch, with five
  changes from its reviews.
- Two steps on the progress page: `sandboxd` and 27's own `amfid` stay up through a login
  boot (3 boots, display test overlays), and a translated program's arm64-only helper is
  started as itself (2 boots).

### Changed

- B17 (now "27's sandboxd did not stay up under launchd") is closed: named for a newer
  translator build, launchd's `sandboxd` ran as one process all boot with no crash report
  (first on 2026-11-25; 3 login boots).
- B26 is closed by AC (first on 2026-11-26; 2 login boots); programs on builds without AC
  still start their children under the translator's identity.
- B11 and the `amfid` rows: Apple's 27 `amfid` is back on the display test overlays and
  stays up with no crash report (3 login boots); the default test base still carries
  macOS 26's. R5's and R8's notes say so; neither milestone changes state.
- The login steps' counts: 19 boots for the window and an authorized login, 17 for the
  session, 14 for User Account Updater, 12 for the Dock, Finder, SystemUIServer and Control
  Center; the Dock drawn in 11 of 12, first seen between about 10 and 50 minutes after the
  login; a menu bar and a wallpaper in 9; WindowManager up and a Finder window in 8; TextEdit
  in 7; the Apple menu in 3; About This Mac and Control Center in 2.
- B22, on the default test base: the load's cause (the translator's work for three network
  daemons that keep restarting), and a diagnostic boot that removed it (the Dock within 15
  minutes, 1 boot); the translator change meant to fix it is built and not booted. A
  daemon there aborts for want of a model identity; which identity the guest presents is
  pending the owner.
- The fork's public branch: 60 commits on upstream's main, its tip booted (1 boot). Our
  upstream items read again on 2026-11-26: unchanged.
- B23: the latest disk readings (5.04 to 5.52 GiB on the display test overlays; 6.24, 5.23
  and 6.36 GiB on the default test base).
- `docs/roadmap.md`: "on more than one boot" is met on the display test overlays (4 boots);
  the stage 2 list says where `amfid` stands.

### Withdrawn

- The Dock on the default test base: 3.3.0 to 3.4.0 said it was not drawn in that base's
  login boot, from frames read only up to 35 minutes. Later frames of the same boot show it
  drawn after 35 minutes, by about 50, as in the next login boot there.

## [3.4.0] &mdash; 2026-11-25

A new layout, with charts; no figure, state or claim changed.

### Added

- Charts, drawn from `data/*.json` by `scripts/charts.py` and shown in GitHub's light or
  dark theme to match the reader's: milestones (as tiles in the order set, and met by
  date), where each progress table stands, the feature matrix part by part, and how the
  pieces run. Every chart has a legend, and its figures are also in a table.
- `scripts/render.py` 1.2.0: draws and checks the charts as it does the tables; links in
  generated tables resolve from any page.

## [3.3.0] &mdash; 2026-11-25

Later the same day: with the first-login Setup Assistant skipped by the test, WindowManager
stays up after the login, a Finder window opens and an app takes typed text; the login set-up tried on the default test base; causes found for two
crashing daemons and for a translated program's arm64-only children carrying the translator's
identity.

### Added

- Milestones L8 (a Finder window drawn after the login, 3 boots) and L9 (an app opens a
  window and takes typed text: TextEdit, 2 boots).
- Translator patch AB: the translator makes its event queues and raises the memory limit
  before the program starts, never takes a refused queue for a descriptor, and leaves its
  stores alone in a sandboxed process (3 login boots). On the fork's public branch with five
  later commits that have unit tests only; the translator built from the branch's tip has
  not been booted.
- Open wall B26: an arm64-only program that a translated program starts itself carries the
  translator's identity, so peers asking the kernel for its entitlements get the
  translator's. Cause read in source; a translator change is built and not booted.
- New steps in the README's "Where it stands": WindowManager stays up, a Finder window
  opens, TextEdit takes typed text, About This Mac and Control Center open (late and partly
  drawn). `docs/roadmap.md`: how close stage 1 is, part by part.

### Changed

- B25 (now "WindowManager kept crashing after the login") is closed by AB: one instance all
  boot, no crash report, 3 boots.
- The login steps' counts: 14 boots for the window and an authorized login, 12 for the
  session, 9 for User Account Updater, 7 for the Dock, Finder, SystemUIServer and Control
  Center; the Dock drawn in 5 of 7, first seen between about 10 and 35 minutes after the
  login; a menu bar and a wallpaper in 4; the Apple menu click in 2; more clicks (L7).
- B22: what is still wrong with the drawing (causes not read); the same set-up placed on the
  default test base had more free space but drew no Dock, had one daemon refused system calls
  and another aborting, and ran
  with a much higher load (1 boot), so the login boots stay on their own overlays.
- `amfid` and `sandboxd` (B11, B17, R5, R8, the boot-program and component rows): on the login
  overlays and the default test base `amfid` is macOS 26's, and on the overlays `sandboxd` runs on
  a build without patch U; both crash there, with causes read and placement-only fixes chosen, not yet booted on the login line.
- R2 and B23: free space in the newest login boots; on the default test base, one per-home
  store of slid data was left in a login boot, and the translator's other cached files were
  still kept per home. AA and B24: each observed process of the five agents asked once in each of
  the 3 later boots.
- Q2 and Z: login-boot counts (12 and 5; 0 refused-read warnings in the 3 new boots' captured
  output). R3's note dated (the 27-only root had no graphical session then).
- The fork's public branch has 54 commits on Maclator's main. Our upstream items were read
  again: unchanged.
- `docs/notes-for-liberator.md`: two counts (11 to 14 later boots with a typed login; 1 to 4
  boots in which each observed MenuBarAgent process asked once).

## [3.2.0] &mdash; 2026-11-25

The login line reaches a partly drawn desktop; a new default test base; three translator
changes on the fork's public branch.

### Added

- Milestones L5 (the Dock, Finder, SystemUIServer and Control Center start after the first
  login, 2026-11-24, 4 boots), L6 (a menu bar and a wallpaper drawn, 2026-11-25, 1 boot) and
  L7 (a click is seen to open the Apple menu, 2026-11-25, 1 boot). All three rest on a per-user
  marker, placed by the test, that skips the first-login Setup Assistant.
- Open walls B24 (the session's app-sandboxed agents stopped before their main function,
  because the translator's start-up asked for their sandbox before they did; with patch AA,
  each observed process of the five agents asked once and none stopped at that point, 1
  boot) and B25 (WindowManager keeps crashing: its own sandbox profile refuses the
  translator's event-queue calls; a fix is being worked on, with no result yet).
- Translator patches Z (guest memory read through the task name libSystem keeps: refused-read
  warnings 1,001 to 0) and AA (one App Sandbox request per program, under its own name).
- Boot-path programs: WindowManager, and the five app-sandboxed session agents.
- The kernel row in `docs/components.md`: one call the self-built kernel allowed that
  Apple's arm64 kernel refused on an Apple silicon Mac running macOS 27.0.1, under different
  security settings, and that Apple's published source allows only with a kernel-debugger
  setting the guest leaves off.

### Changed

- The login steps' counts: 11 boots for the window and an authorized login, 9 for the
  session, 6 for User Account Updater.
- B22 is now "No usable desktop after the first login". The boots of the login line with no
  login window each had a disk-management service crashing; with Apple's own disk-arbitration
  daemon in place of the recompiled one, the window appeared in all 4 scored boots
  (`diskarbitrationd` row); the earlier lead that the guest's load may be why one of them
  showed no window is dropped. Setup Assistant is skipped, not fixed: why it showed no pane
  is still not read.
- Dock, Finder, SystemUIServer (now with ControlCenter): from *not started* to *in progress*,
  run translated.
- The default test base was replaced on 2026-11-25 (31 of 31 and 29 of 29 required rows;
  free space fell 1.54 GiB against 5.23 GiB for a matched control of the previous base; no
  per-home copies of the slid data).
- R2 and B23: free space in the three latest login boots stayed at 5.1 GiB or more; disk use
  through a login with every program on the fix is still not shown. R2 is now on the fork's
  public branch, which has 45 commits on Maclator's main; the translator built from its tip
  has not itself been booted. Our upstream items were read again: unchanged.
- One click has now been seen to open a control (the Apple menu, 1 boot), replacing "whether
  a click reaches a control has not been tested" everywhere it was said.
- `docs/roadmap.md`: a paragraph on the defect the translator's own use of `libSystem`
  caused (B24), and that Apple's Rosetta runtime loads no libraries.
- `docs/notes-for-liberator.md`: the MenuBarAgent exits were traced to our translator in
  later boots (inferred for the two boots that row first counted), and one count (7 to 11
  later boots with a typed login).

## [3.1.0] &mdash; 2026-11-24

Later the same day: the results of two more login boots, what was read in an earlier one,
and two updates to the project's items with Maclator.

### Changed

- A second boot got through the login and User Account Updater (2 boots now): Setup
  Assistant was launched anyway, although its record for the user was marked complete
  beforehand, and the screen went black in the same way, with the same final frame; the
  disk did not run out in that boot, so running out of space is not why (B22). The login
  steps' counts are 7 boots for the window and an authorized login, 5 for the session and
  2 for User Account Updater.
- R2 and B23: the first build of the one root-owned store has booted in two arrangements.
  With nearly every translated program on it, one copy and no full disk, but no login
  window (the boot 3.0.0 recorded, now with what was read in it: the guest's load rose past
  300, which may be why); named for 81 programs on the login path, a login, but 140 per-home copies made by
  the programs on another build. A later build has booted once, with no login window.
- B21: two more boots without a login window. B22: one more, which placed a per-user
  marker that may let the first login skip Setup Assistant; whether it does is not read.
  Its control boot has no result yet.
- Patch K and `UPSTREAMS.md`: a commit was added to pull request #22 (the runtime's own
  sysctl names stay usable in a forked child), and the descriptions of #19 and #22 were
  revised.

## [3.0.0] &mdash; 2026-11-24

### Added

- `docs/roadmap.md`: the two stages of the work (something that works first, then
  replacing what it leans on), what done means for the first, the dependence on Apple's
  x86-64 libraries stated plainly, the safeguards and their state, and what would change
  the plan.
- `UPSTREAMS.md`: the projects this work builds on and others close to it, with measured
  activity read on 2026-11-24, this project's open items with them, a quarterly base check,
  and how the page is kept.
- `README.md`: a dated *Where it stands* section with the first stage's steps, their dates
  and boot counts, and the two current blockers.
- Milestones L1 to L4: the login window on the 27-only root (2026-11-23), a typed login
  authorized, the user session started, and the first-login User Account Updater completed
  (2026-11-24).
- Open walls B22 (no desktop after the first login: no window of the first-login Setup
  Assistant appears) and B23 (the translator's shared-cache data fills the disk).
- Translator patches Q2 (mapping a short shared-memory object at the program's own length;
  the user session first started with it) and R2 (one root-owned store of slid shared-cache
  data for every user; built, booted once with the disk not filling, not yet through a login).
- Boot-path programs: Setup Assistant (first login), and `accountsd` with `ScreenTimeAgent`.
- Accepted-risk record G-52, which is *pending the owner*: every way programs run here needs
  Apple's x86-64 libraries, which a release after macOS 27 may drop.

### Changed

- The record is refreshed as of 2026-11-24.
- B21 is closed: the login window appears; whether it does looks like a race with the
  guest's display going to sleep (inferred from one boot's timing). The Liberator notes page says so in a dated update.
- `loginwindow` is recorded as running *translated*, which is how it runs in the login
  boots; the recompiled build still exits with status 70.
- `xpcproxy`, relinked with the newer link tools, lets the two `launchd` jobs that name a
  cryptex start; the link tools' row says so.
- The project's default test base, adopted on 2026-11-24, carries the registry-stall fix
  that adds Apple's x86-64 `IOUserSerial.kext` to the boot collection, and the translator
  build with Q2 as its default translator; the rows that named "not in the furthest
  configuration yet" say so.
- Keyboard input typed at the login window reaches it; the earlier "keyboard and mouse
  input does not work yet" is replaced. Whether a click reaches a control is not tested.
- The translator: the earlier "no long-lived fork" is replaced. The changes the project
  runs are kept on a public branch of its fork, and each change that fits upstream is still
  offered there. The withdrawn "no long-lived fork" statement makes this a major version.
  Pull requests #17, #18, #19 and #22 and issues #20 and #21, posted on
  2026-11-23, are recorded, all open.
- The risks table is 52 rows drawn from a register of 83.

## [2.0.0] &mdash; 2026-11-23

### Added

- A decision for accepted-risk records, *bug-for-bug compatible with Apple* (the term is
  Wine's, for its aim of "bug-for-bug" compatibility with Windows): the project's
  behaviour equals Apple's own on the hardware macOS 27 ships on, a stricter choice was
  possible and was declined, and the record is looked at again if Apple changes. G-34 is
  its first record.
- `docs/notes-for-liberator.md`: two DriverKit findings written up for other projects
  booting macOS 27 on Intel (the registry stall's cause and its two fixes, and the
  DriverKit `libdyld` calling dyld one table slot short), with the boots each rests on and
  what was not tested.
- An open wall, B21: no login window on the display test overlays, so the open-walls table
  has 21 rows.
- Two on-disk edits to Apple files: the DriverKit shared cache's eight `libdyld`
  forwarding stubs moved up one slot (3 boots), and a DriverKit serial extension moved out
  of the scanned folder (7 boots).

### Changed

- The record is refreshed as of 2026-11-23:
  - B18: the 240-second registry stall is explained, with two fixes measured in test boots
    (Apple's x86_64 `IOUserSerial.kext` added to the boot collection, 4 boots; the
    extension moved aside, 7 boots); neither is in the furthest configuration yet.
  - With the registry quiet, 27's own DiskArbitration serves the scratch-disk round in 7
    of 8 boots counted, and the recompiled `diskarbitrationd`, relinked, serves both disk
    rounds in 1 boot.
  - The HID driver extension's crash at start: its fix held in 3 boots; input does not
    work yet.
  - The link tools: a recompiled daemon that died about every 10 s at a lazy-load helper
    ran the whole boot after relinking (1 boot); `KernelEventAgent`'s row says so.
  - A later translator engine, with three more local changes (the third a change to R in two revisions), kept every disk row in a
    full comparison boot; K's follow-up and the change to R are noted.
  - The HID driver extension's row: it ships and runs an x86_64 slice, so it moves from
    *translated* (arm64e only) to Apple's x86_64.
  - Graphics: on overlays of the 27-only root, WindowServer stays up and in 5 of 6 boots
    shows the boot progress window, no login window has appeared, and render-fence timeouts were
    checked and are not the wall (n = 1 for the reading of the login agent). M4,
    `loginwindow` and the desktop rows say so.
  - Patch K posted upstream on 2026-11-23 as pull request #16, open; patch G's merged
    pull request is named (#12).
- `README.md` and `CONTRIBUTING.md`: there are no how-to guides today; dated, best-effort
  guides are planned later (the earlier "there will not be" is withdrawn for guides and
  tooling; disk images and Apple code are still never included).
- The statement: "The images are built and the guests are run privately, on the author's
  own hardware", in place of "The work is done privately".
- `CITATION.cff` names the repository's home, `willmcginnis/macos-on-x86-amd64-vm`.
- G-34 moves from *pending the owner* to *bug-for-bug compatible with Apple*: it is
  what Apple's kernel on Apple silicon does (Apple's Intel kernel is stricter), a
  stricter kernel was built and not adopted, and nothing wrong was measured.
- The short note in `README.md` on Apple's licence terms is replaced by a statement of
  what this project does and does not do. It includes a paragraph on *Apple Inc. v.
  Corellium, Inc.*, cited as the courts stated it and not as a claim that this work is
  lawful.
- `boot.efi` is named as macOS 26's (27.0.1 ships no x86 boot loader) and added to the
  lists of macOS 26 pieces still in the boot, which are now twelve files.
- WindowServer on the 27-only root: 27's arm64e WindowServer runs under translation but
  did not open the framebuffer in the boot read then, so its rows are *in progress*, not
  *not started*.
- Patch G is recorded as merged upstream on 2026-11-10 (`de04499f`), after it was posted
  on 2026-11-08; as of the 2026-11-22 snapshot the other patches had not been posted. Upstream's main branch is now at
  `2d2f5b3e`.
- The record is refreshed as of 2026-11-22.
- The translator queue is recorded as rebased onto that base (25 commits; the
  translator's tests pass when run serially), with the rows it does not carry named.
  Three single boots with the rebased translator, or a variant of it, installed are
  stated as measured and not yet diagnosed. Patch K is noted as a single change on that base, not posted as of 2026-11-22. Patch X is
  now *superseded* by Y, and the sandboxd rows say so.
- M4 (a desktop) moves from *not started* to *in progress*, to agree with the desktop
  row; its pass condition is not met.
- Further narrowing: *done* in the patch table; sandboxd stated in the past tense with
  no result claimed for patch Y; the translated class as "no x86-64 slice"; the kernel's
  added sysctl and the DEVELOPMENT comparison without a claimed cause; the HID drivers
  as crashing at start; what *not started* means for a `launchd` label; and what R7 and
  R8 still need.
- A feature-matrix row for mutation tests of the project's own tool self-tests: 603
  deliberate bugs in 31 tables, all caught in one run.
- Narrower wording from a further review: which recompiled functions are checked against
  Apple's originals; what one longer-timeout ssh boot shows; Apple's x86-64 kernel and
  the DEVELOPMENT build described by what was tried; the kernel-collection and `launchd`
  inventories described by what they list; `loginwindow` as both translated and
  recompiled; "many", not "most", rows resting on one boot; the boot tasks row; and the
  licence summary in `CONTRIBUTING.md`.
- `scripts/render.py` 1.1.1 &mdash; two table labels reworded.
- 27's own loginwindow, recompiled to x86_64, gets its own row: in one boot of an overlay
  of the 27-only root it launches and exits with status 70 every time, so it and the
  desktop row are *in progress*, not *not started*. Dock, Finder and SystemUIServer stay
  *not started*.
- The HID user drivers' crash at start is described, with its cause as read statically
  from 27.0.1's own binaries (`n` is now two boots).
- Corrections from a review of the whole record: the `n` for xpcproxy (2, not 3) and for
  sshd (9 boots); xpcroleaccountd from *done* to *in progress* (it is not shown working);
  G-34 to *pending the owner*, since it loosens a policy; patch G's evidence is its unit
  tests, not its reviews; label counts told apart from program counts; the reason for each
  display byte edit; R3 met on the hybrid image; eight, not nine, platform extensions for
  the recompile route; one Kernel Debug Kit, not each; the Sandbox kext's 958 reachable
  functions of 967; when the milestone pass conditions were written; the load figures
  for B15; and narrower wording where a claim said "every", "nothing" or "all".
- Corrections from a second pass: the `launchd` inventory's scope now names the five
  labels whose programs sit under `/Library/Apple` in the Data-volume template; the three
  XProtect labels move from `apple-27-x86_64` to `apple-27-arm64e-translated`, since 27.0.1
  ships those two programs for Apple silicon only; `com.apple.MRTd` leaves the listed
  labels, since 27.0.1's image has no MRT and that boot's job table did not hold it (421
  labels listed, from 422; 299 and 110 by class, from 303 and 107); the inventory metadata separates what was measured from what was inferred; and "every
  row" and "every table" are narrowed to the progress tables and inventories.

## [1.1.0] &mdash; 2026-11-08

### Added

- An open wall, B20 (stopping a service panicked the guest; fixed), so 20 open walls.
- A short note in `README.md` on Apple's licence terms.
- `scripts/render.py` 1.1.0 &mdash; says on each page that the accepted-risk table is a
  selection from a larger register.

### Changed

- The two `launchd` label counts (126 of 411 and 118 of 422) now each say which labels
  they count; both are from one boot.
- 27's own amfid, logd and logd_helper now replace macOS 26's on the furthest
  configuration; the ssh login counts and their cause are stated per boot.
- Corrected the arm64e-only count in the README, the other-translator claim in the gaps
  page, and the sandbox and login `n` values.

## [1.0.0] &mdash; 2026-11-08

First snapshot, covering the project through 2026-11-08.

### Added

- `data/` &mdash; eight JSON files holding every figure on the site: headline claims and
  limits, milestones, the feature matrix, boot-path programs, 422 `launchd` job labels,
  196 kernel-collection entries, the translator and kernel patch tables, and 19 open
  walls with 51 accepted-risk records (a selection from a register of 82).
- `scripts/render.py` 1.0.0 &mdash; renders every generated table in `README.md` and `docs/`
  from `data/`, with `--check` to fail on drift. Standard library only.
- `README.md` &mdash; status at a glance, the measured claims, what is not shown yet, and
  the per-directory licence terms.
- `docs/` &mdash; seven pages: milestones, the feature matrix, boot-path programs,
  `launchd` labels, kernel-collection entries, translator patches, and open walls and
  accepted risks.
- `CITATION.cff`, `CONTRIBUTING.md` and a CI workflow running `render.py --check`.

### Known limits of this snapshot

Carried here as well as in the README because they bound everything above:

- Many progress rows rest on **one boot of one configuration**, several of them on a
  heavily loaded machine. One boot shows that something can work, not that it does
  reliably.
- For most programs only *running* was measured, not that they did their job.
- There is no desktop on the macOS 27-only root and no graphics acceleration anywhere.
- Pieces of macOS 26 are still in the furthest boot (nine kexts, the tool that builds
  the kernel collection, and the APFS driver the boot loader uses), and the kernel is
  self-built from Apple's published macOS 26.5 source rather than being Apple's macOS 27
  kernel.
- Recompiled programs that must be platform binaries are signed with a key generated in
  the lab and trusted only inside the guest. That is a lab arrangement and not a
  mechanism a real install could use.
