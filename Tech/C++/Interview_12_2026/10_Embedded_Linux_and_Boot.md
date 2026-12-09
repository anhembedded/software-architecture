---
title: "Embedded Linux, Boot and Drivers"
tags:
  - interview
  - embedded
  - english/b2
status: review
---

# Embedded Linux, Boot and Drivers

[[00_Interview_Map|Back to interview map]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open technical notes only for follow-up questions. Code snippets are illustrative unless stated otherwise.

## 1. How does an operating system boot?

**Spoken answer**

After power-on or reset, firmware initializes enough hardware to start the boot process. A bootloader then loads the operating system kernel and passes the required boot information. The kernel initializes memory management, drivers, and other core subsystems. Finally, it starts the first user-space process, which brings up services and applications.

```mermaid
flowchart LR
    R[Reset] --> F[Boot ROM / firmware]
    F --> B[Bootloader]
    B --> K[Kernel]
    K --> I[Init process]
    I --> S[Services and applications]
```

> [!note]- Technical notes
> PC firmware may perform POST; embedded boards often follow a SoC-specific Boot ROM and staged bootloader sequence. Linux commonly uses a device tree, kernel command line and optional initramfs. Bare-metal firmware can start without an operating system or a separate bootloader.

## 2. What is a bootloader?

**Spoken answer**

A bootloader is an early-stage program that prepares the system for the next stage of boot. It may initialize hardware, locate and load a firmware image or kernel, pass configuration information, and transfer control to it. In embedded systems, it can also support firmware updates and recovery.

> [!note]- Technical notes
> Bootloaders can reside in ROM, Flash, eMMC or other boot media. Some systems verify image authenticity before execution; others execute images directly from Flash instead of copying them into RAM.

## 3. What is U-Boot?

**Spoken answer**

U-Boot is an open-source bootloader commonly used in embedded systems. It supports many hardware architectures and can load a Linux kernel from storage or a network. It also provides commands and configuration options that are useful for board bring-up, boot debugging, and recovery.

> [!note]- Technical notes
> A board may use several stages before full U-Boot, such as a small SPL. Exact boot media and commands depend on configuration. U-Boot is common in embedded Linux, not a universal bootloader for every Android device.

## 4. What is a device driver?

**Spoken answer**

A device driver is software that controls a hardware device and provides a standard way for the rest of the system to use it. It hides device-specific details such as register access, interrupts, and data transfers. This allows higher-level software to work with a consistent interface.

> [!note]- Technical notes
> Drivers can run in kernel space or, in some designs, user space. Linux may expose devices through character devices, subsystem interfaces, or other abstractions. `printf` is a C library function, not a UART driver API by itself.

## 5. What is a device tree, and how is it related to a driver?

**Spoken answer**

A device driver is a software component that acts as a bridge between the operating system and a hardware device. Instead of interacting directly with the hardware, applications and the operating system communicate through the driver.

The driver handles all the hardware-specific details, such as accessing device registers, processing interrupts, and managing data transfers. This abstraction allows higher-level software to use different hardware devices through a consistent interface without needing to know how each device works internally

```dts
// Simplified illustrative node; actual bindings depend on the board.
serial@40000000 {
    compatible = "vendor,example-uart";
    reg = <0x40000000 0x1000>;
    status = "okay";
};
```

> [!note]- Technical notes
> DTS source is compiled into a DTB. Properties such as `compatible`, `reg`, `interrupts`, and `clocks` help the kernel identify and configure devices. A device tree describes hardware; it is not executable driver code. The exact `reg` encoding depends on the parent bus.

## Quick recall

- Bootloader vs kernel? Loads and prepares the next stage vs manages the running OS.
- Device tree vs driver? Hardware description vs hardware control.
- Does every MCU need U-Boot? No.
- What comes after Linux kernel initialization? The initial user-space process and services.
