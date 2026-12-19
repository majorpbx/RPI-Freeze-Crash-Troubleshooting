# RPI-Freeze-Crash-Troubleshooting

# Raspberry Pi freeze and crash field guide

For Raspberry Pi computers running Raspberry Pi OS Buster, Bookworm or Trixie. Run the Linux commands either over SSH or at a keyboard and display attached to the Pi. Windows commands run on your SSH client PC. If the Pi is frozen now, start at step 1. If it has already restarted, start at step 3. If it is healthy, start at step 4. An incident can affect one application, the desktop, networking, storage, or the whole system. Identify which paths still work before changing anything.

## 1. Test what is still alive

1. Record the time (including time zone), what the Pi was doing, and any recent changes. Photograph any kernel message on screen, including lines above the last line. Note whether you saw the boot screen return on its own.
2. If you use SSH, try the Pi’s known IP address from a second computer. For local-only troubleshooting, go straight to item 3. On Windows use the following, substituting its address and your Pi login. Test these once while the Pi is healthy so you know what normally succeeds.

```powershell
ping -n 4 192.168.1.50
Test-NetConnection 192.168.1.50 -Port 22
ssh youruser@192.168.1.50
```

3. At the Pi keyboard, use the existing shell or press Ctrl+Alt+F2 for a text login if the desktop is frozen. For SSH-only access, use your existing session or try a fresh login in another terminal. In any working shell type `date -Is` twice a few seconds apart and run `uptime`. A new timestamp shows that user processes are still running. A freshly reset uptime suggests a reboot.
4. Choose the first matching row.

| What works | Next action |
|---|---|
| Other applications work, one application stopped | Save its logs and process state before restarting that application. For a system service use step 5. |
| Screen is frozen, SSH or a text console executes commands | Capture step 2. Inspect desktop, graphics and memory evidence in step 5. |
| Local shell works, remote access fails | Run `ip -br addr`, `ip route`, `systemctl status ssh --no-pager`, and `ss -ltn`. Check whether the IP changed and whether port 22 is listening. If IP works but hostname fails, investigate name resolution. |
| Ping works, SSH connection stalls | Try the attached keyboard and display if available. If this is a headless Pi, record the local result as untested. Ping alone only shows that something at that address can answer ICMP. Check for memory pressure, blocked I/O and SSH service failures. |
| No tested path responds | Photograph the local screen or save the last SSH output and note LED behavior. If the board stays inaccessible and you must restore it, power-cycle once and record when you did so. A forced power cut can damage unwritten data. Proceed directly to step 3. |
| Pi restarted by itself | Note the time and read the previous boot in step 3 before another restart changes the boot numbering. |

## 2. Capture live evidence before restarting

Run the following in a working shell. If a command hangs, move to another existing shell. Record which command stalled. If storage is suspect, save the SSH terminal output on your client or photograph the local screen.

```bash
date -Is
uptime
free -h
vmstat 1 6
ps -eo pid,stat,wchan:24,comm,%cpu,%mem --sort=-pcpu | head -20
ps -eo pid,stat,rss,comm --sort=-rss | head -15
sudo dmesg | tail -100
```

- In `vmstat`, read samples after the first line of data. The first reports averages since boot. Compare sustained runnable tasks (`r`) with `nproc`. High CPU usage plus a repeatedly busy process points to CPU contention. Process CPU percentages from `ps` are lifetime averages. Use `top` for current activity.
- Check **available** memory in `free`. Low available memory, continuing swap-ins/outs (`si/so`) and long delays suggest memory pressure. Swap already in use, by itself, is weak evidence. Run `swapon --show` to see what backs it.
- A growing blocked count (`b`), repeated process state `D`, or high I/O wait (`wa`) warrants inspecting the kernel log. Tasks in `D` are waiting inside the kernel. The wait can involve a disk, network filesystem or driver.
- On a Pi with the utility installed, run `vcgencmd get_throttled` and `vcgencmd measure_temp` before reboot. Interpret the flags in step 5.
- Optional for a suspected I/O hang with a working root-capable shell: `echo w | sudo tee /proc/sysrq-trigger >/dev/null`, then `sudo dmesg | tail -200`. On kernels supporting Magic SysRq this prints blocked-task stacks. Capture the stack output in your SSH session or photograph it on the local display.
- After capture, restart only the affected application if practical. To restart the board from a responsive shell use `sudo systemctl reboot`.

## 3. Reconstruct the previous boot

```bash
sudo journalctl --list-boots
sudo journalctl -b -1 -n 150 --no-pager
sudo journalctl -k -b -1 -n 200 --no-pager
```

Boot 0 is the running boot. Boot -1 is the preceding recorded boot. Match timestamps to your incident and use its full boot ID in place of -1 if other boots intervened. Read the unfiltered ending first. Then search the same boot for clues:

```bash
sudo journalctl -b -1 --no-pager | grep -Ei 'under.?voltage|throttl|oom-kill|out of memory|killed process|mmc.*(error|timeout)|I/O error|EXT4-fs error|reset.*USB|uas|nvme.*timeout|soft lockup|hard lockup|blocked for more than|rcu.*stall|kernel panic|call trace|segfault'
```

Read the minute or two **before** the first relevant error, including messages from other services. Filesystem recovery in the new boot may be a consequence of pulling power. An abrupt log ending leaves several possibilities, including power loss, a kernel hang or storage that stopped accepting writes. A clean shutdown sequence points toward a requested reboot or shutdown. If no previous boot exists, check `/var/log/syslog*` and `/var/log/kern.log*` where present, including rotations. Use `less` for plain files and `zless` for gzip files. Current `dmesg` starts with the new kernel. Set up step 4 before trying to reproduce.

## 4. Prepare each healthy image once

Record the board, image, kernel, network configuration and root device. Save this output on your PC along with the power supply, cable, peripherals, storage make/model, and expected workload.

```bash
tr -d '\0' </proc/device-tree/model; echo
cat /etc/os-release
uname -a
findmnt -no SOURCE,FSTYPE,OPTIONS /
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT
df -h /
df -i /
ip -br addr
swapon --show
systemctl is-active NetworkManager dhcpcd
```

| Stock Raspberry Pi OS | Boot configuration | Network service to inspect first |
|---|---|---|
| Buster | /boot/config.txt and /boot/cmdline.txt | dhcpcd |
| Bookworm | /boot/firmware/config.txt and cmdline.txt in the same directory | NetworkManager |
| Trixie | /boot/firmware/config.txt and cmdline.txt in the same directory | NetworkManager |

Custom images can differ. Check `findmnt /boot` and `findmnt /boot/firmware` to see the actual boot mount. Trixie can use compressed RAM swap through rpi-swap. Use the observed swap device when investigating disk activity.

**Keep logs across reboots.** First run `sudo journalctl --list-boots`. If older boots are already available, skip the setup. Otherwise, on an ordinary writable root filesystem, create a dedicated journald drop-in. The 64 MB limit below is a starting budget for an SD card. Inspect free space first. If this filename already exists, review it instead of overwriting it.

```bash
sudo mkdir -p /etc/systemd/journald.conf.d /var/log/journal
sudo tee /etc/systemd/journald.conf.d/90-freeze-diagnostics.conf >/dev/null <<'CONF'
[Journal]
Storage=persistent
SystemMaxUse=64M
CONF
sudo systemd-tmpfiles --create --prefix /var/log/journal
sudo systemctl restart systemd-journald
sudo journalctl --flush
logger -t pi-freeze-test "Persistence check before planned reboot"
sudo journalctl --sync
```

At the next convenient time, run `sudo systemctl reboot`. After login run `sudo journalctl -b -1 -t pi-freeze-test --no-pager`. Seeing your marker proves the old boot is retrievable. If missing, check free space, whether /var/log is in RAM, read-only or overlay mounts, and other journald overrides. Persistent logs add writes and can still lose the last moments of a crash.

**Optional SSH capture on Windows.** On your Windows PC with OpenSSH, open PowerShell. Enable SSH on the Pi first through raspi-config if needed. Use a Pi account with journal access. Confirm you see kernel messages, and leave this window open during the workload:

```powershell
$log = "pi-kernel-$(Get-Date -Format yyyyMMdd-HHmmss).log"
ssh youruser@192.168.1.50 'journalctl -k -f -n 30 --no-pager' |
    Tee-Object -FilePath $log
```

If journal access is denied, use an authorized administrator account or run `ssh -t youruser@192.168.1.50 'sudo journalctl -k -f -n 30 --no-pager'` with the same Tee-Object pipeline, and enter the password at the prompt. The file stays in the Windows working directory if SSH disconnects. For an application incident, replace `-k` with `-u your-service.service`. For local-only monitoring, use step 6.

## 5. Interpret the first symptom and choose one test

| Evidence near the incident | What to check next |
|---|---|
| Under-voltage warning or firmware flags | Record flags before reboot. Repeat the same workload using a known-good, model-appropriate supply and cable. Pay particular attention to USB disk spin-up or a load change. |
| Temperature rises and throttling begins | Log temperature and flags under the original workload. Check fan operation, airflow and heatsink contact. Repeat with one cooling change. Throttling alone does not establish the cause of a freeze. |
| Repeated mmc timeouts, USB resets, NVMe timeouts, I/O errors, or ext4 remounts read-only | Identify the affected device with lsblk and findmnt. Preserve data first. Repeat using a cloned image on known-good media or test a USB cable/power path separately. Run filesystem repair only on an unmounted copy after backup. |
| OOM or Killed process | Identify the named process and preceding memory summary. The killed process was selected as a victim and may differ from the process that drove growth. Sample RSS across time; repeat with the suspected workload limited or stopped. |
| Desktop frozen but text login/SSH responds | Check `sudo journalctl -b -u display-manager`, the logged-in desktop user's `journalctl --user -b`, and kernel messages mentioning drm, vc4, v3d or GPU timeouts. Compare the same non-graphical workload from a console-only boot if feasible. Restarting the display manager ends graphical sessions. |
| One service fails while the rest of Linux works | Run `systemctl status NAME.service --no-pager` and `sudo journalctl -b -u NAME.service -n 100`. Substitute the actual unit name. Check its exit status, signal or dependency failure. Use -b -1 for a previous boot. |
| Loss of network only | From the local console ping the default gateway shown by `ip route`. Inspect `ip -s link`, the active network service journal and kernel link messages. Compare Ethernet with Wi-Fi where supported. |
| “watchdog: BUG: soft lockup”, RCU stall, hung task, Oops or kernel panic | Save the exact first warning and all following stack lines, kernel version, task and driver names. A soft-lockup report means a CPU failed to schedule normally for the detector interval. A hung task can be blocked waiting for I/O. A panic means the kernel stopped normal operation. Similar-looking screens can have different causes. |
| Root filesystem full or out of inodes | Check both `df -h /` and `df -i /`. Identify the growing log, cache or spool and preserve incident evidence before freeing space. |
| Repeated sudden restart without a shutdown sequence | Compare off-board logs, power and cable, and whether a hardware or service watchdog is configured. A watchdog-triggered reset can be the consequence of an earlier stall. |

### Decode Raspberry Pi throttling flags

The hexadecimal result can contain multiple flags. Low bits describe the current condition and the corresponding upper bits record it earlier in the same boot. Availability varies by board and firmware.

| Condition | Current mask | Occurred this boot |
|---|---:|---:|
| Under-voltage | 0x1 | 0x10000 |
| ARM frequency capped | 0x2 | 0x20000 |
| Throttled | 0x4 | 0x40000 |
| Soft temperature limit | 0x8 | 0x80000 |

Example: `throttled=0x50000` means under-voltage and throttling were recorded earlier. Neither flag is active at the moment of the reading. `0x50005` includes both current flags too. Neither value timestamps the event. A fresh boot showing `0x0` cannot rule out a power interruption in the preceding boot.

## 6. Capture an intermittent freeze with SSH or a local display

1. **At the Pi:** Sign in at a text console and run the command below. Leave that console visible during the test. Run the workload in a second console (Ctrl+Alt+F3) or in its usual service. Return to the monitoring console with Ctrl+Alt+F2 if you started it there. For a graphical workload that requires the desktop to stay visible, leave it active and try the text console when the symptom appears.

   ```bash
   sudo journalctl -k -f -n 30 --no-pager
   ```

2. **Over SSH:** Start the Windows capture in step 4 before reproducing the problem. Use a second SSH session for the workload or the live checks in step 2. If the connection drops, keep the client log and record the disconnect time. An SSH disconnect alone cannot establish that the entire Pi froze.
3. **At the first sign of trouble:** Note the time and the last visible warnings. If either shell responds, capture step 2 before restarting anything. Use Ctrl+C to leave the live log viewer if that is your only working shell.
4. **If neither available shell responds:** Photograph any visible error or preserve the SSH transcript. If a power cycle is necessary, record its time. After login use step 3. The journal may end before the fault, especially if the kernel stopped scheduling tasks or storage stopped accepting writes.

If the Pi never reaches Linux again, leave the original media intact. Try a known-good compatible image on spare media and the appropriate supply. Record any repeating ACT LED flash pattern and match it against the official boot warning codes for the exact board. A bootloader blink code and an activity light during a running-system freeze have different meanings.

## 7. Use Buster, Bookworm and Trixie as controlled tests

1. Start with the original image on compatible hardware. Write down the reproducible trigger, typical failure interval and how you recognize failure. Make a backup before changing the image.
2. For a media test, put the **same image** on a known-good spare card. Keep the board, PSU, peripherals and workload fixed. A fresh OS on a different card changes two variables at once.
3. For an OS comparison, reuse the same known-good test medium sequentially or control for card differences. Use a compatible build for each board. Buster is a useful comparison on a Pi 3; a Pi 5 needs a newer supported image. Match workload, data, desktop versus Lite, architecture where supported, and power/cooling. Record kernel and package versions.
4. Repeat each test through at least the usual failure window. If the freeze is intermittent, record elapsed time and repeat comparable runs. A failure that follows one image narrows the search to its kernel, drivers, packages or configuration. An image change alone cannot identify the responsible component.
5. Apply one targeted fix, repeat the original trigger, and check both symptoms and logs. For example, if a USB backup causes a freeze after 15 minutes, run the same backup past that point and verify completion and absence of the earlier resets. Only reintroduce a suspect condition if doing so is safe for the data and equipment.

### Incident record — copy for each test

| Date/time and time zone | Board / OS / kernel | Boot medium / PSU / peripherals | Trigger / elapsed time | SSH / local console (works, failed, untested) | First error / boot ID | Single change | Outcome / run duration |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

### Primary references

- [Raspberry Pi hardware, power requirements and boot diagnostics](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html)
- [Raspberry Pi engineer's get_throttled bit table](https://forums.raspberrypi.com/viewtopic.php?t=240215)
- [Raspberry Pi Bookworm migration guide](https://pip-assets.raspberrypi.com/categories/1261-transitioning/documents/RP-006519-WP-1-Transitioning%20from%20Bullseye%20to%20Bookworm.pdf)
- [Raspberry Pi engineer's Trixie swap notes](https://forums.raspberrypi.com/viewtopic.php?t=390708)
- [systemd journal storage](https://www.freedesktop.org/software/systemd/man/249/journald.conf.html) and [journalctl boot selection](https://www.freedesktop.org/software/systemd/man/251/journalctl.html)
- [Linux lockup detectors](https://docs.kernel.org/admin-guide/lockup-watchdogs.html) and [Magic SysRq diagnostics](https://docs.kernel.org/admin-guide/sysrq.html)
