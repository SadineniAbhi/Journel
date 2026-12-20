# How Linux Boots

> Very high-level overview, not even the tip of the iceberg.
> Reference: [Linux boot process: a guide to get you started][ref]

[ref]: https://www.fosslinux.com/43278/linux-boot-process-a-guide-to-get-you-started.html

## The big picture

Each stage does just enough to load the next one, then hands over control.

```text
 ┌──────────┐   ┌────────────┐   ┌──────────┐
 │ Firmware │──▶│ Bootloader │──▶│  Kernel  │
 │BIOS/UEFI │   │GRUB / sd-  │   │          │
 │ (POST)   │   │   boot     │   │          │
 └──────────┘   └────────────┘   └────┬─────┘
                                      │
       ┌──────────────────────────────┘
       ▼
 ┌───────────┐   ┌─────────┐   ┌───────┐
 │ initramfs │──▶│ systemd │──▶│ Login │
 │ (temp /)  │   │ (PID 1) │   │       │
 └───────────┘   └─────────┘   └───────┘
```

## The steps

1. **Firmware runs POST.** The machine's firmware (BIOS or UEFI) runs
   the Power-On Self-Test: it checks that the hardware (CPU, RAM, disks)
   works.
2. **Firmware starts the bootloader.** Common ones are **GRUB** and
   **systemd-boot**.
3. **Bootloader loads the kernel and the initramfs** into memory, then
   jumps to the kernel.
4. **Kernel sets up the hardware** and uses the **initramfs** as a
   temporary root filesystem. The initramfs has the drivers and tools
   needed to find and mount the **real root filesystem**. Once it's
   mounted, the kernel switches over to it.
5. **systemd starts as PID 1** (the first userspace process) and
   activates the **default target**, which starts all the services.
6. **You see the login screen.**

## Where `/boot` fits in

The firmware runs first, but `/boot` is where the files the boot needs live

## What amazed me

**How big a role systemd plays.** I already use it all the time without
thinking about it: when I install something like Postgres or Docker
directly on the machine (outside a container), it runs as a systemd
service, and I use `systemctl` to check on it.

```bash
systemctl status docker      # is the service running?
sudo systemctl start postgresql
sudo systemctl enable docker # start it at boot
```
