# Linux laptop troubleshooting notes

## 20 November 2026

These notes record the troubleshooting work carried out on the HP laptop. The purpose is to keep a dated technical history of the symptoms, tests, changes and findings, so that future investigations can continue from the available evidence rather than repeat earlier work.

### Laptop details

The laptop used during these investigations was recorded as:

- **Model:** HP 15s-eq2xxx
- **Operating system:** Ubuntu 24.04
- **RAM:** 8 GB
- **Storage:** Samsung 512 GB NVMe SSD
- **Graphics:** AMD Lucienne
- **Wi-Fi:** Realtek RTL8821CE

These details should be checked again if the hardware or operating system configuration changes.

### Problem history

The reported problems included intermittent system freezes, unexpected shutdowns or restarts, kernel panics and occasions when the laptop failed to detect the boot drive.

The initial freeze reports particularly mentioned using Chrome with multiple tabs open. This records the situation in which freezes were noticed; it does not establish Chrome as the cause. Complete system freezes were also reported, along with unexpected shutdowns or restarts.

Errors seen during the troubleshooting history included:

- `Attempted to kill init`
- HP boot error `3F0`
- `No hard drive installed`

The problems were not conclusively attributed to one cause. The investigations covered both hardware and Ubuntu software/driver behaviour.

### Tests and hardware checks

The following results were recorded during earlier troubleshooting:

| Check | Recorded result |
|---|---|
| SSD SMART health | PASSED |
| SSD media/data integrity errors | 0 |
| SSD error log errors | 0 |
| HP Memory Quick Test | PASSED |
| HP SSD Quick Test | PASSED |
| HP SSD Long DST | PASSED |

An earlier SSD health check reported approximately 3% life used and a temperature of 36°C at the time of that check.

Passing these tests did not rule out an intermittent physical connection problem. A drive can pass its health tests while its connection is unreliable.

### Physical inspection

A diagnostic centre identified a loose NVMe/SSD connection inside the laptop.

This is an important finding because an intermittent connection could explain occasions when the SSD was not detected by the firmware or operating system, including the reported `3F0` and `No hard drive installed` messages.

The precise repair or reseating work carried out at the centre, and whether the connection has remained stable since then, should be recorded when confirmed.

### BIOS, firmware and kernel work

The recorded BIOS version was **F.34**, dated **29 July 2024**.

Firmware and Ubuntu kernel/firmware updates were part of the troubleshooting work. The exact package versions, update dates and any BIOS changes should be added when the relevant system records are available. Do not assume that an update fixed the underlying problem unless this is supported by subsequent observations.

### Ubuntu logs and driver investigation

### Realtek Wi-Fi messages

During the November 2026 investigation, Ubuntu logs showed recurring messages associated with the Realtek RTL8821CE Wi-Fi driver, including:

```text
rtw88_8821ce: firmware failed to leave lps state
unhandled firmware c2h interrupt
```

These messages indicate a problem involving communication between the Wi-Fi driver and its firmware. They are worth tracking, but the investigation did not establish that they caused the complete system freezes or kernel panics.

### Boot history

The command below was used to inspect the recorded boot history:

```bash
journalctl --list-boots
```

The output examined on 19 November 2026 showed nine recorded boots for that date.

### Kernel panic

The error `Attempted to kill init` was also part of the reported kernel-panic history. Its root cause was not established by the log review described here.

The logs examined at that stage did not establish corresponding NVMe I/O errors, AMD graphics errors, memory errors or machine-check exceptions. This is limited to the logs reviewed; it is not proof that those components can never be involved.

### Findings so far

| Area | What is known |
|---|---|
| SSD health | Earlier SMART and HP SSD tests passed. |
| SSD connection | A diagnostic centre identified a loose NVMe/SSD connection. |
| RAM | HP Memory Quick Test passed. |
| BIOS/firmware | BIOS version F.34 was recorded; firmware and Ubuntu kernel/firmware updates were performed. |
| Realtek Wi-Fi | Recurring driver/firmware messages were found in November logs. Their relationship to the freezes is unconfirmed. |
| Kernel panics | `Attempted to kill init` was reported; its cause remains unresolved. |
| AMD graphics | No specific fault was established in the logs reviewed. |

### Current assessment

There is evidence of a physical NVMe connection issue identified during inspection, as well as a separate, unresolved investigation into Ubuntu kernel and Realtek Wi-Fi driver messages.

It would be premature to attribute every freeze, restart or kernel panic to either one of these findings. Further observations and logs are needed to establish whether the problems share a cause or are separate issues.


## 25 November 2026

This entry records the further investigation carried out on 25 November 2026. The laptop continued to freeze during ordinary work. The aim was to inspect storage health, boot logs, kernel messages, memory use, firmware status and possible hardware/driver errors. The investigation did not identify one confirmed cause.

### Symptoms reported today

- The laptop continued to hang intermittently, even with fewer open windows and fewer Firefox tabs.
- Visual Studio Code was closed during one period of testing, but the system still froze.
- The freezes were not limited to a situation with many applications open. This does not establish that Firefox or any particular application is responsible.
- The earlier reports of unexpected restarts, boot-drive detection failures, CMOS settings returning to defaults and the kernel panic remain part of the overall history.

### System and firmware identification

The following details were checked directly with `dmidecode`:

| Item | Result |
|---|---|
| System product name | HP Laptop 15s-eq2xxx |
| System SKU | `50M62PA#ACJ` |
| BIOS version | F.34 |
| Operating system | Ubuntu 24.04 |
| Kernel in use during the storage check | `7.0.0-43-generic` |

The commercial model has been reported as HP 15s-eq2143AU, while the system's DMI product name is the broader HP 15s-eq2xxx family identifier.

### Kernel versions and updates

Ubuntu updates installed during the earlier work included the HWE kernel transition from `6.17.0-35-generic` to `7.0.0-43-generic`, as well as a `linux-firmware` package update.

The laptop had shown problems on both kernel versions. A boot/read-only-filesystem problem was also seen when testing the older kernel. Therefore, the evidence does not point conclusively to the newer kernel as the sole cause.

The user reported that the laptop felt slower after the kernel/firmware upgrade. This is an observation, not proof that the update caused the freezes.

### NVMe SSD health check

The SSD was identified as a Samsung 512 GB NVMe drive, model `SAMSUNG MZVL4512HBLU-00BH1`, with firmware `HPS3NHAV`.

The command used was:

```bash
sudo smartctl -a /dev/nvme0
```

The reported results included:

| SMART item | Result |
|---|---:|
| Overall health | PASSED |
| Critical Warning | 0 |
| Temperature | 41°C |
| Available Spare | 100% |
| Percentage Used | 5% |
| Media and Data Integrity Errors | 0 |
| Error Information Log Entries | 0 |
| Error log | No errors logged |
| Extended self-test | Completed without error |

The report also showed 2,569 power-on hours and 600 unsafe shutdowns. The unsafe-shutdown count is cumulative; it is not, by itself, proof of SSD failure. Repeated forced power-offs may contribute to that count.

**Interpretation:** The SMART report is reassuring about the SSD media and its recorded error history. It does not rule out an intermittent NVMe connection, slot, controller, power or PCIe communication problem. This limitation matters because a diagnostic centre had previously identified a loose NVMe/SSD connection.

### NVMe and filesystem messages in the current boot

The current boot was examined using a kernel-log filter for NVMe, I/O, read-only and filesystem messages.

The output showed that the NVMe device was detected and its partitions were listed. The root EXT4 filesystem was mounted read/write. No explicit NVMe timeout, reset, storage I/O error or EXT4 filesystem error was found in the output examined for the current boot.

The log also contained:

```text
nvme nvme0: using unchecked data buffer
nvme0: Ignoring bogus Namespace Identifiers
```

These lines were observed, but no evidence was found in this investigation that they represented the cause of the freezes. They should not be treated as proof of SSD failure.

### Earlier read-only filesystem messages

A photograph of an earlier boot showed repeated journald write failures, including messages of this form:

```text
systemd-journald: Failed to write entry to .../system.journal
Read-only file system (errno 30)
```

This is significant because it shows that the system was unable to write to its journal at that time. Possible explanations include filesystem errors or an underlying storage I/O problem, among other causes. The current boot mounted the root filesystem read/write, so the earlier messages do not establish that the filesystem is permanently read-only or that corruption has been confirmed.

An offline filesystem check has not yet been recorded as completed.

### Memory use

The system reported approximately 7.1 GiB of RAM. During the checks, the amount of memory available was reported between approximately 1.8 GiB and 1.9 GiB in one reading; another reading showed around 1.8 GiB available, with some swap in use.

A process memory listing showed substantial Firefox-related memory use. Several Firefox content processes were large. The Firefox Task Manager also showed high memory use by web applications/tabs, including Telegram Web, ChatGPT and Gmail.

This confirms that the browser workload was memory-intensive at the time of inspection. It does not prove that memory pressure caused a complete system freeze. No controlled test established a direct link between Firefox memory use and the hangs, and no Firefox configuration change was established as a fix.

The `memtester` command was attempted but the utility was not installed. Therefore, no memtester RAM test was completed today. The earlier HP Memory Quick Test had passed, but that does not replace a longer memory test.

### ACPI and firmware-related messages

The previous boot's logs contained the following ACPI errors:

```text
ACPI BIOS Error (bug): AE_AML_BUFFER_LIMIT, Index (0x000000032) is beyond end of object (length 0x32)
ACPI Error: Aborting method _SB.WMID.WQBZ due to previous error
ACPI Error: Aborting method _SB.WMID.WQBE due to previous error
```

These are genuine ACPI/firmware-related errors in the logs. Their relationship to the freezes has not been established.

The current boot's messages also included:

```text
ACPI: thermal: [Firmware Bug]: Invalid critical threshold (-274000)
```

The thermal zone was reported as `[THRM] (12 C)`. This suggests a firmware-reported thermal threshold/value anomaly, but the logs reviewed did not establish an actual overheating event.

### AMD graphics and other hardware-related log checks

The current boot's filtered logs showed that the AMD graphics driver (`amdgpu`) initialised. The inspection did not find a reported GPU reset, machine-check exception, explicit hardware error, NVMe timeout/reset, storage I/O error or EXT4 error in the selected output.

Other messages included:

```text
psp gfx command LOAD_TA(0x1) failed and response status is (0x7)
Runtime PM not available
```

These were recorded, but their significance to the system freezes was not established. The successful graphics initialisation does not rule out an intermittent graphics or platform issue.

### Realtek Wi-Fi

The previously recorded Realtek RTL8821CE driver/firmware messages remain relevant:

```text
rtw88_8821ce: firmware failed to leave lps state
unhandled firmware c2h interrupt
```

No test today established that these messages caused the full-system hangs. The Wi-Fi driver remains an item to investigate, not a confirmed root cause.

### Firmware update availability

The command `fwupdmgr get-updates` was run.

It reported no available firmware update for the Samsung NVMe device or the system firmware. It listed an available UEFI dbx update, from version `20230501` to `20260402`. This is a UEFI Secure Boot revocation database update, not a BIOS update and not a demonstrated fix for the freezes.

The installed BIOS remained F.34. No compatible newer BIOS update for the exact product SKU `50M62PA#ACJ` was verified during this investigation. A BIOS package previously mentioned during the discussion was found to apply to a different HP product family (15z-ef2xxx), not this 15s-eq2xxx laptop. It must not be used for this machine.

### Battery and CMOS observations

The earlier report that the battery level fell from approximately 90% to approximately 11% while the laptop lid was closed overnight was discussed. This could relate to suspend power consumption or battery/power reporting, but it was not tested or diagnosed today.

The repeated CMOS warning/settings-reset reports also remain unresolved. No verified BIOS update or completed CMOS hardware repair was recorded today.

### Assessment at the end of 25 November

| Area | Evidence from today's investigation | Status |
|---|---|---|
| SSD media health | SMART passed; no media/data integrity errors or logged NVMe errors | Reassuring, but does not exclude a connection or controller issue |
| NVMe physical connection | A diagnostic centre had previously identified a loose connection | Important hardware finding; current physical condition not verified |
| Filesystem | Earlier boot showed journald write failures and read-only filesystem messages; current boot mounted root read/write | Needs an offline filesystem check; cause not established |
| RAM | Earlier HP Memory Quick Test passed; `memtester` was not installed today | No extended memory test completed today |
| Memory pressure | Firefox processes and web tabs used substantial RAM | Observed; not proven to cause system hangs |
| Kernel | Problems reported on both 6.17.0-35 and 7.0.0-43 | No single kernel version identified as the cause |
| ACPI/BIOS | ACPI AML errors and an invalid thermal threshold message were logged | Firmware anomalies observed; causal link unconfirmed |
| AMD graphics | Driver initialised; no GPU reset found in the selected log output | No confirmed graphics fault |
| Realtek Wi-Fi | Driver/firmware errors previously recorded | Causal link to freezes unconfirmed |
| BIOS update | F.34; no system firmware update offered by `fwupdmgr` | Compatible newer BIOS not verified |
| Battery/CMOS | Overnight battery drop and CMOS reset warnings reported | Not diagnosed |

### Next steps

1. Back up important files before further hardware or filesystem work.
2. Have the NVMe SSD connection and retaining screw/slot inspected and the SSD properly reseated. This is justified by the earlier physical finding of a loose connection; it is not a claim that the connection has been proven to cause every freeze.
3. Run an offline filesystem check on the Ubuntu root partition while it is unmounted, after backup. The root partition was identified in the boot output as `/dev/nvme0n1p2`; verify the partition before running any repair.
4. Run an extended memory test, preferably the HP UEFI memory test, because a memtester test was not completed today.
5. Continue recording the exact time of any freeze and inspect the previous boot's kernel logs after the next forced restart, looking specifically for NVMe resets/timeouts, I/O errors, GPU hangs, machine-check errors and memory faults.
6. Verify any BIOS update only through HP support for the exact product number `50M62PA#ACJ`. Do not install firmware intended for a different HP model.

**Conclusion:** The root cause of the freezes remains unconfirmed. The most actionable hardware lead is the previously identified loose NVMe connection, while the earlier read-only filesystem messages warrant an offline filesystem check. Today's SMART results are reassuring about the SSD media, but they do not eliminate an intermittent connection or platform fault.


### Checklist for the repair person

Please inspect and test the following, in this order:

1. **NVMe SSD connection:** Remove and reseat the Samsung NVMe SSD. Check that it is properly fitted and secured with its retaining screw. Inspect the M.2 slot and SSD contacts for damage or looseness. A previous inspection identified a loose SSD connection.
2. **SSD and M.2 slot stability:** Check whether the SSD is consistently detected across repeated boots and during sustained read/write activity. If available, test with a known-good NVMe SSD before recommending replacement.
3. **RAM:** Run an extended memory test, preferably the HP UEFI memory test. The earlier HP Memory Quick Test passed, but an extended test has not yet been completed.
4. **CMOS/RTC battery:** Check the CMOS/RTC battery and investigate why BIOS settings have repeatedly reset or shown a CMOS invalid warning.
5. **Battery and power:** Check battery health, charging behaviour and power stability, considering the reported overnight battery drop while the laptop lid was closed.

**Important:** The SSD's SMART health check passed, so do not recommend replacing it solely because the laptop freezes. First inspect the physical connection and test the slot/drive stability. Do not format the SSD or reinstall Ubuntu as part of the initial inspection. Back up important files before hardware or filesystem work.


### Ubuntu 26.04 LTS upgrade and first boot

A full Ubuntu release upgrade was carried out on 25 November 2026 as part of the attempt to eliminate possible software, kernel, driver and power-management causes of the laptop's freezes and unexpected shutdowns. The upgrade was an intervention in the troubleshooting process; it was not itself the original objective and does not establish that the hardware problem has been fixed.

#### Upgrade details

- Starting release: Ubuntu 24.04 LTS (Noble).
- Target release offered and installed: Ubuntu 26.04 LTS (Resolute Raccoon).
- The release upgrade was started from the terminal with `sudo do-release-upgrade`.
- The upgrader warned that the installed Node.js package was an unofficial package from the `nodistro` source. The user chose to continue.
- The package plan reported 36 packages to be removed, 282 new packages to be installed and 1,780 packages to be upgraded.
- The estimated download was approximately 2,833 MB.
- Package downloads used the Indian Ubuntu archive, `http://in.archive.ubuntu.com/ubuntu`. The download was slow at times despite a Fast.com result of approximately 36-38 Mbps on the Jio connection. The download nevertheless completed.
- During the upgrade, Snap packages were refreshed, including `core20`, `core24`, `chromium`, `brave` and `snapd`.

#### Configuration prompts handled

- For the libc/system library prompt asking whether services should be restarted automatically during package upgrades, **Yes** was selected.
- For the Docker prompt asking whether to restart the Docker daemon, **Yes** was selected. This can stop running containers; containers only return automatically if their restart policies or service configuration provide for it.
- The upgrader detected a locally modified `/etc/gdm3/custom.conf`. The difference showed that the existing file enabled automatic login for user `i12`, while the package maintainer's version removed those active settings and supplied commented examples. The user reported that they already have to enter a password during login (and encounter a second password prompt). The package maintainer's version (**Y**) was selected. This changes the GDM configuration; it is not a demonstrated fix for system freezes or shutdowns.

#### Completion and restart

The release upgrader reported:

```text
System upgrade is complete.
Restart required
```

The user first typed `y` after the upgrader had returned to the shell; the shell responded `y: command not found`. This did not damage the completed upgrade. A manual restart using `sudo reboot` was then advised.

After reboot, the laptop displayed the Ubuntu Pro welcome screen, indicating that the upgraded desktop had started. The screen offered enabling Ubuntu Pro or skipping it. Ubuntu Pro is optional; no evidence in this session confirms that it was enabled. The user was advised that the free personal subscription can provide extended security maintenance and other security features, but it is not a crash-repair service.

#### What this upgrade establishes - and what it does not

- The release upgrade completed and the laptop reached the Ubuntu 26.04 desktop welcome/setup screen after reboot.
- This is evidence that the system successfully booted into the upgraded environment at least once.
- It does **not** establish that intermittent freezes, unexpected shutdowns, kernel panics, CMOS warnings or storage detection failures have been fixed.
- It does **not** repair a loose NVMe connection, defective RAM, a failing power component, a CMOS/RTC battery issue or other physical fault.
- No post-upgrade stability test or post-upgrade crash-log analysis had yet been completed when this entry was written.
- The earlier finding of a loose NVMe connection, previous read-only filesystem messages, ACPI errors and CMOS warnings remain relevant and must not be dismissed because the operating system upgrade succeeded.

#### Next troubleshooting work after initial setup

1. Finish the Ubuntu first-run welcome/setup screens and confirm the release and running kernel with `cat /etc/os-release` and `uname -r`.
2. Confirm that Wi-Fi, graphics, audio, suspend/resume and normal shutdown work in the upgraded installation.
3. Check package-manager health and whether the release upgrade left any packages unconfigured before installing unrelated software.
4. Continue monitoring for freezes and unexpected shutdowns. If a freeze requires a forced power-off, inspect the previous boot's kernel logs after restarting.
5. Arrange physical inspection of the NVMe SSD seating/retaining screw and M.2 slot, as already noted in the repair-person checklist.
6. Complete an offline filesystem check and extended RAM test after appropriate backup and preparation.
7. Continue investigating the CMOS/RTC warning and overnight battery drain separately from the software upgrade.

**Status at the end of the session:** Ubuntu 26.04 LTS upgrade completed; the laptop reached the post-upgrade Ubuntu Pro welcome screen. Whether the original crash/shutdown problem is resolved remains **untested and unknown**.

### Firmware metadata refresh and Secure Boot update

After the Ubuntu 26.04 LTS upgrade, the LVFS firmware metadata was refreshed with:

```bash
sudo fwupdmgr refresh --force
sudo fwupdmgr get-updates
```

The metadata refresh completed successfully and reported that eight devices were updatable in the metadata and that one update had been published for a supported device. The subsequent update check identified the following:

| Device | Result |
|---|---|
| System Firmware (HP BIOS/UEFI) | No available firmware update |
| Samsung NVMe SSD (`MZVL4512HBLU-00BH1`) | No available firmware update |
| UEFI dbx | Update available and subsequently installed |
| Windows Production PCA, KEK CA, SBAT, UEFI CA, Secure Boot DB and Secure Boot KEK | No available updates |

The UEFI dbx update completed successfully, from version `20230501` to `20260402`. This is the Secure Boot revocation database, not the HP BIOS. It does not establish a fix for the laptop's freezes or unexpected shutdowns.

At the optional firmware-report prompt, the user declined to upload the report and chose the default `N` when asked whether to disable future report prompts. This preference does not affect firmware installation.

**Result:** The BIOS remained at F.34, and the Samsung SSD firmware remained at HPS3NHAV. LVFS did not offer a BIOS or SSD firmware update for the detected devices at this check.

### Ubuntu package updates after the release upgrade

The package lists were refreshed successfully:

```bash
sudo apt update
```

The configured repositories reported the `resolute`, `resolute-updates`, `resolute-security` and `resolute-backports` suites. The first refresh reported one package available for upgrade: `libxrender1`.

The available version was:

- Installed: `1:0.9.12-1build1`
- Available: `1:0.9.12-1ubuntu0.26.04.1`

The user ran:

```bash
sudo apt upgrade
```

The upgrade completed successfully. `libxrender1` was updated to `1:0.9.12-1ubuntu0.26.04.1`. The transaction upgraded one package, installed none and removed none. Apt described it as one standard LTS security update.

The apt output also listed additional security updates available through Ubuntu Pro's optional `esm-apps` service. This was informational; it did not indicate that the package upgrade had failed. No evidence was established that the `libxrender1` update would resolve the laptop's hardware-related symptoms.

### Storage capacity and RAM discussion

The user reported approximately 290 GB free on the 512 GB SSD (about 222 GB used). This is ample free space; no storage cleanup was needed for the current troubleshooting. The amount of data stored on the SSD does not directly consume RAM or cause background processes to run. Low free disk space can cause separate system problems, but the reported free capacity does not suggest that condition.

The distinction between SSD storage, RAM, swap and background-process usage was discussed. The following checks were suggested but had **not yet been run** at the end of this session:

```bash
free -h
systemd-cgtop
```

No new RAM diagnostic or background-process measurement was completed after the Ubuntu release upgrade.

### BIOS update investigation - status

The user shared a proposed Gemini procedure for downloading an HP Windows BIOS SoftPaq from Ubuntu, extracting it and applying it through HP UEFI Firmware Management using a USB drive or EFI partition.

The general concept of applying an HP BIOS update through a supported UEFI firmware interface may be valid, but the exact package, required extracted files, folder structure and availability of the relevant menu on this laptop have **not** been verified. No BIOS package was downloaded, no firmware files were copied to USB or `/boot/efi`, and no BIOS flash was attempted.

The exact product number remains `50M62PA#ACJ` (HP 15s-eq2143AU; DMI family HP Laptop 15s-eq2xxx). Any BIOS package and installation method must be confirmed for this exact product. Do not use a package for another HP family, and do not assume that the absence of an LVFS update means that an HP SoftPaq is necessarily available or compatible.

### Status after these additional steps

- Ubuntu 26.04 LTS release upgrade: completed; stability remains untested.
- LVFS metadata: refreshed successfully.
- UEFI dbx: updated successfully to `20260402`.
- HP System Firmware/BIOS: no LVFS update available; BIOS remains F.34.
- Samsung NVMe firmware: no LVFS update available; firmware remains HPS3NHAV.
- Ubuntu package update: `libxrender1` updated successfully.
- SSD free space: approximately 290 GB; no cleanup required.
- RAM/background-process check after the release upgrade: not yet performed.
- Root cause of the freezes, unexpected shutdowns, boot-drive detection failures and CMOS warnings: still unknown.

The successful firmware metadata refresh, dbx update and package update are maintenance results, not evidence that the original fault has been fixed. Continue with post-upgrade stability observation and the previously listed hardware investigations, especially the known loose NVMe connection, filesystem history, RAM, CMOS/RTC battery and power behaviour.



## 29 November 2026 —Technician inspection and reported improvement

The laptop was taken to a technician on 29 November 2026 for a physical inspection.

### Work reported by the technician

- The technician checked the internal connections.
- The motherboard was cleaned.
- The RAM was cleaned.
- The hard disk/SSD connection was checked. The user understands that the connection may now have been fixed, but the exact reseating or repair procedure was not confirmed.
- The technician advised that more thorough servicing is required.

The laptop contains a Samsung 512 GB NVMe SSD (model `MZVL4512HBLU-00BH1`). The technician's reference to the hard disk connection is recorded here as the storage connection; the precise work performed should be confirmed if possible.

### User's observation after the visit

The user reported that unexpected restarts have become much less frequent since the technician's inspection. This is an encouraging improvement following physical work on the laptop.

The improvement is consistent with the possibility that an internal connection or contamination/cleanliness issue contributed to the instability. However, it does not prove which specific intervention helped, nor does it establish that the underlying problem is fully resolved.

At the time of this entry, it had not yet been confirmed whether complete system freezes had stopped, whether boot-drive detection errors had returned, or whether the recommended thorough servicing had been completed.

### Current status and follow-up

- Unexpected restarts: noticeably fewer, according to the user.
- NVMe/SSD connection: checked by the technician; possibly corrected, but exact repair details are unconfirmed.
- Motherboard and RAM: cleaned.
- Further servicing: technician recommended more thorough servicing; pending.
- Root cause: not conclusively established.
- Long-term stability: still requires observation.

Continue using the laptop normally and record any recurrence of a freeze, unexpected restart, boot-drive detection error or CMOS warning. Avoid making unnecessary kernel, BIOS or firmware changes while assessing the effect of the physical inspection. The previous BIOS, SSD, filesystem, RAM and power/CMOS findings remain part of the diagnostic history.

**Assessment:** The reduction in restarts after the technician's physical inspection is a meaningful positive development. It increases the importance of the hardware/connection line of investigation, particularly the NVMe/SSD connection previously identified as loose. It is not yet evidence that all symptoms have been fixed.

## 1 December 2026 — RAM pressure during multitasking

The laptop showed an Ubuntu "Application Stopped" / low-memory warning while several application windows were open. Ubuntu indicated that an application using a large amount of memory had been stopped.

The investigation on 1 December focused on the available RAM, swap usage and the processes consuming memory. The laptop has 8 GB of physical RAM, of which approximately 6.6 GiB was reported as usable by Ubuntu.

### Memory and swap readings

The output of `free -h` was:

```text
Mem: 6.6Gi total, 5.3Gi used, 528Mi free, 810Mi buff/cache, 1.3Gi available
Swap: 4.0Gi total, 2.2Gi used, 1.8Gi free
```

The active swap configuration was:

```text
NAME      TYPE SIZE USED PRIO
/swap.img file 4G 2.2G -1
```

This confirms that the system was under memory pressure: most physical RAM was in use and approximately 2.2 GiB of the 4 GiB swap file was occupied. Swap use alone does not prove that the system was actively thrashing; some pages may have been moved to swap earlier and remained there.

### Processes using memory

The process list, sorted by memory use, showed that Firefox accounted for a substantial share of the listed process memory. Several Firefox processes were individually using hundreds of megabytes of resident memory. The largest observed processes were approximately:

| Process | Approximate resident memory |
|---|---:|
| Firefox content process | 758 MB |
| Firefox process | 578 MB |
| Other Firefox processes | 510 MB, 506 MB, 358 MB, 347 MB, 306 MB and smaller |
| GNOME Shell | 169 MB |

Firefox uses multiple processes for tabs, site isolation and browser functions. These figures are separate processes and should not be interpreted as separate browser windows. The process listing establishes that Firefox was a major memory user at the time of the check, but it does not identify which individual tab, website or extension was responsible.

The user had previously stopped using Chromium to reduce browser memory consumption. The present readings show that Firefox alone can still account for substantial memory use when many tabs or demanding web applications are open. A long ChatGPT conversation may also add to browser page memory, particularly when it contains many messages and embedded elements; this was discussed as a possible contributor, not measured independently.

### Swap activity and system load

The output of `vmstat 1 5` showed:

```text
procs -----------memory---------- ---swap-- -----io---- -system-- -------cpu-------
 r b swpd free buff cache si so bi bo in cs us sy id wa st gu
 1 0 2353484 1042072 8448 552824 321 401 1300 768 2998 18 10 5 85 0 0 0
 0 0 2353484 1041280 8448 552760 0 0 104 0 4022 6368 2 2 97 0 0 0
 0 0 2353484 1040344 8448 552760 0 0 0 0 7463 7401 2 2 97 0 0 0
 0 0 2353480 1039744 8448 553152 4 0 4 392 4082 6502 1 2 97 0 0 0
 2 0 2353480 1038880 8448 553152 0 0 0 0 3918 6316 1 2 97 0 0 0
```

The first sample showed some swap-in and swap-out activity. The following samples showed little or no swap activity. CPU idle time was approximately 85-97%, with no blocked processes and no sustained I/O wait in these samples.

**Interpretation:** At the time of this short sample, the laptop had memory pressure, but the output did not show sustained heavy swapping or a CPU bottleneck. These readings are a snapshot and may differ when the workload changes.

### Firefox cookies, cache, extensions and long ChatGPT threads

The possible effect of browser cleanup was discussed:

- Deleting cookies is not expected to make a meaningful difference to ongoing RAM use; it can sign the user out of websites.
- Clearing the browser cache is mainly a storage/cache operation and is unlikely to provide a lasting reduction in RAM use.
- Removing or disabling extensions that are not needed may reduce their background memory use.
- Restarting Firefox can release memory retained during a long browsing session.
- Many open tabs and memory-intensive web applications are plausible contributors to the observed Firefox memory footprint.
- A very long ChatGPT conversation may require additional memory for the browser to render and manage the page. Its individual contribution was not measured.

No extensions were removed, no cookies or cache were cleared, and no controlled browser comparison was performed as part of this investigation. Therefore, none of these actions has been established as a fix.

### Practical assessment and proposed response

The immediate issue is limited physical RAM during heavy multitasking, rather than insufficient SSD storage. The laptop had approximately 290 GB of SSD space free, as recorded in the earlier entry; that free space does not increase available RAM.

The following options were discussed:

1. Consider increasing the swap file from 4 GiB to 8 GiB. This may give Ubuntu more room during memory pressure, but it does not add physical RAM and cannot provide the performance of additional RAM. No swap change was made during this investigation.
2. Review and disable or remove Firefox extensions that are no longer needed. No extension changes were made.
3. Investigate whether the laptop's exact hardware configuration supports a physical RAM upgrade to 16 GB before purchasing memory. Compatibility and upgradeability have not yet been verified.
4. Keep the present kernel, BIOS and firmware configuration unchanged while monitoring the improvement following the technician's 29 November physical inspection.

### Status on 1 December

| Area | Observation | Status |
|---|---|---|
| Physical RAM | 6.6 GiB usable; 5.3 GiB used in the recorded snapshot | Memory pressure observed |
| Swap | 4 GiB configured; 2.2 GiB used | Occupied; sustained thrashing not demonstrated |
| Firefox | Multiple processes using hundreds of MB each | Major observed memory user |
| GNOME Shell | Approximately 169 MB resident memory | Recorded |
| CPU | 85-97% idle in the sampled output | No CPU bottleneck indicated |
| I/O wait | 0% in the sampled output | No sustained I/O wait indicated |
| SSD storage | Approximately 290 GB free, from the earlier check | Not a storage-capacity problem |
| Swap increase | 8 GiB discussed | Not performed |
| Physical RAM upgrade | 16 GB discussed | Compatibility not yet verified |
| Browser cleanup | Extensions and long sessions discussed | No changes made |

**Conclusion:** The 1 December readings support memory pressure during multitasking, with Firefox accounting for a substantial portion of the observed process memory. They do not establish that Firefox caused the earlier system freezes or unexpected restarts, particularly given the improvement reported after the technician's physical inspection on 29 November. No additional terminal diagnostics or system configuration changes were considered necessary at the end of this session.

