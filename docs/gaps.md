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
11 closed, 12 narrowed or being fixed, 4 open with no fix under way.

|  | Wall | State | Evidence | Notes |
|---|---|---|---|---|
| B1 | Identity of a program under translation | done | measured | The kernel's exec option gives an arm64e program its own Apple identity. For a recompiled program that must be a platform binary, a lab key is trusted through Apple's developer trusted-key mechanism; how that would work in a user install is undecided. For an arm64-only program that a translated program starts itself, only with patch AC, which hands the start to the kernel; builds without it, and the cases AC keeps on the old re-launch, still give such a child the translator's identity: B26. |
| B2 | No Data volume beside 27's system volume | done | measured | The volume group id was written offline; a real volume group boots. |
| B3 | Mounting the Preboot volume needs an arm64e-only program | in progress | measured | Closed by a 945-byte stand-in script; lifting 27's mount would retire it. |
| B4 | No x86_64 Sandbox kext for 27 | done | measured | 27's own Sandbox kext, recompiled, boots and enforces. Inside it: network-outbound rows are no reading, a sysctl deny is not closed, and ten deny pairs against real 27 are undecided. |
| B5 | fork safety under translation | in progress | measured | 15,500 children at 4 vCPU: none hung, none wrong, no guest panic; the 1,000 that died did so where the native program dies the same way. 8 vCPU under heavy host load not retested. |
| B6 | pid 1 from 27's own launchd | in progress | measured | Works on the furthest configuration (3 boots); also in the default test bases, each one standalone disk image (2 test boots each). Whether the lab trusted-key route stays is the owner's decision. |
| B7 | Display-state mismatch and the backdrop abort (hybrid image) | done | measured | Both are small byte edits on disk, found by pattern per build. One risk, that an edit could be silently wrong, is the owner's to accept. |
| B8 | No GPU | not started | measured | Below the main line. A software Vulkan compute test passes in the guest. |
| B9 | Building the kernel collection with 27's own tools | in progress | measured | Still macOS 26's kmutil in a recovery guest. 27's kmutil runs under translation but has not loaded a kext. |
| B10 | 27's own logd | in progress | measured | 27's own logd and logd_helper run translated on the furthest configuration, exit status 0 in 3 of 3 boots. Reading messages back through the translated logd is measured only on other configurations (2 of 2), not yet on this one. Recompiled x86-64 builds of both ran through one whole login boot in place of macOS 26's, one process each, and all 4 test messages sent were read back (1 boot). They are not yet the login boots' default: that waits for the same result in a second boot. |
| B11 | 27's own amfid | in progress | measured | Runs and stays up (4 boots of the furthest configuration). In one boot it refused an ad hoc signed program carrying a restricted entitlement; an edited-signature test did not discriminate, so validation is partly tested. A recompiled amfid has not been linked with the current tools. On the display test overlays used for login boots, macOS 26's x86_64 build had been in place: it wrote 7 and 9 crash reports in the 2 boots read, after calling a method that 27's code-signing framework has renamed. Apple's 27 amfid is back there, named for a translator build carrying patch S (which build ran it was not read directly): one process all boot, no crash report, and no kernel line of a code-directory check finding its server gone (3 login boots; 11 such lines in a boot before); one process all boot and no crash report again in a fourth login boot there, a measuring boot (1 boot). The current default test base still carries the macOS 26 build: the 6 amfid crash reports of its first login boot name it, and its later login boots with it wrote 6, 7, 5 and 7 (which build they name was not read), with 12 such kernel lines in one. In thirteen login boots on overlays of that base, Apple's 27 amfid was put back and named for each boot's default translator build (the fork branch's tip with AD; then that with AE; then the combined build with AE to AH; then the combined build with AE to AI, in four boots; then that with AJ, in three; then a local build with AK, in one; then AK with its fix, in two): one process all boot, no crash report and no such kernel line (13 boots). |
| B12 | Daemons that run but do not yet serve | in progress | measured | In one boot, before 27's own amfid replaced macOS 26's, 126 of the 411 labels in launchd's job table ran and 15 had a nonzero status; causes of 12 of them are unread. |
| B13 | DEVELOPMENT build of the self-built kernel | not started | measured | Boots; core daemons end themselves in a loop. |
| B14 | A circular wait at exec that could freeze the boot | done | measured | Read from kernel stacks in five boots; removed in kernel 1.4.3, with a follow-up fix in 1.4.4. |
| B15 | The first translated run of a boot is slow | not started | measured | Up to 233 s and 412 s for a first read, 9 to 65 s later, on a host at load 130 to 198 with no translation cache kept across boots. Not split between translation cost and starvation. |
| B16 | File flags lost on the Data volume | done | measured | Restored and read back, 14,024 of 14,024 flagged entries equal. |
| B17 | 27's sandboxd did not stay up under launchd | done | measured | Traced to a refused write to guest memory; a translator fix removed it for a hand-started copy in 2 of 2 boots, while in the second the launchd-started copy kept restarting (with a trace option the hand-started one lacked). That fix (patch X) had an open race and has been replaced by patch Y. On the display test overlays used for login boots, sandboxd ran on an older translator build that lacks patch U, so it was stopped at once when its own sandbox profile refused run-time code (17 crash reports in each of 2 boots read). Closed by naming it for a newer translator build carrying U: in that login boot launchd's sandboxd ran as one process all boot, never exited, wrote no crash report, and lived through the one refusal of run-time code its profile still made (by the interpreter fallback, inferred). It stayed up the same way, with no crash report, in 2 more login boots on 2026-11-26, the second on the build from the fork's public branch (its use for sandboxd there is inferred from its setting), and in a measuring login boot after them (1 boot). Whether all its answers are right has not been read. In eighteen login boots read for it on the current default test base no sandboxd crash report was written; named for each boot's default translator build (the fork branch's tip with AD; then that with AE; then the combined build with AE to AH; then the combined build with AE to AI, in four boots; then that with AJ, in three; then AK with its fix, in two), it ran as one process all boot (12 boots). In one more, on AK as first built (docs/translator-patches.md), it did not stay up: it exited with status 1 at every start, 557 starts by the end (1 boot). Its sandbox refused a call the translator had added to read the flags of the program's file; that this is what stopped it is inferred from the order of the refusals and the translator's source. The fix leaves that call out in a sandboxed program. The login boots now use the fixed build; the default test base itself does not. Which build it ran on there was not read in any of them. |
| B18 | The 240-second registry stall and the HID driver extension | in progress | measured | An arm64e-only DriverKit serial extension, whose kernel side (com.apple.driver.driverkit.serial) had no x86_64 build in the boot collection, keeps IOUserResources from ever matching (the mechanism is inference; the fixes are measured). Two fixes work: Apple's x86_64 IOUserSerial.kext from the Kernel Debug Kit added to the boot collection (4 boots), or the extension moved out of the scanned folder (7 boots). With either, the registry went quiet in every boot, and no stall line or hidden disk was seen in any boot that counted them. With the registry quiet, 27's own DiskArbitration served the scratch-disk round in 7 of 8 boots counted. The project's default test bases carry the first fix (2 test boots each); most rows of this record predate them. The HID extension's crash at start is fixed in 3 boots (docs/boot-programs.md). Keyboard input typed at the login window has reached it in each login boot since (B21); pointer events reached the HID queue in earlier boots, and after a login clicks have opened controls (the Apple menu in 3 boots, a Finder window from the Dock in 7; milestone L7). Both written up for other projects: docs/notes-for-liberator.md. |
| B19 | A launchd-managed sshd on the furthest configuration | not started | measured | Logins so far are to a debug sshd the test payload starts. |
| B20 | Stopping a service panicked the guest | done | measured | The recompiled launchd exited when it stopped a service, and the kernel panicked (1 control boot). With the fix: 0 panics in 2 boots; in one, launchd waited its 10 s exit timeout, then killed a service that ignored the stop request, and stayed pid 1. |
| B21 | No login window on the display test overlays | done | measured | Closed: the login window appears. In six earlier boots, WindowServer stayed up and in 5 of them showed the boot progress window (the sixth stayed on the text console), but no login window appeared. Whether it appears looks like a race: SecurityAgent has to show its window before the guest's display goes to sleep, and once the display sleeps nothing redraws it (inferred from one boot's timing, in which SecurityAgent logged that it was showing its window one second before the screens slept). The window was drawn in 2 of 2 boots of one set-up and 1 of 2 of another when nothing held the display awake, and in each of 40 later scored boots in which a login was typed. In one of those, on a very busy host, nothing typed reached the window's fields until the window was clicked: the login window had lost the keyboard to the menu bar's program, because the screen before it took longer to step aside than the login window waits (read in the guest's log; 1 boot). In 4 other boots, set up differently, it did not appear; the cause is read for some of them only. On the login line, every boot without a window (4, one of which may be among those 4) had a disk-management service crashing; with Apple's own disk-arbitration daemon in place of the recompiled one, the window appeared in all 12 scored boots (B22; docs/boot-programs.md, diskarbitrationd). What follows the login: B22. |
| B22 | No usable desktop after the first login | in progress | measured | After the first login, User Account Updater completes (29 boots, and not read in six more). In the 2 boots in which loginwindow then launched the first-login Setup Assistant, no pane of it appeared (in the first it was seen to become the frontmost app); the screen stayed black to the end of the boot and no Dock or Finder process started, the same final frame byte for byte in both. In the first the disk also ran out of space (B23); in the second it did not, so running out of space is not why. Marking Setup Assistant's record for the user complete beforehand did not stop it being launched (1 boot). Why no pane appears is not read. A per-user marker, placed by the test before the login, makes the updater skip Setup Assistant; the Dock, Finder, SystemUIServer and Control Center then start and are running, once each, at the last reading (28 boots; in one, the Dock as a second process that replaced the first). With the fix for app-sandboxed programs (B24) a menu bar and a wallpaper are drawn (19 boots; in six more, a menu bar on a plain white desktop with no wallpaper in any frame read), and since WindowManager stays up (B25, closed) a Finder window opens (25 boots) and TextEdit takes typed text (23 boots). What is still wrong, read in frames of those boots: at a first login the Dock is drawn late, first seen between about 10 and 55 minutes after it (26 boots) or, on a busy host, after about 85 and 94 (2), or not at all (1); in one login boot the Dock's first process never drew it, and a second Dock process, started in its place, drew it about 49 minutes after the login (1 boot; what it waited on, below); most app icons in a Finder window stay placeholders for minutes; Control Center opens with unnamed modules and no slider tracks, and About This Mac shows the model and chip as Unknown (2 boots); a box of old boot-console text covered part of the menu bar for a time (in at least 9 boots); the Dock's Safari tile is a question mark, Safari's files being in Apple's App cryptex, which these overlays do not mount (1 boot read). On the display test overlays, one measuring boot (1 boot; the earlier set-up repeated with nothing placed differently in the image, but with the agent traced and some of the test's logging dropped) read what the Dock waits on: the Dock's main thread sat for about 5.5 minutes, and on into its tile phase, after asking the user's icon-services agent (iconservicesagent) for something, and in all 8 readings of the Dock's ports over those 7 minutes the agent held a reply owed to the Dock, and from about a minute into them readings of the agent's own ports showed it waiting on no other service; once the agent's work ended it held none. The agent used about 310 seconds of processor time, 68% of it on one thread, most of it inferred to be its icon-image work, drawn without a graphics back end. In that boot the Dock was first seen about 10.5 minutes after the login, the earliest in its line (why is not read). spindump, which macOS 27 ships for arm64 only and so runs translated, was started again and again (13 processes in 26 minutes), each long run writing a file that spindump says means it may be stuck, about 80 seconds in, and no spindump report in 25 minutes; its 730 failures to read translated threads' registers come from the translator, which answered every such request with a failure. It used 15.7% of the guest's processor time while the Dock waited and 35.5% after. With a translator change that answers such requests (AG), a translated test inspector read another translated program's waiting threads' registers, but in that boot spindump's reads of threads' registers still failed (11,385 failure lines in its log; of the 8,112 in the part read, 3,551 were for translated programs and 4,552 for programs that do not run on the translator), it was started 34 times and left 31 of the files it writes when it may be stuck, and none of the reports it writes when it finishes was found (two reports named for spindump itself were found and not read; 1 boot). In eight later login boots with the environment change (AI, below) as well, spindump ran once all boot and logged between 4 and 7 live-process inspections, with no such failure line, so whether its reads of translated threads now succeed is not shown (1 boot each). On the current default test base, where the Dock came only after 35 minutes, by about 50, in the first two login boots and the guest's load stayed 5 to 10 times higher while it was used, the load is read: three network daemons (airportd, wifip2pd and searchpartyd) exit and are restarted about every 10 seconds all boot, the guest having no Wi-Fi hardware; on that base's default translator build each run lasts seconds, at many of airportd's exits the translator starts background work to rebuild its saved translations (read in its source; that the extra processes seen are that work is inferred), and many runs crossed their memory limit (inferred to be the runs that loaded a saved translation). With the translator's saved-translation cache turned off for those three, as a diagnostic, the load while the guest was used fell to the display overlays' level and the Dock was drawn within 15 minutes (1 boot). The fix meant is a translator change, not that setting (docs/translator-patches.md, AD): with it, paired with a control boot without it, the load while used was 22 to 52 against 366 to 838 and the Dock came after about 38 minutes against about 52 (1 boot each); in a later login boot with it the load while used was 52 to 73 and the Dock came after about 43 minutes (1 boot), and in two after that, with the changes after it, 45 to 88 and 27 to 40, with the Dock after about 42 and 27 minutes (1 boot each); in one more, with AI as well, the Dock came after about 27 minutes (1 boot; another guest shared the host, so its load and timings are not compared), and in one more again, with a lab edit to Apple's Swift runtime as well (B27), after about 49 minutes (1 boot; the host was shared again); with the translator's mapping of saved translations switched on instead (docs/translator-patches.md, AF), after about 21 minutes (1 boot; the host shared through the login and the Dock); and with the lab edit again, after about 18 minutes (1 boot; no other guest on the host). In four more login boots, with later translator builds (docs/translator-patches.md, AJ and AK) and no other guest on the host, the Dock came after about 24 minutes with neither the edit nor the mapping, after about 11 and 14 with both, and after about 38 with both while the host was busy with other work (1 boot each); in three with AK's fix and both, on a busy host, after about 94, 85 and 21 minutes (1 boot each); the second of these times is inferred from the colours of a frame, and in the first two the test opened the Applications folder before the Dock was drawn, which may have added to the wait by giving the icon-services agent more to draw. Most of that wait is paid once: at a second login on the same disk the Dock came within about 1 to 2 minutes (3 boots, two of them on a busy host), and by then the user's icon-services agent had used 1 to 5 seconds of processor time, against about 300 to 730 at three first logins (it did much of its work after the Dock was up, 639 to 2,108 seconds in all); the icons it drew the first time stay on the disk (that this is the saving is inferred). With a recompiled icon-services agent that handed out no icons to the user's programs, by a fault of the link tools (G-17), a first login's Dock came after about 4 minutes, on a busy host, with 17 of its 21 places empty (1 boot), which also says that most of the wait is for icons (inferred). What the Dock waited on in the two boots with the edit, as far as their kept logs go (2 boots): in both, the Dock, the user's icon-services agent and Finder started while the user's LaunchServices database was still being seeded, and before its first tile the Dock waited about 31 minutes in the first and 12 in the second, where the boot before the edit took 17 seconds for that step, while that agent worked through a backlog of LaunchServices record searches (inferred from their timing: in both, the wait ended within a fraction of a second of one of them). The kept logs show about 1,100 to 1,200 such searches in each of those two, in the boot with the mapping and without the edit, and in the next three (in the last of these the count stops about 40 minutes into the boot; later boots are not counted), against 16 in the boot before them all. So the 49-minute Dock is not shown to come from the edit or from that start order; the first of the two shared the host with another guest and the second did not, and whether that slowed the agent is not tested. In the first, the Dock's first process ended right after two of its listener check-ins were refused (how it ended is not read) and a second process drew the Dock; in the second, one process drew it with no refused check-in. Why airportd exits: at start Apple's airportd checks whether it is a launchd-managed job, and if the check gives zero, further checks can lead it to exit with status 1 (read in its binary); in the boot with AD in which the Dock came after about 43 minutes, its own log showed its start 431 times and never what follows that check, and every exit launchd logged for it had status 1, which fits that branch. A test program run as a launchd job in the same boot read managed when run natively as x86_64 and not managed when translated (as arm64e and as arm64), with launchd's service name in its environment both ways (1 boot). In two later boots the value launchd gave such test jobs was in each translated job's exec area while the jobs still read not managed, so it is lost after the exec, inferred to be in the translator's own start-up (2 boots); with a translator change meant for it (AI), translated test jobs read managed, as arm64e and as arm64, as the native one does, and airportd ran as one process all boot, never exiting, with no memory-limit crossing over the whole boot; in the comparison windows the crash reporter was started 35 times against 158 in the boot before, and the memory-exception reporter 5 times against 18 (1 boot). The same held in seven more login boots with AI, five with a lab edit to Apple's Swift runtime file (B27) and four with the translator's mapping of saved translations switched on (docs/translator-patches.md, AF; three had both, one neither): one airportd process all boot, no memory-limit crossing (1 boot each). In the two after those, with both, airportd again ran as one process all boot (2 boots). In the 2 login boots before the first with AI, airportd ran 469 and 486 times, every one of its exits in launchd's log window (128 and 130) had status 1, and it crossed its memory limit 273 and 566 times over the whole boot: in the first, not before about 33 minutes of uptime, in the second from the start; what makes that difference is not settled (1 boot each). Four other daemons (wifip2pd, searchpartyd, identityservicesd and imagent) stopped at start in libmalloc, which, by the translator's fault reports, could not find executable_boothash, a value the kernel passes to a new process and the translator did not pass on (read in the translator's source). With the translator handing it on (docs/translator-patches.md, AE), each of the four ran as one process that had not exited when last read, late in the boot, and wrote no crash report (12 login boots). searchpartyd, once running, logged a retry it describes as 30 seconds hundreds of times a second (read in the first of them), and late readings of its processor use were about 101%, 188% and 189% in the first three, 105% and 111% in the fifth, and 112% and 116% in the seventh (B27); in the other seven, with a lab edit to Apple's Swift runtime file, it logged no such retry and used almost no processor time (B27; 7 boots). About This Mac's Unknown model and chip are inferred to come from a model identity missing from the guest's firmware description, which also makes a daemon there abort (which identity the guest should present is pending the owner). The wallpaper: in the first login boot with that lab edit the picture was there until the Dock was drawn and the desktop was plain white from then on, and in the six later ones with it that were read in full no picture was seen in any frame read, while in the two latest boots without it the picture stayed in every desktop frame read (9 boots). In the five short boots, all with the edit, the desktop was black or white, but for one frame of a second login that shows the picture just before the desktop turned white. Whether the edit is why is not tested. In those five no menu bar was seen in any frame read either; why is not read. Boots of this line that showed no login window at all (4) each had storagekitd, a disk-management service, crashing; in the 5 that showed one, its last exit status was 0 (no crash report in the one of them read for it), and one more was void; with Apple's own disk-arbitration daemon in place of the recompiled one, the window appeared in all 12 scored boots (docs/boot-programs.md, diskarbitrationd). |
| B23 | The translator's shared-cache data fills the disk | in progress | measured | The translator's store of slid shared-cache data (docs/translator-patches.md, R) is kept per home directory, and macOS gives every sandbox container and daemon user its own, so the same files are copied into a store for each that uses it: in one boot 16 stores held about 9 GiB of cache files, mostly duplicated slid data, and the root's 51.5 GB container ran out of space. A fix keeps one root-owned store for every user (R2). In the login boots since, with it named for 81, then 97, then about 120 programs of the login session and the rest on another build, the lowest free space was 2.15, 2.33, then 5.71, 5.49 and 5.12 GiB; in the last three, four per-home stores (56 slid files) remained, written, where the writer was named, by programs on another build. In the next five login boots on the display test overlays it was 5.84, 4.55, 5.52, 5.51 and 5.04 GiB, and in the measuring boot after them 5.52 GiB, with three per-home stores left in each. On the current default test base, which uses it as the default translator, no per-home copies were found in its 2 test boots, which take no login; in its first three login boots the lowest free space was 6.24, 5.23 and 6.36 GiB and one per-home store of slid data remained in each (its writer not read), while the translator's other cached files were still kept per home. So disk use through a login with every program on the fix is not shown yet. That every user's processes trust root's copy is a lab policy the owner has not ruled on. |
| B24 | The session's app-sandboxed agents stop before their main function | in progress | measured | Four agents the session needs for its menu bar, notifications, AirPlay and wallpaper stopped before their main function, refused a second sandbox profile (239 crash reports in 1 boot); in the same boot the menu-bar agent's launches after the login failed earlier still, in the launcher, at a step of the test's own logging set-up (inferred), and a fifth app-sandboxed agent exited with the same status, at a point not read. Read in the logs and in Apple's code: the translator starts on Apple's x86_64 libSystem, whose start-up, seeing the program's App Sandbox entitlement, asked for the program's sandbox first; the program's own start-up then asked again, and the guest's Sandbox policy refused the second profile. In a stand-in test on an Apple silicon Mac running macOS 27.0.1, two such requests under the earlier translator were both accepted, so that refusal is not shown to match Apple. Native x86_64 app-sandboxed programs in the boot that showed the traps started and stayed up. With patch AA (docs/translator-patches.md) each process of the five asked once, under its own name, and none stopped there; four stayed up, and, with Setup Assistant skipped by the test's marker, a menu bar and a wallpaper were drawn (1 boot). Not closed: the fix is not yet given to every translated program, and programs seen on another build in that boot still made a request under the translator's name. In 8 login boots after it, each process of the five again asked once and all five were running at the end. |
| B25 | WindowManager kept crashing after the login | done | measured | WindowManager crashed soon after each start and was restarted. In the first login boots that ran it, it exited with status 134 again and again, the reason not read; in the next, with its error output captured, every crash followed the translator's refused reads of the program's own memory, and patch Z removed those (1,001 refused-read warnings across 125 processes, then 0; 1 boot each). It then died at a different point, a disconnect Apple's libraries treat as impossible: 9 times, after which it stayed up from its tenth start (1 boot); in the next boot it did not settle, and its run count reached 297 (1 boot). The cause, read in the second of those boots, each step in code or a log but the whole chain not watched live: WindowManager applies its own sandbox profile, Apple's, which lists the system calls it may make; the translator, imitating the kernel's thread pool for the program, creates kernel event queues, which the real program never does and the profile does not allow; the translator does not check that the call failed, and the failure surfaces as that disconnect. No Apple profile gives Rosetta extra system calls, and Apple's published kernel filters translated programs like any other. Closed by patch AB (docs/translator-patches.md), which makes the translator's event queues before the program starts, and so before it applies its own profile, and no longer takes a refused queue for a descriptor: in the 24 login boots since that were read for it (in the last 16 of them, that WindowManager ran with AB is inferred from the build it ran on), WindowManager ran as one instance all boot, with no crash report, and in the first 8 the collected sandbox lines (with a few short gaps) showed no refused system call for it (the first boot with its tracing on, the others without). Programs on other translator builds do not have the fix yet (B22; docs/translator-patches.md, AB). |
| B26 | An arm64-only program started by a translated program carries the translator's identity | done | measured | When a translated program started another program that 27.0.1 ships for arm64e only, the translator started a copy of itself with that program as an argument instead of handing the start to the kernel, so the kernel's record of the child named the translator's file, and any other process that asked the kernel for the child's signature or entitlements got the translator's (read in the translator's source and in Apple's published kernel source). Programs the kernel starts itself, launchd's jobs among them, are not affected (B1). Seen as a refusal: a disk-image helper started by a translated disk-image tool was refused by Apple's disk-image eject daemon for a missing entitlement. Closed by patch AC (docs/translator-patches.md), which hands such a start to the kernel: in a login boot on 2026-11-26 the translated disk-image tool, on a build with AC, attached a RAM disk and detached it; its helper was started by the kernel as itself (the kernel's record named the helper's own file, its signature valid, with its own entitlement) and no process was refused an entitlement, while in the same boot the same tool on a build without AC failed for the missing entitlement, as before. The pair read the same way in a second login boot that day, on the build from the fork's public branch, where the control's helper was also read carrying the translator's identity and no entitlement. Not shown: the identity of other kinds of child (it was read only for the disk-image helper's family; in the second boot a parent with AC also handed another program's start to the kernel and the command worked, how that child then ran not read), and the cases AC keeps on the old re-launch beyond one test each. Programs on builds without AC still start their children this way (one seen). |
| B27 | Swift timed waits can fire at once in translated programs | in progress | measured | Read in Apple's 27.0.1 binaries and in the translator's source, and confirmed in seven boots with a lab edit: Apple's arm64e Swift concurrency runtime converts a timer's deadline from nanoseconds to Apple silicon's clock ticks with a fixed factor of 3/125 (a 24 MHz tick) and never asks for the clock's rate, while on this route a translated program's clock is the x86 host's, taken to count nanoseconds (the translator answers the clock with the host's values and passes the rate request on to the host kernel; that the host answers in nanoseconds is inferred). So a timed wait on Swift's continuous or suspending clock reaches the dispatch library with a deadline about 41.7 times too small; once the guest has been up for more than about a 41st of the wait (under a second for a 30-second wait), that deadline is already past and the wait fires at once. Waits on the wall clock take another path. Without the edit, searchpartyd's log fits this: a retry it logs as a 30-second wait ran hundreds of times a second, the six log lines from its 1-second wait to its first 30-second one came within 63 ms, and 16 of its internal services failed to start with a timeout error within one 3.6-second window (1 boot, an earlier login boot); in the login boot just before the edit, its 25 tries of one device read all came within 4.6 seconds (1 boot). Apple's dispatch library checks the clock's rate and is not affected, and Apple's x86-64 Swift runtime has no such factor (both read in the binaries). The lab edit (docs/translator-patches.md, on-disk edits to Apple files) changes the conversion at its two sites in Apple's file on disk to what Apple's own x86-64 build of the same function does: the deadline is passed on in nanoseconds, capped as that build caps it. Booted once, in the set-up of the boot before, the edit the only change to the software under test (the boot also took some extra readings; 1 boot): searchpartyd wrote 1,151 log lines from boot to about 71 minutes of uptime, none of them that retry, where the boot before had about 1.5 million by a similar point; it had used 12.8 seconds of processor time at the last reading, against 3,148 seconds; all 23 of its internal services started, where 12 had failed with a timeout error; the device read's tries backed off over real time, their spacing growing to about 5 minutes; no crash report named the Swift concurrency library, no launchd job exited on a trap signal in the whole boot (two had in the part of the boot before's log that was read), and every functional row the boot before had shown working held. Siri, not started in the boot before, started (whether because of the edit is not shown). Another guest shared the host, so load and timings are not compared; a count of each program's timeout lines over the whole boot was not read (its counter was stopped by a time limit before it wrote), and in the part read, the first 38 minutes, none of the programs read, those that import a timed Swift wait, logged more than 17 in any 10 seconds. Booted a second time in the same set-up, with readings for the late Dock added and no other guest on the host (1 boot): again no line of that retry, all 23 internal services started, 7.2 seconds of processor time at the last reading, and the device read's tries again backed off to about 5 minutes apart; no crash report named the Swift concurrency library; one launchd job, diagnosticd, exited on a trap signal once, as it had in one boot without the edit; Siri started again; every scored regression row that was read held (one, a census comparison, was not read), and a Finder window and TextEdit with a typed word opened, but no wallpaper was seen in the frames read (B22). The timeout lines of the programs checked were again counted only in part (the first few minutes of the boot, and from about 40 to about 85 minutes), and in those parts none of them logged more than 9 in any 10 seconds. In three later login boots with the edit, on later translator builds and with the mapping of saved translations switched on, there was again no line of that retry, all 23 internal services started, and searchpartyd had used 6.9, 8.0 and 22.5 seconds of processor time at the last reading (1 boot each; the host was busy in the third); in the boot just before those three, without the edit, it was at 112% and 116% of one processor at two late readings. Siri was not running at the last reading in two of the three, and was in the boot without the edit. In two more, on AK with its fix and a busy host, the same held, with 34 and 21 seconds of processor time (1 boot each). So the Swift readings taken held in all seven boots with the edit; the spacing of the device read's tries was read in the first three (7 boots). Of the launchd jobs whose program 27.0.1 ships for arm64 only, 23 import a timed Swift wait by name (a lower bound: frameworks they load can wait too). Which fix stays is undecided, pending the owner: the edit to Apple's file, which has to be found again for each macOS build and needs every saved translation the translator made of that shared cache cleared from every store whenever the edit is put in or taken out; or the translator presenting Apple silicon's clock rate to translated code, which would match Apple without editing its files and would also cover other code that assumes that rate (inferred), being designed and not built. The edit covers this one conversion only; other code with the same assumption is not read. |

<sub>Generated from `data/gaps.json` by `scripts/render.py`. Data and generated tables: [CC0-1.0](../LICENSE-CC0) (public domain).</sub>
<!-- generated:gaps-blockers:end -->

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

The risks table is a selection: 79 rows drawn from the project's register of 129 records. Related records are combined into one row (for example, eight path-rewriting corner cases are one row). Which records were left out, and why, is not recorded here.

| Who decided | Records | What that means |
|---|---|---|
| accepted by the owner | 6 | the project owner accepted the risk, often as interim |
| bug-for-bug compatible with Apple | 1 | the owner accepted it because it is what Apple's own system does, on the hardware macOS 27 ships on (the term is Wine's: it aims at "bug-for-bug" compatibility with Windows); a stricter choice was possible and was declined, and the record is looked at again if Apple changes. Never used where the project is looser than Apple |
| unfinished work | 23 | not accepted by anyone: a difference from a real Mac, or a fault, that is still to be closed |
| project default | 11 | fails loudly and loses nothing, so the project accepted it by its own rule; the owner may overturn it |
| pending the owner | 17 | could fail silently or loosens a policy, so only the owner may accept it; not yet decided |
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
| G-73 | macOS's library validation refuses the translator's App Sandbox library (patch AA) in Apple's own platform programs, so that fix does not run there | unfinished work | 26 refusals in one login boot, Finder's and imagent's among them. |

</details>

<details>
<summary><strong>Apple programs that stop</strong> &mdash; 2 records</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-77 | corespotlightd stopped on a fault about 10 times in 20 minutes in the login boots read for it, and hybridsearchd stopped too, so search inside apps probably finds nothing | unfinished work | corespotlightd asks for a setting that Apple's x86-64 library cache does not have and the arm64 build of the search library does. On-screen search was tried in one boot: its window opened and it listed an app; whether it finds text inside a note was not read. |
| G-78 | softwareupdated and diagnosticd have stopped in several login boots, and early crash reports are lost | unfinished work | The causes are not read; either may be a fault of the translator. |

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
| G-75 | macOS 26's boot loader finds no root-hash file and goes on, so the start-up check of the system volume's seal is off in the test guests | pending the owner | 27.0.1 ships no x86 boot loader. |

</details>

<details>
<summary><strong>Exec route</strong> &mdash; 5 records</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-34 | With the exec option on, a native process may register a signature form Apple's Intel kernel would refuse | bug-for-bug compatible with Apple | Matches Apple's kernel on Apple silicon, where macOS 27 ships: from Apple's published source, it accepts code-signature pages of 4 KiB or of the kernel's own page size, from every process. On Apple silicon that page is 16 KiB, which is the page size a native process reads there; the source does not fix it. Apple's Intel kernel accepts 4 KiB only, so the match is with the Apple silicon kernel, not the Intel one. A stricter kernel was built and not adopted: it would refuse a registration one of Apple's own drivers makes on every boot checked (four). Nothing wrong measured. |
| G-35 | The runtime writes the engine's stack below its own frame, past a very small stack | project default | &mdash; |
| G-36 | The exec route trusts the translator runtime by its fixed path, a lab policy | pending the owner | To be pinned at a release, together with the translator it starts and that translator's settings files. |
| G-37 | A circular wait at exec could freeze the boot | fixed | &mdash; |
| G-47 | With 27's own amfid in place, a check of the translator runtime had no answer and amfid did not start | fixed | Apple's 27 amfid ran all boot in 17 login boots. Why it did not start in the earlier boot was never read. |

</details>

<details>
<summary><strong>Graphics</strong> &mdash; 3 records</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-09 | Skipping a compositor assertion in live memory | retired | Replaced by an on-disk edit (G-33); the real fix is a GPU path. |
| G-10 | A live-memory fix to the display-state mismatch | retired | Developer-only since the on-disk edit. |
| G-33 | An on-disk edit to Apple's cache could be silently wrong on a later build | pending the owner | Recommendation: accept, with the per-build check, which boots each built image once. |

</details>

<details>
<summary><strong>Image checks</strong> &mdash; 1 record</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-05 | The image verifier could not tell 'never placed' from 'wrong path asked' | fixed | Run again for the current default test base, from a listing of its image: every difference on the system and Preboot volumes has a record. A few things there, part of the Data volume among them, were not read. |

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
| G-74 | In the test guests, anything signed with the lab's key counts as Apple's own | pending the owner | By design, for the recompiled programs (B1). Not something a user install could rely on. |

</details>

<details>
<summary><strong>Link tools</strong> &mdash; 18 records</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-17 | Four calling-convention corners: narrow or floating-point stack arguments, narrow results of unknown width, aggregates the two ABIs place differently, a native caller's stack arguments | pending the owner | Silent if hit. Counted over the first 20 recompiled programs: narrow results were found at 8 sites and read as harmless. That was wrong for one kind, a yes-or-no result with other bits set beside it: it made a recompiled icon agent refuse every client (1 boot; docs/boot-programs.md), and 41 of 108 programs read that way test such a result the same way (read in their code; no other was seen going wrong). The tools now read how wide a result is from Apple's own code, and mark it where that code does not show it. Four recompiled programs in use can still take no for yes (read in their code, not looked for in a boot). Three have to be linked again: remoted, powerexperienced, and launchd, which does so at one place for certain, with an effect not followed further. In the fourth, cc_fips_test, it is harmless. One more shape of the third corner occurs and has its own record, G-76. |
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
| G-79 | An error (a C++ or Objective-C exception) in a recompiled program ended the program, even where Apple's code catches it | unfinished work | Built: errors now pass through recompiled code and are caught in it, with Apple's own x86_64 code deciding who catches. Shown on an Apple silicon Mac under Rosetta 2 (34 of 34 tests), not in a boot. The recompiled programs in use were made before it, so an error still ends them, with a crash report. Of the 98 programs that got through the tools, 27 have code that catches errors. |

</details>

<details>
<summary><strong>Network</strong> &mdash; 1 record</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-39 | Some boot recipes still inject macOS 26's vmxnet3 driver | project default | The login boots use 27's own virtio network driver. The macOS 26 driver is still loaded there and does nothing; a boot-loader image without it is made and has not been booted. |

</details>

<details>
<summary><strong>Platform</strong> &mdash; 1 record</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-52 | Every way programs run here needs Apple's x86_64 libraries, which macOS 27 ships for Rosetta and a later release may drop | pending the owner | Native and recompiled programs load them; the translator itself starts on Apple's x86_64 dyld and libSystem. macOS 27, the target, ships them, and 27.3 still does. Apple has said general-purpose Rosetta stays through macOS 27 and only a subset after. A translator needing no x86_64 user space would remove most of the exposure; it is not started (docs/roadmap.md). |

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
<summary><strong>Self-built kernel</strong> &mdash; 3 records</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-44 | One sanitizer query always answers 0 | unfinished work | It differs from Apple's kernel. No program that asks is known in the guest. |
| G-46 | Recompiled launchd aborted without a sysctl 27 registers | fixed | The recompiled launchd is process 1 in every login boot on the kernel that registers it. The cause was not isolated by a control boot. |
| G-51 | A translated process may raise its own memory limit, by up to 64 MB | pending the owner | It loosens a kernel policy. The program it was made for no longer needs it; a login boot without it comes before the decision. |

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
<summary><strong>Translator, differences from a Mac</strong> &mdash; 16 records</summary>

|  | What could go wrong | Who decided | Notes |
|---|---|---|---|
| G-53 | A translated program is told two memory page sizes: 4 KiB on the system's common page, 16 KiB by the usual calls. Memory calls on part of a 16 KiB page act on 4 KiB | unfinished work | 18 of 20 cases measured on an Apple silicon Mac differ from a native program: old bytes left where zeros belong, a smaller guard page, success where a Mac refuses. No failure on the boot path has been traced to it, and no boot has looked. |
| G-54 | A program that frees 4 KiB inside a 16 KiB page leaves a hole that other memory can fall into; freeing the whole range later destroys that memory. A Mac refuses the first call | unfinished work | Silent. Seen in a test on an Apple silicon Mac, in 8 of 24 rounds; not looked for in the guest. |
| G-55 | When translated code faults, the program ends; a handler it installed for that fault does not run. An instruction the translator does not know ends it too | unfinished work | Loud. No unknown instruction was counted in the two login boots read for it. |
| G-56 | Suspending a thread reports success and does nothing | unfinished work | Silent: the caller may read or move memory under a running thread. Not seen in a boot. |
| G-57 | When a translated program starts an arm64-only program that should run as root, the new program keeps the caller's identity | unfinished work | Three such files are on 27.0.1's system volume. Only seen in code so far. |
| G-58 | Some programs are still started by re-launching the translator: a sandboxed program's children, a path spelled in an unusual way, and a few more cases. Other programs then see the translator's signature and rights instead of theirs | unfinished work | What is left after patch AC (B26). |
| G-59 | For a file holding several ARM versions of a program, the kernel and the translator can choose different ones | unfinished work | Silent: one version's code runs under the other's identity. |
| G-60 | A program is told its real path, not the name it was started by | unfinished work | Silent. None is known to misbehave for it. |
| G-61 | An argument, or an environment entry, that is not valid UTF-8 text stops a program at its start | unfinished work | Loud. Not seen in a boot. |
| G-62 | A program and the translator share one set of file numbers, so a file can get another number than on a Mac, and two rare starts can hang or open the wrong file | pending the owner | No failure seen in a boot. |
| G-63 | An exit can be reported one event late, and re-enabling a watch can give two events where a Mac gives one | pending the owner | Neither has been seen in a boot. |
| G-64 | Kernel events the translator collects early can be lost or held, and a few rare event calls get other answers than on a Mac | unfinished work | Mostly silent. None seen in a boot. |
| G-65 | Some ways of replacing code still leave the old translation in use: plain unmapping, overwriting without the cache flush ARM asks for, and a fork in the moment of the change | unfinished work | Silent. What is left after patch AJ. Not seen in a boot. |
| G-66 | Under a sandbox profile that lists the allowed system calls, a forked child is refused the event queue the translator needs, and stops at its first use of Apple's dispatch library | unfinished work | Loud. What is left after patch AB (B25). |
| G-67 | Questions about executable memory get the x86 host's answer | unfinished work | libffi's closures would refuse such a page (read in its source). No program in the guest has been seen to meet it. |
| G-68 | ARM code with Apple silicon's clock rate built in computes wrong times here, by a factor of 41.7 | pending the owner | Swift's timers are the case that was met (B27). Arithmetic of the same kind is in CoreAudio and some 30 other libraries and has not been read. |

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
