# Proxmox Power Saving

[XDA's Proxmox power and disk-space recommendations](https://www.xda-developers.com/proxmox-ships-with-settings-that-quietly-waste-power-and-disk-space-and-one-cleanup-fixes-both/)
cover CPU governors, PCIe ASPM, and guest discard/TRIM. Check your actual settings
before changing them. Compare idle wall power and guest performance before and
after each change; CPU frequency alone does not measure power consumption.

Concepts

- [Processor P-states and C-states](https://www.thomas-krenn.com/en/wiki/Processor_P-states_and_C-states)
- [Generic Scaling Governors](https://www.kernel.org/doc/html/latest/admin-guide/pm/cpufreq.html?#generic-scaling-governors)
- [`intel_pstate` CPU Performance Scaling Driver](https://docs.kernel.org/admin-guide/pm/intel_pstate.html)
- [ASPM](https://en.wikipedia.org/wiki/Active_State_Power_Management)

Apps

- [powertop](https://linrunner.de/tlp/faq/powertop.html),
  [repo](https://github.com/fenrus75/powertop)
- [cpupower](https://hreniuc.dev/how-to-use-cpupower-cpu-governors)

Install on ubuntu:

```
sudo apt install powertop linux-tools-`uname -r`
```

Install on debian:

```
sudo apt install powertop linux-cpupower
```

Info:

- [CPU frequency
  scaling](https://wiki.archlinux.org/title/CPU_frequency_scaling)
- [thread1](https://forum.proxmox.com/threads/fix-always-high-cpu-frequency-in-proxmox-host.84270/)
- [thread2](https://forum.proxmox.com/threads/cpu-power-throttle-back-to-save-energy.27510/)
- [switch to acpi-cpufreq
  governor](https://silvae86.github.io/2020/06/13/switching-to-acpi-power/)
- [Building a Power Efficient Home Server](https://www.youtube.com/watch?v=MucGkPUMjNo)

Just in case you have AMD CPUs:
[thread3](https://forum.level1techs.com/t/gigabyte-server-activity-corner-proxmox-docker-and-config-notes/167614).

## Monitoring

CPU frequency

```sh
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_cur_freq
```

better yet:

```sh
watch grep \"cpu MHz\" /proc/cpuinfo
```

## Use cpupower

```console
root@fuji:~# cpupower frequency-info
analyzing CPU 0:
  driver: intel_pstate
  CPUs which run at the same hardware frequency: 0
  CPUs which need to have their frequency coordinated by software: 0
  maximum transition latency:  Cannot determine or is not supported.
  hardware limits: 800 MHz - 3.90 GHz
  available cpufreq governors: performance powersave
  current policy: frequency should be within 800 MHz and 3.90 GHz.
                  The governor "performance" may decide which speed to use
                  within this range.
  current CPU frequency: Unable to call hardware
  current CPU frequency: 3.90 GHz (asserted by call to kernel)
  boost state support:
    Supported: yes
    Active: yes
```

## CPU Governor

[About
governors](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/6/html/power_management_guide/cpufreq_governors):

The descriptions below apply to generic CPUFreq governors. In active mode,
[`intel_pstate`](https://docs.kernel.org/admin-guide/pm/intel_pstate.html)
provides its own `powersave` algorithm, which still raises frequency under load.
The active `amd-pstate-epp` driver also supports dynamic scaling with `powersave`.
For `acpi-cpufreq`, prefer `schedutil` when available if you want dynamic scaling;
the generic `powersave` governor requests the lowest frequency.

- cpufreq_performance - offers no power saving benefit;
- cpufreq_powersave - forces the CPU to use the lowest possible clock frequency,
  this frequency will be statically set, and will not change. This is more of a
  speed limiter than a power saver.
- cpufreq_ondemand - a dynamic governor that allows the CPU to achieve maximum
  clock frequency when system load is high, and also minimum clock frequency when
  the system is idle.
- cpufreq_conservative - like the ondemand governor, adjusts the frequency,
  however more gradually.
- cpufreq_userspace - allows userspace programs to set the frequency, used
  with the cpuspeed daemon.

### Show Scaling Driver and Available Governors

```sh
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_driver
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_available_governors
```

### Change Governor

To change governor until reboot:

```console
root@suprox:~# cpupower frequency-set -g powersave
Setting cpu: 0
Setting cpu: 1
Setting cpu: 2
Setting cpu: 3
```

Test guest workloads before making the change permanent. If performance or
stability suffers, restore the governor you recorded above with
`cpupower frequency-set -g <previous-governor>`.

To persist the choice, the article recommends the kernel parameter
`cpufreq.default_governor=powersave` (use your chosen governor). Follow the
[Proxmox bootloader instructions](https://pve.proxmox.com/wiki/Host_Bootloader#sysboot_edit_kernel_cmdline)
for the bootloader your host actually uses. Preserve existing parameters.

For **GRUB**, append the parameter inside `GRUB_CMDLINE_LINUX_DEFAULT` in
`/etc/default/grub`, then run:

```sh
update-grub
```

For **systemd-boot**, append the parameter to the existing single line in
`/etc/kernel/cmdline`, then run:

```sh
proxmox-boot-tool refresh
```

Reboot when convenient and check `scaling_governor` again. Drivers may select
their own defaults, so verify the result on your host. To undo this setting,
remove the parameter, rerun the matching bootloader command, and reboot.

## intel-pstate vs acpi-cpufreq

Is this still true? [acpi-cpufreq is
better](https://www.phoronix.com/scan.php?page=article&item=intel_pstate_linux315&num=10).
Switch the governor [to
acpi-cpufreq](https://silvae86.github.io/2020/06/13/switching-to-acpi-power/).

### Enable Power Saving Governor

To enable PowerSave (instead of Performance) governor:

```sh
echo "powersave" | tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
```

## Switch back to intel_pstate Governor

Ensure `intel_pstate=enable` is there for `GRUB_CMDLINE_LINUX_DEFAULT`
in `/etc/default/grub`. Then `sudo update-grub` and reboot.

To check:

```sh
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_driver
```

## Enable CPU Turbo Boost

Just make sure that:

```console
root@duo:~# cat /sys/devices/system/cpu/intel_pstate/no_turbo
0
```

To change it:

```sh
echo 0 | tee /sys/devices/system/cpu/intel_pstate/no_turbo
```

If you get
`tee: /sys/devices/system/cpu/intel_pstate/no_turbo: Operation not permitted`
this means turbo is disabled in BIOS.

## PCIe Active State Power Management

ASPM reduces power use on idle PCIe links and can help the system reach deeper
idle states. Check link capabilities and the current configuration as root:

```sh
lspci -vv | grep -E '^[[:xdigit:]]{2,4}:|LnkCap:|LnkCtl:'
```

`LnkCap` shows supported ASPM states; `LnkCtl` shows which are enabled. If the
hardware supports ASPM, enable it in BIOS/UEFI, reboot, and check again. Firmware
and driver policy can affect whether it becomes active.

The article flags network dropouts with Intel I225/I226 2.5GbE controllers when
ASPM is enabled. Have local console access before testing, and revert the BIOS
setting if networking or storage becomes unreliable.

## Reclaim Space with Guest Discard/TRIM

Deleting files inside a VM frees space in the guest filesystem. To return unused
blocks to thin-provisioned host storage, the guest must issue TRIM/UNMAP requests
and the virtual disk must pass them through. This can reclaim host capacity and,
when discards reach an SSD, reduce unnecessary internal writes. Snapshots may
continue to retain blocks.

In the Proxmox UI, select **VM → Hardware → Hard Disk → Edit → Discard** for each
applicable disk. Some guests also need **SSD emulation**. See the official
[`qm` manual's Trim/Discard guidance](https://pve.proxmox.com/pve-docs/qm.1.html).

Alternatively, inspect the disk configuration on the host:

```sh
qm config 100
```

For example, if VM 100's complete `scsi0` value is
`local-lvm:vm-100-disk-0,size=32G`, enable discard with:

```sh
qm set 100 --scsi0 local-lvm:vm-100-disk-0,size=32G,discard=on
```

Substitute your VM ID, disk key, and complete existing disk value, preserving
all other options. Confirm `discard=on` with `qm config 100` and apply any pending
changes before testing.

Inside a Linux guest, check discard support, trim unused blocks, and enable
periodic trimming if the distribution provides `fstrim.timer`:

```sh
lsblk --discard
sudo fstrim -av
sudo systemctl enable --now fstrim.timer
```

Checking **Discard** permits guest TRIM requests; it does not schedule trimming
or make every file deletion trigger it immediately.

On a host using the default `pve/data` LVM thin pool, inspect discard handling
and pool usage before and after trimming:

```sh
lvs -o lv_name,lv_size,data_percent,discards pve/data
```

`passdown` means the pool also passes discards to the underlying device. Adapt
the pool name to your setup; other storage backends have different reclamation
behavior. Reclaiming thin-pool space and passing TRIM to a physical SSD are
separate steps.

## Addressing `powertop` Recommendations

Create recommendation file:

```sh
sudo powertop --html
```

Add to `/etc/sysctl.conf`:

```
# recommended by powertop
kernel.nmi_watchdog=0
vm.dirty_writeback_centisecs=1500
```

Create `/etc/udev/rules.d/10-runtime-pm.rules`:

```
SUBSYSTEM!="pci", GOTO="power_runtime_rules_end"
ACTION!="add", GOTO="power_runtime_rules_end"

KERNEL=="????:??:??.?"
PROGRAM="/bin/sleep 0.1"

ATTR{power/control}=="*", ATTR{power/control}="auto"

LABEL="power_runtime_rules_end"
```

## More

Switch governor:
https://github.com/tteck/Proxmox/blob/main/misc/scaling-governor.sh

## Undervolting CPU

https://wiki.archlinux.org/title/Undervolting_CPU
