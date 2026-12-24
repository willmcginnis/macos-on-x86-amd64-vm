# Progress

[&larr; back to the README](../README.md)

The current figures of this record. This page, the other pages under `docs/` and the
charts take each routine update; the README changes only at a major milestone
([docs/maintaining.md](maintaining.md)). How to read the state and evidence words:
[docs/reading-guide.md](reading-guide.md).

<!-- generated:chart-milestones:start -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="charts/milestones-dark.svg">
  <img alt="Milestone chart: tiles show each of the 26 milestones in the order set, by its state now (20 met); a step line counts milestones by the date each was first met (20 so far). Every milestone is also in the table of docs/milestones.md." src="charts/milestones-light.svg" width="880">
</picture>
<!-- generated:chart-milestones:end -->

## Where it stands

The work runs in two stages ([docs/roadmap.md](roadmap.md)):
first something that works, built on whatever works today, including x86 code of Apple's
that the project means to stop depending on later; then the longer tail of replacing it.
The first stage's steps so far, all on test overlays of the 27-only root:

| Step | First reached | Boots |
|---|---|---|
| macOS 27's login window on screen | 2026-11-23 | Drawn in 2 of 2 boots of one set-up and 1 of 2 of another when nothing kept the display awake; whether it appears looks like a race with the guest's display going to sleep (inferred from one boot's timing, in which SecurityAgent logged that it was showing its window one second before the screens slept). Drawn in each of the 40 later scored boots in which a login was typed |
| A name and password typed at that window are authorized | 2026-11-24 | 40; in the first two, no session followed |
| The user session starts | 2026-11-24 | 38, all with a translator fix for mapping short shared-memory objects ([Q2](translator-patches.md)); in 18 of them its presence is inferred from the build's history |
| The first-login User Account Updater completes | 2026-11-24 | 29, all after `xpcproxy` was relinked so that `accountsd` could start; not read in six more |
| The Dock, Finder, SystemUIServer and Control Center start and are running at the last reading | 2026-11-24 | 28, each with a per-user marker, placed by the test, that skips the first-login Setup Assistant; in one, the Dock's first process was replaced by a second |
| The Dock is drawn | 2026-11-24 | 32 of 33 boots. At a first login, first seen between about 10 and 55 minutes after it in 26, after about 85 (inferred from the colours of a frame) and 94 in two on a busy host, and after about 4 with most of its icons empty in one (below) |
| A second login on the same disk brings the Dock and the open windows back | 2026-12-23 | 3: the Dock within about 1 to 2 minutes of the password, and TextEdit and a Finder window left open before |
| A menu bar and a wallpaper are drawn | 2026-11-25 | 19; in six more, a menu bar on a plain white desktop, with no wallpaper in any frame read |
| A click opens the Apple menu | 2026-11-25 | 3 |
| WindowManager stays up after the login | 2026-11-25 | 24, all with a translator fix ([AB](translator-patches.md)); in the last 16 its presence is inferred from the build WindowManager ran on |
| A Finder window opens | 2026-11-25 | 25: from the Dock in 7, from the keyboard in 18 |
| An app, TextEdit, opens a window and takes typed text | 2026-11-25 | 23 |
| About This Mac and Control Center open | 2026-11-25 | 2, partly drawn; About This Mac shows the model and chip as Unknown |
| `sandboxd` and 27's own `amfid` stay up through a login boot | 2026-11-25 | 16: 4 on the display test overlays, 12 on overlays of the current default test base; not in one more, on a local translator build since repaired |
| 27's own `logd` and `logd_helper`, recompiled, run through a login boot | 2026-12-23 | 1 |
| A translated program's arm64-only helper is started as itself | 2026-11-26 | 2, with a translator change ([AC](translator-patches.md)) |

The counts include the login boots described below. Five of them were short boots, made to
time the login, which took few readings: they count only in the rows that were read for them
(the first three, the Dock, a second login and a Finder window). The host was busy with other
work in most of the newest boots, so their times are not benchmarks.

The newest results (each boot here is n = 1; where two boots share a set-up, it says so):

- **A second login is quick: the Dock came within about 1 to 2 minutes of the password (3
  boots).** Two disks that had been through a first login were started again and logged in to
  again, one of them once and the other twice. Each time the login window came up by itself, the
  typed login was accepted, and TextEdit and a Finder window that had been open came back. Three
  things did not work: no menu bar was seen, a new Finder window asked for from the keyboard did
  not appear (why is not read for either), and unsaved text in TextEdit was lost. In the one
  matched pair, with the same translator build and a busy host both times, the Dock took about 21
  minutes at the first login and about 1.5 at the second (1 boot each). At the second the Dock no
  longer waits for its icons: the first login left them on the disk (inferred). The user's icon
  agent, the program that draws the icons, had used 4 seconds of processor time when the Dock
  appeared, against 730 at the first login; it then worked on behind the finished Dock.
- **27's own logging daemons, recompiled, ran a whole login session.** `logd` and `logd_helper`
  took the place of macOS 26's in one login boot of about two hours (1 boot). Each ran as one
  process that never exited and wrote no crash report, and all 4 test messages sent were read
  back. They were the last two macOS 26 programs in the login boots; macOS 26's boot loader, nine
  of its kernel extensions and a boot-loader driver are still there. The pair is not the login
  boots' default yet: that waits for the same result in a second boot.
- **The translator build that broke `sandboxd` is repaired.** The build that keeps two forms of
  a saved translation apart ([AK](translator-patches.md)) had made `sandboxd` exit at every
  start. With its fix, `sandboxd` ran as one process all boot in both login boots read for it (2
  boots), three short boots with it reached the desktop, and the login boots now use it. In the
  first of these boots, on a very busy host, nothing typed reached the login window until it was
  clicked: the menu bar's program had the keyboard ([docs/gaps.md](gaps.md), B21). The Dock came
  after about 94 minutes in one and about 85 in the other (the second inferred from the colours
  of a frame), with the host busy in both. The host's load alone may not explain it: another
  first login on a busy host took about 21. In the two long boots, the test opened the
  Applications folder before the Dock was drawn, which may have added to the wait by giving the
  icon agent more to draw.
- **A recompiled icon agent brought the Dock after about 4 minutes, but with empty icons.** At a
  first login the Dock waits for the user's icon agent, so a recompiled build of it took the
  translated one's place in one short boot, on a busy host (1 boot). 17 of the Dock's 21 places
  stayed empty boxes to the end. The cause is found: the agent asks one of Apple's x86-64
  functions whether it runs as root; the answer *no* came back with unrelated bits set beside
  it, and the recompiled code read that as *yes*. So the user's agent refused every program that
  asked it for icons. The link tools are fixed ([docs/gaps.md](gaps.md), G-17); the repaired
  agent has not been booted.
- **The recompiling tools now get through 98 of the 108 arm64-only programs of a login.** These
  are the programs of one login boot that Apple ships for arm64 only; nearly all of them ran
  translated there. **Passing is not working:** the tools turn a program into C and compile it,
  and most of the 98 have not yet been through Apple's linker, which makes the program that can
  be tried. Of the 108, only four have been tried recompiled in a boot: `logd_helper` and
  `diskarbitrationd`, which ran, the icon agent above, and an earlier build of `loginwindow`,
  which exits at once ([docs/boot-programs.md](boot-programs.md)). The 98 are two runs put
  together: 96 passed at one version of the tools, and AssetCache and `identityservicesd`, whose
  C had come out too large to compile, after a small fix. Finder and the menu bar's program are
  among the ten that are refused. As a check on the code, a test against an emulator running
  Apple's originals was run on 4,059 functions, all of `loginwindow`'s and random samples from
  the Dock, WindowManager and Control Center: 3,774 gave the same result, none a different one,
  and 285 gave no reading ([docs/components.md](components.md#tools)).
- **Errors and whole libraries, shown on a Mac and not in a boot.** An error (a C++ or
  Objective-C exception) used to end a recompiled program; now it passes through recompiled code
  and is caught there as in Apple's, in 34 of 34 tests on an Apple silicon Mac under Rosetta 2.
  Five libraries that some of the programs need were recompiled whole, and all five build and
  load on such a Mac. Apple also ships x86-64 copies of two of them, outside its library cache,
  so the tools now use Apple's copies there.
- **The wallpaper and the menu bar.** In the boots with the lab edit to Apple's Swift runtime
  file (B27) the desktop ends up plain white. In the first the picture was there until the Dock
  was drawn, in six later ones read in full it was seen in no frame, and in one of the five
  short boots a single frame shows it just before the desktop turned white. In the two latest
  boots without the edit it stayed in every desktop frame read. Whether the edit causes it has
  not been tested. In the five short boots no menu bar was seen in any frame read; why is not
  read.
- **Two more Apple programs were opened.** Calculator, opened by command at the end of three
  boots, drew its window. iPhone Mirroring, opened the same way, stopped within about 20 seconds
  of its start (3 boots); why is not read.
- **Built and not booted yet:** the repaired icon agent; and the platform extension of the
  MIT-licensed project [Anathema](https://github.com/summythq/anathema), adapted and linked
  against this project's kernel, meant to replace the nine extensions borrowed from macOS 26.

<details>
<summary><strong>Earlier results</strong></summary>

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
  the old translation in use (G-65 in [docs/gaps.md](gaps.md)). It is on the third public branch
  of the project's fork, and was booted alone in the set-up of the first login boot with AE to
  AI (1 boot), and every functional row held. No program was seen to replace its own code, so
  the boot shows that nothing broke, not that the change does its work; the translator's own
  tests cover that. Two other readings were outside the ranges expected, and neither was traced
  to the change: the load while the guest was used (14 to 31), and three crash reports of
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
  any 10 seconds. The edit is still a lab interim, and which fix stays is undecided.
- **With the translator's mapping of saved translations switched on, translated programs
  mapped them from their files.** The change in the combined build that maps a program image's
  saved translation from its file instead of copying it ([AF](translator-patches.md)), built in
  but off until then, was switched on in one login boot, in the set-up of the first login boot
  with the combined build (the boot before the Swift edit), with no other change: in the
  translator's default settings and for 112 of the 128 programs given their own (not `amfid`
  and `sandboxd`, nor 14 named for another build). Saved translations, which carry no code
  signature, were mapped as executable file memory into translated processes on this kernel
  with no code-signing refusal or kill, no sandbox denial naming them and no invalid page. At
  three readings 25, 27 and 25 processes, `launchd` daemons the kernel started among them, had
  one mapped, where that earlier boot, with it off, had none. A small program the translator
  started both ways in the mapping boot had a memory footprint of 33 MB with the mapping and
  167 MB with the copy. The lab user's own programs had none mapped at those readings
  (inferred: their translations were built after they started), and neither had `airportd`
  (why is not read); memory use over the whole boot was not compared, and whether the mapping
  lowers memory-limit crossings is not shown (that earlier boot already had none for
  `airportd`). Every functional row of that earlier boot held. A menu bar, the Dock and a
  Finder window were on screen together while the test used the desktop, and TextEdit took
  its typed word with the Dock drawn: on overlays of the default test base, the first boot to
  do so without the diagnostic setting described below. The Dock, one process, came about 21
  minutes after the login. Another guest shared the host through the login, the use of the
  desktop and the Dock's drawing (about the first half of the boot), so load and timings are
  not compared. Whether the mapping is switched on by default is not decided.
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
  Swift wait, logged more than 17 in any 10 seconds. The edit is a lab interim: whether it
  stays, or the translator instead presents Apple silicon's clock rate to translated code, is
  undecided.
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
  held in 12 login boots on overlays of the current default test base, one with that change
  alone and eleven with later builds (above and below); in all twelve Apple's 27 `amfid` ran as
  one process all boot with no crash report, and in all but one (AK as first built) so did
  `sandboxd`. A program the translator starts or re-launches itself still gets neither value: a
  test program started that way under one of the daemons' names still stopped.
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
  programs; with a lab edit `searchpartyd` logged none of its runaway retries (7 boots).**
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
  seven login boots, and in the three in which the spacing of its device-read tries was read they
  backed off over real time (above). That edit has to be found again for each macOS build and
  covers this one conversion only; the other fix, the translator presenting Apple silicon's
  clock rate to translated code, would match Apple without editing its files and is being
  designed, not built. Which stays is undecided, pending the owner ([docs/gaps.md](gaps.md),
  B27).
- **The translator changes are public.** AE to AH, and a change that gives a translated program
  the environment it was started with, without the translator's own settings but for five it
  already passed on ([AI](translator-patches.md); meant for why `airportd` exits, below; booted
  in ten login boots, above), are on a second public branch of the project's fork,
  [`engine-combined-integration-exec-time-environment-20261202-reviewed`](https://github.com/willmcginnis/maclator/tree/engine-combined-integration-exec-time-environment-20261202-reviewed),
  69 commits on the first. A build of its tip passed the translator's whole test suite on an
  Apple silicon Mac; the booted builds were made before its comments were reworded, with the
  same code. AJ is on a third branch, 32 commits on the second
  ([UPSTREAMS.md](../UPSTREAMS.md)). None of it is offered upstream yet.
- **On the default test base, Apple's 27 `amfid` and `sandboxd` stayed up.** In a login boot on
  an overlay of the current default test base, with Apple's 27 `amfid` put back in place of
  macOS 26's and both daemons named for that boot's default translator build, the fork branch's
  tip with AD, each ran as one process all boot with no crash report, and no kernel line of a
  code-directory check found `amfid`'s server gone; with macOS 26's `amfid` that base's login
  boots wrote 5 to 7 `amfid` crash reports each. Which build ran them was not read, and whether
  each answers every request correctly is not shown; the base itself still carries macOS 26's
  `amfid`. In the same boot the Dock came after about 43 minutes, the load while the guest was
  used was 52 to 73, and a Finder window and TextEdit with typed text opened as before. In a
  side test there, the Apple originals of three recompiled programs (`launchctl`, `cc_fips_test`
  and `dirs_cleaner`) were run under the translator, started by the kernel and by the translator
  directly, and gave the same results as the recompiled builds: the same output for `launchctl`,
  all 23 self-tests passed for `cc_fips_test` (its output differing only in the platform it
  names and its timings), and the same effect for `dirs_cleaner`.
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
- **Booting without the borrowed APFS firmware driver.** One boot of the current default test
  base reached `launchd` with no APFS firmware driver loaded: `boot.efi`, its settings files
  and the kernel collection were read from a FAT partition of the boot loader's disk, and the
  root was then mounted by 27's own APFS kext, as in the control boot with the driver (1 boot
  each). It is not adopted as the layout; `boot.efi` is still macOS 26's.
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
  translator's answer to every such request ([B22](gaps.md)).
- **The translator change for the load was booted.** The change that builds each program image's
  saved translation at most once, with one builder at a time for each store, and ends a fault by
  its signal ([AD](translator-patches.md)) is on the fork's public branch. In a login boot on an
  overlay of the current default test base, paired with a control boot of the branch without it
  on the same host at the same time: one builder for each store, `airportd`'s memory-limit
  crossings 51 against 139, the load while the guest was used 22 to 52 against 366 to 838, and
  the Dock after about 38 minutes against about 52. That is still slower than the diagnostic
  boot below (load 5 to 17, Dock within 15 minutes). Its fault reports showed why four daemons
  stopped at start (`wifip2pd`, `searchpartyd`, `identityservicesd`, `imagent`): libmalloc could
  not find `executable_boothash`, a value the kernel passes to a new process and the translator
  did not pass on (read in the translator's source; fixed by AE, above).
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
- **On the default test base, the load and the late Dock are read.** In its first two login
  boots the Dock was drawn only after 35 minutes, by about 50, while the guest's load stayed 5
  to 10 times higher; frames read only up to 35 minutes had shown no Dock. The load is read:
  three network daemons exit and are restarted about every 10 seconds all boot (the guest has no
  Wi-Fi hardware); on that base's default translator build each run lasts seconds, at many of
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

Separately, the current default test base is the previous base's
standalone disk image with a later translator build as its default translator (adding the
one root-owned store of slid shared-cache data, [R2](translator-patches.md), and fix Z)
and an empty shared store; `amfid` is still macOS 26's x86-64 build (named by its crash reports
in one login boot on it; thirteen login boots on overlays of it ran Apple's 27 build, above), recompiled programs are not translated, and the registry-stall fix stays in its kernel collection. In its 2 test boots
every required row passed (31 of 31 and 29 of 29), and no per-home copies of the slid data
were found at any sample. Against a matched control boot of the previous base, free space
fell by 1.54 GiB over about 20 minutes from early in the boot, against 5.23 GiB (1 boot
each). It is not yet where logins are tested; its login boots are described above.

Blocked now:

- **Drawing after a first login is slow or incomplete.** The Dock was first seen between about
  10 and 55 minutes after it in most boots, after 85 and 94 on a busy host, and in 1 of 33 boots
  not at all; most icons stay placeholders for minutes; a second login is quick (above); Control Center opened with unnamed modules and no slider
  tracks, and About This Mac showed the model and chip as Unknown (2 boots); old screen
  contents show through in places. On the default test base the load is read as what held
  the Dock back (above); on the display test overlays one measuring boot found the Dock
  waiting on a reply from the user's icon-services agent (above; [docs/gaps.md](gaps.md), B22).
- **The default test base is not yet sound for login boots**: with the translator changes above
  its load while the guest is used is lower than in its first login boots on a host that is not
  busy, and above the diagnostic boot's in many of them; with the Swift edit and no other guest on the
  host it was 5 to 9, 4 to 7 and 7 to 18 (1 boot each), without the edit 14 to 31 (1 boot), and
  in one with the edit and the host busy with other work, 145 to 649 (1 boot); the Dock
  is still late at a first login, `searchpartyd` has logged hundreds of retries a second without the Swift edit,
  used more than a whole processor again in the latest boot without it, and logged no such retry
  in the 7 with it (B27), `airportd` ran as one process only in the 10 boots with AI read for
  it, and the base's own `amfid`, `logd` and `logd_helper` are still macOS 26's (thirteen of its
  eighteen login boots read in full put Apple's 27 `amfid` back, and one the logging pair).

Still open:

- **The translator's shared-cache data fills the disk.** The same files were copied into
  every store directory the translator made, one per home directory or sandbox container
  that used it: 16 stores held about 9 GiB of cache files in one boot, mostly duplicated
  slid data, and the disk ran out. With the fix (one root-owned store) named for about 120
  to 130 programs of the login session, the lowest free space in the latest three login boots
  on the display test overlays was between 5.04 and 5.52 GiB, with three per-home stores
  left in each. In the first three login boots on the default test base, which uses the fix for
  nearly every translated program, it was 6.24, 5.23 and 6.36 GiB with one per-home store
  left in each, but the translator's other cached files were still kept per home. Disk use
  through a login with every program on the fix is not shown yet (B23).
- **Which model identity the guest presents**: pending the owner (above).

What does not work yet, plainly: there is no usable desktop (drawing is slow or incomplete:
in the boots counted in the step table the Dock was drawn in 32 of 33, at a first login
mostly about 10 to 55 minutes after it; TextEdit has taken a typed word, and Calculator has
drawn its window) and no GPU acceleration; for most programs seen running, whether they do
their job has not been tested; pieces of macOS 26 are still in the boot; and every way
programs run here leans on Apple's x86-64 libraries, which a release after macOS 27 may
drop. How close the first stage, and so the first guide, is, part by part:
[docs/roadmap.md](roadmap.md#stage-1-working-first). The full list is
[What is not shown yet](#what-is-not-shown-yet), below.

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
| Milestones | 26 | 20 | 3 | 3 | &mdash; | [docs/milestones.md](milestones.md) |
| Feature matrix: Host, firmware and boot loader | 5 | 3 | 2 | 0 | &mdash; | [docs/components.md](components.md#host) |
| Feature matrix: Kernel | 5 | 4 | 1 | 0 | &mdash; | [docs/components.md](components.md#kernel) |
| Feature matrix: Kernel extensions | 5 | 1 | 4 | 0 | &mdash; | [docs/components.md](components.md#kexts) |
| Feature matrix: Boot-path userland | 9 | 4 | 5 | 0 | &mdash; | [docs/components.md](components.md#userland) |
| Feature matrix: Network and remote access | 3 | 2 | 1 | 0 | &mdash; | [docs/components.md](components.md#network) |
| Feature matrix: Graphics and desktop | 4 | 0 | 3 | 1 | &mdash; | [docs/components.md](components.md#graphics) |
| Feature matrix: Translation tooling | 7 | 5 | 2 | 0 | &mdash; | [docs/components.md](components.md#tools) |
| Boot-path programs | 32 | 11 | 21 | 0 | &mdash; | [docs/boot-programs.md](boot-programs.md) |
| Translator patches | 38 | 23 | 13 | 0 | 2 superseded | [docs/translator-patches.md](translator-patches.md) |
| Self-built kernel versions | 5 | 5 | 0 | 0 | &mdash; | [docs/translator-patches.md](translator-patches.md#self-built-kernel-versions) |
| On-disk edits to Apple files | 9 | 8 | 1 | 0 | &mdash; | [docs/translator-patches.md](translator-patches.md#on-disk-edits-to-apple-files) |
| Open walls | 27 | 11 | 12 | 4 | &mdash; | [docs/gaps.md](gaps.md) |

<sub>Generated from `data/status.json`, `data/milestones.json`, `data/components.json`, `data/boot-programs.json`, `data/translator.json`, `data/gaps.json` by `scripts/render.py`. Data and generated tables: [CC0-1.0](../LICENSE-CC0) (public domain).</sub>
<!-- generated:progress-status:end -->

Inventories, which are lists rather than progress trackers:

<!-- generated:progress-inventories:start -->
| Inventory | Rows | Breakdown | Measured | Detail |
|---|---|---|---|---|
| Kernel-collection entries | 196 | 185 apple-27-x86_64, 9 borrowed-tahoe-x86_64, 1 apple-27-lifted, 1 self-built-kernel | 2026-11-08 | [docs/kexts.md](kexts.md) |
| launchd job labels, by origin | 421 | 299 apple-27-x86_64, 110 apple-27-arm64e-translated, 7 apple-27-lifted, 3 borrowed-tahoe-x86_64, 2 apple-27-flags-changed | 2026-11-08 | [docs/launchd-labels.md](launchd-labels.md) |
| launchd job labels, by what happened in one boot | 421 | 103 ran, 15 ran but exited nonzero, 303 not started | 2026-11-08 | [docs/launchd-labels.md](launchd-labels.md) |
| Accepted-risk records (a selection from a register of 129), by who decided | 79 | 6 accepted by the owner, 1 bug-for-bug compatible with Apple, 23 unfinished work, 11 project default, 17 pending the owner, 12 fixed, 9 retired | &mdash; | [docs/gaps.md](gaps.md#accepted-risk-records) |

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
- On test overlays of the 27-only root, 27's own login window is drawn, a name and password typed at it are authorized, the user session starts, and the first-login User Account Updater completes. With a per-user marker that skips the first-login Setup Assistant, the Dock, Finder, SystemUIServer and Control Center then start and are running, once each, at the last reading (in one boot the Dock as a second process that replaced the first), and a menu bar and a wallpaper are drawn. With a translator fix (patch AB) WindowManager stays up, a Finder window opens, and TextEdit opens a window and takes typed text; clicks opened the Apple menu, About This Mac and Control Center. No usable desktop follows yet: drawing is slow or incomplete. *(measured, n = window and authorized login: 40 boots; session: 38; User Account Updater: 29; Dock, Finder, SystemUIServer and Control Center: 28; Dock drawn: 32 of 33; menu bar and wallpaper: 19; WindowManager staying up: 24; a Finder window: 25; TextEdit: 23; the Apple menu: 3; About This Mac and Control Center: 2; the counts of the step table on docs/progress.md)*
- The kernel the furthest configuration uses is built by the project from Apple's published xnu source (macOS 26.5's), plus the interfaces 27 needs, re-derived from 27's own x86_64 machine code. It is not Apple's kernel and reports version 25.5.0. *(measured, n = build reproduced for each version)*

<sub>Generated from `data/status.json` by `scripts/render.py`. Data and generated tables: [CC0-1.0](../LICENSE-CC0) (public domain).</sub>
<!-- generated:progress-headline:end -->

## What is not shown yet

This list is the point of the page. It is kept at least as current as the one above,
because a progress record that lists only the wins is not a record of anything.

<!-- generated:progress-not-shown:start -->
- No usable desktop on the 27-only root yet. On its test overlays, after the first login, the Dock, Finder, SystemUIServer and Control Center start (28 boots), a menu bar and a wallpaper are drawn (19 boots; in 6 more, a menu bar on a plain white desktop), WindowManager stays up with patch AB (24 boots; in the last 16 of them, that WindowManager ran with AB is inferred from the build it ran on), a Finder window opens (25 boots) and TextEdit opens a window and takes typed text (23 boots). But drawing is slow or incomplete: at a first login the Dock was first seen between about 10 and 55 minutes after it in 26 boots, after about 85 and 94 in two on a busy host, and after about 4, with most of its icons empty, in one with a recompiled icon agent; it was not drawn at all in 1 of 33 boots; at a second login on the same disk it came within about 1 to 2 minutes (3 boots); most app icons in a Finder window stay placeholders for minutes; Control Center opened with unnamed modules and no slider tracks, and About This Mac shows the model and chip as Unknown (2 boots); old screen contents show through in places. These counts are those of the step table on docs/progress.md. On the display test overlays one measuring boot read what the Dock waits on: a reply owed to it by the user's icon-services agent, which was busy with its own work meanwhile (1 boot; docs/gaps.md, B22). On the current default test base the guest's load while it was used stayed 5 to 10 times higher in its first two login boots, and its cause is read: the translator's work for three network daemons that keep restarting. With a diagnostic setting that removed it, the Dock was drawn within 15 minutes (1 boot); with the translator change meant to fix it (patch AD) the load while used was 22 to 52 and 52 to 73, and the Dock came after about 38 and 43 minutes (2 boots; the second also had Apple's 27 amfid put back); in two later login boots there, with the changes after it, the load while used was 45 to 88 and 27 to 40 and the Dock came after about 42 and 27 minutes (1 boot each), and in one more, with the change for the environment a translated program gets at exec (patch AI) as well, the Dock came after about 27 minutes (1 boot; another guest shared the host, so its load and timings are not compared), and in one more again, with a lab edit to Apple's Swift runtime as well (docs/gaps.md, B27), after about 49 minutes (1 boot; the host was shared again, so not compared either); then after about 21 minutes with the translator's mapping of saved translations switched on instead (patch AF; 1 boot; the host shared through the login and the Dock), and after about 18 minutes with the lab edit again (1 boot; no other guest on the host, so not compared with the shared boots either); and in four more, with later translator builds (patches AJ and AK) and no other guest on the host, after about 24 minutes with neither the edit nor the mapping, about 11 and 14 with both, and about 38 with both while the host was busy with other work (1 boot each); and in three with AK's fix and both, on a busy host, after about 94, 85 and 21 minutes (1 boot each); the base is not yet where logins are tested. Setup Assistant is skipped on these overlays by a per-user marker the test places; in the 2 boots in which it ran, no pane of it appeared, and why is not read. The 27-only root's login window is drawn; the recovery window and the installer are drawn only on a hybrid image (macOS 26's recovery volume with 27's files placed over it), with a software compositor; Disk Utility was drawn there too, and once after a login on the 27-only root, where nothing in it was tried.
- The kernel is self-built from Apple's macOS 26.5 source, not Apple's 27.0.1 kernel. Apple's own 27.0.1 x86_64 kernel also boots, but only with load-time patches. In one test the self-built kernel allowed a call that Apple's arm64 kernel refused on an Apple silicon Mac running macOS 27.0.1, under different security settings, and that Apple's published source allows only with a kernel-debugger setting the guest leaves off (docs/components.md, the kernel row).
- No GPU acceleration: there is no Metal device.
- Pieces of macOS 26 (Tahoe) are still in the boot: the x86 boot loader (boot.efi, which 27.0.1 does not ship), nine kexts, the tool that builds the kernel collection, and the APFS driver the boot loader uses (one boot went without that driver, with boot.efi and the kernel collection read from a FAT partition of the boot loader's disk; 1 boot, not adopted); some boot set-ups also add macOS 26's vmxnet3 network driver; and the current default test base still carries macOS 26's amfid (below), which the display test overlays used for login boots, and thirteen login boots on overlays of that base, replaced with Apple's 27 build. 27's own logd and logd_helper replaced macOS 26's in three boots of the furthest configuration, translated, and in one login boot, recompiled; the other login boots ran macOS 26's.
- The ssh logins are to a debug sshd the test payload starts, not to launchd's own sshd job, and that sshd is 27's arm64e program under translation.
- macOS 27's own amfid runs under translation and stays up (4 boots of the furthest configuration, and, with no crash report, 4 login boots on the display test overlays and 13 on overlays of the current default test base). In one boot it refused an ad hoc signed program carrying a restricted entitlement, as Apple's does; whether it answers every signature check correctly has not been tested, and an edited-signature test did not discriminate. The current default test base itself still carries macOS 26's x86_64 build, the one that crashed on the overlays after calling a method macOS 27's code-signing framework has renamed; its login boots with that build wrote 6, 6, 7, 5 and 7 amfid crash reports (those of the first name that build) (docs/gaps.md, B11).
- sandboxd is shown staying up when launchd starts it on the display test overlays used for login boots: one process all boot, no crash report (4 login boots), named for a newer translator build. Before, on an older build without patch U, it was stopped at once there when its own sandbox profile refused run-time code (17 crash reports in each of 2 boots read). On overlays of the current default test base, named for each boot's default translator build, it also ran as one process all boot with no crash report (12 boots); in one more, on a local translator build since repaired, it exited at every start (docs/gaps.md, B17). Whether all its answers are right has not been read, and which build runs it on the default test base was not read (docs/gaps.md, B17).
- The 240-second registry stall early in boot is explained (docs/gaps.md, B18), and the project's default test bases carry one of its two fixes; most rows of this record predate them. Keyboard input reaches the login window, and after the login it reached TextEdit (23 boots). On a very busy host typed text can miss the login window until it is clicked (1 boot; docs/gaps.md, B21). After a login, clicks have opened the Apple menu (3 boots), a Finder window from the Dock (7 boots), a folder in Finder (at least 8 boots), About This Mac and Control Center (2 boots); an earlier click, on a display test overlay, changed nothing on screen.
- The translator copies the same slid shared-cache data into a store per home directory or sandbox container that uses it: in one boot 16 stores held about 9 GiB of cache files, mostly duplicated slid data, and the root's 51.5 GB container ran out of space. A fix keeps one root-owned shared copy (patch R2). In the login boots on the display test overlays, with it named for about 120 to 130 programs of the login session, the lowest free space in five of them was between 4.55 and 5.84 GiB, and in the measuring boot 5.52 GiB, with three per-home stores left in each. On the current default test base, which uses it for nearly every translated program, no per-home copies were found in its 2 test boots, which take no login; in its first three login boots the lowest free space was 6.24, 5.23 and 6.36 GiB and one per-home store of slid data remained in each (its writer not read), while the translator's other cached files were still kept per home. So disk use through a login with every program on the fix is still not shown (docs/gaps.md, B23).
- Every way programs run here needs Apple's x86_64 libraries, which macOS 27 ships for Rosetta: Apple's own x86_64 programs, the recompiled ones, and the translator itself. Apple has said general-purpose Rosetta stays through macOS 27 and only a subset after it. What that means for the plan: docs/roadmap.md.
- For most programs only 'running' was measured, not that they do their job. On Swift's continuous and suspending clocks, a translated program's timed wait can fire at once, depending on the requested delay and the guest's uptime, because Apple's arm64e Swift runtime assumes Apple silicon's clock rate; with a lab edit to that file on disk one daemon, searchpartyd, logged none of its runaway retries in seven login boots, and in the three in which the spacing of its device-read tries was read they backed off over real time. Which fix stays, that edit or the translator presenting Apple silicon's clock rate, is undecided (docs/gaps.md, B27).
- Most of what the recompiling tools can now turn into x86_64 programs has never run in a boot. Of the 108 programs of one login boot that Apple ships for arm64 only, 98 pass every step of the tools that comes before Apple's linker (docs/components.md, the Lifter row); only the ones docs/boot-programs.md lists as lifted or recompiled have been booted.
- Many results are one boot per configuration, often on a heavily loaded lab host. Behaviour past a 1-minute load average of about 100 has not been tested systematically; the first-run timings in docs/gaps.md (B15) were taken at a load of 130 to 198.
- Lifted programs that must be platform binaries are signed with a lab key that Apple's developer trusted-key mechanism is told to trust. That is a lab arrangement, not something a user install could rely on.

<sub>Generated from `data/status.json` by `scripts/render.py`. Data and generated tables: [CC0-1.0](../LICENSE-CC0) (public domain).</sub>
<!-- generated:progress-not-shown:end -->

## Detail

<!-- generated:progress-details:start -->
<details open>
<summary><strong>Milestones</strong> &mdash; 20 done, 3 in progress, 3 not started</summary>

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

Pass conditions, evidence and notes: [docs/milestones.md](milestones.md).

</details>

<details open>
<summary><strong>Feature matrix, by area</strong> &mdash; 19 done, 18 in progress, 1 not started</summary>

| Area | Rows | done | in progress | not started |
|---|---|---|---|---|
| Host, firmware and boot loader | 5 | 3 | 2 | 0 |
| Kernel | 5 | 4 | 1 | 0 |
| Kernel extensions | 5 | 1 | 4 | 0 |
| Boot-path userland | 9 | 4 | 5 | 0 |
| Network and remote access | 3 | 2 | 1 | 0 |
| Graphics and desktop | 4 | 0 | 3 | 1 |
| Translation tooling | 7 | 5 | 2 | 0 |

Every row, with what runs there today: [docs/components.md](components.md).

</details>

<details open>
<summary><strong>Boot-path programs</strong> &mdash; 11 done, 21 in progress, 0 not started</summary>

| How it runs | Rows |
|---|---|
| Apple x86_64 | 4 |
| lifted | 12 |
| translated | 15 |
| stand-in | 1 |

Every program, with its note: [docs/boot-programs.md](boot-programs.md).

</details>

<details open>
<summary><strong>Translator patches</strong> &mdash; 23 done, 13 in progress, 0 not started, 2 superseded</summary>

The translator changes the project runs, up to AJ, are kept on three public branches of its fork (the first is queue/boot-tested-2026-11-24 on willmcginnis/maclator; UPSTREAMS.md). The login boots now use a later local build, AK with its fix. Each change that fits upstream is still offered there as a small, clean change framed around that project's own goals; patch J still needs splitting first. The upstream cut of patch G was merged (de04499f, pull request #12). Patch K (pull request #16), four more changes (#17, #18, #19 and #22) and two questions as issues (#20 and #21) were posted, and a commit was added to #22 (the runtime's own sysctl names stay usable in a forked child); all were open, with no reply from anyone else, at the latest read. The dates are in UPSTREAMS.md. The rest have not been posted. The first branch also carries R2, Z, AA, AB, patch AC with five changes from its reviews, AD, and some smaller fixes to the translation cache, the event imitation and their tests. A translator built from the branch before AD was booted on a display test overlay, in place of the local builds for every program they had been named for but the disk-image control, and every row for the programs it ran held (1 boot), while the Dock, which does not run on it, came late and two programs not on it newly crashed; the branch's tip, with AD, was booted on overlays of the current default test base (2 login boots); local builds carrying R2, Z, AA and AB had been booted before. A second public branch of the fork, engine-combined-integration-exec-time-environment-20261202-reviewed, adds 69 commits to the first: AE to AI. Builds of the same code as its first 9 commits (AE), its first 53 (AE to AH) and all 69 (AE to AI), made before its comments were reworded, were booted in login boots on overlays of the current default test base: one each for the first two, four for all 69. A third public branch, engine-invalidation-epoch-and-mach-message-routes-20261203-reviewed, adds 32 commits to the second: AJ. A build of it, made before its last commit (a comment), was booted in 5 login boots there, two of them short ones. AK is a later local build, not public: booted once as first built, and in five login boots with its fix, three of them short ones that took few readings.

Every patch, what it fixes and how it was tested: [docs/translator-patches.md](translator-patches.md).

</details>

<details open>
<summary><strong>Open walls</strong> &mdash; 11 done, 12 in progress, 4 not started</summary>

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
| B22 | No usable desktop after the first login | in progress |
| B23 | The translator's shared-cache data fills the disk | in progress |
| B24 | The session's app-sandboxed agents stop before their main function | in progress |
| B25 | WindowManager kept crashing after the login | done |
| B26 | An arm64-only program started by a translated program carries the translator's identity | done |
| B27 | Swift timed waits can fire at once in translated programs | in progress |

Notes, and the accepted-risk records beside them: [docs/gaps.md](gaps.md).

</details>

<sub>Generated from `data/milestones.json`, `data/components.json`, `data/boot-programs.json`, `data/translator.json`, `data/gaps.json` by `scripts/render.py`. Data and generated tables: [CC0-1.0](../LICENSE-CC0) (public domain).</sub>
<!-- generated:progress-details:end -->
