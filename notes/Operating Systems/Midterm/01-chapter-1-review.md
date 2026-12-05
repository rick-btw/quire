---
title: "Midterm Review: Chapter 1 (Introduction)"
description: Condensed midterm review of chapter 1, slides 1.1–1.58. Covers what an OS is, the boot process, interrupts and I/O, DMA, storage, multiprocessors, multiprogramming, dual mode and the timer.
tags: [operating-systems, midterm]
---
# Midterm Review: Chapter 1 (Introduction)

> [!abstract] Chapter 1, slides 1.1–1.58 · Stage 1 of the [[00-midterm-roadmap|Midterm Roadmap]]
> This is the condensed version. Each section links to its detailed note from the [[00-overview|chapter 1 notes]].

## 1. What an operating system is ★★★

An **operating system** is **a program that acts as an intermediary between the user and the computer hardware**.

**Three goals:**
1. Execute user programs and make solving user problems easier.
2. Make the computer system **convenient** to use.
3. Use the hardware **efficiently**.

**Four components of a computer system** (bottom up):
- **hardware** (CPU, memory, I/O)
- **operating system** (controls and coordinates the hardware)
- **application programs** (compilers, browsers, databases, games)
- **users** (people, machines, other computers)

<svg viewBox="0 0 700 392" width="100%" style="max-width:700px;display:block;margin:1.25em auto;font-size:13px" role="img" aria-label="Abstract view of the components of a computer system (slide 1.6): users 1 to n at the top, each talking both ways with a program such as a compiler, assembler, text editor or database system. The programs form the system and application programs layer, which sits on the operating system, which sits on the computer hardware." xmlns="http://www.w3.org/2000/svg">
<defs><marker id="mr-os-components-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--text-muted, #777)"/></marker></defs>
<rect x="50" y="12" width="90" height="46" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="95" y="40" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">user 1</text>
<rect x="190" y="12" width="90" height="46" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="235" y="40" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">user 2</text>
<rect x="330" y="12" width="90" height="46" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="375" y="40" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">user 3</text>
<rect x="570" y="12" width="90" height="46" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="615" y="40" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">user <tspan style="font-style:italic">n</tspan></text>
<text x="495" y="40" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:16px;font-weight:600">…</text>
<rect x="30" y="130" width="640" height="160" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<rect x="150" y="225" width="400" height="105" rx="5" style="fill:var(--bg, var(--background-primary, #fff));stroke:none"/>
<rect x="150" y="225" width="400" height="105" rx="5" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<rect x="245" y="275" width="210" height="105" rx="5" style="fill:var(--bg, var(--background-primary, #fff));stroke:none"/>
<rect x="245" y="275" width="210" height="105" rx="5" style="fill:var(--accent, #6c99bb);fill-opacity:0.38;stroke:var(--accent, #6c99bb)"/>
<text x="95" y="152" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">compiler</text>
<text x="235" y="152" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">assembler</text>
<text x="375" y="152" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">text editor</text>
<text x="615" y="152" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">database</text>
<text x="615" y="168" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">system</text>
<text x="495" y="152" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:16px;font-weight:600">…</text>
<text x="350" y="200" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">system and application programs</text>
<text x="350" y="255" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">operating system</text>
<text x="350" y="332" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">computer hardware</text>
<path d="M95,60 V128" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-start="url(#mr-os-components-m)" marker-end="url(#mr-os-components-m)"/>
<path d="M235,60 V128" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-start="url(#mr-os-components-m)" marker-end="url(#mr-os-components-m)"/>
<path d="M375,60 V128" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-start="url(#mr-os-components-m)" marker-end="url(#mr-os-components-m)"/>
<path d="M615,60 V128" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-start="url(#mr-os-components-m)" marker-end="url(#mr-os-components-m)"/>
</svg>

Users talk to programs, and programs reach the hardware **only through the OS** (slide 1.6).

**Points of view:**
- A PC user wants convenience and performance and doesn't care about utilization.
- A shared mainframe must keep **all** users happy.
- Handhelds optimize **usability and battery life**.
- Embedded systems have little or no UI.

**Two system-view definitions:**
- **Resource allocator**: manages all resources and settles conflicting requests **efficiently and fairly**.
- **Control program**: controls program execution to **prevent errors and improper use**.

**The kernel** is *the one program running at all times on the computer*. Everything else is a **system program** (ships with the OS) or an **application program**. There's no universally accepted definition of an OS; "everything the vendor ships" is a rough approximation.

→ Details: [[01-what-is-an-operating-system]]

## 2. The boot process ★★★

The **bootstrap program** is firmware stored in **ROM/EPROM**, loaded at power-up or reboot. RAM is volatile and empty at power-on, which is why the first code must be in ROM. The bootstrap:
- **initializes all aspects of the system**, and
- **loads the kernel and starts it**.

A **bootloader** is a vendor-specific image that brings up the kernel. On a Linux PC, it's **GRUB**.

<svg viewBox="0 0 720 120" width="100%" style="max-width:720px;display:block;margin:1.25em auto;font-size:13px" role="img" aria-label="The boot chain on a BIOS PC: power on, CPU runs firmware in ROM, the BIOS initializes hardware and reads the MBR, the MBR's boot code (GRUB stage 1) loads the rest of GRUB, GRUB loads the kernel, the OS runs." xmlns="http://www.w3.org/2000/svg">
<defs><marker id="mr-boot-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--text-muted, #777)"/></marker></defs>
<rect x="10.0" y="22.0" width="96.0" height="40.0" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="58.0" y="47.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">power on</text>
<path d="M107,42 H126" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mr-boot-m)"/>
<rect x="128.0" y="22.0" width="96.0" height="40.0" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="176.0" y="47.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">ROM</text>
<text x="176.0" y="90.5" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:11px">CPU starts here</text>
<path d="M225,42 H244" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mr-boot-m)"/>
<rect x="246.0" y="22.0" width="96.0" height="40.0" rx="5" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="294.0" y="47.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">BIOS</text>
<text x="294.0" y="83.5" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:11px">init hardware</text>
<text x="294.0" y="97.5" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:11px">find boot disk</text>
<path d="M343,42 H362" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mr-boot-m)"/>
<rect x="364.0" y="22.0" width="96.0" height="40.0" rx="5" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="412.0" y="47.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">MBR</text>
<text x="412.0" y="83.5" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:11px">sector 0</text>
<text x="412.0" y="97.5" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:11px">512 B → 0x7C00</text>
<path d="M461,42 H480" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mr-boot-m)"/>
<rect x="482.0" y="22.0" width="96.0" height="40.0" rx="5" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="530.0" y="47.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">GRUB</text>
<text x="530.0" y="90.5" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:11px">stage 1 → 1.5 → 2</text>
<path d="M579,42 H598" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mr-boot-m)"/>
<rect x="600.0" y="22.0" width="96.0" height="40.0" rx="5" style="fill:var(--accent, #6c99bb);fill-opacity:0.38;stroke:var(--accent, #6c99bb)"/>
<text x="648.0" y="47.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">kernel</text>
<text x="648.0" y="90.5" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:11px">OS running</text>
</svg>

**The steps (slide 1.12):**
0. Power on.
1. The CPU looks in **ROM**.
2. It finds the **BIOS** and runs it.
3. The BIOS initializes the hardware.
4. The BIOS looks for the **MBR** on the boot device.
5. It finds the MBR: **512 bytes**, with partition information.
6. The MBR is copied to **memory address `0x7C00`**. It's GRUB stage 1. (The slide says "physical disk", but `0x7C00` is a RAM address.)
7. GRUB finds Linux and loads the kernel.
8. Linux runs.

The MBR is the **first sector (sector 0)** of the disk:

<svg viewBox="0 0 700 110" width="100%" style="max-width:700px;display:block;margin:1.25em auto;font-size:13px" role="img" aria-label="The 512-byte MBR: bytes 0 to 445 are boot code (446 bytes), bytes 446 to 509 are the partition table of four 16-byte entries (64 bytes), and bytes 510 and 511 are the 0x55AA boot signature (2 bytes)." xmlns="http://www.w3.org/2000/svg">
<defs><marker id="mr-mbr-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--text-muted, #777)"/></marker></defs>
<rect x="20.0" y="20.0" width="574.9" height="44.0" rx="0" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="307.5" y="47.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">boot code: 446 B</text>
<rect x="594.9" y="20.0" width="20.6" height="44.0" rx="0" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<rect x="615.5" y="20.0" width="20.6" height="44.0" rx="0" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<rect x="636.2" y="20.0" width="20.6" height="44.0" rx="0" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<rect x="656.8" y="20.0" width="20.6" height="44.0" rx="0" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="636.2" y="47.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:1px"></text>
<rect x="677.4" y="20.0" width="2.6" height="44.0" rx="0" style="fill:var(--accent, #6c99bb);fill-opacity:0.38;stroke:var(--accent, #6c99bb)"/>
<text x="680.0" y="84.0" text-anchor="end" style="fill:var(--text-muted, #777);font-size:12px">partition table: 4 entries × 16 B = 64 B</text>
<text x="680.0" y="14.0" text-anchor="end" style="fill:var(--text-muted, #777);font-size:11px">boot signature 0x55AA: 2 B</text>
<text x="20.0" y="102.0" text-anchor="start" style="fill:var(--text-muted, #777);font-size:11px">byte 0</text>
<text x="594.9" y="102.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:11px">446</text>
<text x="680.0" y="102.0" text-anchor="end" style="fill:var(--text-muted, #777);font-size:11px">512</text>
</svg>

The boot code must be small because it has to fit in **one sector**.

| | **MBR** | **GPT** |
| --- | --- | --- |
| Where | Sector 0 | LBA 1 header + LBA 2–33 entries (+ a protective MBR at 0) |
| Partitions | **4 primary** (16-byte entries) | **128** (128-byte entries) |
| Addresses | **32-bit** LBA → max **2 TiB** | **64-bit** LBA, GUIDs |
| Safety | One copy, no checksum | Backup header and CRC32 checksums |
| Firmware | BIOS | **UEFI** |

**GRUB is file-system aware**, so it finds the kernel by **path** (no hardcoded sectors, no MBR update when kernels move). That makes it too big for the MBR, so it's **split into stages**:

| Stage | File | Where | Job |
| --- | --- | --- | --- |
| 1 | `boot.img` (446 B) | The MBR | Points to the next stage |
| 1.5 | `core.img` | The gap after the MBR | Has file-system drivers |
| 2 | `/boot/grub` | A partition | Shows the menu, loads the kernel |

**Firmware:**
- **BIOS**: firmware on the motherboard that initializes hardware and provides runtime services.
- **UEFI**: the BIOS's replacement; it uses **GPT**.
- **CSM**: lets UEFI boot old BIOS/MBR disks. **Disabling it** enables UEFI-only features such as fast boot.

**Disk:** a surface is divided into **tracks**, tracks into **sectors** (512 B or 4 KiB), and a **cluster** is a group of sectors.

→ Details: [[02-boot-process]], [[03-bios-and-uefi]], [[04-disk-structure]], [[05-mbr-and-gpt]], [[06-grub]]

## 3. Computer-system organization, interrupts and I/O ★★

**Organization:**
- CPUs and **device controllers** share memory over a **common bus**, and run **concurrently**.
- Each controller handles one device type and has a **local buffer**.
- The CPU moves data between memory and those buffers.
- When it finishes, the controller **raises an interrupt**.
- The OS has a **device driver** per controller, giving the kernel a **uniform interface**.

**Interrupts:**
- An interrupt transfers control to the **interrupt service routine** through the **interrupt vector** (a table of ISR addresses).
- The **address of the interrupted instruction** (the PC) and the **registers** must be saved.
- A **trap / exception** is a **software-generated interrupt**, caused by an **error** or a **system call**.
- **An OS is interrupt driven.**

| Topic | Two options |
| --- | --- |
| Finding the source | **Polling** (ask every device) vs **vectored** (the device supplies an index) |
| Interrupt lines | **Non-maskable** (critical errors, can't be disabled) vs **maskable** (can be turned off briefly) |
| I/O | **Synchronous**: control returns only when I/O completes, so one request at a time. **Asynchronous**: control returns at once, and a **device-status table** tracks the requests |

**The interrupt-driven I/O cycle:**
1. The driver starts I/O.
2. The controller does the I/O while the CPU keeps working.
3. The controller signals an interrupt.
4. The CPU runs the handler.
5. The CPU resumes the interrupted task.

**DMA** (direct memory access) is for **fast devices**. The controller moves a **whole block** directly to memory **without the CPU**, so there's **one interrupt per block** instead of one per byte.

→ Details: [[07-computer-system-organization]], [[08-interrupts]], [[09-io-structure]], [[10-dma]]

## 4. Storage ★★

- **Bit**, **byte** (8 bits), **word** (the native unit, e.g. 8 bytes). 1 KB = 1024 B, and so on.
- **Main memory** is the **only large storage the CPU accesses directly**. It's **random access** and **volatile**.
- **Secondary storage** is **large and nonvolatile**: HDDs (platters, tracks, sectors) and **SSDs** (faster).

<svg viewBox="0 0 640 292" width="100%" style="max-width:640px;display:block;margin:1.25em auto;font-size:13px" role="img" aria-label="Storage-device hierarchy from top to bottom: registers, cache, main memory, solid-state disk, hard disk, optical disk, magnetic tapes. Higher levels are faster, smaller and more expensive per byte; the top three are volatile." xmlns="http://www.w3.org/2000/svg">
<defs><marker id="mr-hier-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--text-muted, #777)"/></marker></defs>
<rect x="185.0" y="14.0" width="150.0" height="30.0" rx="3" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="260.0" y="33.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">registers</text>
<rect x="160.0" y="52.0" width="200.0" height="30.0" rx="3" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="260.0" y="71.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">cache</text>
<rect x="135.0" y="90.0" width="250.0" height="30.0" rx="3" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="260.0" y="109.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">main memory</text>
<rect x="110.0" y="128.0" width="300.0" height="30.0" rx="3" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="260.0" y="147.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">solid-state disk</text>
<rect x="85.0" y="166.0" width="350.0" height="30.0" rx="3" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="260.0" y="185.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">hard disk</text>
<rect x="60.0" y="204.0" width="400.0" height="30.0" rx="3" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="260.0" y="223.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">optical disk</text>
<rect x="35.0" y="242.0" width="450.0" height="30.0" rx="3" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="260.0" y="261.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">magnetic tapes</text>
<path d="M560,46 V250" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mr-hier-m)" marker-start="url(#mr-hier-m)"/>
<text x="560.0" y="26.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:12px">faster, smaller,</text>
<text x="560.0" y="40.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:12px">costlier per byte</text>
<text x="560.0" y="266.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:12px">slower, larger,</text>
<text x="560.0" y="280.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:12px">cheaper per byte</text>
<text x="20.0" y="70.0" text-anchor="start" style="fill:var(--text-muted, #777);font-size:12px;font-weight:600">volatile</text>
<path d="M20,124 H500" style="fill:none;stroke:var(--text-muted, #777);stroke-dasharray:4 4"/>
<text x="20.0" y="142.0" text-anchor="start" style="fill:var(--text-muted, #777);font-size:12px;font-weight:600">nonvolatile</text>
</svg>

**Caching:**
- Copy data in use from **slower to faster** storage, and **check the cache first**.
- On a **hit**, use it directly. On a **miss**, copy it into the cache.
- The cache is smaller than what it caches, so the design problems are **cache size** and the **replacement policy**.
- Main memory is a cache for secondary storage.

→ Details: [[11-storage-structure]], [[12-storage-hierarchy-and-caching]]

## 5. Computer-system architecture ★★

**Multiprocessors** (also called parallel or tightly-coupled systems) have **three advantages**:
1. **Throughput**: more work done, but with N CPUs the speed-up is less than N.
2. **Economy of scale**: shared peripherals, storage and power.
3. **Reliability**: graceful degradation and fault tolerance.

| | Asymmetric (AMP) | Symmetric (SMP) |
| --- | --- | --- |
| Tasks | Each CPU has **a specific task** (boss–worker) | **Every CPU does all tasks** |

| Pair | Difference |
| --- | --- |
| Multicore vs multiprocessor | **One chip** with several cores vs **several CPUs** |
| Core vs thread | **Physical** unit that executes instructions vs **logical software** unit running on a core |
| Concurrent vs parallel | Actions **in progress** at the same time (can interleave on one core) vs **executing simultaneously** (needs several cores) |

**Clustered systems** are whole computers working together, usually sharing storage over a **SAN**.
- They provide **high availability**.
- **Asymmetric** clustering keeps a **hot-standby** machine. **Symmetric** clustering has all nodes run apps and monitor each other.
- **HPC** clusters need parallelized apps. A **DLM** prevents conflicting operations.

→ Details: [[13-multiprocessor-systems]], [[14-cores-threads-concurrency]], [[15-clustered-systems]]

## 6. OS structure and operations ★★

| **Multiprogramming** (batch) | **Timesharing** (multitasking) |
| --- | --- |
| Goal: **keep the CPU busy** | Goal: **interactivity** |
| Switches jobs when one **waits** (e.g. for I/O) | Switches **so often** users can interact; **response < 1 s** |
| Uses **job scheduling** | Uses **CPU scheduling**, **swapping**, **virtual memory** |

**Dual-mode operation:**
- There are two modes, **user mode** (mode bit **1**) and **kernel mode** (mode bit **0**).
- **Privileged instructions** run **only in kernel mode**: I/O, timer, interrupt management.
- A **system call** traps to kernel mode, and the return goes back to user mode.
- Some CPUs add more modes, such as **VMM** mode for virtual machines.

**The timer** prevents infinite loops and hogging:
- The OS sets a counter, which is a **privileged** instruction.
- The clock decrements it.
- At zero, an interrupt **returns control to the OS**.

→ Details: [[16-multiprogramming-and-timesharing]], [[17-dual-mode-and-timer]]

## Memorize

| | |
| --- | --- |
| OS goals | **3**: run programs, convenience, efficiency |
| Computer-system components | **4**: hardware, OS, applications, users |
| MBR | Sector 0, **512 = 446 + 64 (4 × 16) + 2** (`0x55AA`); loaded at **`0x7C00`** |
| MBR limit | 32-bit LBA → **2 TiB**, **4** primary partitions |
| GRUB stages | `boot.img` → `core.img` → `/boot/grub` |
| Interrupt-source methods | Polling vs vectored |
| DMA | **1 interrupt per block** |
| Multiprocessor advantages | **3**: throughput, economy of scale, reliability |
| Timesharing response | **< 1 s** |
| Mode bit | Kernel **0**, user **1** |

## Check yourself

> [!question]- Describe the boot process of a BIOS-based Linux PC.
> Power on → the CPU runs firmware in ROM → the BIOS initializes the hardware and finds the boot device → it loads the MBR (sector 0, 512 B: 446 B code + 64 B table + 2 B signature) into memory at `0x7C00` → the MBR code (GRUB stage 1) loads `core.img`, which has file-system drivers → GRUB stage 2 reads `/boot/grub`, shows the menu and loads the kernel → the OS runs.

> [!question]- What are the two system-view definitions of an OS?
> A resource allocator (manages resources and settles conflicting requests fairly and efficiently) and a control program (controls execution to prevent errors and improper use).

> [!question]- What happens when an interrupt occurs?
> The CPU saves the interrupted instruction's address and the registers, finds the handler through the interrupt vector (or by polling), runs the ISR, then restores the state and resumes.

> [!question]- Why does DMA exist?
> Fast devices would otherwise cause one interrupt per byte. With DMA, the controller transfers a whole block straight to memory without the CPU and interrupts once per block.

> [!question]- What is the difference between multiprogramming and timesharing?
> Multiprogramming keeps several jobs in memory and switches when one waits, to keep the CPU busy. Timesharing switches so frequently that users can interact with each job (response under 1 second), which needs CPU scheduling, swapping and virtual memory.

> [!question]- How do dual mode and the timer protect the OS?
> Privileged instructions only run in kernel mode, so user programs can't touch the hardware or other programs. The timer, which only the OS can set, interrupts after a set time, so a runaway program can't keep the CPU forever.

> [!question]- Compare AMP and SMP, and multicore and multiprocessor.
> AMP: each processor has a specific task. SMP: every processor does all tasks. Multicore: one chip with several cores. Multiprocessor: several CPUs.

---
[[00-midterm-roadmap|← Roadmap]] · [[02-chapter-2-review|Next: Chapter 2 review →]]
