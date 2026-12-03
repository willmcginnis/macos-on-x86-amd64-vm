# Notes for Liberator: where our macOS 27 work overlaps, and what we have for each

> **Liberator does not officially support running in a virtual machine.** Where this page
> describes Liberator's own release, it reports what we measured running it in one, or read in
> its published files; nothing here asks for that to be supported.

Notes for the author of [Liberator](https://github.com/nullmoth/liberator), and for anyone
else getting macOS 27 to start on Intel hardware. This project boots macOS 27 in a KVM
virtual machine; Liberator puts it on real PCs and Intel Macs. Where the two meet the same
problem in macOS 27, this page lists what we have already done about it on our side, with
how to check whether the problem exists on your setup. It asks for nothing, and it may be
old news: Liberator's Beta 6 notes (v3.0.0-beta.6) already say *"sharingd,
Finder, Dock, Control Center and the widget service start once and stay up."* That is about
those programs staying up once started; item A below is about when the Dock, Finder and
SystemUIServer first start after a login.

**Where the readings come from.** Most come from macOS 27.0.1 (26A434) as a QEMU and KVM
guest on Linux, with no GPU acceleration, on this project's own route: its kernel is the
project's own, built from Apple's published macOS 26.5 source, and Apple's arm64 programs
run under [our fork of Maclator](https://github.com/willmcginnis/maclator/tree/queue/boot-tested-2026-11-24).
Some come from Liberator's own public Beta 6 release (app 0.6.0, kit 3.0.0-beta.6, the
checksums on its release page), run in a KVM guest of the same kind: a setup Liberator does
not claim to support. Each item says which. Liberator's Beta 7 (v3.0.0-beta.7) came out
after those runs: we read its notes, its source and some of its files but have not run it,
so what this page says about Liberator's release in our guest is about Beta 6; nothing we
read in Beta 7 changes the items below. Boot counts are small. Some items report that a fix
held in every later boot that checked it.

## Overlaps where we have something

Each "what we have" is what we use on our own route: a public commit on our Maclator fork
(branch `queue/boot-tested-2026-11-24`, or, for the mapping change in I and the fix in J, a second
branch built on it), or a setting
or a file we place. None of it is code for Liberator.

**A. After the first login on 27: the wallpaper, but no Dock, Finder or menu bar for many
minutes.** Seen on Liberator's release in our guest and on our own route. On Liberator's release:
one install, five boots of 27.2 in all, three of which reached a login; the wait was seen in
the 2 that reached a login before the Setup Assistant was completed, and was gone in the 1
after it. The post-login Setup Assistant ran (we infer, because the carried-over account had
no completed macOS 27 Setup Assistant record), and none of the Dock, Finder and SystemUIServer
started on its own while it waited for input: Finder and SystemUIServer started one second after its last
page was clicked, and at the next boot, where it did not run, the Dock started on its own
too (that loginwindow is what starts them is inferred). In our guest its first page had not appeared 16 minutes after the
login in one boot, and was visible by about 23 minutes after it in the other (section 3).
*Check:* `launchctl print gui/$(id -u)/com.apple.Dock.agent` (`runs = 0` and no exit
means nothing asked for it), `ps -ax | grep -i 'Setup Assistant'` (a `-MiniBuddyYes`
process), and `defaults read com.apple.SetupAssistant` as that user
(`MiniBuddyLaunchReason` 13 in our guest). *What we have:* on our own route we place,
before the first boot, a completed Setup Assistant record in the lab account's
`com.apple.SetupAssistant` preferences together with an empty file `~/.skipbuddy`; Apple's
`MiniLauncherPlugin` then logs `SkipBuddy cookie state: true` and the Setup Assistant never
runs (18 of 18 boots on 27.0.1). In one earlier boot the completed record alone, without the
file, was not enough: the plugin logged `SkipBuddy cookie state: false` and the Setup
Assistant ran for the account. The file alone was not tried, and neither was tried on 27.2 or
on Liberator's install. On Liberator's
install, completing the Setup Assistant once was enough: the next login drew the desktop
(1 boot). **Partly:** a placement we use, untested on Liberator.

**B. The I/O Registry never goes quiet; WindowServer logs an `IOKitWaitQuiet` timeout;
non-boot disks stay hidden.** Our own route only. Cause, by inference from the two fixes
(the mechanism was not traced): the arm64e-only DriverKit serial
extension `com.apple.DriverKit-IOUserDockChannelSerial.dext`, whose kernel side
`com.apple.driver.driverkit.serial` had no x86_64 copy in our boot collection (section 1).
*Check:* `ioreg -w0 -r -c IOUserResources -d 2` (matched and quiet, or busy) and
`kmutil showloaded | grep driverkit.serial`. `kernelmanagerd`'s own stall line names the
nodes holding the registry busy; ours named only `IOUserResources`. A registry busy on other
nodes, with `IOUserResources` matched, is a different problem. *What we have:* Apple's own x86_64 `IOUserSerial.kext` from the 27.0.1 Kernel
Debug Kit in the boot collection (4 boots), or the `.dext` moved out of the scanned folder
(7 boots). **Yes**, a placement. Liberator's kit already lists Apple's `IOUserSerial.kext`
in the system kernel collection it builds (read in the Beta 6 and Beta 7 kits, not run), so
this is probably old news there.

**C. Apple's HID driver extension crashes at start (SIGBUS) and is relaunched over and
over.** Our own route only. Cause, read statically (seven matched by name, the eighth
inferred): eight `libdyld` stubs in the x86_64
DriverKit shared cache call dyld's table one slot short (section 2). *Check:* crash reports
for `com.apple.AppleUserHIDDrivers`, and the kernel line `server launched, validating`.
*What we have:* the eight stubs moved up one slot and the cache re-signed (3 boots). **Yes**,
a change to Apple's file, described in section 2; only relevant where Apple's x86_64
DriverKit cache is used.

**D. A translated program's sandbox refuses the translator's own system calls.** Our own
route only, and only where the sandbox enforces. WindowManager applies Apple's own profile
`com.apple.WindowManager.sb`, which lists the system calls it may make; our translator's
`kqueue` (362), `memorystatus_control` (440) and `socket` (97) were refused and WindowManager crashed in a
loop (section 4). *Check:* kernel `deny(1) syscall-unix` lines naming the process. *What we
have:* fork commits
[`ff3ddfb`](https://github.com/willmcginnis/maclator/commit/ff3ddfb) (never take a refused
`kqueue` for a descriptor),
[`2718ed6`](https://github.com/willmcginnis/maclator/commit/2718ed6) (make the workqueue's
kqueues before the program starts) and
[`70301f9`](https://github.com/willmcginnis/maclator/commit/70301f9) (raise the memory limit
before the program starts); WindowManager then stayed up, one process all boot (every later
boot that read it). **Yes**, translator code.

**E. Translated app-sandboxed programs (MenuBarAgent and others) exit with status 134 at
start.** Our own route only: our translator's own x86_64 start-up asked for the program's
App Sandbox before the program did, and the program's own request was refused. *Check:*
secinitd's log shows two sandbox requests for one pid. *What we have:* fork commit
[`6d1b49c`](https://github.com/willmcginnis/maclator/commit/6d1b49c) (leave the App Sandbox
to the program's own start-up); one request per process and no exit 134 (4 boots and every
later one). **Yes**, translator code. On Liberator, a lead only: by our reading of the
Beta 6 kit, its host program is also an x86_64 program bound to Apple's x86_64 frameworks;
whether it asks for the program's sandbox during its own start-up was not established. Its
stand-in sandbox policy answers every check allowed, which may also keep this from biting
(inferred). In our run of Liberator's release, MenuBarAgent stayed
up for the 16 minutes watched (1 boot); we did not look for a second sandbox request there.

**F. `sandboxd` aborts about 50 ms after every start.** Our own route only, and only where
the sandbox enforces. Its built-in profile denies `dynamic-code-generation` (measured on
Apple silicon 27.0.1 too), so a translator's writable and executable code memory is refused
(18 refusals in one boot, all `sandboxd`). *Check:* kernel `deny(1)
dynamic-code-generation` lines and `sandboxd` crash reports. *What we have:* fork commits
[`34770c2`](https://github.com/willmcginnis/maclator/commit/34770c2) (run in the
interpreter when the JIT code cache is refused) and
[`dff06cf`](https://github.com/willmcginnis/maclator/commit/dff06cf) (fall back to
`mach_vm_copy` when `mach_vm_write` is denied, the next refusal after it); `sandboxd` then
ran as one process with 0 crash reports (every later boot). **Yes**,
translator code.

**G. A peer reads the translator's entitlements, not the program's.** Our own route only:
when a translated program started an arm64-only child, our translator started itself with
the child's path, so the kernel's main image for the child was the translator and a peer
asking for the child's entitlements got the wrong ones (`diskimages-helper` refused by
`hdiejectd`). *Check:* the peer's "missing entitlement" log line. *What we have:* fork commit
[`f775c17`](https://github.com/willmcginnis/maclator/commit/f775c17) (let the kernel start a
program's arm64 children when it started the program), with
[`bb6c686`](https://github.com/willmcginnis/maclator/commit/bb6c686),
[`ce2a459`](https://github.com/willmcginnis/maclator/commit/ce2a459) and
[`210db3a`](https://github.com/willmcginnis/maclator/commit/210db3a) keeping the old path
for set-user-ID programs and unusual path spellings; `hdiutil attach` then worked (2 boots).
**Yes**, translator code; it probably does not arise where the kernel already starts every
arm64 program.

**H. `apsd` aborts on every start, and About This Mac shows "Unknown".** Our own route
only. `apsd` aborts with `setObject:forKey: object cannot be nil (key: ProductType)` (20 of
20 runs): on Apple silicon 27.0.1 that value comes from `sub-product-type` on the
`IODeviceTree:/product` node (read statically), and our node had no properties (section 4).
*Check:* `ioreg -p IODeviceTree -n product -l` and `apsd`'s log. *What we have:* the boot
loader fills `/product`'s `sub-product-type` and `product-name` before the kernel starts;
with Apple's own virtual-Mac values there, `apsd` did not abort and About This Mac showed the
model name (1 boot; a lab value, not a choice). **Yes**, a setting. On Liberator, a lead: on
Liberator's install we did not read `apsd`, the `/product` node or About This Mac;
what we did read there is `hw.model` `Mac15,14` and the brand string "Apple M2 Ultra".
In Beta 7's source (read, not run) the model, serial and chip identifiers are set in other
places, and `/product` is not among them; whether `apsd` finds a `ProductType` on that
install is unmeasured.

**I. Translated daemons cross their memory limits.** Our own route only. Many macOS 27 daemons
have small limits (79 to 104 MB for `airportd`, `wifip2pd`, `searchpartyd`); translated code
held in anonymous memory counts against them, and the kernel logs a full crash snapshot
(`Full corpse enqueued`) for a crossing, which the system's crash handlers then process
(section 4). *Check:* count `crossed memory high watermark` and `Full
corpse enqueued` kernel lines. *What we have, partly:* fork commit
[`838d9de`](https://github.com/willmcginnis/maclator/commit/838d9de) (ask the kernel to
raise the limit for the translator's own memory, as dyld does with
`MEMORYSTATUS_CMD_INCREASE_JETSAM_TASK_LIMIT`; only kernels that accept that call raise
it) and `70301f9` above (one raise, before the program's own sandbox can refuse it).
Copied translations count as anonymous memory; Rosetta maps its ahead-of-time translations
from files instead, and our translator now can too when asked, off by default: fork commit
[`2e6296f`](https://github.com/willmcginnis/maclator/commit/2e6296f) and the commits after it
on the branch named in J (patch AF). In one boot with it switched on, translated programs,
`launchd` daemons among them, mapped their saved translations from their files with no
code-signing refusal or kill on our kernel, and a small program's memory footprint was 33 MB
mapped against 167 MB copied (1 boot). Whether it lowers the daemons' memory-limit crossings
is not shown. **Partly.**

**J. Four daemons (`wifip2pd`, `searchpartyd`, `identityservicesd`, `imagent`) die at launch
in libmalloc: *"BUG IN LIBMALLOC: couldn't find executable_boothash"*.** Our own route only,
seen in 2 boots.
macOS 27's libmalloc requires the kernel's `executable_boothash` start-up value of the
processes it treats as security-critical, these four among them, and our translator started
them without it. *Check:* that string in crash reports. *What we have:* the first nine
commits of the branch
[`engine-combined-integration-exec-time-environment-20261202-reviewed`](https://github.com/willmcginnis/maclator/tree/engine-combined-integration-exec-time-environment-20261202-reviewed),
[`44bab47`](https://github.com/willmcginnis/maclator/commit/44bab47) to
[`35f89e0`](https://github.com/willmcginnis/maclator/commit/35f89e0), the core of them
[`6631e89`](https://github.com/willmcginnis/maclator/commit/6631e89) (hand a program the
kernel started the kernel's two code-signing strings, `executable_cdhash` and
`executable_boothash`); each of the four then ran as one process with no crash report (6
boots). A program the translator starts or re-launches itself still gets
neither. **Yes**, translator code; any translator that builds a program's start-up values
itself may meet this.

## Seen, with no fix of ours

Recorded with how to check; we have nothing to offer for these beyond the reading. The rows
seen on Liberator's release were in our virtual machine, a setup it does not support, and
some may come from the virtual machine rather than from Liberator.

| What | Where we saw it | Seen in | How to check |
|---|---|---|---|
| The kernel logs *"OSMetaClass: Kext com.nullmoth.NMXGPU class NMXIrq is a duplicate; kext com.nullmoth.NMXAudio already has a class by that name"*, then `0xdc008017` for NMXGPU. In the Beta 7 kit both kexts still carry the class name (read from the files; not run) | Liberator's release (Beta 6) | 1 install | `grep -a 'is a duplicate' /var/log/auxkcload.log` |
| With SIP fully on in macOS 26, the install stopped making the Preboot folder (`mkdir` EPERM) after preflight had passed; with SIP relaxed to `0xA03`, it completed (that SIP was the cause is inferred from that one change). `0xA03` is the value written by the builder of 1401, which Liberator builds on; our macOS 26 configuration was not made by it, so this probably does not arise on a machine set up that way (inferred) | Liberator's release (Beta 6) | 1 install | `csrutil status` before the install |
| The WindowServer gate's wait, logged as up to 300 s, lasted about 14 minutes of wall time in a heavily loaded guest. Beta 7 keeps the 300 s wait (read; not run) | Liberator's release (Beta 6) | 1 boot (376 s and about 490 s in two others) | the gate's log times against the clock |
| In `log show`, translated processes were named wrongly and most loginwindow lines did not compose; queries by process ID worked | Liberator's release (Beta 6) | 1 install | `/usr/bin/log show --predicate 'processID == <pid>'`, with the numeric process ID |
| After the login, no wallpaper picture (black, then plain white); `IOConsoleUsers` reported `kCGSSessionSystemSafeBoot = Yes` with `kern.safeboot` 0 | Liberator's release (Beta 6) | 1 boot | the `IOConsoleUsers` line of `ioreg -l -d 1`, and `sysctl kern.safeboot` |
| The Dock drew late after the login (about 19 minutes in one boot, 10.5 in a later one): it waits on a reply owed to it by the user's `iconservicesagent`, which is slow by itself, not waiting on another service. Its log says no Metal or CoreImage renderer is usable, so the icons are probably drawn in software (inferred) | our own route | 1 (the wait measured) | `iconservicesagent`'s CPU time and log after a login, and `lsmp` on the Dock |
| The system's `spindump` (arm64-only on 27.0.1) crossed its 104 MB mark 29 times in one boot and 28 in another, and was logged as burning CPU 21 and 12 times | our own route | 2 | kernel log lines naming `spindump` (`crossed memory high watermark`, `caught burning CPU`) |

The sections below give the details: section 1 for B, section 2 for C, section 3 for A, and
section 4 for D, F, H and I; E's exits are under "Also seen" at the end. Where a reading could come from our
virtual machine or our translated programs rather than from macOS 27 on Intel, it says so.

## 1. An arm64e-only serial extension keeps the registry busy

27.0.1 ships `com.apple.DriverKit-IOUserDockChannelSerial.dext` in
`/System/Library/DriverExtensions`, with no x86_64 slice. Its kernel side is
`com.apple.driver.driverkit.serial` (`IOUserSerial.kext`), which the kernel collections we
booted did not carry for x86_64.

**Without a fix** (counts are per boot):

| Reading | Result | Boots counted |
|---|---|---|
| `IOUserResources` busy 1 in every sample | yes | 4 |
| `IOUserResources` registered, *not matched* | yes | 2 (the boots with that detailed reading) |
| `kernelmanagerd` stall events, each naming only `IOUserResources` | 4 per boot | 4 |
| WindowServer's `IOKitWaitQuiet: (iokit/common) I/O Timeout` line | 1 to 3 per boot | 3 |
| Disk media hidden from matching (so non-boot disks never appear) | 5 | 1 |

<details>
<summary><strong>Fix 1: Apple's x86_64 IOUserSerial.kext in the boot collection</strong> (4 boots)</summary>

The kext comes from 27.0.1's Kernel Debug Kit, which ships it with an x86_64 slice. The
test collection held the same 196 entries as the one it replaced, with identical UUIDs, plus
this one kext. All 373 of its imports resolved against our self-built kernel and `IOSerialFamily`.
The serial extension was left where Apple put it.

| Reading | Result, 4 boots |
|---|---|
| `com.apple.driver.driverkit.serial` loaded | yes (read in 2 boots; the collection carrying it confirmed in all 4) |
| `IOUserResources` | matched, busy 0, after 749 ms to 6.7 s of busy time |
| Registry nodes still busy late in the boot | 0 (of 290 to 394) |
| `kernelmanagerd` stall lines | 0 |
| Hidden disk media | 0 |

The extension itself: in all four boots the kernel logged one short burst for it (a
non-fatal AMFI line, then one `failed to launch server` line), and no later retry was seen
while the boots were observed (8.5 to 15 minutes). In the two boots where it was checked, the
nub was gone afterwards. In the two boots
where `kernelmanagerd`'s own log was read, it logged at least three and at least two launch
attempts in that burst. Longer boots, and what happens on a later rematch or a power
event, were not read.

</details>

<details>
<summary><strong>Fix 2: the extension moved out of the scanned folder</strong> (7 boots)</summary>

In one comparison, moving the `.dext` to a folder the system does not scan was the only
change to the system disk from a boot that stalled. Across the seven boots counted with it moved (some also carried
other changes, such as a newer translator):

| Reading | Result |
|---|---|
| Registry quiet late in the boot (0 busy nodes; `IOUserResources` matched wherever it was read) | 7 of 7 |
| `kernelmanagerd` stall events | 0, in every boot that counted them |
| Hidden disk media | 0, in every boot that counted them |
| WindowServer's `IOKitWaitQuiet` timeout line | 0, in the 2 boots where it was counted |

Fix 1 replaces the boot collection (with one of Apple's own kexts added) and leaves the
`.dext` in place; fix 2 keeps the collection the boot already had and moves the `.dext`. Which is better for a given setup is a judgement, not a measurement.

</details>

<details>
<summary><strong>What the quiet registry let through: disks</strong></summary>

With either fix, 27's own `diskarbitrationd` (Apple's arm64e program, under translation in
our guest) listed the disks, in some boots only after a delay (below), and a scratch-disk
round passed: the disk formatted, then mounted, unmounted and mounted again through
DiskArbitration, with a file written and read back: **7 of 8 boots**. In the eighth, the scratch disk
was used before DiskArbitration had listed it, so the first mount found no disk.

When DiskArbitration first lists the non-boot disks varies: in one boot all were listed at
the first listing (about 191 s); in another, three were still missing at 453 s. In three
boots at matched host load the delay happened with either fix and was longest with the
extension moved aside. DiskArbitration's log shows it probing disks one
at a time, and the delay followed how late the registry went quiet in that boot (inference,
3 boots; its per-disk log lines are redacted, so per-disk timing is not readable).

</details>

<details>
<summary><strong>What is inference, and what was not tested</strong></summary>

- **Inference:** that the extension's personality, waiting on a kernel side that is not
  there, is what holds `IOUserResources` back. The fixes are measured; the mechanism was not
  traced.
- **Inference:** whether the `IOKitWaitQuiet` timeout matters to anything that waits on
  WindowServer.
- **Not tested:** 27.2, real hardware, Apple's own x86_64 kernel, any collection built
  differently from ours, and
  the other 14 DriverKit extensions in 27.0.1 that have no x86_64 slice (none of them held
  up matching in our boots).

</details>

**Three read-only checks distinguish this registry symptom.** `ioreg -w0 -r -c
IOUserResources -d 2` shows whether `IOUserResources` is matched and whether it or a child
is busy. `kmutil showloaded` shows whether `com.apple.driver.driverkit.serial` is loaded.
`lipo -archs` on the extension's executable shows its slices. If the registry is quiet and
your disks appear, that rules out the problem described in this section. A registry that is
busy for another reason (other nodes busy, `IOUserResources` matched) is a different problem.

## 2. The DriverKit `libdyld` calls dyld one slot short

**What we saw** without a fix: Apple's HID driver extension (`com.apple.AppleUserHIDDrivers`)
crashed at start, with SIGBUS, before any driver code ran, and was launched again and
again: 6 launches and 17 crash lines in the boot used as the baseline.

**Cause, read statically from 27.0.1's own files.** In the x86_64 DriverKit shared cache,
eight of the 95 `libdyld` stubs that forward to dyld's API table (those using slots `0x418`
to `0x450`) sit one slot (8 bytes) below where 27.0.1's own dyld keeps those functions; the
other stubs agree with dyld or could not be matched by name. Seven of the eight are matched
by name; the eighth's name is stripped in the cache, and that it is shifted too is inferred
from its two shifted neighbours. For example, `_dyld_call_with_writable_tpro_memory` is
called through `0x420`; dyld keeps it at `0x428`. So each of those calls reaches the
neighbouring function. The same audit, run on the macOS
(not DriverKit) x86_64 cache's `libdyld`, detected no shifted stub. That the DriverKit build of
`libdyld` leaves out one table entry is our guess, not confirmed.

**With the eight stubs moved up one slot** and the cache re-signed (every page hash
re-checked), in 3 boots on two different overlays:

| Reading | Without (1 boot) | With the fix |
|---|---|---|
| HID extension launches | 6 | 1, never relaunched (2 boots read) |
| Crash lines naming it | 17 | 0 (3 boots) |
| Kernel `server launched, validating` | 0 | logged (3 boots) |
| Both HID event services (keyboard and tablet) started | no | yes (1 boot read in full) |
| Still up late in the boot | no | yes, at 15 and 34 minutes (2 boots) |

Two things it did not fix. The extension uses a steady 0.05 to 0.1 CPU-second per second
with no input, for a reason we have not found. And input still does not fully work in our
guest: in two boots with the fix and a recompiled HID plug-in (one of them outside the three
above), key presses reached the keyboard
queue and WindowServer logged the process holding keyboard focus as their destination, while
the last pointer events seen were in the HID queue.

This only matters if Apple's DriverKit drivers are loaded on Intel. It was not tested on
27.2 or with any other driver extension.

## 3. Liberator Beta 6 in a KVM guest: the first login waits for Setup Assistant

**The setup, stated plainly.** Liberator Beta 6 (app 0.6.0, kit 3.0.0-beta.6, the public
release files with the checksums its release page lists), run on a macOS 26.7.3 x86_64
guest under OpenCore in QEMU and KVM, with QEMU's VMware SVGA display and no GPU. That is
not a setup Liberator supports, and we made two changes after refusals in this guest: the guest's display
device ID was changed so that the graphics check passed, and SIP was relaxed on 26 (see
the notes below). The guest also had other settings of ours from the start of that run: OpenCore's `ExposeSensitiveData` set to
7, the AMFI boot arguments Liberator's own macOS 26 setup writes, `csr-active-config` in
OpenCore's NVRAM delete list, and a second, virtio network card for 27. Golden Gate then put
macOS 27.2 (26B123) down beside 26, and 27.2 booted. One install, five boots of 27.2 (the
first two restarted by the system before a login, below), one account carried over from 26.
Beta 7 came out after these runs; we have not run it.

**What we saw** (each measured, n=1 install):

| Reading | First boot that reached a login, Setup Assistant not completed | Second such boot | The boot after it was completed |
|---|---|---|---|
| Login | accepted (keyboard typed over QEMU's USB keyboard) | accepted | accepted |
| Screen after login | the default wallpaper; no menu bar, no Dock, for the 16 minutes watched | no window at +9 min; the Setup Assistant's first page by about +23 min, still waiting at +40 min | the Dock drawn in the frame taken 10 min after the login, the full menu bar by the 23 min frame (the guest was under heavy load); the Apple menu and a Finder window opened on a click |
| `launchctl print gui/<uid>/com.apple.Dock.agent` | `state = not running`, `runs = 0` at +16 min | the same at +2, +25 and +40 min | running, `runs = 1`, `non-ipc demand`, no restarts to +38 min |
| A Setup Assistant process for the user | one in the log about 15 min after the login | yes, `Setup Assistant -MiniBuddyYes` | none |
| The user's `com.apple.SetupAssistant` preferences | not read | `MiniBuddyLaunchReason` 13, every `DidSee*` key false, no `LastSeenBuddyBuildVersion` | `MiniBuddyLaunchReason` 0, `LastSeenBuddyBuildVersion` 26B123 |

So the Dock, Finder and SystemUIServer were never refused by launchd: nothing asked for
them. They are on-demand agents; Finder and SystemUIServer started one second after the
Setup Assistant's last page was clicked, and the Dock started on its own at the next boot (by
loginwindow, inferred). In that guest its first page had not appeared 16
minutes after the login in the first boot that reached a login, which is why that boot looked
stuck at the wallpaper, and was visible by about 23 minutes after it in the second.
Golden Gate's own output for that install listed the Setup Assistant as done, and that is
true at system level: the lay-down marks setup done for the whole system
(`/var/db/.AppleSetupDone`). We found nothing in Liberator's public source, Beta 6 or Beta 7,
that writes a per-user Setup Assistant record. We infer that the carried-over account lacked
a completed macOS 27 Setup Assistant record at its first 27 login, and so the post-login
Setup Assistant ran; once the account had a record, it did not run (1 boot).

Three more readings from the second boot that reached a login before the Setup Assistant was
completed. At +40 minutes its first page was still waiting for input. Ending the Setup
Assistant process logged the user out within a minute. After a second login in the same boot,
we clicked through its pages without entering an Apple Account; Finder and SystemUIServer
started one second after the last click (we had started the Dock by hand earlier in that
boot); the Setup
Assistant's backdrop then stayed in front, on a spinner, for the 13 minutes left in that
boot. At the next boot's login it did not run at all, and the desktop drew and took clicks.

**How to check this on your own setup.** After a first login on 27 that shows the wallpaper
and nothing else: `launchctl print gui/$(id -u)/com.apple.Dock.agent` (`runs = 0` with no
exit means nothing asked for it), `ps -ax | grep -i 'Setup Assistant'`, and
`defaults read com.apple.SetupAssistant` as that user. If those show the Setup Assistant
running with a non-zero launch reason, completing it is what let Finder and SystemUIServer
start in our guest; the desktop itself was seen working only at the next boot.

**Lead, not tested on Liberator.** In this project's own guests (27.0.1, our own route,
18 of 18 boots that reached a login) the post-login Setup Assistant never ran for a lab
account whose home held, before the boot, both a completed Setup Assistant record and an
empty file `~/.skipbuddy`. Apple's x86_64 `MiniLauncherPlugin` (part of
UserAccountUpdater) checks for that file in the user's home and logs
`SkipBuddy cookie state: true` or `false`; in all 18 boots it logged `true`. The record and
the file were placed together in those boots; in one earlier boot the record alone was not
enough (the plugin logged `false` and the Setup Assistant ran), and the file alone was not
tried. Apple documents neither;
the file is a trick known from Mac administrators' forums. It was not tried on 27.2 or on
Liberator's install.

<details>
<summary><strong>Other things we saw Beta 6 do in the guest</strong> (each one boot or one install)</summary>

- **SIP and the Preboot folder.** With SIP fully on in the 26 guest, the install stopped
  at the step that makes the Preboot folder (`mkdir` refused with EPERM) and removed the
  volumes it had made. Preflight had passed. With SIP relaxed to `0xA03` (the value 1401's
  builder writes) and nothing else changed, the install ran to the end. That SIP was the
  cause is inferred from that one change.
- **A duplicate class in the kit's kexts.** The kernel logged *"OSMetaClass: Kext
  com.nullmoth.NMXGPU class NMXIrq is a duplicate; kext com.nullmoth.NMXAudio already has a
  class by that name"*, then `0xdc008017` for NMXGPU, in the serial log and in
  `/var/log/auxkcload.log`. In our guest that changes nothing (there is no GPU for it to
  drive); on a machine using the Intel or AMD test graphics path it would stop that driver
  (inferred). Check: `grep -a 'is a duplicate' /var/log/auxkcload.log`.
- **The framebuffer wait.** The WindowServer gate's log gives a wait of up to 300 s for a
  GPU framebuffer. In the boot that reached the desktop it lasted about 14 minutes of wall
  time (in earlier boots, 376 s and about 490 s), with the guest under heavy load, before
  WindowServer started on the firmware framebuffer.
- **Restarts with no display head.** With no NVIDIA head, the system restarted itself twice
  (the documented two-in-a-row limit) before the third boot stayed up: about 16 minutes in
  a VM before the login window could appear.
- **The unified log.** In `log show` output, translated processes were named wrongly and
  most loginwindow lines did not compose, so queries by process name missed them. Queries
  by process ID worked.
- **After the desktop drew.** No wallpaper picture after the login (black, then plain
  white), while the login window had shown one. Keyboard Setup Assistant opened at every
  login for QEMU's USB keyboard (ordinary macOS for an unidentified keyboard). Finder's
  Recents stayed blank. `IOConsoleUsers` reported `kCGSSessionSystemSafeBoot = Yes` with
  `kern.safeboot` 0 and no `-x` in the boot arguments; what that means was not read.
- **An OpenCore setting carried over.** The device-ID change we had made in the 26
  OpenCore configuration appeared in the 27 configuration Golden Gate wrote (we removed it
  there before booting 27).

</details>

## 4. Leads: macOS 27 behaviour a translator may meet

Each of these was met on this project's own route (our kernel, our translator, 27.0.1), so
some may never arise on Liberator's. They are listed because each starts from something in
Apple's own 27 files (a profile, a limit, a device-tree key), not from our translator alone. All are leads, with their boot counts.

- **Daemons that sandbox themselves and forbid run-time code.** `sandboxd` runs under a
  built-in profile that denies `dynamic-code-generation` (measured natively on Apple
  silicon 27.0.1 with `sandbox_check`, which says denied for it and allowed for launchd). A
  translator that needs writable and executable memory inside such a process is refused
  there (18 refusals, all `sandboxd`, in one boot); Rosetta under such a profile fails too
  (`unable to mmap ExecutableHeap: 22`). This only arises where the sandbox enforces.
- **System-call lists in Apple's profiles.** WindowManager applies
  `/System/Library/Sandbox/Profiles/com.apple.WindowManager.sb` itself, just after it
  starts. That profile lists the system calls it may make; `kqueue` (362),
  `memorystatus_control` (440) and `socket` (97) were refused, so a call the real
  program would not make is refused in it (1 boot); on Apple silicon the real WindowManager
  ran for nine days with no refused call. 34 of 27.0.1's 553 profiles carry such a list;
  `kqueue` is allowed in 2. Check: kernel `deny(1) syscall-unix` lines naming the process.
  Also only where the sandbox enforces.
- **Memory limits on daemons.** Many 27 daemons have small inactive memory limits (for
  example 79 to 104 MB for `airportd`, `wifip2pd` and `searchpartyd`). Translated code held
  in anonymous memory counts against them; each crossing is logged as `crossed memory high
  watermark`, followed by `Full corpse enqueued`. In one boot, 116
  of 167 `airportd` runs, 83 of 129 `wifip2pd` runs and 63 of 97 `searchpartyd` runs
  crossed (all three were crash-looping for other reasons), and `ReportCrashService` was
  started 229 times (1 boot). The system's own `spindump` (arm64-only on 27.0.1) also crossed its
  104 MB mark 29 times and was "caught burning CPU" 21 times, taking 20 to 49% of the CPU in
  use, in another boot (28 and 12 times in a third). Check: count those kernel lines naming each daemon, and the reports in
  `/Library/Logs/DiagnosticReports`.
- **The model name in the device tree.** `apsd` aborted in 20 of 20 runs with
  `setObject:forKey: object cannot be nil (key: ProductType)`. On Apple silicon 27.0.1 that
  value comes from MobileGestalt's `ProductTypeDescForAnalytics`, which the arm64e copy reads
  from `sub-product-type` on the `IODeviceTree:/product` node (read statically; the
  x86_64 copy falls back to `hw.product`). Our guest's `/product` node had no properties.
  With `sub-product-type` and `product-name` filled with the values of Apple's own virtual
  Mac, `apsd` did not abort (1 boot) and About This Mac showed the model name; the chip name comes from `product-soc-name`
  (read in the binaries; not yet seen in a guest). On Liberator's install we read only `hw.model` `Mac15,14`
  and the brand string "Apple M2 Ultra", not `apsd`, `/product` or About This Mac; Liberator's
  Beta 6 notes say About This Mac shows the chip. Check:
  `ioreg -p IODeviceTree -n product -l` and `apsd`'s log.

## Also seen in our guest, cause not found

| What | Boots | Note |
|---|---|---|
| The login window was not shown in six earlier boots. SecurityAgent logs that it is showing the window; its main thread stays blocked in a synchronous LocalAuthentication call that never gets a reply | 1 (stack samples); the missing window, 6 | **It does appear; most likely a race.** See below the table |
| `loginwindow`'s child job `com.apple.MenuBarAgent` exits with status 134, three times per boot | 2 | **Most likely our translator's fault**: in later boots the same exit was traced to it (the translator's own start-up asked for the program's app sandbox first, so the program's own request was refused); for the 2 boots this row counted, that is inferred (below) |

On the login window: the peer of SecurityAgent's blocked call is probably `coreauthd`, from
a log line on the same thread (inference). In the same boot WindowServer also refused
SecurityAgent the front once, because another program had made itself the only one allowed
there; which of the two holds the window back is not settled. Render-fence timeouts in
WindowServer's log were checked and are not the wall: WindowServer still presented changes
after them.

These could come from our virtual machine or our translated programs rather than from
macOS 27 on Intel; nothing here says which.

The login window does appear. Whether it does looks like a race:
SecurityAgent has to show its window before the guest's display goes to sleep, and once the
display sleeps nothing redraws it (inferred from one boot's timing, in which SecurityAgent
logged that it was showing its window one second before the screens slept; no frame of
that boot showed it). The window was drawn in 2 of 2 boots of one set-up and
1 of 2 of another when nothing kept the display awake, and in each of 14 later scored boots
in which a login was typed; keyboard input typed at it reached it. Where the login goes after
that: [docs/gaps.md](gaps.md), B21 and B22.

On MenuBarAgent: in later boots the same exits were traced to our
translator. It starts on Apple's x86-64 `libSystem`, so in a translated app-sandboxed
program the translator's start-up asked for the program's sandbox before the program did,
and the program's own request was then refused. With that changed in our translator, each
of its processes asked once and it stayed up (4 boots). For the 2 boots the row above counts, the same
cause is inferred, not read; as far as we can tell, it is not about macOS 27 on Intel
hardware.

---

The counts on this page come from the project's private working notes.
