# Progress

[&larr; back to the README](../README.md)

The current figures of this record. This page, the other pages under `docs/` and the
charts take each routine update; the README changes only at a major milestone
([docs/maintaining.md](maintaining.md)). How to read the state and evidence words:
[docs/reading-guide.md](reading-guide.md).

<!-- generated:chart-milestones:start -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="charts/milestones-dark.svg">
  <img alt="Milestone chart: tiles show each of the 27 milestones in the order set, by its state now (21 met); a step line counts milestones by the date each was first met (21 so far). Every milestone is also in the table of docs/milestones.md." src="charts/milestones-light.svg" width="880">
</picture>
<!-- generated:chart-milestones:end -->

## Where it stands

The work runs in two stages ([docs/roadmap.md](roadmap.md)):
first something that works, built on whatever works today, including x86 code of Apple's
that the project means to stop depending on later; then the longer tail of replacing it.

**The first stage is reached, by the project's own definition**
([roadmap.md](roadmap.md#stage-1-working-first)). In two cold boots of macOS 27.0.1 under KVM, a
typed login reached a desktop with the menu bar, the Dock and a Finder window, drawn without a
GPU. TextEdit was then used for a small task: a note was typed, saved and closed, and after
TextEdit had been quit and started again, the note was opened from its file and read back.

What has to be known beside it:

- An automated test, not a person, did all the typing and clicking.
- In those two boots a test script running as root inside the guest made the user account, and
  let the menu bar's program write to a log file it needed. The disk image used now needs
  neither at each boot (below).
- Setup Assistant, which greets a new user, is skipped by a marker file on the disk.
- In those two boots a double click in Finder found no program for the saved file. From the disk
  image used now a double click opens a document (below).
- Drawing is slow and has visible faults ([gaps.md](gaps.md), B22).
- The kernel is the project's own build from Apple's source, some parts come from macOS 26, and
  many programs run translated or recompiled.
- It is one app, one note of two lines, and two boots. A restart with the note still there and
  hours of running have not been tried.

The boots start from fresh copies of prepared disk images. Four of them are named on these pages,
*test base 1* to *test base 4*, and test base 4 is the default ([what each
holds](reading-guide.md#the-test-bases)). The two boots above started from test base 3. All are
built from macOS 27.0.1's own system volume (the *27-only root*). [The roadmap](roadmap.md) lists
the borrowed parts.

| Step | First reached | Boots |
|---|---|---|
| macOS 27's login window on screen | 2026-11-23 | Drawn in 2 of 2 boots of one set-up and 1 of 2 of another when nothing kept the display awake; whether it appears looks like a race with the guest's display going to sleep (inferred from one boot's timing, in which SecurityAgent logged that it was showing its window one second before the screens slept). Drawn in each of the 69 later scored boots in which a login was typed |
| A name and password typed at that window are authorized | 2026-11-24 | 69; in the first two, no session followed |
| The user session starts | 2026-11-24 | 67, all with a translator fix for mapping short shared-memory objects ([Q2](translator-patches.md)); in 47 of them its presence is inferred from the build's history |
| The first-login User Account Updater completes | 2026-11-24 | 35, all after `xpcproxy` was relinked so that `accountsd` could start; not read in 27 others; at two second logins it was read not to start |
| The Dock, Finder, SystemUIServer and Control Center start and are running at the last reading | 2026-11-24 | 34, each with a marker file that skips the first-login Setup Assistant; in one, the Dock's first process was replaced by a second, and in three, a recompiled Dock or Control Center was tried first and Apple's put back |
| The Dock is drawn | 2026-11-24 | 60 of 62 boots. At a first login from test base 3, after about 2 to 3 minutes on a nearly idle host (3 boots) and about 5 to 11 on a busier one (16); on the set-ups before it, mostly after about 10 to 55 (30 boots). The rest: [gaps.md](gaps.md), B22 |
| A second login on the same disk brings the Dock back | 2026-12-23 | 5 of 6: the Dock within about 1 to 2 minutes of the password. In three of them TextEdit and a Finder window left open before came back too; in the other two they had been closed. In the sixth the desktop never came ([gaps.md](gaps.md), B29) |
| A menu bar and a wallpaper are drawn | 2026-11-25 | 25; in 23 more, a menu bar on a plain white desktop, the picture there for a moment at most |
| A click opens the Apple menu | 2026-11-25 | 3; in three more, the test shut macOS down through that menu |
| WindowManager stays up after the login | 2026-11-25 | 28, all with a translator fix ([AB](translator-patches.md)); in the last 20 its presence is inferred from the build WindowManager ran on |
| A Finder window opens | 2026-11-25 | 52: from the Dock in 7, from the keyboard in 45 |
| An app, TextEdit, opens a window and takes typed text | 2026-11-25 | 44 |
| A note is typed in TextEdit, saved, closed, and opened again after TextEdit was quit | 2026-12-25 | 2. In two earlier boots the note was typed, saved and closed, and the test then asked Finder to open it; Finder found no program for it |
| A document opens by a double click in Finder | 2026-12-25 | 3, each with Apple's own Apple-silicon build of `lsd`, the program that keeps the list of what opens what, under the translator ([gaps.md](gaps.md), B28). The document is a small text file that the test put there |
| Safari opens a page stored in the guest | 2026-12-24 | 2, with Safari's files put on the disk by the test |
| About This Mac and Control Center open | 2026-11-25 | 2, partly drawn; About This Mac shows the model and chip as Unknown |
| `sandboxd` and 27's own `amfid` stay up through a login boot | 2026-11-25 | 22: 4 on the display test overlays, 12 on overlays of test base 2, 6 on test base 3; not in one more, on a local translator build since repaired |
| 27's own `logd` and `logd_helper`, recompiled, run through a login boot | 2026-12-23 | 7 |
| A translated program's arm64-only helper is started as itself | 2026-11-26 | 2, with a translator change ([AC](translator-patches.md)) |

Twenty-eight of the 69 login boots took few readings: they count only in the rows that were read
for them. The host was busy with other work in most boots, so the times are not benchmarks.

The newest results:

- **A login boot now starts from a disk that has been logged in to once.** Test base 4 holds the
  account, one finished first login, Apple's arm64e `lsd` and the changes to the drawing (next
  two points), and a recompiled `loginwindow`. In the first boot from it the login window came
  147 seconds after the kernel's start, and the Dock about a minute after the password. Nothing
  was done from inside the guest to help: no account made, no file opened. A word typed in
  TextEdit appeared, a document opened by a double click, system sounds arrived, and macOS shut
  down through the Apple menu (1 boot). In a second boot from it, with a newer translator put
  in, the Dock came within 109 seconds. Still seen: the desktop is black for up to a minute
  before the wallpaper, and two boxes say that a disk is not readable (scratch disks of the
  test). The first boot missed two of its own checks: one picture was taken while the desktop
  was still black, and a second Finder window showed the grey block over its side bar. The
  project made this disk the default all the same, because the later pictures were right and the
  grey block was known. The account itself was made by the test, in the boot that prepared the
  disk.
- **A double click in Finder opens a document (3 boots).** TextEdit came up with the text 34 to
  40 seconds after the click. Before, Finder found no program for the saved text file, nor for
  266 kinds of file that only arm64 programs open. Apple's own Apple-silicon (arm64e) build of
  `lsd`, the daemon that keeps the list of programs, now runs under the translator in place of
  Apple's x86-64 build ([gaps.md](gaps.md), B28). It costs time once: at the first login on a
  fresh disk the login window came about 5 minutes later than before. A picture is another
  matter: Preview started for it, but its window stayed white for 15 minutes (1 boot).
- **The wallpaper, the mouse pointer and the title bars are drawn right in most places.** Test
  base 4 has a mend for each: Apple's still picture in place of the film, macOS 26's copy of the
  pointer pictures, and a setting for plain title bars. The wallpaper and white title bars were
  seen in all five boots that had them. What is still drawn wrong: [gaps.md](gaps.md), B22.
- **A recompiled Dock ran for nearly two hours as one process after a login, and is not in use
  (1 boot).** The test then put Apple's own back in the same boot, to compare. The two did the
  same six things when asked: drawing itself, starting a program, bringing one to the front,
  minimising a window, bringing it back, and Mission Control. But the recompiled one draws a
  white "forbidden" sign over the icons of 18 programs. Inferred: a program that runs as Intel
  code takes an arm64-only program for one that cannot run. It also uses a whole processor while
  an icon bounces, where Apple's used about a fifth of one (seen twice against once, on a shared
  host). Recompiled builds of WindowManager and Control Center ended in both boots that tried
  them, and Apple's were put back. A recompiled `loginwindow` has now run in six boots and is in
  test base 4.
- **One fault that gave a wrong result without any error is mended, in local builds only.** An
  ordinary instruction that reverses the bits of each byte in a 16-byte value (`RBIT`) left the
  upper half zero. Seven more of the kind were found after it and are mended there too. Others
  are left: rounding modes other than the usual one are still ignored in most places
  ([AN](translator-patches.md)). Apple's libraries use `RBIT` in a few places, inferred to be
  for packing and unpacking one kind of compressed picture; no boot was seen to go wrong by it.
  It came to light through another contributor's open pull request at Maclator
  ([#24](https://github.com/linuxkid473/maclator/pull/24)), whose fix the local build takes.
  **The project's public branch still has the fault**, and so does test base 4.
- **Two newer translator versions are in use.** The first gives back memory that a program sends
  away ([AL](translator-patches.md)); it is in test base 4. The second has the mend above and
  seven more of its kind, and runs 26 instructions of an M1 that ended a program before ([AM and
  AN](translator-patches.md)). In its one boot every check held but one: a widget of Podcasts
  wrote two crash reports. Those were read to come from an older fault (G-73), which the version
  before has too, so the project took the version into use on that reading. It is the one new
  boots start with.
- **Eight of Apple's own apps were given five minutes each (1 boot).** Passwords and Photos drew
  their first page. Freeform drew a welcome sheet, black at the bottom and without a button, and
  Home only its background picture. Messages, Maps and News opened no window. Books stopped
  after 59 seconds. Before, Messages and Maps ended within about 35 seconds, because macOS
  refused a small library of the translator's; here that library was signed with a key that only
  the lab's guests trust. Test base 4 does not hold the signed library ([gaps.md](gaps.md),
  G-73). The logs point to one cause for the windowless ones and for Home: a wait for Apple's
  push daemon, which ends itself at every start because the guest has no model name. That this
  wait is what holds their windows back is inferred ([gaps.md](gaps.md), B29). **iPhone
  Mirroring is out of reach**: as things stand it ends soon after its start, and in a throwaway
  boot with macOS's library check switched off it showed Apple's own message that it needs Apple
  silicon or a T2 chip, and quit (1 boot).
- **One second login never reached the desktop (1 of 6).** The password was accepted, and
  `loginwindow` then waited without a time limit for an answer from Apple's program for managed
  settings. Why that never came is inferred: the program had passed a question on to the push
  daemon, which did not answer ([gaps.md](gaps.md), B29).
- **The recompiling tools: of 111 programs and libraries, 92 are built with Apple's linker, load
  on a Mac and passed the function tests, outside a boot.** Of their functions, two in Finder
  gave no reading. The others agreed with Apple's code in the cases compared, some on a short
  stretch only, and nearly half through another function with the same code. One function of a
  program outside the 92 gave a different result. The last round tested 154,832 functions, and
  none of those differed. Eleven more use library functions that the newer macOS on that Mac no
  longer has, so they could not be loaded whole there. Most have never run in a boot. The tools
  were mended again after these builds ([components.md](components.md#tools)).
- **An open-source driver in place of the nine kernel extensions (kexts) from macOS 26: 48 of 50
  checks, so its trial is still not passed.** With the platform extension of the MIT-licensed
  project [Anathema](https://github.com/summythq/anathema), changed for this kernel, the guest
  booted and the test ran to its end (1 boot, no login). Of the two checks missed, one is a gap
  in this project's changes (the machine's model name), and one counted error lines about USB
  input devices, of which a faster guest writes more ([components.md](components.md#kexts)).

<details>
<summary><strong>Earlier results</strong></summary>

- **Test base 3 holds the whole set-up of the login boots.** Before, the test placed its files on
  a disk for up to an hour before each boot. The base carries the translator build with
  [patch AK](translator-patches.md) and its fix, Apple's 27 `amfid`, 27's `logd` and
  `logd_helper` and the user's icon agent recompiled, and the lab edit to Apple's Swift runtime
  (B27). Of the first thirteen login boots from it, nine had no file placed for the boot. In eight
  of the nine, the menu bar, the Dock and a Finder window were on screen together and TextEdit
  took its typed word. In the ninth the desktop came, but the test did not recognise it.
- **About 30 recompiled programs run in login boots.** 29 of them, `launchd` as process 1 among
  them, ran together in five boots read in full, and none crashed. In four of these a recompiled
  `loginwindow` also logged the user in and ran to the end. A first recompiled Dock ended at all
  696 starts (1 boot); at 689 of them it stopped where the project's own runtime is inferred to
  have refused a call that passes rectangles on the stack. In a later boot a second build ended
  at all 12 starts, and beside it recompiled builds of WindowManager at all 13 and of Control
  Center at all 9. The cause was one for all three: the runtime cleared registers in which
  Apple's Swift functions expect the type they work on. That is mended
  ([boot-programs.md](boot-programs.md)).
- **The repaired icon agent draws the Dock's icons.** In the first three boots with it every icon
  was right but Safari's, whose files were not on the disk, and no program was turned away.
- **Safari opened a page.** With its files put in place by the test, it opened from the Dock and
  drew a page stored in the guest, whose script ran (2 boots). In the second, the page's request
  to a server inside the guest was answered and a typed word appeared in it. No page from the
  internet was tried.
- **The guest has sound, as far as QEMU.** Apple's x86-64 driver for QEMU's virtual sound card
  came up, macOS listed the card as its default output, and three system sounds arrived in the
  file QEMU writes: first in a boot with nobody logged in, then after a login in 4 boots. It needs
  a one-byte change to Apple's PCI driver.
- **Two translator builds before the present ones were tried and left.** With the first,
  `loginwindow` crashed again and again (1 boot). The second logged in (1 boot), but did not pass
  all the checks asked for beforehand.
- **A second login is quick: the Dock came within about 1 to 2 minutes of the password (3
  boots).** Two disks that had been through a first login were started again and logged in to
  again, one of them once and the other twice. Each time the login window came up by itself, the
  typed login was accepted, and TextEdit and a Finder window that had been open came back.
  Unsaved text in TextEdit was lost. No menu bar was seen and a new Finder window asked for from
  the keyboard did not appear; both were the test's fault: it left out the step that opens the
  menu bar's log file, and it pressed the keys before Finder was ready (read in the guest's
  logs). In the one matched pair, on a busy host both times, the Dock took about 21 minutes at
  the first login and about 1.5 at the second (1 boot each).
- **The translator build that broke `sandboxd` is repaired.** The build that keeps two forms of
  a saved translation apart ([AK](translator-patches.md)) had made `sandboxd` exit at every
  start. With its fix, `sandboxd` ran as one process all boot in both login boots read for it (2
  boots). In the first, on a very busy host, nothing typed reached the login window until it was
  clicked: the menu bar's program had the keyboard ([docs/gaps.md](gaps.md), B21). The Dock came
  after about 94 minutes in one and about 85 in the other (the second inferred from the colours
  of a frame), with the host busy in both.
- **A first recompiled icon agent left the Dock's icons empty.** 17 of the Dock's 21 places
  stayed empty boxes (1 boot). The agent asks one of Apple's x86-64 functions whether it runs as
  root; the answer *no* came back with unrelated bits set beside it, and the recompiled code read
  that as *yes* and turned every program away ([docs/gaps.md](gaps.md), G-17). The repaired
  agent: above.
- **Errors and whole libraries, shown on a Mac and not in a boot.** An error (a C++ or
  Objective-C exception) used to end a recompiled program; now it passes through recompiled code
  and is caught there as in Apple's, in 34 of 34 tests on an Apple silicon Mac under Rosetta 2.
  Five libraries that some of the programs need were recompiled whole, and all five build and
  load on such a Mac. Apple also ships x86-64 copies of two of them, outside its library cache,
  so the tools now use Apple's copies there.
- **Two more Apple programs were opened.** Calculator, opened by command at the end of three
  boots, drew its window. iPhone Mirroring, opened the same way, stopped within about 20 seconds
  of its start: it enters its sandbox twice, and the kernel refuses the second time (read in the
  log of one boot; [docs/gaps.md](gaps.md), G-73).
- **Three changes put together held in two boots, and the Dock came after about 11 and 14
  minutes.** The set-up has a translator build with a new change ([AJ](translator-patches.md),
  next bullet but one), the mapping of saved translations switched on
  ([AF](translator-patches.md)) and the lab edit to Apple's Swift runtime file (B27). Each had
  been booted without the other two. It was booted twice, with no other guest on the host (2
  boots). In both, the menu bar, the whole Dock and a Finder window were on screen together
  while the test used the desktop, and TextEdit took its typed word; in the first, only after
  the test's own mis-aimed click was repeated. `amfid`, `sandboxd`, WindowManager, `airportd`,
  `wifip2pd`, `searchpartyd`, `identityservicesd` and `imagent` each ran as one process all
  boot, and `searchpartyd` stayed out of its runaway retry loop (B27) and used 7 and 8 seconds
  of processor time. No wallpaper was seen. The mapping saved a small program 136 MB of
  memory in the second boot and 18 MB in the first (why: [AF](translator-patches.md)).
- **A later build keeps two forms of that translation apart, and broke `sandboxd`.** In the two
  boots above, most daemons running as root could use one saved translation of Apple's shared
  library cache, and one daemon needed another form of it, because its copy of the system's
  common page (a page of values the system gives every program) was not mapped at the usual
  address. Both forms had the same file name, so building either made the other useless, and in
  the first boot a request to build one went unmet, inferred to be because the queue was full. A
  local build that names them apart and lets a request wait ([AK](translator-patches.md)) was
  booted once, with the same set-up, while the host was busy with other work (1 boot). Both
  forms stood side by side to the end, and a request that had to wait was then built. But
  `sandboxd` exited at every start, 557 of them by the end. Its sandbox refused a call the
  translator had added to read the flags of the program's file, and that is inferred to be what
  stopped it. The Dock came after about 38 minutes; the login and a Finder window held, and so
  did TextEdit on a second try, as the desktop came later than the test expected. The repaired
  build: above.
- **With AJ alone, the login, Finder and TextEdit still worked.** AJ drops old translations when
  a program maps new code over an existing image; some other ways of replacing code still leave
  the old translation in use (G-65 in [docs/gaps.md](gaps.md)). It is on the public branch of
  the project's fork, and was booted alone in the set-up of the first login boot with AE to AI
  (1 boot), and every functional row held. No program was seen to replace its own code, so the
  boot shows that nothing broke, not that the change does its work; the translator's own tests
  cover that. Two other readings were outside the ranges expected, and neither was traced to the
  change: the load while the guest was used (14 to 31), and three crash reports of
  `corespotlightd`, which other boots have had too. The Dock came after about 24 minutes.
  Without the Swift edit, `searchpartyd` was again at more than a whole processor in two late
  readings (112% and 116%).
- **The Swift edit held in a second boot, and the Dock came after about 18 minutes.** The set-up
  of the first boot with the lab edit to Apple's Swift runtime file (two bullets down) was
  booted again, with readings for the late Dock added and, this time, no other guest on the
  host. The Swift rows held again: no line of `searchpartyd`'s retry, all 23 of its internal
  services started, 7.2 seconds of processor time at the last reading, and its device-read tries
  backed off to about 5 minutes apart. No crash report named the Swift concurrency library, Siri
  started again, and every scored regression row that was read held (one, a census comparison,
  was not read); a Finder window opened and TextEdit took its typed word, but no wallpaper was
  seen. One `launchd` job, `diagnosticd`, exited on a trap signal once, as it had in one boot
  without the edit. The Dock, one process, was drawn about 18 minutes after the login, where the
  first boot with the edit took about 49. What it waited on, read in the kept logs of both (n =
  2): in both, the Dock, the user's icon-services agent and Finder started while the user's
  LaunchServices database was still being seeded, and before its first tile the Dock waited
  about 31 minutes in the first and 12 in this one (17 seconds in the boot before the edit),
  while that agent worked through a backlog of LaunchServices record searches (inferred from
  their timing: the wait ended within a fraction of a second of one of them). The kept logs show
  about 1,100 to 1,200 such searches in each of those two, in the next one below, without the
  edit, and in the next three boots after them (in the last of these the count stops about 40
  minutes into the boot; later boots are not counted), against 16 in the boot before them all. So
  the 49-minute Dock is not shown to come from the edit or from that start order; the first
  shared the host with another guest and this one did not, and whether that slowed the agent is
  not tested. No wallpaper was seen: from 5 minutes after the login the desktop was plain white
  in every frame read. The timeout lines of the programs checked, those that import a timed
  Swift wait, were again counted only in part; in those parts none of them logged more than 9 in
  any 10 seconds. The edit is still a lab interim.
- **With the translator's mapping of saved translations switched on, translated programs mapped
  them from their files.** The change in the combined build that maps a program image's saved
  translation from its file instead of copying it ([AF](translator-patches.md)), built in but
  off until then, was switched on in one login boot, in the set-up of the first login boot with
  the combined build (the boot before the Swift edit), with no other change: in the translator's
  default settings and for 112 of the 128 programs given their own (not `amfid` and `sandboxd`,
  nor 14 named for another build). Saved translations, which carry no code signature, were
  mapped as executable file memory into translated processes on this kernel with no code-signing
  refusal or kill, no sandbox denial naming them and no invalid page. At three readings 25, 27
  and 25 processes, `launchd` daemons the kernel started among them, had one mapped, where that
  earlier boot, with it off, had none. A small program the translator started both ways in the
  mapping boot had a memory footprint of 33 MB with the mapping and 167 MB with the copy. The
  lab user's own programs had none mapped at those readings (inferred: their translations were
  built after they started), and neither had `airportd` (why is not read); memory use over the
  whole boot was not compared, and whether the mapping lowers memory-limit crossings is not
  shown (that earlier boot already had none for `airportd`). Every functional row of that
  earlier boot held. A menu bar, the Dock and a Finder window were on screen together while the
  test used the desktop, and TextEdit took its typed word with the Dock drawn: on overlays of
  test base 2, the first boot to do so without the diagnostic setting described below. The Dock,
  one process, came about 21 minutes after the login. Another guest shared the host through the
  login, the use of the desktop and the Dock's drawing (about the first half of the boot), so
  load and timings are not compared. The translator leaves the mapping off unless asked; test bases 3 and 4 switch it on.
- **With a lab edit to Apple's Swift runtime, `searchpartyd`'s runaway retries were gone.**
  Apple's arm64e Swift concurrency runtime file was edited on disk at the two places where it
  converts a timer's deadline to Apple silicon's clock ticks, to do what Apple's own x86-64
  build of the same function does (B27, below). It was booted once, in the set-up of the boot
  before; the edit was the only change to the software under test, and the boot also took some
  extra readings. `searchpartyd` wrote 1,151 log lines from boot to about 71 minutes of uptime,
  none of them its retry, where the boot before had about 1.5 million by a similar point; it had
  used 12.8 seconds of processor time at the last reading, against 3,148 seconds, and all 23 of
  its internal services started, where 12 had failed with a timeout error. Its tries of one
  device read backed off over real time, their spacing growing to about 5 minutes, where before
  all 25 came within 4.6 seconds. No crash report named the Swift concurrency library, no
  `launchd` job exited on a trap signal in the whole boot (two had in the part of the boot
  before's log that was read), and every functional row the boot before had shown working held.
  Siri, not started in the boot before, started; whether because of the edit is not shown. The
  Dock was drawn about 49 minutes after the login, by a second Dock process started in place of
  the first, which never drew it (what it waited on: above). Another, unrelated guest again
  shared the host, so load and timings are not compared. A count of each program's timeout lines
  over the whole boot was not read (its counter was stopped by a time limit before it wrote); in
  the part read, the first 38 minutes, none of the programs read, those that import a timed
  Swift wait, logged more than 17 in any 10 seconds. The edit is a lab interim
  (B27, below).
- **With the environment change, translated test jobs read *managed*, and `airportd` no longer
  exits.** The combined build with a change that gives a translated program the environment it
  was started with ([AI](translator-patches.md)) was booted once in the same set-up as the boot
  before, with no other change. Translated test programs run as `launchd` jobs, as arm64e and as
  arm64, read *managed*, as the native x86_64 one does, and in a traced one the translator
  logged that its own start-up had changed one variable, `XPC_FLAGS`. `airportd` ran as one
  process all boot and never exited, where in the boot before it ran 486 times, and it crossed
  its memory limit 0 times over the whole boot, against 566. In the comparison windows the crash
  reporter was started 35 times against 158, and the memory-exception reporter 5 times against
  18; `spindump` ran once all boot (34 times before) and logged 7 live-process inspections, so
  whether its reads of translated threads' registers now succeed is not shown. Every functional
  row the boot before had shown working held. The Dock was drawn about 27 minutes after the
  login, after the test had used the desktop, and `searchpartyd`'s processor use was still about
  189% and 208% at two late readings (B27). Siri, running at the end of the three login boots
  before, was not started in this one; why is not read. Another, unrelated guest ran on the same
  host through the whole boot, so its load and timings are not compared with the boot before.
- **Four daemons that stopped at start now run.** With a translator change that hands the
  kernel's two code-signing values, `executable_cdhash` and `executable_boothash`, on to a
  program the kernel started ([AE](translator-patches.md)), `wifip2pd`, `searchpartyd`,
  `identityservicesd` and `imagent`, which had stopped at start in libmalloc, each ran as one
  process that had not exited when last read, late in the boot, and wrote no crash report. That
  held in 12 login boots on overlays of test base 2, one with that change alone and eleven with
  later builds (above and below); in all twelve Apple's 27 `amfid` ran as one process all boot
  with no crash report, and in all but one (AK as first built) so did `sandboxd`. A program the
  translator starts or re-launches itself still gets neither value: a test program started that
  way under one of the daemons' names still stopped.
- **A combined translator build held every functional row the boot before had shown working.**
  That change, a change that can map a saved translation from its file instead of copying it
  ([AF](translator-patches.md); built in but off, so the mapping was not used; whether its
  presence changed anything else is not read), answers for inspection tools that ask for a
  translated thread's registers ([AG](translator-patches.md)) and five small fixes to the crash
  and save paths ([AH](translator-patches.md)) were built together and booted once in the same
  set-up. The four daemons, `amfid` and `sandboxd`, WindowManager, the five app-sandboxed
  agents, the login, a Finder window and TextEdit with typed text all held, and a translated
  test program read the registers of another translated program's waiting threads, where the
  build without AG failed the same requests in that boot (1 boot). Three load and
  crash-reporting readings fell outside the ranges expected from the boot before: in the
  comparison windows, `airportd` crossed its memory limit 173 times against 11, the crash
  reporter started 158 times against 32, and the memory-exception reporter started 18 times
  against 4.
- **Still wrong in the two login boots before the first with AI.** `airportd` had run 469 and
  486 times by the end, every one of its exits in `launchd`'s log window (128 and 130) had
  status 1, and it crossed its memory limit 273 and 566 times over the whole boot: in the first
  not before about 33 minutes of uptime, in the second from the start. In the window read from
  the login window on, the crash reporter, whose starts have tracked `airportd`'s crossings in
  that window in three boots, was started 32 and 158 times; what makes that difference is not
  settled (1 boot each). In the second, `spindump` was started 34 times and left 31 of the files
  it writes when it may be stuck; none of the reports it writes when it finishes was found (two
  reports named for `spindump` itself were found and not read), and its reads of threads'
  registers still failed (11,385 failure lines in its log; of the 8,112 in the part read, 3,551
  were for translated programs and 4,552 for programs that do not run on the translator).
  `searchpartyd`, now running, logged a retry it describes as 30 seconds hundreds of times a
  second (its log was read for that in the first boot), and late readings of its processor use
  were about 101% and 188% (below). The Dock was drawn about 42 and 27 minutes after the login,
  after the test had used the desktop, so the Finder window there was opened from the keyboard;
  the load while the guest was used was 45 to 88 and 27 to 40.
- **Swift timed waits on the continuous and suspending clocks can fire at once in translated
  programs; with a lab edit `searchpartyd` logged none of its runaway retries (10 boots).**
  Apple's arm64e Swift concurrency runtime converts a timer's deadline from nanoseconds to Apple
  silicon's clock ticks with a fixed factor (3/125, a 24 MHz tick) and never asks for the
  clock's rate, while on this route a translated program's clock is the x86 host's, taken to
  count nanoseconds (not measured in the guest). So a timed wait on Swift's continuous or
  suspending clock reaches the dispatch library with a deadline about 41.7 times too small; once
  the guest has been up for more than about a 41st of the wait (under a second for a 30-second
  wait), that deadline is already past and the wait fires at once. Waits on the wall clock take
  another path. That fits `searchpartyd`'s log without the edit: its lines for waits of 1, 2, 4,
  8, 16 and then 30 seconds came within 63 ms, and 16 of its internal services failed to start
  with a timeout error within 3.6 seconds (1 boot, an earlier one than the boot just before the
  edit). Of the `launchd` jobs whose program 27.0.1 ships for arm64 only, 23 import a timed
  Swift wait by name. Changing the conversion's two sites in Apple's file on disk to what
  Apple's own x86-64 build of the same function does ended `searchpartyd`'s runaway retries in
  the ten login boots read for it, and in the three in which the spacing of its device-read
  tries was read they backed off over real time (above). That edit has to be found again for
  each macOS build and covers this one conversion only. It stays for now. The other way, the
  translator presenting Apple silicon's clock rate to translated code, was weighed and is not
  planned: it would make wrong every clock value that passes between a translated program and an
  x86-64 one ([docs/gaps.md](gaps.md), B27).
- **On test base 2, Apple's 27 `amfid` and `sandboxd` stayed up.** In a login boot on an overlay
  of test base 2, with Apple's 27 `amfid` put back in place of macOS 26's and both daemons named
  for that boot's default translator build, the fork branch as far as AD, each ran as one
  process all boot with no crash report, and no kernel line of a code-directory check found
  `amfid`'s server gone; with macOS 26's `amfid` that base's login boots wrote 5 to 7 `amfid`
  crash reports each. Which build ran them was not read, and whether each answers every request
  correctly is not shown; the base itself still carries macOS 26's `amfid`. In the same boot the
  Dock came after about 43 minutes, the load while the guest was used was 52 to 73, and a Finder
  window and TextEdit with typed text opened as before. In a side test there, the Apple
  originals of three recompiled programs (`launchctl`, `cc_fips_test` and `dirs_cleaner`) were
  run under the translator, started by the kernel and by the translator directly, and gave the
  same results as the recompiled builds: the same output for `launchctl`, all 23 self-tests
  passed for `cc_fips_test` (its output differing only in the platform it names and its
  timings), and the same effect for `dirs_cleaner`.
- **Why airportd exits.** At start, Apple's `airportd` checks whether it is a `launchd`-managed
  job; if the check gives zero, further checks can lead it to exit with status 1 (read in its
  binary). In that boot its log showed its start 431 times and never what follows that check,
  and every exit `launchd` logged for it had status 1, which fits that branch. A test program
  run as a `launchd` job in the same boot read *managed* when run natively as x86_64, and *not
  managed* when translated, as arm64e and as arm64, with `launchd`'s service name in its
  environment both ways. In two later boots, the value `launchd` gave such test jobs was in each
  translated job's exec area while the jobs still read *not managed*, so it is lost after the
  exec, inferred to be in the translator's own start-up. With a translator change meant for it
  ([AI](translator-patches.md)), translated test jobs read *managed* in eight login boots, and
  `airportd` ran as one process all boot in those eight and in two more (above).
- **Booting without the borrowed APFS firmware driver.** One boot of test base 2 reached
  `launchd` with no APFS firmware driver loaded: `boot.efi`, its settings files and the kernel
  collection were read from a FAT partition of the boot loader's disk, and the root was then
  mounted by 27's own APFS kext, as in the control boot with the driver (1 boot each). It is not
  adopted as the layout; `boot.efi` is still macOS 26's.
- **What the Dock waits on.** A measuring boot on a display test overlay, the set-up of an
  earlier boot repeated with nothing placed differently in the image, but with the icon-services
  agent traced and some of the test's logging dropped, found the Dock's main thread waiting
  about 5.5 minutes, and on into its tile phase, on a reply owed to it by the user's
  icon-services agent (`iconservicesagent`): in all 8 readings of the Dock's ports over those 7
  minutes the agent held that reply, and from about a minute into them readings of the agent's
  own ports showed it waiting on no other service; once its work ended it held none. The agent
  used about 310 seconds of processor time, 68% of it on one thread; that this is its icon-image
  work, drawn with no graphics back end, is inferred. The Dock was first seen about 10.5 minutes
  after the login, the earliest in its line (why is not read). In the same boot `spindump`,
  which macOS 27 ships for arm64 only, was started again and again (13 processes in 26 minutes);
  each long run wrote, about 80 seconds in, the file `spindump` writes when it may be stuck, and
  it wrote no report in 25 minutes. It used 15.7% of the guest's processor time while the Dock
  waited and 35.5% after. Its 730 failures to read translated threads' registers are the
  translator's answer to every such request ([AG](translator-patches.md)).
- **The translator change for the load was booted.** The change that builds each program image's
  saved translation at most once, with one builder at a time for each store, and ends a fault by
  its signal ([AD](translator-patches.md)) is on the fork's public branch. In a login boot on an
  overlay of test base 2, paired with a control boot of the branch without it on the same host
  at the same time: one builder for each store, `airportd`'s memory-limit crossings 51 against
  139, the load while the guest was used 22 to 52 against 366 to 838, and the Dock after about
  38 minutes against about 52. That is still slower than the diagnostic boot below (load 5 to
  17, Dock within 15 minutes). Its fault reports showed why four daemons stopped at start
  (`wifip2pd`, `searchpartyd`, `identityservicesd`, `imagent`): libmalloc could not find
  `executable_boothash`, a value the kernel passes to a new process and the translator did not
  pass on (read in the translator's source; fixed by AE, above).
- **`sandboxd` and 27's `amfid` stay up.** On the display test overlays, `sandboxd` was named
  for a newer translator build, and Apple's 27 `amfid` was put back in place of macOS 26's,
  named for a build carrying patch S; neither needed new code. In 3 login boots there, each ran
  as one process all boot and wrote no crash report, where before they wrote 17, and 7 to 9, a
  boot; no kernel line of a code-directory check found `amfid`'s server gone. Which build ran
  `amfid` was not read directly, and whether either answers every request correctly is not shown
  ([docs/gaps.md](gaps.md), B17, now closed, and B11).
- **A translated program's arm64-only helper is started as itself.** With a translator change
  that hands such starts to the kernel ([AC](translator-patches.md)), a translated disk-image
  tool attached a RAM disk: the kernel started its arm64-only helper as itself, with its own
  signature and entitlement, and no daemon refused it; in the same boot the same tool on a
  build without AC was refused for the missing entitlement, as before (2 boots; B26, now
  closed). The child's identity was read only for that helper's family; in the
  second boot a parent with AC also handed another program's start to the kernel and the
  command worked (how that child then ran was not read). Programs on builds without AC still
  start their children under the translator's identity.
- **The translator from the fork's public branch was booted.** Built from the branch before
  AD ([UPSTREAMS.md](../UPSTREAMS.md)), it replaced the local builds for every program they had
  been named for but the disk-image control, and every row for the programs it ran held:
  the disk-image pair, WindowManager up, the five app-sandboxed agents, TextEdit, `sandboxd`
  and the disk-arbitration daemon one process each, and, of the six system calls the test
  tracks, none refused for any program but a test probe (1 boot). Not shown yet:
  which build ran `sandboxd` (inferred from its setting); the Dock, which does not run on the
  changed build, came late, after about 22 minutes and a click (inferred to vary from boot to
  boot, not ruled out); and two programs that do not run on the changed build crashed where
  the boot before had no such crash, one with an illegal instruction.
- **On test base 2, the load and the late Dock are read.** In its first two login boots the Dock
  was drawn only after 35 minutes, by about 50, while the guest's load stayed 5 to 10 times
  higher; frames read only up to 35 minutes had shown no Dock. The load is read: three network
  daemons exit and are restarted about every 10 seconds all boot (the guest has no Wi-Fi
  hardware); on that base's default translator build each run lasts seconds, at many of
  airportd's exits the translator starts background work to rebuild its saved translations (read
  in its source; that the extra processes seen are that work is inferred), and many runs crossed
  their memory limit and got a full crash snapshot (inferred to be the runs that loaded a saved
  translation). With the translator's saved-translation cache turned off for those three
  daemons, an existing translator setting used as a diagnostic, the load while the guest was
  used was 5 to 17 (before, 57 to 149), the Dock was drawn within 15 minutes, a Finder window
  opened from it and TextEdit took a typed word (1 boot). The fix meant is in the translator: a
  change that builds each program image's saved translation at most once for each translation
  format (a failed build is tried again later), with one builder at a time for each store
  ([AD](translator-patches.md)); its boots are above. Naming two other daemons for a newer
  build, the boot before (1 boot), removed one daemon's refused memory call, while the other
  still aborted (19 crash reports), the load stayed high and the Dock was still late.
- **A daemon there aborts for want of a model identity.** The log of `apsd`, read for the first
  time, shows each of its 20 runs ending on an uncaught exception: the model identity it asks
  macOS for comes back empty, and it puts that in a dictionary unchecked (inferred). Its abort
  text was read on one translator build, and its crash reports had the same shape on another, so
  this is inferred not to be the translator. Read in Apple's binaries and the guest's firmware
  settings (not yet in a running guest): the guest's firmware creates the entry macOS 27 reads
  this answer from, but puts no values in it; About This Mac's Unknown model and chip are
  inferred to share the cause. Which identity the guest should present is pending the owner.

</details>

Blocked now:

- **Apple's push daemon keeps ending, and other programs wait for it**: Messages, Maps and News
  open no window, and a second login can stop before the desktop, both inferred to come from it
  ([docs/gaps.md](gaps.md), B29). The daemon needs a model name, and which one the guest should
  have is pending the owner.
- **Speed and faults of the drawing** after a login: what is slow, what is drawn wrong and what is
  known of the causes is in [docs/gaps.md](gaps.md), B22.
- **A first login by hand has not been shown.** The account on test base 4 was made by the test,
  and in the two boots that ran Setup Assistant no pane of it appeared ([docs/gaps.md](gaps.md),
  B22).

Still open:

- **The translator's shared-cache data fills the disk.** The same files were copied into every
  store directory the translator made, one per home directory or sandbox container that used it:
  16 stores held about 9 GiB of cache files in one boot, mostly duplicated slid data, and the
  disk ran out. With the fix (one root-owned store) named for about 120 to 130 programs of the
  login session, the lowest free space in the latest three login boots on the display test
  overlays was between 5.04 and 5.52 GiB, with three per-home stores left in each. In the first
  three login boots on test base 2, which uses the fix for nearly every translated program, it
  was 6.24, 5.23 and 6.36 GiB with one per-home store left in each, but the translator's other
  cached files were still kept per home. In the three login boots on test base 3 read in full first it was 7.36, 7.43 and 7.47 GiB. Disk use through a login with every program
  on the fix is not shown yet (B23).
- **Which model identity the guest presents**: pending the owner (above).

What does not work yet, plainly: nothing beyond the small task above has been shown to work in
daily use; a picture opened from Finder stays white; Messages, Maps and News open no window;
drawing is slow and faulty, with no GPU acceleration; for most programs seen running, whether
they do their job has not been tested; pieces of macOS 26 are still in the boot; and every way
programs run here leans on Apple's x86-64 libraries, which a release after macOS 27 may drop.
The full list is [What is not shown yet](#what-is-not-shown-yet), below.

The projects this work builds on, their measured activity, and this project's open items
with them: [UPSTREAMS.md](../UPSTREAMS.md).

<!-- generated:chart-status-overview:start -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="charts/status-overview-dark.svg">
  <img alt="Bar chart: for each progress table, the share of its rows that are done, in progress, not started or superseded. The same counts are in the status table of docs/progress.md." src="charts/status-overview-light.svg" width="880">
</picture>
<!-- generated:chart-status-overview:end -->

## Status at a glance

<!-- generated:progress-status:start -->
Guest: **macOS 27.0.1 (build 26A434)**. Host: an ordinary x86_64 PC running Linux, QEMU and KVM.

| What | Rows | done | in progress | not started | Other | Detail |
|---|---|---|---|---|---|---|
| Milestones | 27 | 21 | 3 | 3 | &mdash; | [docs/milestones.md](milestones.md) |
| Feature matrix: Host, firmware and boot loader | 5 | 3 | 2 | 0 | &mdash; | [docs/components.md](components.md#host) |
| Feature matrix: Kernel | 5 | 4 | 1 | 0 | &mdash; | [docs/components.md](components.md#kernel) |
| Feature matrix: Kernel extensions | 5 | 1 | 4 | 0 | &mdash; | [docs/components.md](components.md#kexts) |
| Feature matrix: Boot-path userland | 9 | 4 | 5 | 0 | &mdash; | [docs/components.md](components.md#userland) |
| Feature matrix: Network and remote access | 3 | 2 | 1 | 0 | &mdash; | [docs/components.md](components.md#network) |
| Feature matrix: Graphics and desktop | 5 | 0 | 4 | 1 | &mdash; | [docs/components.md](components.md#graphics) |
| Feature matrix: Translation tooling | 7 | 5 | 2 | 0 | &mdash; | [docs/components.md](components.md#tools) |
| Boot-path programs | 35 | 12 | 23 | 0 | &mdash; | [docs/boot-programs.md](boot-programs.md) |
| Translator patches | 41 | 23 | 16 | 0 | 2 superseded | [docs/translator-patches.md](translator-patches.md) |
| Self-built kernel versions | 5 | 5 | 0 | 0 | &mdash; | [docs/translator-patches.md](translator-patches.md#self-built-kernel-versions) |
| On-disk edits to Apple files | 9 | 8 | 1 | 0 | &mdash; | [docs/translator-patches.md](translator-patches.md#on-disk-edits-to-apple-files) |
| Open walls | 29 | 12 | 13 | 4 | &mdash; | [docs/gaps.md](gaps.md) |

<sub>Generated from `data/status.json`, `data/milestones.json`, `data/components.json`, `data/boot-programs.json`, `data/translator.json`, `data/gaps.json` by `scripts/render.py`. Data and generated tables: [CC0-1.0](../LICENSE-CC0) (public domain).</sub>
<!-- generated:progress-status:end -->

Inventories, which are lists rather than progress trackers:

<!-- generated:progress-inventories:start -->
| Inventory | Rows | Breakdown | Measured | Detail |
|---|---|---|---|---|
| Kernel-collection entries | 196 | 185 apple-27-x86_64, 9 borrowed-tahoe-x86_64, 1 apple-27-lifted, 1 self-built-kernel | 2026-11-08 | [docs/kexts.md](kexts.md) |
| launchd job labels, by origin | 421 | 299 apple-27-x86_64, 110 apple-27-arm64e-translated, 7 apple-27-lifted, 3 borrowed-tahoe-x86_64, 2 apple-27-flags-changed | 2026-11-08 | [docs/launchd-labels.md](launchd-labels.md) |
| launchd job labels, by what happened in one boot | 421 | 103 ran, 15 ran but exited nonzero, 303 not started | 2026-11-08 | [docs/launchd-labels.md](launchd-labels.md) |
| Accepted-risk records (a selection from a register of 130), by who decided | 79 | 6 accepted by the owner, 1 bug-for-bug compatible with Apple, 24 unfinished work, 11 project default, 16 pending the owner, 12 fixed, 9 retired | &mdash; | [docs/gaps.md](gaps.md#accepted-risk-records) |

<sub>Generated from `data/kexts.json`, `data/launchd-labels.json`, `data/gaps.json` by `scripts/render.py`. Data and generated tables: [CC0-1.0](../LICENSE-CC0) (public domain).</sub>
<!-- generated:progress-inventories:end -->

<!-- generated:chart-how-pieces-run:start -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="charts/how-pieces-run-dark.svg">
  <img alt="Segmented bars: the boot-path program rows, the listed launchd job labels and the kernel-collection entries, split by where their code comes from (Apple&#x27;s x86_64 code, lifted, translated, macOS 26, other, not running yet). The same counts, and when the two inventories were measured, are in the tables of docs/progress.md." src="charts/how-pieces-run-light.svg" width="880">
</picture>
<!-- generated:chart-how-pieces-run:end -->

## What has been measured

The claims the rest of the repository rests on. Each says how it is known and how many
times.

<!-- generated:progress-headline:start -->
- A root built only from macOS 27.0.1's own system volume, with a real Data volume, boots under QEMU and KVM and reaches launchd's daemon phase. *(measured, n = many boots)*
- On that root, macOS 27's own launchd (pid 1) and xpcproxy run as x86_64 programs recompiled from Apple's arm64e builds by the project's lifter. *(measured, n = 3 boots for launchd and 2 for xpcproxy, one configuration each)*
- macOS 27's own arm64e Sandbox kext, its 958 reachable functions (of 967) recompiled to x86_64, loads and enforces: file read, write and exec denies, a network deny and default-deny give the same results as native 27.0.1. *(measured, n = 2 boots on Apple's kernel image; on the self-built kernel, 2 boots agreeing on every probe row plus 1 on a later version)*
- Root logins over ssh return sw_vers 27.0.1 on x86_64. *(measured, n = 3 of 3 logins in 8 of 9 boots of the furthest configuration with a 180 s login timeout, 1 of 3 in one; 0 with a 60 s timeout, explained in docs/components.md)*
- The first stage is reached by the project's own definition (docs/roadmap.md): from a cold boot of a prepared disk image (test base 3), with no file placed on it for the boot, a typed login reached a desktop with the menu bar, the Dock and a Finder window, drawn without a GPU, and TextEdit was used for a small task. A note was typed, saved and closed, and after TextEdit had been quit and started again it was opened from its file and read back. An automated test did the typing and clicking; a test script running as root made the user account and opened a log file the menu bar's program needs; Setup Assistant was skipped; a double click on the saved file in Finder found no program to open it, which is mended since; drawing is slow and has visible faults. The kernel is the project's own build from Apple's source, some parts come from macOS 26, and many programs run translated or recompiled. *(measured, n = 2 boots for the whole task; over all login boots counted: window and authorized login 69; session 67; Dock drawn 60 of 62; a Finder window 52; TextEdit with typed text 44; a document opened by a double click 3; the other counts are in the step table on docs/progress.md)*
- The kernel the furthest configuration uses is built by the project from Apple's published xnu source (macOS 26.5's), plus the interfaces 27 needs, re-derived from 27's own x86_64 machine code. It is not Apple's kernel and reports version 25.5.0. *(measured, n = build reproduced for each version)*

<sub>Generated from `data/status.json` by `scripts/render.py`. Data and generated tables: [CC0-1.0](../LICENSE-CC0) (public domain).</sub>
<!-- generated:progress-headline:end -->

## What is not shown yet

This list is the point of the page. It is kept at least as current as the one above,
because a progress record that lists only the wins is not a record of anything.

<!-- generated:progress-not-shown:start -->
- Everyday use. What was done after a login is one app and one two-line note, by an automated test, over about 6 minutes in each of two boots. Not tried or not shown: a person using it, a restart with the note still there, hours of running, logging out, copying files, changing a setting in System Settings, printing, and most of Apple's apps. What is known not to work: Preview shows a white window for a picture (docs/gaps.md, B22); Messages and Maps end soon after their start, and with a lab signature that keeps them open they and News draw no window (docs/gaps.md, G-73 and B29); Books stopped 59 seconds after its start when it was given that long (1 boot), and Weather within a minute (1 boot); iPhone Mirroring refuses this kind of Mac by Apple's own rule; a second login can stop before the desktop (1 of 6; docs/gaps.md, B29); search inside apps probably finds nothing (docs/gaps.md, G-77). Drawing is slow and has visible faults (docs/gaps.md, B22). The user account on the default test base was made by a test script. A first login through Setup Assistant is not shown: a marker file skips it, and in the 2 boots in which it ran, no pane of it appeared. The recovery window and the installer are drawn only on a hybrid image (macOS 26's recovery volume with 27's files placed over it).
- The kernel is self-built from Apple's macOS 26.5 source, not Apple's 27.0.1 kernel. Apple's own 27.0.1 x86_64 kernel also boots, but only with load-time patches. In one test the self-built kernel allowed a call that Apple's arm64 kernel refused on an Apple silicon Mac running macOS 27.0.1, under different security settings, and that Apple's published source allows only with a kernel-debugger setting the guest leaves off (docs/components.md, the kernel row).
- No GPU acceleration: there is no Metal device.
- Pieces of macOS 26 (Tahoe) are still in the boot: the x86 boot loader (boot.efi, which 27.0.1 does not ship), nine kexts, the tool that builds the kernel collection, and the APFS driver the boot loader uses (one boot went without that driver, with boot.efi and the kernel collection read from a FAT partition of the boot loader's disk; 1 boot, not adopted); some boot set-ups also add macOS 26's vmxnet3 network driver. Test bases 3 and 4 carry Apple's 27 amfid, logd and logd_helper where the bases before them had macOS 26's; test base 4 has macOS 26's copy of the mouse pointer pictures. An open-source replacement for the nine kexts passed 48 of 50 checks in its latest boot, so its trial is not passed yet (docs/components.md, the platform kexts row).
- The ssh logins are to a debug sshd the test payload starts, not to launchd's own sshd job, and that sshd is 27's arm64e program under translation.
- macOS 27's own amfid runs under translation and stays up (4 boots of the furthest configuration, and, with no crash report, 4 login boots on the display test overlays, 13 on overlays of test base 2 and 6 on test base 3). In one boot it refused an ad hoc signed program carrying a restricted entitlement, as Apple's does; whether it answers every signature check correctly has not been tested, and an edited-signature test did not discriminate. Test base 2 itself carries macOS 26's x86_64 build, the one that crashed on the overlays after calling a method macOS 27's code-signing framework has renamed; its login boots with that build wrote 6, 6, 7, 5 and 7 amfid crash reports (those of the first name that build) (docs/gaps.md, B11).
- sandboxd is shown staying up when launchd starts it on the display test overlays used for login boots: one process all boot, no crash report (4 login boots), named for a newer translator build. Before, on an older build without patch U, it was stopped at once there when its own sandbox profile refused run-time code (17 crash reports in each of 2 boots read). On overlays of test base 2, named for each boot's default translator build, it also ran as one process all boot with no crash report (12 boots), and so it did on test base 3 (6 boots); in one more, on a local translator build since repaired, it exited at every start (docs/gaps.md, B17). Whether all its answers are right has not been read, and which build ran it on test base 2 was not read (docs/gaps.md, B17).
- The 240-second registry stall early in boot is explained (docs/gaps.md, B18), and the project's test bases carry one of its two fixes; most rows of this record predate them. Keyboard input reaches the login window, and after the login it reached TextEdit (44 boots). On a very busy host typed text can miss the login window until it is clicked (2 boots; docs/gaps.md, B21). After a login, clicks have opened the Apple menu (3 boots), a Finder window from the Dock (7 boots), a folder in Finder (at least 8 boots), About This Mac and Control Center (2 boots); an earlier click, on a display test overlay, changed nothing on screen.
- The translator copies the same slid shared-cache data into a store per home directory or sandbox container that uses it: in one boot 16 stores held about 9 GiB of cache files, mostly duplicated slid data, and the root's 51.5 GB container ran out of space. A fix keeps one root-owned shared copy (patch R2). In the login boots on the display test overlays, with it named for about 120 to 130 programs of the login session, the lowest free space in five of them was between 4.55 and 5.84 GiB, and in the measuring boot 5.52 GiB, with three per-home stores left in each. On test base 2, which uses it for nearly every translated program, no per-home copies were found in its 2 test boots, which take no login; in its first three login boots the lowest free space was 6.24, 5.23 and 6.36 GiB and one per-home store of slid data remained in each (its writer not read), while the translator's other cached files were still kept per home. So disk use through a login with every program on the fix is still not shown (docs/gaps.md, B23).
- Every way programs run here needs Apple's x86_64 libraries, which macOS 27 ships for Rosetta: Apple's own x86_64 programs, the recompiled ones, and the translator itself. Apple has said general-purpose Rosetta stays through macOS 27 and only a subset after it. What that means for the plan: docs/roadmap.md.
- For most programs only 'running' was measured, not that they do their job. On Swift's continuous and suspending clocks, a translated program's timed wait can fire at once, depending on the requested delay and the guest's uptime, because Apple's arm64e Swift runtime assumes Apple silicon's clock rate; with a lab edit to that file on disk one daemon, searchpartyd, logged none of its runaway retries in the ten login boots read for it, and in the three in which the spacing of its device-read tries was read they backed off over real time. The edit stays for now, as unfinished work (docs/gaps.md, B27).
- Some translated results can still be wrong without any error. One such fault was found and is mended in local builds only: the 16-byte form of the RBIT instruction, and seven smaller ones with it (docs/translator-patches.md, AM). The default test base and the project's public translator branch still have them. The comparison that found the seven does not cover rounding modes, the flags of floating-point exceptions, or more than two threads.
- Most of what the recompiling tools can now turn into x86_64 programs has never run in a boot. Of 108 programs of a login that Apple ships for arm64 only, 106 pass every step of the tools before Apple's linker (docs/components.md, the Lifter row), and 92 of 111 programs and libraries were built, loaded on a Mac and tested function by function outside a boot; about 30 recompiled programs have run in login boots, listed in docs/boot-programs.md.
- Many results are one boot per configuration, often on a heavily loaded lab host. Behaviour past a 1-minute load average of about 100 has not been tested systematically; the first-run timings in docs/gaps.md (B15) were taken at a load of 130 to 198.
- Lifted programs that must be platform binaries are signed with a lab key that Apple's developer trusted-key mechanism is told to trust. That is a lab arrangement, not something a user install could rely on.

<sub>Generated from `data/status.json` by `scripts/render.py`. Data and generated tables: [CC0-1.0](../LICENSE-CC0) (public domain).</sub>
<!-- generated:progress-not-shown:end -->

## Detail

<!-- generated:progress-details:start -->
<details open>
<summary><strong>Milestones</strong> &mdash; 21 done, 3 in progress, 3 not started</summary>

|  | Milestone | State | First met |
|---|---|---|---|
| M0 | Harness control: macOS 26 x86 recovery boots under QEMU, KVM and OpenCore | done | 2026-10-26 |
| M1a | Build a kernel collection around 27.0.1's x86_64 kernel | done | 2026-10-26 |
| M1 | Boot 27.0.1's x86_64 kernel | done | 2026-10-26 |
| M1b | Map the commpage into user processes | done | 2026-10-26 |
| M2 | 27's x86_64 frameworks under macOS 26's boot daemons | done | 2026-10-26 |
| M3 | 27's own userland: 27's x86_64 dyld, shared cache and programs | done | 2026-10-27 |
| G1 | A window on screen (hybrid image) | done | 2026-10-26 |
| R1 | A root built only from 27.0.1's own system volume | done | 2026-11-04 |
| R2 | 27's own Sandbox kext, recompiled to x86_64, enforcing | done | 2026-11-04 |
| R3 | A kernel built from Apple's published source boots 27.0.1 | done | 2026-11-04 |
| R4 | 27's own launchd as pid 1 and xpcproxy, recompiled | done | 2026-11-08 |
| R5 | 27's own amfid, logd, logd_helper and sandboxd in place of macOS 26's | in progress | &mdash; |
| R6 | Fold the furthest configuration into one disk image | not started | &mdash; |
| R7 | launchd's own sshd reachable from the host | not started | &mdash; |
| R8 | No macOS 26 piece left in the boot | in progress | &mdash; |
| M4 | A desktop on 27's own programs | in progress | &mdash; |
| M5 | Graphics acceleration | not started | &mdash; |
| L1 | 27's login window on the 27-only root | done | 2026-11-23 |
| L2 | A typed login authorized | done | 2026-11-24 |
| L3 | The user session starts | done | 2026-11-24 |
| L4 | The first-login User Account Updater completes | done | 2026-11-24 |
| L5 | The Dock, Finder, SystemUIServer and Control Center start after the first login | done | 2026-11-24 |
| L6 | A menu bar and a wallpaper drawn after the login | done | 2026-11-25 |
| L7 | A click reaches a control | done | 2026-11-25 |
| L8 | A Finder window drawn after the login | done | 2026-11-25 |
| L9 | An app opens a window and takes typed text | done | 2026-11-25 |
| S1 | Stage 1, by the project's definition and in an automated test: a login, the desktop, and an app used (with limits: docs/milestones.md) | done | 2026-12-25 |

Pass conditions, evidence and notes: [docs/milestones.md](milestones.md).

</details>

<details open>
<summary><strong>Feature matrix, by area</strong> &mdash; 19 done, 19 in progress, 1 not started</summary>

| Area | Rows | done | in progress | not started |
|---|---|---|---|---|
| Host, firmware and boot loader | 5 | 3 | 2 | 0 |
| Kernel | 5 | 4 | 1 | 0 |
| Kernel extensions | 5 | 1 | 4 | 0 |
| Boot-path userland | 9 | 4 | 5 | 0 |
| Network and remote access | 3 | 2 | 1 | 0 |
| Graphics and desktop | 5 | 0 | 4 | 1 |
| Translation tooling | 7 | 5 | 2 | 0 |

Every row, with what runs there today: [docs/components.md](components.md).

</details>

<details open>
<summary><strong>Boot-path programs</strong> &mdash; 12 done, 23 in progress, 0 not started</summary>

| How it runs | Rows |
|---|---|
| Apple x86_64 | 5 |
| lifted | 17 |
| translated | 12 |
| stand-in | 1 |

Every program, with its note: [docs/boot-programs.md](boot-programs.md).

</details>

<details open>
<summary><strong>Translator patches</strong> &mdash; 23 done, 16 in progress, 0 not started, 2 superseded</summary>

The translator changes the project runs, up to AL, are kept on one public branch of its fork (queue/boot-tested-2026-11-24 on willmcginnis/maclator; UPSTREAMS.md). AM and AN are local. So that branch still has the wrong result that AM mends: the 16-byte form of the RBIT instruction leaves its upper half zero, with no error. Each change that fits upstream is still offered there as a small, clean change framed around that project's own goals; patch J still needs splitting first. The upstream cut of patch G was merged (de04499f, pull request #12). Patch K (pull request #16), four more changes (#17, #18, #19 and #22) and two questions as issues (#20 and #21) were posted, and a commit was added to #22 (the runtime's own sysctl names stay usable in a forked child); all were open, with no reply from anyone else, at the latest read. The dates are in UPSTREAMS.md. The rest have not been posted. Beside the patches in the table it carries five changes from the reviews of AC and some smaller fixes to the translation cache, the event imitation and their tests. A translator built from the branch before AD was booted on a display test overlay, in place of the local builds for every program they had been named for but the disk-image control, and every row for the programs it ran held (1 boot), while the Dock, which does not run on it, came late and two programs not on it newly crashed; the branch as far as AD was booted on overlays of test base 2 (2 login boots); local builds carrying R2, Z, AA and AB had been booted before. Builds with AE, with AE to AH and with AE to AI were booted in login boots on overlays of test base 2: one each for the first two, four for the third. A build with AJ was booted in 5 login boots there, two of them short ones; AK once as first built, and in 28 login boots with its fix; and AL, the code at the branch's tip, in 4. Test base 4 carries AL. The build with AM and AN was booted once and is the one new boots start with.

Every patch, what it fixes and how it was tested: [docs/translator-patches.md](translator-patches.md).

</details>

<details open>
<summary><strong>Open walls</strong> &mdash; 12 done, 13 in progress, 4 not started</summary>

|  | Wall | State |
|---|---|---|
| B1 | Identity of a program under translation | done |
| B2 | No Data volume beside 27's system volume | done |
| B3 | Mounting the Preboot volume needs an arm64e-only program | in progress |
| B4 | No x86_64 Sandbox kext for 27 | done |
| B5 | fork safety under translation | in progress |
| B6 | pid 1 from 27's own launchd | in progress |
| B7 | Display-state mismatch and the backdrop abort (hybrid image) | done |
| B8 | No GPU | not started |
| B9 | Building the kernel collection with 27's own tools | in progress |
| B10 | 27's own logd | in progress |
| B11 | 27's own amfid | in progress |
| B12 | Daemons that run but do not yet serve | in progress |
| B13 | DEVELOPMENT build of the self-built kernel | not started |
| B14 | A circular wait at exec that could freeze the boot | done |
| B15 | The first translated run of a boot is slow | not started |
| B16 | File flags lost on the Data volume | done |
| B17 | 27's sandboxd did not stay up under launchd | done |
| B18 | The 240-second registry stall and the HID driver extension | in progress |
| B19 | A launchd-managed sshd on the furthest configuration | not started |
| B20 | Stopping a service panicked the guest | done |
| B21 | No login window on the display test overlays | done |
| B22 | Drawing after a login is slow and has visible faults | in progress |
| B23 | The translator's shared-cache data fills the disk | in progress |
| B24 | The session's app-sandboxed agents stop before their main function | in progress |
| B25 | WindowManager kept crashing after the login | done |
| B26 | An arm64-only program started by a translated program carries the translator's identity | done |
| B27 | Swift timed waits can fire at once in translated programs | in progress |
| B28 | Opening a document from Finder finds no program for it | done |
| B29 | Apple's push daemon keeps ending, and other programs wait for it | in progress |

Notes, and the accepted-risk records beside them: [docs/gaps.md](gaps.md).

</details>

<sub>Generated from `data/milestones.json`, `data/components.json`, `data/boot-programs.json`, `data/translator.json`, `data/gaps.json` by `scripts/render.py`. Data and generated tables: [CC0-1.0](../LICENSE-CC0) (public domain).</sub>
<!-- generated:progress-details:end -->
