# Open walls and accepted risks

[&larr; back to the README](../README.md)

Two different things, kept on one page because they are easy to confuse:

- an **open wall** is something that does not work yet and is being worked on;
- an **accepted risk** is a known way the work can go wrong where a fix exists and was
  deliberately not paid for. The same table also lists smaller known differences from a real
  Mac that nobody has accepted, marked *unfinished work*.

The second list is the more useful one to a reader checking this project, and it is the
list most write-ups of this kind do not have. A gap that has been written down with who
decided to leave it open is a different thing from a gap nobody noticed.

## Open walls

<!-- generated:gaps-blockers:start -->
13 closed, 12 narrowed or being fixed, 4 open with no fix under way.

|  | Wall | State | Evidence | Notes |
|---|---|---|---|---|
| B1 | Identity of a program under translation | done | measured | The kernel's exec option gives an arm64e program its own Apple identity. For a recompiled program that must be a platform binary, a lab key is trusted through Apple's developer trusted-key mechanism; how that would work in a user install is undecided. For an arm64-only program that a translated program starts itself, only with patch AC, which hands the start to the kernel; builds without it, and the cases AC keeps on the old re-launch, still give such a child the translator's identity: B26. |
| B2 | No Data volume beside 27's system volume | done | measured | The volume group id was written offline; a real volume group boots. |
| B3 | Mounting the Preboot volume needs an arm64e-only program | in progress | measured | Closed by a 945-byte stand-in script; lifting 27's mount would retire it. |
| B4 | No x86_64 Sandbox kext for 27 | done | measured | 27's own Sandbox kext, recompiled, boots and enforces. Inside it: network-outbound rows are no reading, a sysctl deny is not closed, and ten deny pairs against real 27 are undecided. |
| B5 | fork safety under translation | in progress | measured | 15,500 children at 4 vCPU: none hung, none wrong, no guest panic; the 1,000 that died did so where the native program dies the same way. 8 vCPU under heavy host load not retested. |
| B6 | pid 1 from 27's own launchd | in progress | measured | Works on the furthest configuration (3 boots); also in the project's test bases, each one standalone disk image (2 test boots each of test bases 1 and 2). Whether the lab trusted-key route stays is the owner's decision. |
| B7 | Display-state mismatch and the backdrop abort (hybrid image) | done | measured | Both are small byte edits on disk, found by pattern per build. One risk, that an edit could be silently wrong, is the owner's to accept. |
| B8 | No GPU | not started | measured | No graphics chip draws for the guest. There is a Metal device in trials, and the processor does its drawing: on it Apple's window server for Apple silicon drew whole desktops (2 boots; docs/components.md, the graphics rows). Handing that work to a graphics chip is not started. |
| B9 | Building the kernel collection without macOS 26's kmutil | done | measured | Closed by another route than 27's own tools: the collection is built on Linux, in seconds, by the library whose source Apple publishes with dyld (macOS 26.5's) and a small caller of the project's own. The collection test base 4 boots came out the same, byte for byte, and so did eight others kmutil had made (docs/components.md, the collection builder row). 27's own kmutil runs under translation, but refuses to build an x86_64 collection and has not loaded a kext. |
| B10 | 27's own logd | in progress | measured | 27's own logd and logd_helper run translated on the furthest configuration, exit status 0 in 3 of 3 boots. Reading messages back through the translated logd is measured only on other configurations (2 of 2), not yet on this one. Recompiled x86-64 builds of both took macOS 26's place in the login boots: in the eight read in full, one process each all boot, and the test messages sent were read back (8 boots). Test bases 3 and 4 carry them. Whether they do their whole job is not shown. |
| B11 | 27's own amfid | in progress | measured | Runs and stays up (4 boots of the furthest configuration). In one boot it refused an ad hoc signed program carrying a restricted entitlement; an edited-signature test did not discriminate, so validation is partly tested. A recompiled amfid ran as one process through one login boot from test base 4 and was accepted for a later base. On the display test overlays used for login boots, macOS 26's x86_64 build had been in place: it wrote 7 and 9 crash reports in the 2 boots read, after calling a method that 27's code-signing framework has renamed. Apple's 27 amfid is back there, named for a translator build carrying patch S (which build ran it was not read directly): one process all boot, no crash report, and no kernel line of a code-directory check finding its server gone (3 login boots; 11 such lines in a boot before); one process all boot and no crash report again in a fourth login boot there, a measuring boot (1 boot). Test base 2 carries the macOS 26 build: the 6 amfid crash reports of its first login boot name it, and its later login boots with it wrote 6, 7, 5 and 7 (which build they name was not read), with 12 such kernel lines in one. In thirteen login boots on overlays of that base, Apple's 27 amfid was put back and named for each boot's default translator build (the fork branch's tip with AD; then that with AE; then the combined build with AE to AH; then the combined build with AE to AI, in four boots; then that with AJ, in three; then a local build with AK, in one; then AK with its fix, in two): one process all boot, no crash report and no such kernel line (13 boots). Test bases 3 and 4 carry Apple's 27 amfid, and in the seven login boots from test base 3 that were read in full it ran the same way (7 boots). |
| B12 | Daemons that run but do not yet serve | in progress | measured | In one boot, before 27's own amfid replaced macOS 26's, 126 of the 411 labels in launchd's job table ran and 15 had a nonzero status; causes of 12 of them are unread. |
| B13 | DEVELOPMENT build of the self-built kernel | not started | measured | Boots; core daemons end themselves in a loop. |
| B14 | A circular wait at exec that could freeze the boot | done | measured | Read from kernel stacks in five boots; removed in kernel 1.4.3, with a follow-up fix in 1.4.4. |
| B15 | The first translated run of a boot is slow | not started | measured | Up to 233 s and 412 s for a first read, 9 to 65 s later, on a host at load 130 to 198 with no translation cache kept across boots. Not split between translation cost and starvation. |
| B16 | File flags lost on the Data volume | done | measured | Restored and read back, 14,024 of 14,024 flagged entries equal. |
| B17 | 27's sandboxd did not stay up under launchd | done | measured | Traced to a refused write to guest memory; a translator fix removed it for a hand-started copy in 2 of 2 boots, while in the second the launchd-started copy kept restarting (with a trace option the hand-started one lacked). That fix (patch X) had an open race and has been replaced by patch Y. On the display test overlays used for login boots, sandboxd ran on an older translator build that lacks patch U, so it was stopped at once when its own sandbox profile refused run-time code (17 crash reports in each of 2 boots read). Closed by naming it for a newer translator build carrying U: in that login boot launchd's sandboxd ran as one process all boot, never exited, wrote no crash report, and lived through the one refusal of run-time code its profile still made (by the interpreter fallback, inferred). It stayed up the same way, with no crash report, in 2 more login boots on 2026-11-26, the second on the build from the fork's public branch (its use for sandboxd there is inferred from its setting), and in a measuring login boot after them (1 boot). Whether all its answers are right has not been read. In eighteen login boots read for it on test base 2 no sandboxd crash report was written; named for each boot's default translator build (the fork branch's tip with AD; then that with AE; then the combined build with AE to AH; then the combined build with AE to AI, in four boots; then that with AJ, in three; then AK with its fix, in two), it ran as one process all boot (12 boots). In one more, on AK as first built (docs/translator-patches.md), it did not stay up: it exited with status 1 at every start, 557 starts by the end (1 boot). Its sandbox refused a call the translator had added to read the flags of the program's file; that this is what stopped it is inferred from the order of the refusals and the translator's source. The fix leaves that call out in a sandboxed program. Test bases 3 and 4 carry builds with the fix, and in the seven login boots from test base 3 that were read in full sandboxd ran as one process all boot (7 boots). Which build it ran on was not read in the boots before those. |
| B18 | The 240-second registry stall and the HID driver extension | in progress | measured | An arm64e-only DriverKit serial extension, whose kernel side (com.apple.driver.driverkit.serial) had no x86_64 build in the boot collection, keeps IOUserResources from ever matching (the mechanism is inference; the fixes are measured). Two fixes work: Apple's x86_64 IOUserSerial.kext from the Kernel Debug Kit added to the boot collection (4 boots), or the extension moved out of the scanned folder (7 boots). With either, the registry went quiet in every boot, and no stall line or hidden disk was seen in any boot that counted them. With the registry quiet, 27's own DiskArbitration served the scratch-disk round in 7 of 8 boots counted. The project's test bases carry the first fix (2 test boots each of test bases 1 and 2); most rows of this record predate them. The HID extension's crash at start is fixed in 3 boots (docs/boot-programs.md). Keyboard input typed at the login window has reached it in each login boot since (B21); pointer events reached the HID queue in earlier boots, and after a login clicks have opened controls (the Apple menu in 3 boots, a Finder window from the Dock in 7; milestone L7). Both written up for other projects: docs/notes-for-liberator.md. |
| B19 | A launchd-managed sshd on the furthest configuration | not started | measured | Logins so far are to a debug sshd the test payload starts. |
| B20 | Stopping a service panicked the guest | done | measured | The recompiled launchd exited when it stopped a service, and the kernel panicked (1 control boot). With the fix: 0 panics in 2 boots; in one, launchd waited its 10 s exit timeout, then killed a service that ignored the stop request, and stayed pid 1. |
| B21 | No login window on the display test overlays | done | measured | Closed: the login window appears. In six earlier boots, WindowServer stayed up and in 5 of them showed the boot progress window (the sixth stayed on the text console), but no login window appeared. Whether it appears looks like a race: SecurityAgent has to show its window before the guest's display goes to sleep, and once the display sleeps nothing redraws it (inferred from one boot's timing, in which SecurityAgent logged that it was showing its window one second before the screens slept). The window was drawn in 2 of 2 boots of one set-up and 1 of 2 of another when nothing held the display awake, and in each of 134 later scored boots in which a login was typed. In two of those, on a very busy host, nothing typed reached the window's fields until the window was clicked. In the first, the login window had lost the keyboard to the menu bar's program, because the screen before it took longer to step aside than the login window waits (read in the guest's log; 1 boot). In 4 other boots, set up differently, it did not appear; the cause is read for some of them only. On the login line, every boot without a window (4, one of which may be among those 4) had a disk-management service crashing; with Apple's own disk-arbitration daemon in place of the recompiled one, the window appeared in all 12 scored boots read for it (docs/boot-programs.md, diskarbitrationd). What follows the login: B22. |
| B22 | Drawing after a login is slow and has visible faults | in progress | measured | A desktop comes after a typed login (docs/milestones.md, S1), and this wall is what is wrong with how it is drawn. At a first login the Dock came about 2 to 3 minutes after the password on a nearly idle host (3 boots) and about 5 to 11 on a busier one (17 boots), from test base 3; on the set-ups before it mostly about 10 to 55 (30 boots). At a later login it mostly takes about half a minute to 2 minutes. The white desktop, the missing mouse pointer and the grey title bars have a mend each in test base 4. Still wrong: a grey block over Finder's side bar, alerts without a background, Control Center's panel without its modules, blank icons in System Settings, old screen contents in places, and a white window where Preview should show a picture (G-80). About This Mac shows the model and chip as Unknown. The details are below the table. |
| B23 | The translator's shared-cache data fills the disk | in progress | measured | The translator's store of slid shared-cache data (docs/translator-patches.md, R) is kept per home directory, and macOS gives every sandbox container and daemon user its own, so the same files are copied into a store for each that uses it: in one boot 16 stores held about 9 GiB of cache files, mostly duplicated slid data, and the root's 51.5 GB container ran out of space. A fix keeps one root-owned store for every user (R2). In the login boots since, with it named for 81, then 97, then about 120 programs of the login session and the rest on another build, the lowest free space was 2.15, 2.33, then 5.71, 5.49 and 5.12 GiB; in the last three, four per-home stores (56 slid files) remained, written, where the writer was named, by programs on another build. In the next five login boots on the display test overlays it was 5.84, 4.55, 5.52, 5.51 and 5.04 GiB, and in the measuring boot after them 5.52 GiB, with three per-home stores left in each. On test base 2, which uses it as the default translator, no per-home copies were found in its 2 test boots, which take no login; in its first three login boots the lowest free space was 6.24, 5.23 and 6.36 GiB and one per-home store of slid data remained in each (its writer not read), while the translator's other cached files were still kept per home. So disk use through a login with every program on the fix is not shown yet. That every user's processes trust root's copy is a lab policy the owner has not ruled on. |
| B24 | The session's app-sandboxed agents stop before their main function | in progress | measured | Four agents the session needs for its menu bar, notifications, AirPlay and wallpaper stopped before their main function, refused a second sandbox profile (239 crash reports in 1 boot); in the same boot the menu-bar agent's launches after the login failed earlier still, in the launcher, at a step of the test's own logging set-up (inferred), and a fifth app-sandboxed agent exited with the same status, at a point not read. Read in the logs and in Apple's code: the translator starts on Apple's x86_64 libSystem, whose start-up, seeing the program's App Sandbox entitlement, asked for the program's sandbox first; the program's own start-up then asked again, and the guest's Sandbox policy refused the second profile. In a stand-in test on an Apple silicon Mac running macOS 27.0.1, two such requests under the earlier translator were both accepted, so that refusal is not shown to match Apple. Native x86_64 app-sandboxed programs in the boot that showed the traps started and stayed up. With patch AA (docs/translator-patches.md) each process of the five asked once, under its own name, and none stopped there; four stayed up, and, with Setup Assistant skipped by the test's marker, a menu bar and a wallpaper were drawn (1 boot). Not closed: the fix is not yet given to every translated program, and programs seen on another build in that boot still made a request under the translator's name. In 8 login boots after it, each process of the five again asked once and all five were running at the end. |
| B25 | WindowManager kept crashing after the login | done | measured | WindowManager crashed soon after each start and was restarted. In the first login boots that ran it, it exited with status 134 again and again, the reason not read; in the next, with its error output captured, every crash followed the translator's refused reads of the program's own memory, and patch Z removed those (1,001 refused-read warnings across 125 processes, then 0; 1 boot each). It then died at a different point, a disconnect Apple's libraries treat as impossible: 9 times, after which it stayed up from its tenth start (1 boot); in the next boot it did not settle, and its run count reached 297 (1 boot). The cause, read in the second of those boots, each step in code or a log but the whole chain not watched live: WindowManager applies its own sandbox profile, Apple's, which lists the system calls it may make; the translator, imitating the kernel's thread pool for the program, creates kernel event queues, which the real program never does and the profile does not allow; the translator does not check that the call failed, and the failure surfaces as that disconnect. No Apple profile gives Rosetta extra system calls, and Apple's published kernel filters translated programs like any other. Closed by patch AB (docs/translator-patches.md), which makes the translator's event queues before the program starts, and so before it applies its own profile, and no longer takes a refused queue for a descriptor: in the 29 login boots since that were read for it (in the last 21 of them, that WindowManager ran with AB is inferred from the build it ran on), WindowManager ran as one instance all boot, with no crash report, and in the first 8 the collected sandbox lines (with a few short gaps) showed no refused system call for it (the first boot with its tracing on, the others without). Programs on other translator builds do not have the fix yet (B22; docs/translator-patches.md, AB). |
| B26 | An arm64-only program started by a translated program carries the translator's identity | done | measured | When a translated program started another program that 27.0.1 ships for arm64e only, the translator started a copy of itself with that program as an argument instead of handing the start to the kernel, so the kernel's record of the child named the translator's file, and any other process that asked the kernel for the child's signature or entitlements got the translator's (read in the translator's source and in Apple's published kernel source). Programs the kernel starts itself, launchd's jobs among them, are not affected (B1). Seen as a refusal: a disk-image helper started by a translated disk-image tool was refused by Apple's disk-image eject daemon for a missing entitlement. Closed by patch AC (docs/translator-patches.md), which hands such a start to the kernel: in a login boot on 2026-11-26 the translated disk-image tool, on a build with AC, attached a RAM disk and detached it; its helper was started by the kernel as itself (the kernel's record named the helper's own file, its signature valid, with its own entitlement) and no process was refused an entitlement, while in the same boot the same tool on a build without AC failed for the missing entitlement, as before. The pair read the same way in a second login boot that day, on the build from the fork's public branch, where the control's helper was also read carrying the translator's identity and no entitlement. Not shown: the identity of other kinds of child (it was read only for the disk-image helper's family; in the second boot a parent with AC also handed another program's start to the kernel and the command worked, how that child then ran not read), and the cases AC keeps on the old re-launch beyond one test each. Programs on builds without AC still start their children this way (one seen). |
| B27 | Swift timed waits can fire at once in translated programs | in progress | measured | Read in Apple's 27.0.1 binaries and in the translator's source, and confirmed in ten boots with a lab edit: Apple's arm64e Swift concurrency runtime converts a timer's deadline from nanoseconds to Apple silicon's clock ticks with a fixed factor of 3/125 (a 24 MHz tick) and never asks for the clock's rate, while on this route a translated program's clock is the x86 host's, taken to count nanoseconds (the translator answers the clock with the host's values and passes the rate request on to the host kernel; that the host answers in nanoseconds is inferred). So a timed wait on Swift's continuous or suspending clock reaches the dispatch library with a deadline about 41.7 times too small; once the guest has been up for more than about a 41st of the wait (under a second for a 30-second wait), that deadline is already past and the wait fires at once. Waits on the wall clock take another path. Without the edit, searchpartyd's log fits this: a retry it logs as a 30-second wait ran hundreds of times a second, the six log lines from its 1-second wait to its first 30-second one came within 63 ms, and 16 of its internal services failed to start with a timeout error within one 3.6-second window (1 boot, an earlier login boot); in the login boot just before the edit, its 25 tries of one device read all came within 4.6 seconds (1 boot). Apple's dispatch library checks the clock's rate and is not affected, and Apple's x86-64 Swift runtime has no such factor (both read in the binaries). The lab edit (docs/translator-patches.md, edits to Apple's files) changes the conversion at its two sites in Apple's file on disk to what Apple's own x86-64 build of the same function does: the deadline is passed on in nanoseconds, capped as that build caps it. Booted once, in the set-up of the boot before, the edit the only change to the software under test (the boot also took some extra readings; 1 boot): searchpartyd wrote 1,151 log lines from boot to about 71 minutes of uptime, none of them that retry, where the boot before had about 1.5 million by a similar point; it had used 12.8 seconds of processor time at the last reading, against 3,148 seconds; all 23 of its internal services started, where 12 had failed with a timeout error; the device read's tries backed off over real time, their spacing growing to about 5 minutes; no crash report named the Swift concurrency library, no launchd job exited on a trap signal in the whole boot (two had in the part of the boot before's log that was read), and every functional row the boot before had shown working held. Siri, not started in the boot before, started (whether because of the edit is not shown). Another guest shared the host, so load and timings are not compared; a count of each program's timeout lines over the whole boot was not read (its counter was stopped by a time limit before it wrote), and in the part read, the first 38 minutes, none of the programs read, those that import a timed Swift wait, logged more than 17 in any 10 seconds. Booted a second time in the same set-up, with readings for the late Dock added and no other guest on the host (1 boot): again no line of that retry, all 23 internal services started, 7.2 seconds of processor time at the last reading, and the device read's tries again backed off to about 5 minutes apart; no crash report named the Swift concurrency library; one launchd job, diagnosticd, exited on a trap signal once, as it had in one boot without the edit; Siri started again; every scored regression row that was read held (one, a census comparison, was not read), and a Finder window and TextEdit with a typed word opened, but no wallpaper was seen in the frames read (B22). The timeout lines of the programs checked were again counted only in part (the first few minutes of the boot, and from about 40 to about 85 minutes), and in those parts none of them logged more than 9 in any 10 seconds. In three later login boots with the edit, on later translator builds and with the mapping of saved translations switched on, there was again no line of that retry, all 23 internal services started, and searchpartyd had used 6.9, 8.0 and 22.5 seconds of processor time at the last reading (1 boot each; the host was busy in the third); in the boot just before those three, without the edit, it was at 112% and 116% of one processor at two late readings. Siri was not running at the last reading in two of the three, and was in the boot without the edit. In two more, on AK with its fix and a busy host, the same held, with 34 and 21 seconds of processor time (1 boot each). So the Swift readings taken held in the first seven boots with the edit; the spacing of the device read's tries was read in the first three (7 boots). Of the launchd jobs whose program 27.0.1 ships for arm64 only, 23 import a timed Swift wait by name (a lower bound: frameworks they load can wait too). The edit was in every login boot since, and in the first three of those read for it there was again no line of that retry (3 boots). The edit stays for now, as unfinished work: it does not match Apple, it has to be found again for each macOS build, and every saved translation the translator made of that shared cache has to be cleared from every store whenever it is put in or taken out. The other way, the translator presenting Apple silicon's clock rate to translated code, was weighed and is not planned: every clock value that passes between a translated program and an x86-64 one, or the kernel, is right now and would be wrong until each such place was converted. What the edit leaves open is other code with Apple's rate built in, found so far mainly in Apple's sound libraries (G-68). |
| B28 | Opening a document from Finder finds no program for it | done | measured | Closed: with Apple's arm64e lsd, a double click in Finder opened a text file in TextEdit in each of the 20 boots that waited for the window, in the first five 30 to 40 seconds after the click, and Finder's Open command did so in one of those five. Before, it ended in the box "There is no application set to open the document" (4 of 4 boots). The cause was lsd, the daemon that keeps the list of which program opens what: it ran as Apple's x86_64 build, and on an Intel machine that build takes a program without an x86_64 half for one that cannot run and leaves it out of the index Finder asks. So 88 of Apple's programs and 266 kinds of file were missing, and 116 of 119 extensions inside such programs. Now Apple's own arm64e build of lsd runs under the translator, with nothing in it changed: 441 of 444 entries of arm64-only programs are in the index (the other three name no kind of file), and all 119 extensions are registered (docs/boot-programs.md, lsd). What it does not reach: a program that runs as Intel code can make the same judgement again in its own process. That was the reason for the signs over the recompiled Dock's icons. Four bytes changed in Apple's x86_64 library cache mend the judgement at its source: with them no icon had a sign, Apple's own x86_64 lsd kept the same number of entries and extensions, and a document opened from Finder after 139 seconds (1 boot). The test bases from 5 on hold the edit; two other places in Apple's code that judge a program in their own way are not reached by it (docs/boot-programs.md, lsd; docs/translator-patches.md). A picture opened the same way starts Preview, whose window stays white in the test bases (B22). |
| B29 | Apple's push daemon keeps ending, and other programs wait for it | in progress | measured | apsd, the daemon for Apple's push messages, ends itself at every start, about 20 times in a boot, because the guest reports no model name (its own error names the missing key). launchd then holds its next start back, in the end for 20 minutes each time, and a program that asks it a question meanwhile can wait without a time limit. Taking the daemon away in a running guest freed four services and Messages (1 boot). In another boot it freed the login that hangs: loginwindow, which had waited 644 seconds, had its answer 31 milliseconds later, and the desktop followed (1 boot). In one boot with a model name, that of Apple's own virtual Mac, it did not end at all. The owner has decided that the test guests take that name, with others kept ready; the test bases do not carry it yet. That it also cures the login is expected and not shown. The course of the three boots is below the table. |

<sub>Generated from `data/gaps.json` by `scripts/render.py`. Data and generated tables: [CC0-1.0](../LICENSE-CC0) (public domain).</sub>
<!-- generated:gaps-blockers:end -->

### B22: what is slow, and what is drawn wrong

<details>
<summary><strong>The readings and the causes</strong></summary>

**Speed at a first login**, from the password to the Dock:

| Set-up | Minutes | Boots |
|---|---|---|
| test base 3, nearly idle host | about 2 to 3 | 3 |
| test base 3, busier host | about 5 to 11 | 17 |
| test base 3, a recompiled Dock tried first, which ended at every start | about 24 | 1 |
| test base 3, the boot in which test base 4 was made (why so late is not read) | about 25 | 1 |
| set-ups before it | about 10 to 55 | 30 |
| set-ups before it, very busy host | about 85 (inferred from the colours of a frame) and 94 | 2 |
| test base 2, 13 more programs recompiled | about 6 | 1 |
| test base 2, a faulty icon agent, most icons empty | about 4 | 1 |
| a set-up before it | not drawn | 1 |

At a later login on the same disk it took about 1 to 2 minutes (10 of the first 12 such boots;
in the other two the desktop did not come by itself, B29). From test base 4 the login window
itself came 130 to 148
seconds after the kernel's start (3 boots in which it was timed). Where the time goes, from the
logs of two boots: for a new account macOS first runs User Account Updater and holds the Dock
back until it ends (271 of 457 seconds, and 202 of 569); then the Dock waits for its icons one
by one. The user's icon agent draws them without graphics acceleration, and in one boot it stood
still for minutes until `lsd` had finished its list of programs (that it waited for it is
inferred from the times). Icons and list stay on the disk (that this is why a second login is
quick is inferred). Reading the logs for the test itself took about a quarter to a third of the
guest's processor time in those two boots.

**What is drawn wrong, with the cause where it is known:**

- **The white desktop**: mended in test base 4. The default wallpaper of macOS 27 is a film in
  10-bit colour, and Apple's software compositor fills a film it cannot read with white (found
  in Apple's code; the times fit in the boots checked). It usually happens in boots with the lab
  edit to Swift's timers (B27); without the edit the film never starts and a still picture
  stays. That is mostly why 24 boots had a menu bar on plain white. With Apple's still picture
  of the same view chosen, it was on screen in the first seven login boots from test base 4,
  one of them after a restart. The desktop is black at first, once still so two minutes after the
  password.
- **No mouse pointer**, and a square of old screen contents where it was: mended in test base 4.
  Apple's file of pointer pictures has no x86-64 half in macOS 27. The mend is macOS 26's copy of
  that file, which holds the same pictures.
- **Flat grey title bars**: mended but for one place. The material behind them cannot be drawn in
  software. With a setting of Apple's that asks for the plain version, TextEdit's bar and
  Finder's are white; a grey block stays over Finder's side bar.
- **A white window in Preview** (2 boots). Preview runs as an arm64 program, and Apple's arm64
  build of Core Image, which it draws pictures with, gives up without a graphics device, unless
  it is asked expressly for software drawing, where the x86-64 build goes on in software by
  itself (read in Preview's log and in Apple's code). That is only the first of two causes. A
  small library that asks for Apple's software renderer did its work inside Preview, and the
  window stayed white all the same (1 boot). What loses the picture after that is not found.
  In a separate trial with a Metal layer it stayed on the screen in two openings (1 boot; G-80).
- **Old contents and frames.** Finder's icons show on another window; alerts show what is behind
  them; a grey frame surrounds the desktop for a time; 13 icons of System Settings' list are blank
  (1 boot). These causes are not known, or only in part.
- **Control Center and About This Mac.** Control Center opened with unnamed modules and no
  slider tracks (2 boots), and as one flat grey sheet (1 boot). About This Mac showed the model
  and chip as Unknown (2 boots), inferred to come from a model identity missing from the guest's
  firmware description, which also makes the push daemon end (B29). In the two boots with a
  model name macOS read the name back, and in one of them About This Mac showed it, with the
  chip still Unknown (G-84).

First-login Setup Assistant showed no pane in the 2 boots in which it ran: the screen stayed
black, and no Dock or Finder process started. Why is not known. In every boot that reached the
desktop a marker file skips it. Readings of the set-ups before, such as the daemons that kept
restarting and what the Dock waited on there, are under Earlier results on
[progress.md](progress.md).

</details>

### B29: what waits for Apple's push daemon

<details>
<summary><strong>The three boots</strong></summary>

- **The daemon taken away, then the apps (1 boot).** Every question that waited for it failed at
  once. Four services that had stood still for 12 to 20 minutes went on within 30 seconds, one
  after the other, and Messages, which had stood still for more than two minutes, went on after
  them. News, Home and Maps, opened after that, each drew a window with something of their own,
  which they had not done in an earlier boot; that their earlier wait was for the same daemon is
  read from the logs of the two boots. Messages asked for Apple's sign-in, did not get the
  helper that draws it, and ended itself soon afterwards
  ([translator-patches.md](translator-patches.md), AS). Maps ended by a fault of the translator
  (AQ).
- **The login that hangs (1 boot).** On one disk a second login had stopped before the desktop.
  It stopped there again. `loginwindow` had waited 644 seconds when the daemon was taken away;
  it had its answer 31 milliseconds later, asked for the Dock after 1.6 seconds, and the Dock
  was on screen within a minute. `loginwindow` waits for the user's copy of `mdmclient`, Apple's
  program for managed settings, and that copy asks the push daemon. The disk holds a settings
  profile that Apple's Screen Time left there at the first login. One other disk got one too.
  Without a profile the login skips this wait, as it did from test base 4.
- **With a model name, cut off from the internet (1 boot).** The daemon ran as one process to
  the end, as in an earlier boot with that name, and the services were ready two to three
  minutes after the login. There is no picture of an app from this boot, because the test itself
  went wrong and macOS locked the screen; the log shows a window made for Calculator, News,
  Home, Contacts and Maps behind the lock.

Taking the daemon away is a test and no cure: such a guest gets no push messages.

</details>

### The ones that are not going to close quietly

**B1, identity under translation**, is the one with a consequence outside the lab. The
kernel's exec route gives an arm64e program its own Apple identity, which is the clean
case. But a *recompiled* program is a new binary, and some of these must be platform
binaries for the system to accept them, so they have to be signed by something the guest
trusts. Here that is a key the lab generated and then told the guest to trust. That works
inside a virtual machine nobody else uses, and it is explicitly **not** a mechanism a real
install could rely on. How it would work outside a lab is undecided, and it may be that
it cannot.

**B15, the slow first translated run.** The first translated program in a boot can take
up to 233 seconds, and a first read up to 412, against 9 to 65 seconds later in the same
boot. Those numbers were taken on a machine at a load average of 130 to 198 with no
translation cache kept between boots, and the cost has **not** been split between the
translation itself and simply being starved of processor time. So the honest statement is
that nobody yet knows how slow translation is, only that the first run is slow on a busy
machine.

**B12, daemons that run but do not serve.** Of the job labels on the furthest root, a
minority ran during the boot measured, and fifteen exited with a nonzero status; the
causes of twelve of those have not been read. This is the largest pool of unexamined
failure on the project.

**B5, fork safety.** 15,500 forked children in a guest at 4 virtual processors: none
hung, none produced a wrong result, no guest panic, and the thousand that died did so
where the native program dies the same way. That is a real result. It has not been
repeated at 8 virtual processors under heavy host load, which is where the original
failure was found, so it is not closed.

## Accepted-risk records

<!-- generated:gaps-risks:start -->
Every gap is judged by three questions: what the fix costs, whether the gap arises on the macOS 27 path at all, and whether a general translation route would close it along with others. The project's rule is also to compare how Rosetta, Wine, QEMU, FEX-Emu and box64 handle the same thing, and to copy them where they agree. Most records carry such a comparison, but not all: some were judged not to be translation gaps (a value the boot loader supplies, a limit of the project's own test script), several of the newer ones still owe it, one of the older ones until its cause is read, one has no comparison field at all, and at least one says outright that no translator was compared. The comparisons are in the project's private working notes, not in this table. Where the project's behaviour equals Apple's own, on the hardware macOS 27 ships on, and being stricter would be optional, the project matches Apple rather than being stricter, and records the case as bug-for-bug compatible with Apple.

The risks table is a selection: 88 rows drawn from the project's register of 144 records. Related records are combined into one row (for example, eight path-rewriting corner cases are one row). Which records were left out, and why, is not recorded here.

| Who decided | Records | What that means |
|---|---|---|
| accepted by the owner | 7 | the project owner accepted the risk, often as interim |
| bug-for-bug compatible with Apple | 1 | the owner accepted it because it is what Apple's own system does, on the hardware macOS 27 ships on (the term is Wine's: it aims at "bug-for-bug" compatibility with Windows); a stricter choice was possible and was declined, and the record is looked at again if Apple changes. Never used where the project is looser than Apple |
| direction set by the owner | 2 | not accepted as a gap; the owner chose the fix |
| unfinished work | 32 | not accepted by anyone: a difference from a real Mac, or a fault, that is still to be closed |
| project default | 11 | fails loudly and loses nothing, so the project accepted it by its own rule; the owner may overturn it |
| pending the owner | 14 | could fail silently or loosens a policy, so only the owner may accept it; not yet decided |
| fixed | 12 | the fix was built and measured |
| retired | 9 | the thing it was about is no longer used day to day |

<details>
<summary><strong>Analysis tools</strong> &mdash; 3 records</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-06 | The string cross-reference tool matched raw bytes and could name a call site that is not one | fixed | The tool now covers a file's code fully. |
| G-14 | A jump table with no recognised dispatch is not decoded | accepted by the owner | Filled from Ghidra's switch recovery since. |
| G-15 | Two places the cross-reference tool reports a lead rather than a fact | project default | &mdash; |

</details>

<details>
<summary><strong>App Sandbox</strong> &mdash; 1 record</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-73 | macOS's library validation refuses the translator's App Sandbox library (patch AA) in Apple's own platform programs, so that fix does not run there | unfinished work | It has no effect on programs without a sandbox. In Apple's own sandboxed programs the program then enters its sandbox twice, the kernel refuses the second time, and the program ends. Fourteen of Apple's arm64-only apps are both marked for this check and sandboxed, which brings this about (read), and iPhone Mirroring (2 boots), Messages and Maps (1 boot) ended soon after their start; with Apple's arm64e lsd, which starts such extensions, one of Music and a widget of Podcasts end the same way. Tried with macOS's check switched off, a throwaway test, macOS logged for all 13 apps opened that it would have refused the library; twelve of them stayed open for the 30 to 60 seconds each was given, and none had drawn anything in a window (1 boot). Tried with the library signed by the lab's key and the check on, eight apps were given five minutes each: Passwords and Photos drew their first page, Freeform a welcome sheet that is black at the bottom and has no button, and Home its background picture; Messages, Maps and News opened no window, though News drew its menu bar; Books stopped (G-56) (1 boot). With the push daemon taken away, Maps, News and Home drew windows and Messages went on (B29). That signing is not in test base 4. It rests on the lab's key (G-74), so a user install could not use it; there the translator itself would have to answer the second request. iPhone Mirroring is out of reach either way: once open it shows Apple's own message that it needs Apple silicon or a T2 chip, as its code does for this Intel model, and quits; beyond that check it would want a certificate from a Mac's own security chip and a direct Wi-Fi link (read). |

</details>

<details>
<summary><strong>Apple programs that stop</strong> &mdash; 2 records</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-77 | corespotlightd stopped on a fault about 10 times in 20 minutes in the login boots read for it, and hybridsearchd stopped too, so search inside apps probably finds nothing | unfinished work | corespotlightd asks for a setting that Apple's x86-64 library cache does not have and the arm64 build of the search library does. On-screen search was tried in one boot: its window opened and it listed an app; whether it finds text inside a note was not read. |
| G-78 | softwareupdated and diagnosticd have stopped in several login boots, and early crash reports are lost | unfinished work | softwareupdated's stop happens under the translator; recompiled, it stayed up in the boots read for it (3 boots), and in two of them it filed a report about itself and went on running. diagnosticd stops itself once in some boots, on older set-ups as well; why is not read. |

</details>

<details>
<summary><strong>Apple's kernel</strong> &mdash; 2 records</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-01 | An early commpage mapping was never torn down, leaking two entries per process | fixed | The owner chose the proper fix: the commpage now has a real map entry. |
| G-02 | That fix widens each 64-bit task's maximum address, adds a commpage map entry and keeps a port | accepted by the owner | Not in effect on the project's own kernel, which every login boot uses; it matters again only with Apple's 27.0.1 kernel. |

</details>

<details>
<summary><strong>Boot loader</strong> &mdash; 3 records</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-04 | A kext the boot loader injects that fails to link is silent | accepted by the owner | Interim, with the cause worked in parallel. |
| G-48 | With one device-tree property made, kmutil still stopped at the second | fixed | &mdash; |
| G-75 | macOS 26's boot loader finds no root-hash file and goes on, so the start-up check of the system volume's seal is off in the test guests | pending the owner | 27.0.1 ships no x86 boot loader. That is the state of test bases 1 to 4, and of 5 under OpenCore. Whether the project's own start-up loader, which test bases 6 and 7 start by, leads to that check has not been read. |

</details>

<details>
<summary><strong>Exec route</strong> &mdash; 5 records</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-34 | With the exec option on, a native process may register a signature form Apple's Intel kernel would refuse | bug-for-bug compatible with Apple | Matches Apple's kernel on Apple silicon, where macOS 27 ships: from Apple's published source, it accepts code-signature pages of 4 KiB or of the kernel's own page size, from every process. On Apple silicon that page is 16 KiB, which is the page size a native process reads there; the source does not fix it. Apple's Intel kernel accepts 4 KiB only, so the match is with the Apple silicon kernel, not the Intel one. A stricter kernel was built and not adopted: it would refuse a registration one of Apple's own drivers makes on every boot checked (four). Nothing wrong measured. |
| G-35 | The runtime writes the engine's stack below its own frame, past a very small stack | project default | &mdash; |
| G-36 | The exec route trusts the translator runtime by its fixed path, a lab policy | pending the owner | To be pinned at a release, together with the translator it starts and that translator's settings files. |
| G-37 | A circular wait at exec could freeze the boot | fixed | &mdash; |
| G-47 | With 27's own amfid in place, a check of the translator runtime had no answer and amfid did not start | fixed | Apple's 27 amfid ran all boot in 23 login boots. Why it did not start in the earlier boot was never read. |

</details>

<details>
<summary><strong>Graphics</strong> &mdash; 4 records</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-09 | Skipping a compositor assertion in live memory | retired | Replaced by an on-disk edit (G-33); the real fix is a GPU path. |
| G-10 | A live-memory fix to the display-state mismatch | retired | Developer-only since the on-disk edit. |
| G-33 | An on-disk edit to Apple's cache could be silently wrong on a later build | pending the owner | Recommendation: accept, with the per-build check, which boots each built image once. |
| G-80 | Without a Metal device, which the test bases have not, Apple's arm64 Core Image gives a translated program that asks in the usual way no drawing context | unfinished work | Preview is the case met: a white window and no error on screen (2 boots). Apple's x86_64 build goes on in software, which is why the icons are drawn. The arm64 build, asked expressly to draw in software, drew the right colours in a small program. A small library that asks so for Preview gave it the context, and the window stayed white all the same, so there is a second cause behind this one, not found yet (1 boot). Photos, Freeform and others are inferred to be open to it. In a separate trial, with an earlier form of the Metal layer, for which the processor draws, the picture stayed on the screen in two openings (1 boot). No test base holds that layer (docs/components.md, Metal device). |

</details>

<details>
<summary><strong>Image checks</strong> &mdash; 1 record</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-05 | The image verifier could not tell 'never placed' from 'wrong path asked' | fixed | Run again for test base 2, from a listing of its image: every difference on the system and Preboot volumes has a record. A few things there, part of the Data volume among them, were not read. |

</details>

<details>
<summary><strong>Kernel-side tests</strong> &mdash; 1 record</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-42 | The spec generator refused a function that stores a stack address | fixed | &mdash; |

</details>

<details>
<summary><strong>Kext adapter</strong> &mdash; 1 record</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-43 | A proof that a global has no setter scans direct stores only | project default | &mdash; |

</details>

<details>
<summary><strong>Lab signing</strong> &mdash; 1 record</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-74 | In the test guests, anything signed with the lab's key counts as Apple's own | accepted by the owner | Accepted for the test guests only; a public release would need its own decision. By design, for the recompiled programs (B1). Not something a user install could rely on. |

</details>

<details>
<summary><strong>Link tools</strong> &mdash; 18 records</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-17 | Four calling-convention corners: narrow or floating-point stack arguments, narrow results of unknown width, aggregates the two ABIs place differently, a native caller's stack arguments | pending the owner | Silent if hit. Counted over the first 20 recompiled programs: narrow results were found at 8 sites and read as harmless. That was wrong for one kind, a yes-or-no result with other bits set beside it: it made a recompiled icon agent refuse every client (1 boot; docs/boot-programs.md), and 41 of 108 programs read that way test such a result the same way (read in their code; no other was seen going wrong). The tools now read how wide a result is from Apple's own code, and mark it where that code does not show it. Four recompiled programs in use could take no for yes. Three of them (launchd, remoted and powerexperienced) have been linked again, and test base 4 has the new builds. In the fourth, cc_fips_test, it is harmless. One more shape of the third corner occurs and has its own record, G-76. |
| G-18 | Async Swift calls are refused | project default | &mdash; |
| G-19 | An unknown native pointer called with every register sees one register's value | project default | &mdash; |
| G-20 | The smallest lifted functions are entered through a trap | project default | &mdash; |
| G-21 | Call-site screens see only straight-line code; a variadic function behind a pointer; capped argument copies | pending the owner | Counted over the first 20 recompiled programs: none occurs in a harmful form. |
| G-22 | Refusals the review added, the replay oracle's view of selectors, undeclared imports passed a stack address | project default | &mdash; |
| G-23 | Objective-C classes defined in the lifted image | fixed | &mdash; |
| G-24 | Weak symbol coalescing takes the loaded library's definition | pending the owner | Counted over the first 20 recompiled programs: does not occur. |
| G-25 | A category property redeclaring a native class's own keeps the class's attributes | pending the owner | Counted over the first 20 recompiled programs: does not occur. |
| G-26 | Three Objective-C residuals that fail loudly | project default | &mdash; |
| G-27 | Commpage fields shared by name use the running system's values; long double and large struct varargs read wrongly through a converted va_list | pending the owner | Recommendation: accept. Counted over the first 20 recompiled programs: the first occurs at 11 places and means the same on both, the second does not occur. |
| G-28 | A commpage access that bypasses the load callbacks; the CPU number answers with cluster 0 | project default | &mdash; |
| G-29 | An import variant bound to the wrong symbol | fixed | &mdash; |
| G-30 | A native va_list passed into a lifted function; an undeclared import only called through a pointer | pending the owner | Recommendation: accept. Counted over the first 20 recompiled programs: neither occurs (one class not read). |
| G-31 | What reading Apple's x86_64 code for a private import's convention cannot see | pending the owner | Recommendation: accept. |
| G-32 | Private imports that route leaves refused | project default | &mdash; |
| G-76 | A struct passed by value from native code into a recompiled program's own Objective-C method arrived wrongly, with no message | unfinished work | Fixed in the link tools and tested off the boot; no boot has shown a fixed method at work yet. |
| G-79 | An error (a C++ or Objective-C exception) in a recompiled program ended the program, even where Apple's code catches it | unfinished work | Built: errors now pass through recompiled code and are caught in it, with Apple's own x86_64 code deciding who catches. Shown on an Apple silicon Mac under Rosetta 2 (34 of 34 tests), not in a boot. The newest builds of the recompiled programs in use are linked with it, but five of the 29 were turned into C before it, and an error still ends those. Of the 98 programs counted for it, 27 have code that catches errors. |

</details>

<details>
<summary><strong>Network</strong> &mdash; 1 record</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-39 | Some boot recipes still inject macOS 26's vmxnet3 driver | project default | The login boots use 27's own virtio network driver. The boot-loader images of the test bases no longer carry the macOS 26 driver; some other boot recipes still do. |

</details>

<details>
<summary><strong>Platform</strong> &mdash; 3 records</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-52 | Every way programs run here needs Apple's x86_64 libraries, which macOS 27 ships for Rosetta and a later release may drop | direction set by the owner | Native and recompiled programs load them; the translator itself starts on Apple's x86_64 dyld and libSystem. macOS 27, the target, ships them, and 27.3 still does. Apple has said general-purpose Rosetta stays through macOS 27 and only a subset after. The owner has decided that the finished system is to need none of them (docs/roadmap.md). The first step, a translator that needs no x86_64 user space, is not started. |
| G-84 | The guest does not say which Mac it is | direction set by the owner | What hangs on it: Apple's push daemon ends itself, and the programs and the login that ask it a question wait (B29); About This Mac shows Unknown. The owner has chosen the name of Apple's own virtual Mac, with the names of other Macs kept ready. Two boots have had that name, and none of the test bases does yet. |
| G-85 | With the open-source platform driver in place of macOS 26's nine kexts, settings that macOS writes into the machine's firmware are gone after a restart, the power button does nothing, and Sleep cannot work | unfinished work | In the two boots read for it, before and after a restart, macOS wrote nothing there that would be missed (1 start). The guest is still set to sleep after ten idle minutes; what it does then with this driver has not been tried. |

</details>

<details>
<summary><strong>Sandbox</strong> &mdash; 3 records</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-03 | With the borrowed macOS 26 Sandbox kext, profile loading is bypassed, so services run unsandboxed | retired | Gone on the 27-only root, which uses 27's own recompiled kext; accepted as interim on the hybrid and bridge images. |
| G-41 | Bridge-root boots run the borrowed kext with its bypass, and one stopped on a 27-format profile it cannot read | retired | That root is no longer used. |
| G-45 | The recompiled Sandbox kext ran only on Apple's kernel | fixed | Built against the self-built kernel and booted, 2 of 2. |

</details>

<details>
<summary><strong>Saved translations</strong> &mdash; 4 records</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-69 | A program sandboxed at its start cannot use the saved translations, so it translates again on every run; where its profile forbids run-time code, it runs in the slower interpreter | unfinished work | Costs time and memory. sandboxd is one; it answered every sandbox request counted in one login boot (61 of 61). |
| G-70 | A program that waits for all its children also waits for the translator's background builder | unfinished work | Newer source takes the builder out of the program's children; a second thread can still meet a short-lived helper. Its full tests and a boot are still to come. |
| G-71 | A mapped translation file (patch AF) changed in place changes the programs that have it mapped, and a program that turns on strict code signing for itself later already has unsigned pages mapped | unfinished work | No code-signing refusal or kill was seen in the 6 login boots with the mapping that were read for it. |
| G-72 | No store of saved translations has a size limit, and each user and sandbox container keeps its own | unfinished work | Disk and memory only; never a wrong result. |

</details>

<details>
<summary><strong>Self-built kernel</strong> &mdash; 5 records</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-44 | One sanitizer query always answers 0 | unfinished work | It differs from Apple's kernel. No program that asks is known in the guest. |
| G-46 | Recompiled launchd aborted without a sysctl 27 registers | fixed | The recompiled launchd is process 1 in every login boot on the kernel that registers it. The cause was not isolated by a control boot. |
| G-51 | A translated process may raise its own memory limit, by up to 64 MB | pending the owner | It loosens a kernel policy. The program it was made for no longer needs it; a login boot without it comes before the decision. |
| G-86 | A network rule that names a program only by the name in its signature, as macOS 27.2 and later are said to write, has not been tried here | unfinished work | Not seen on 27.0.1, the target: the one program of 27.0.1 found to write these rules always gives the app's number as well (read in their code; whether another program writes some was not looked at). The logs of 4 boots show no refusal of the local network, though the guest has little to talk to there. In 27.2 Apple's kernel checks the names in a second pass, after certain refusals. That 27.2 and 27.3 write rules with the name alone is the word of xnulinux and Snapdragon-Hackintosh, which mended their kernels for it (UPSTREAMS.md). Apple's 27.0.1 kernel and this project's kernel before the change counted such a rule for every program. The kernel in use follows Apple's 27.2. No such rule has been tried in the guest. |
| G-87 | Some of the x86_64 libraries macOS 27 ships, made for Rosetta, use memory addresses that a real x86 processor refuses | unfinished work | Loud: the program ends. Anathema, hao and Blade Native 27 let their kernels carry such an access out (UPSTREAMS.md). Here no case was found in 716 crash reports of test boots, but none of them opened a map in an x86_64 program. In the 3,918 libraries, read through by a tool, the place where such an access is likely is VectorKit, which draws maps: 220 places in 22 functions. Two of the other projects met it in Maps. A kernel change that carries them out is written and has not been booted. |

</details>

<details>
<summary><strong>System protection</strong> &mdash; 1 record</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-88 | macOS's own protection of system files, System Integrity Protection, is open in the test guests, although macOS reports it as on | unfinished work | Silent. On a Mac not even a program running as root can change the files and folders Apple protects. In these guests it can, wherever the volume can be written: root made a file in a protected folder, /Library/Apple, where a real Mac refuses (2 starts, one of them with two builds of the Sandbox extension). So nobody should take such a guest for as closed as a Mac: a program that becomes root, or a mistake made as root, can change protected system files and nothing says so. What still holds: the system volume is mounted read-only, ordinary file permissions count, and the Sandbox rules of single programs are enforced. By reading Apple's code, more hangs on the same answer: folders that only their own program may read, protected firmware settings, and the guard over installed apps. The cause is how this project starts its guests, which it does so that Apple's signature check accepts the project's own key (G-74). That root is let in is not the doing of the recompiled Sandbox extension: its answer at this point was compared with that of Apple's own code for 204 kinds of operation, and all agree. Found on a copy of test base 6; test base 7 starts the same way, and the older bases have not been asked. Started another way, a guest is closed as a Mac is at this point, but not yet reliably. A copy of test base 6, with most of 27.3's extensions, was started so twice, and nobody logged in. Both times it came to the login window, and root was refused in /Library/Apple: making a file, and changing the folder's times and its mode. A guest started the usual way beside it allowed all three. In the two started the other way a few other kinds of protection, which are closed on a Mac, stay open all the same, by the kernel's own answers. One of the two came to the login window again after a restart, and was shut down. In the other the kernel stopped after the restart, in the recompiled Sandbox extension, in its protection of installed apps. The usual start switches that part off, so it had never run in a guest before. Until this fault is mended the default disk starts the usual way and stays open. In both tries Apple's signature check and the kernel's half of Gatekeeper were kept no stricter than in the test bases. Left to set themselves, they let no login window come: the kernel ended launchd (1 try). |

</details>

<details>
<summary><strong>Tests</strong> &mdash; 1 record</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-38 | A test script step that could trigger that wait by its own order | fixed | Closed with G-37. |

</details>

<details>
<summary><strong>Translator</strong> &mdash; 2 records</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-49 | A check-then-store race in the guest-memory write fallback | retired | That code was replaced by patch Y, in which the kernel does the copy. |
| G-50 | A shared slid-cache file changed in place, in a part this process does not sample | pending the owner | Could give a wrong result silently. |

</details>

<details>
<summary><strong>Translator identity patch M</strong> &mdash; 2 records</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-16 | Three ways a translated program's view of its own signature could still differ | retired | Patch M is in no build now in use: the project's kernel answers with the program's own identity. |
| G-40 | At boot the first spawn of one daemon gets no answer from a framework check, falls back and crashes | retired | Patch M is in no build now in use. |

</details>

<details>
<summary><strong>Translator patch L</strong> &mdash; 1 record</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-13 | Four descriptor or rename races between a check and the call it guards | accepted by the owner | Cannot arise where the translator runs at 27's real paths, as it does in the login boots. |

</details>

<details>
<summary><strong>Translator path patch H</strong> &mdash; 1 record</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-11 | Eight corner cases where path rewriting still differs from the kernel (link budgets, check-then-use, long joined paths, effective ids, searchability) | accepted by the owner | Documented coverage gaps. They cannot arise where the translator runs at 27's real paths, as it does in the login boots. |

</details>

<details>
<summary><strong>Translator sysctl patch K</strong> &mdash; 1 record</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-12 | Five corner cases in sysctl answers (bad buffers, unlisted hardware names, name normalisation) | accepted by the owner | One is now fixed, but for two lookups. |

</details>

<details>
<summary><strong>Translator, differences from a Mac</strong> &mdash; 19 records</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-53 | A translated program is told two memory page sizes: 4 KiB on the system's common page, 16 KiB by the usual calls. Memory calls on part of a 16 KiB page act on 4 KiB | unfinished work | 18 of 20 cases measured on an Apple silicon Mac differ from a native program: old bytes left where zeros belong, a smaller guard page, success where a Mac refuses. No failure on the boot path has been traced to it, and no boot has looked. |
| G-54 | A program that frees 4 KiB inside a 16 KiB page leaves a hole that other memory can fall into; freeing the whole range later destroys that memory. A Mac refuses the first call | unfinished work | Silent. Seen in a test on an Apple silicon Mac, in 8 of 24 rounds; not looked for in the guest. Since patch AL the translator gives memory in whole 16 KiB pages where it could reserve an area of its own; what a program did not ask for of its last page goes when it frees the memory. |
| G-55 | When translated code faults, the program ends; a handler it installed for that fault does not run. An instruction the translator does not know ends it too | unfinished work | Loud. No unknown instruction was counted in the two login boots read for it. In a later one Notification Center met one and ended 105 times in 27 minutes; the build that new boots are prepared with knows it (docs/translator-patches.md, AN). |
| G-56 | Suspending a thread reports success and does nothing | unfinished work | Mended by patch AP, which is in the test bases from 5 on; the builds before it have the fault. Silent: the caller may read or move memory under a running thread. A second case is a thread that wants to stop itself: when a program drops an error, Apple's code leaves a thread behind that puts itself to sleep for good, and here it never sleeps. In Contacts such a thread kept a processor busy to the end (1 boot). Its neighbour is met: a program may not read the registers of its own threads either, and Apple's JavaScript engine needs both to clean up its memory. Books stopped there 59 seconds after its start (1 boot; read in its last log line and in the translator). That one is loud. Every translated program that runs JavaScript inside itself is inferred to meet it. |
| G-57 | When a translated program starts an arm64-only program that should run as root, the new program keeps the caller's identity | unfinished work | Three such files are on 27.0.1's system volume. Only seen in code so far. |
| G-58 | Some programs are still started by re-launching the translator: a sandboxed program's children, a path spelled in an unusual way, and a few more cases. Other programs then see the translator's signature and rights instead of theirs | unfinished work | What is left after patch AC (B26). |
| G-59 | For a file holding several ARM versions of a program, the kernel and the translator can choose different ones | unfinished work | Silent: one version's code runs under the other's identity. |
| G-60 | A program is told its real path, not the name it was started by | unfinished work | Silent. One case is known: macOS starts seedusaged with a word where the name stands, the word is lost, and the program does not see that its job is a one-time one. Recompiled, it does. |
| G-61 | An argument, or an environment entry, that is not valid UTF-8 text stops a program at its start | unfinished work | Loud. Not seen in a boot. |
| G-62 | A program and the translator share one set of file numbers, so a file can get another number than on a Mac, and two rare starts can hang or open the wrong file | pending the owner | No failure seen in a boot. |
| G-63 | An exit can be reported one event late, and re-enabling a watch can give two events where a Mac gives one | pending the owner | Neither has been seen in a boot. |
| G-64 | Kernel events the translator collects early can be lost or held, and a few rare event calls get other answers than on a Mac | unfinished work | Mostly silent. One case was seen, and it was loud: FaceTime ended 20 seconds after its start, because one answer was given to it twice and another never (1 boot). That is mended in patch AT: FaceTime then opened, showed its sign-in window and stayed (2 boots). Still open beside it: an event held back for a program is delivered even when the program has cancelled its source in the meantime; no case of that is known. |
| G-65 | Some ways of replacing code still leave the old translation in use: plain unmapping, overwriting without the cache flush ARM asks for, and a fork in the moment of the change | unfinished work | Silent. What is left after patch AJ. Not seen in a boot. |
| G-66 | Under a sandbox profile that lists the allowed system calls, a forked child is refused the event queue the translator needs, and stops at its first use of Apple's dispatch library | unfinished work | Loud. What is left after patch AB (B25). |
| G-67 | Questions about executable memory get the x86 host's answer | unfinished work | libffi's closures would refuse such a page (read in its source). No program in the guest has been seen to meet it. |
| G-68 | ARM code with Apple silicon's clock rate built in computes wrong times here, by a factor of 41.7 | unfinished work | Swift's timers are the case that was met (B27). Read since: the rate is also built into Apple's arm64 sound libraries (CoreAudio, AudioToolbox and others), two libraries for sensor timing and a tool for Apple's graphics chips. Of the 100 programs that ran translated in one login boot, 92 were read and none has it built in. Sound in translated programs has not been tried. |
| G-81 | While a program has very small numbers taken as zero, translated code does not report that an operand was, and reports such a result as rounded as well | unfinished work | Silent, in patch AR. Interpreted instructions report it right. Nobody in Apple's 27.0.1 libraries asks for the first report, and whoever asks for the second does not use that setting (read in their code). Intel's processors tell neither, so the mend would be a test at every such instruction. QEMU's model is right here. |
| G-82 | The flags of floating-point work read as zero in a crash report or by another program, when the program itself never looked at them | unfinished work | Harmless and silent, in patch AR. |
| G-83 | The registers of a thread whose bad memory access waits for the program's own handler are refused | unfinished work | Loud, in patch AP: a program with a crash reporter of its own writes its report without the crashing thread's registers, and waits a second for each question. Before, the same was refused at once. FEX-Emu and QEMU can work the registers out. |

</details>

<details>
<summary><strong>Userland</strong> &mdash; 2 records</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-07 | An in-image import rename to let the plug-in daemon link | retired | Dropped from boot recipes; plug-ins will use 27's own daemon under translation. |
| G-08 | 36 message ids in 27's disk-arbitration client renumbered to match macOS 26's daemon | retired | No longer in use: 27's own daemon runs instead. |

</details>

<sub>Generated from `data/gaps.json` by `scripts/render.py`. Data and generated tables: [CC0-1.0](../LICENSE-CC0) (public domain).</sub>
<!-- generated:gaps-risks:end -->

### How to read this list

The **who decided** column is the point. A record marked *project default* is one that
fails loudly and loses nothing if it is hit, so it was accepted under a standing rule
without being escalated; anything that could fail *silently*, lose data or loosen a
security policy has to be accepted by the project owner personally, and until it is, it
sits as **pending the owner**, or as *unfinished work* where the plan is to close it. Leaving
a silent one open for good would still be the owner's decision. The pending and unfinished
ones are therefore the interesting rows: nobody has signed them off.

Several records are marked *fixed* or *retired* rather than accepted. Those are kept
deliberately. A gap that was accepted, then turned out to be a real defect and was fixed,
is evidence about how well the accepting is being done, and deleting the row would remove
that evidence.

### What is not in this list

- Gaps nobody has thought of. The list is bounded by what review has reached, and the
  review is mostly the project's own, with some cross-checking from other sources.
- Anything about the host machine or the lab it runs in. This page is about the guest.
- Exact code locations. A record says what could go wrong and what the fix would be, not
  where to find the line.
