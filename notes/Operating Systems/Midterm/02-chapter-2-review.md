---
title: "Midterm Review: Chapter 2 (OS Structures)"
description: Condensed midterm review of chapter 2, slides 2.1–2.71. Covers OS services, user interfaces, system calls, system programs, design and implementation, the six OS structures, and system boot.
tags: [operating-systems, midterm]
---
# Midterm Review: Chapter 2 (OS Structures)

> [!abstract] Chapter 2, slides 2.1–2.71 · Stage 2 of the [[00-midterm-roadmap|Midterm Roadmap]]
> This is the condensed version. The detail is in [[chapter-2-summary|Chapter 2 Summary]] (slides 2.1–2.53), [[chapter-2-quiz-3|Quiz 3]] (slides 2.48–2.71), and [[chapter-2-practice-exercises|Chapter 2 Practice Exercises]].

## 1. OS services ★★★

The OS provides **an environment for executing programs** and **services** to programs and users. There are **9 services in two groups**. Memory aid: **UPIFCE + RAP**.

| | Service | One line |
| --- | --- | --- |
| **Helps the user** | **U**ser interface | CLI, GUI, or batch |
| | **P**rogram execution | Load, run, and end a program, normally or abnormally |
| | **I**/O operations | Programs can't control devices directly, so the OS does it |
| | **F**ile-system manipulation | Read, write, create, delete, search files and directories; permissions |
| | **C**ommunications | Between processes, on one machine or a network, through **shared memory** or **message passing** |
| | **E**rror detection | In the CPU, memory, I/O devices and programs; take the right action. Debugging facilities |
| **Keeps the system efficient** | **R**esource allocation | CPU cycles, memory, file storage, I/O among concurrent users and jobs |
| | **A**ccounting | Who uses how much of which resource |
| | **P**rotection and security | **Protection**: all access to resources is controlled. **Security**: authentication and defense against outsiders |

## 2. User interfaces ★★

- **CLI (command interpreter):** fetches a command and executes it.
  - It's implemented in the kernel or as a system program. Its flavors are **shells**.
  - Commands are either **built in**, or **names of programs**. In the second case, new commands need no change to the shell.
- **GUI:** the **desktop metaphor**, invented at **Xerox PARC**.
- **Touchscreen:** gestures, a virtual keyboard, voice.
- Windows, macOS, and Linux all offer **both a GUI and a CLI**.

**Why the shell is kept separate from the kernel:** it changes often and users want a choice of shell; new commands can be added without touching the kernel; and a bug in it can't crash the OS.

## 3. System calls ★★★

**System calls are the programming interface to OS services.** They're written in C or C++, and are usually reached through an **API**:
- **Win32** for Windows;
- **POSIX** for UNIX, Linux, and macOS;
- **Java** for the JVM.

APIs are portable and easier to use than raw system calls.

<svg viewBox="0 0 700 216" width="100%" style="max-width:700px;display:block;margin:1.25em auto;font-size:13px" role="img" aria-label="A system call's path: a user program calls an API function such as printf in the C library, which makes the write system call. The system-call interface traps into kernel mode, looks up the call's number in a table, runs the implementation in the kernel, and returns the status to user mode." xmlns="http://www.w3.org/2000/svg">
<defs><marker id="mr-syscall-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--text-muted, #777)"/></marker></defs>
<text x="20.0" y="24.0" text-anchor="start" style="fill:var(--text-muted, #777);font-size:12px;font-weight:600">user mode</text>
<text x="20.0" y="152.0" text-anchor="start" style="fill:var(--text-muted, #777);font-size:12px;font-weight:600">kernel mode</text>
<rect x="40.0" y="36.0" width="160.0" height="40.0" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="120.0" y="60.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">user program</text>
<rect x="260.0" y="36.0" width="180.0" height="40.0" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="350.0" y="53.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">API / C library</text>
<text x="350.0" y="68.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">printf() → write()</text>
<path d="M201,56 H258" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mr-syscall-m)"/>
<text x="230.0" y="48.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:11px">call</text>
<path d="M10,106 H690" style="fill:none;stroke:var(--border-strong, #bdbdbd);stroke-dasharray:5 4"/>
<rect x="240.0" y="92.0" width="220.0" height="28.0" rx="5" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="350.0" y="110.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px;font-weight:600">system-call interface (trap)</text>
<path d="M350,78 V90" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mr-syscall-m)"/>
<rect x="240.0" y="140.0" width="220.0" height="66.0" rx="3" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="258.0" y="160.0" text-anchor="start" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">0: …</text>
<text x="258.0" y="178.0" text-anchor="start" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">1: write → kernel code</text>
<text x="258.0" y="196.0" text-anchor="start" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">2: …</text>
<path d="M350,122 V138" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mr-syscall-m)"/>
<text x="472.0" y="172.0" text-anchor="start" style="fill:var(--text-muted, #777);font-size:11px">table indexed by</text>
<text x="472.0" y="186.0" text-anchor="start" style="fill:var(--text-muted, #777);font-size:11px">system-call number</text>
<path d="M240,180 H120 V78" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mr-syscall-m)"/>
<text x="126.0" y="198.0" text-anchor="start" style="fill:var(--text-muted, #777);font-size:11px">return → user mode</text>
</svg>

**How they're implemented:**
- Each system call has a **number**. The **system-call interface** keeps a **table** indexed by those numbers, runs the call in the kernel, and returns its status.
- **The caller needs to know nothing about the implementation.**
- `printf()` is a **library call**; it calls the **`write()` system call**.

**The 3 ways to pass parameters:**

| Method | Limit on parameters? |
| --- | --- |
| **Registers** (simplest) | **Yes**: there may be more parameters than registers |
| **A block in memory**, with its **address in a register** (Linux, Solaris) | No |
| **The stack** (the program pushes, the OS pops) | No |

**The 6 types:**

| Type | UNIX examples | Windows examples |
| --- | --- | --- |
| **Process control** | `fork()`, `exit()`, `wait()` | `CreateProcess()`, `ExitProcess()` |
| **File management** | `open()`, `read()`, `write()`, `close()` | `CreateFile()`, `ReadFile()` |
| **Device management** | `ioctl()`, `read()`, `write()` | `SetConsoleMode()`, `ReadConsole()` |
| **Information maintenance** | `getpid()`, `alarm()`, `sleep()` | `GetCurrentProcessID()`, `Sleep()` |
| **Communications** | `pipe()`, `shmget()`, `mmap()` | `CreatePipe()`, `MapViewOfFile()` |
| **Protection** | `chmod()`, `umask()`, `chown()` | `SetFileSecurity()` |

**Running a program:**
- **Copying a file** takes many system calls: prompt, read names, open, create, a read/write loop, close, exit.
- **To run `ls`**, the shell calls `fork()` (make a new process), then the child calls `exec()` (load the program into it).
- **MS-DOS** is **single-tasking**: no process is created, the program overwrites all but the kernel, and the shell is reloaded at exit.
- **FreeBSD** is **multitasking**: `fork()` + `exec()`, the shell waits or continues, and the exit code is 0 (OK) or > 0 (error).

**Linux permissions:** `-rwxr-xr--` is the type, then owner, group, others. With **r = 4, w = 2, x = 1**, this one is `754`. `chmod 755` gives `rwxr-xr-x`.

## 4. System programs ★★

System programs provide **a convenient environment for program development and execution**. **Most users' view of the OS is the system programs, not the system calls.**

**The 7 categories:**
1. **File management**: create, delete, copy, rename, list.
2. **Status information**: date, memory, disk, users, logs. Some systems keep a **registry** (Windows: a database with **atomic updates**, holding settings for hardware, the OS, apps, file associations, and installed software).
3. **File modification**: editors, search.
4. **Programming-language support**: compilers, assemblers, debuggers, interpreters.
5. **Program loading and execution**: loaders, linkage editors.
6. **Communications**: messages, web, email, remote login, file transfer.
7. **Background services**: start at boot and run in **user context**. Also called **services, subsystems, or daemons**.

**Application programs** aren't part of the OS.

**Linux examples:** `systemd`, `bash`, `mount`, `fsck`, `ps`, `top`, `ip`, `ping`, `useradd`, `passwd`, `htop`, `vmstat`. In `ps`:
- **VSZ** is everything the process has mapped (often much more than RAM).
- **RSS** is what's actually in RAM, which is the better indicator of memory use.

## 5. Design and implementation ★★

**Design** starts with goals:
- **User goals**: convenient, easy to learn, reliable, safe, fast.
- **System goals**: easy to design, implement and maintain; flexible, reliable, error-free, efficient.

**Policy vs mechanism:**

| **Mechanism** = **how** | **Policy** = **what** |
| --- | --- |
| The timer exists to protect the CPU | How long to set it for each user |

Keeping them separate gives **maximum flexibility** when policies change.

**Implementation:**
- Languages went from **assembly** → Algol and PL/1 → **C and C++**. Today it's a mix: the lowest levels in assembly, the main body in C, system programs in C, C++ and scripts.
- High-level languages are **easier to port but slower**.

## 6. OS structures ★★★

There are **6**. Memory aid: **S-U-L-M-M-H**.

| # | Structure | Idea | Example | Plus | Minus |
| --- | --- | --- | --- | --- | --- |
| 1 | **Simple** | Most functionality in the **least space**, not modular | MS-DOS | Small | Levels not separated; apps reach the hardware |
| 2 | **UNIX (monolithic)** | **System programs + one big kernel** (below the system-call interface, above the hardware) | Traditional UNIX, Linux | Fast | One huge level, hard to maintain |
| 3 | **Layered** | **Layer 0 = hardware … layer N = UI**; each layer uses **only lower layers** | (an abstraction) | **Easy to debug** | Hard to define the layers; **slower** |
| 4 | **Microkernel** | Move as much as possible **into user space**; parts talk by **message passing** | Mach, macOS Darwin | Extensible, portable, **reliable, secure** | **Message overhead** |
| 5 | **Modules** | **Loadable kernel modules**: separate components, known interfaces, loaded as needed | Linux, Solaris | **Like layers, but more flexible** | — |
| 6 | **Hybrid** | **Combines** monolithic and microkernel | Windows, macOS, Linux | Fast, secure, easy to manage | — |

<svg viewBox="0 0 600 290" width="100%" style="max-width:600px;display:block;margin:1.25em auto;font-size:13px" role="img" aria-label="MS-DOS layer structure: application program, resident system program, MS-DOS device drivers, ROM BIOS device drivers. Applications can bypass layers and reach the BIOS drivers directly." xmlns="http://www.w3.org/2000/svg">
<defs><marker id="mid-q3-msdos-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--text-muted, #777)"/></marker><marker id="mid-q3-msdos-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--accent, #6c99bb)"/></marker></defs>
<rect x="90" y="16" width="330" height="36" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="255.0" y="39.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">application program</text>
<rect x="90" y="84" width="330" height="36" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="255.0" y="107.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">resident system program</text>
<rect x="90" y="152" width="390" height="36" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="285.0" y="175.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">MS-DOS device drivers</text>
<rect x="40" y="220" width="520" height="36" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="300.0" y="243.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">ROM BIOS device drivers</text>
<path d="M255,52 V82" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mid-q3-msdos-m)"/>
<path d="M255,120 V150" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mid-q3-msdos-m)"/>
<path d="M255,188 V218" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mid-q3-msdos-m)"/>
<path d="M420,26 H530 V218" style="fill:none;stroke:var(--accent, #6c99bb);stroke-width:1.6;stroke-dasharray:5 4" marker-end="url(#mid-q3-msdos-a)"/>
<path d="M420,42 H450 V150" style="fill:none;stroke:var(--accent, #6c99bb);stroke-width:1.6;stroke-dasharray:5 4" marker-end="url(#mid-q3-msdos-a)"/>
<path d="M90,102 H62 V218" style="fill:none;stroke:var(--accent, #6c99bb);stroke-width:1.6;stroke-dasharray:5 4" marker-end="url(#mid-q3-msdos-a)"/>
<path d="M150,276 H190" style="fill:none;stroke:var(--accent, #6c99bb);stroke-width:1.6;stroke-dasharray:5 4"/>
<text x="200.0" y="280.0" text-anchor="start" style="fill:var(--text-muted, #777);font-size:12px">applications can skip layers and reach the hardware directly</text>
</svg>

<svg viewBox="0 0 680 356" width="100%" style="max-width:680px;display:block;margin:1.25em auto;font-size:13px" role="img" aria-label="Traditional UNIX structure: users, then shells, compilers and system libraries, then the kernel between the system-call interface and the kernel interface to the hardware, then terminal, device and memory controllers." xmlns="http://www.w3.org/2000/svg">
<defs><marker id="mid-q3-unix-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--text-muted, #777)"/></marker><marker id="mid-q3-unix-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--accent, #6c99bb)"/></marker></defs>
<rect x="56" y="10" width="604" height="30" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="358.0" y="30.0" text-anchor="middle" style="fill:var(--text-muted, #777)">(the users)</text>
<rect x="56" y="48" width="604" height="34" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="358.0" y="70.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">shells and commands · compilers and interpreters · system libraries</text>
<rect x="56" y="92" width="604" height="198" rx="5" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<rect x="56" y="92" width="604" height="28" rx="5" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="358.0" y="111.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-style:italic">system-call interface to the kernel</text>
<rect x="56" y="262" width="604" height="28" rx="5" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="358.0" y="281.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-style:italic">kernel interface to the hardware</text>
<path d="M257.3,120 V262" style="fill:none;stroke:var(--accent, #6c99bb);stroke-opacity:0.6"/>
<path d="M458.7,120 V262" style="fill:none;stroke:var(--accent, #6c99bb);stroke-opacity:0.6"/>
<text x="156.7" y="164.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">signals</text>
<text x="156.7" y="185.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">terminal handling</text>
<text x="156.7" y="206.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">character I/O system</text>
<text x="156.7" y="227.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">terminal drivers</text>
<text x="358.0" y="164.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">file system</text>
<text x="358.0" y="185.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">swapping</text>
<text x="358.0" y="206.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">block I/O system</text>
<text x="358.0" y="227.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">disk and tape drivers</text>
<text x="559.3" y="164.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">CPU scheduling</text>
<text x="559.3" y="185.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">page replacement</text>
<text x="559.3" y="206.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">demand paging</text>
<text x="559.3" y="227.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">virtual memory</text>
<rect x="56.0" y="298" width="201.33333333333334" height="48" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="156.7" y="317.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">terminal controllers</text>
<text x="156.7" y="335.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">terminals</text>
<rect x="257.33333333333337" y="298" width="201.33333333333334" height="48" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="358.0" y="317.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">device controllers</text>
<text x="358.0" y="335.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">disks and tapes</text>
<rect x="458.6666666666667" y="298" width="201.33333333333334" height="48" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="559.3" y="317.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">memory controllers</text>
<text x="559.3" y="335.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">physical memory</text>
<path d="M48,92 H40 V290 H48" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3"/>
<text x="26.0" y="191.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-weight:600" transform="rotate(-90 26 191)">kernel</text>
</svg>

**UNIX's 6 key features** (memory aid "MMS-SPC"): **M**ultiuser, **M**ultitasking, **S**hell scripting, **S**ecurity, **P**ortability, **C**ommunication.

| Linux | UNIX (as the slides put it) |
| --- | --- |
| Free source, GUI + CLI, portable | Not free, CLI only, not portable |
| **Monolithic** kernel, broad hardware support (PCs, servers) | **Modular** kernel, designed for mainframes |

<svg viewBox="0 0 620 340" width="100%" style="max-width:620px;display:block;margin:1.25em auto;font-size:13px" role="img" aria-label="Layered operating system drawn as concentric rings: layer 0 (hardware) at the centre, layer 1, more layers, and layer N (the user interface) on the outside. Each layer uses only the layers below it." xmlns="http://www.w3.org/2000/svg">
<defs><marker id="mid-q3-layers-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--text-muted, #777)"/></marker><marker id="mid-q3-layers-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--accent, #6c99bb)"/></marker></defs>
<circle cx="190" cy="170" r="150" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<circle cx="190" cy="170" r="112" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb);stroke-dasharray:4 4"/>
<circle cx="190" cy="170" r="74" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<circle cx="190" cy="170" r="36" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="190.0" y="36.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">layer N</text>
<text x="190.0" y="51.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">user interface</text>
<text x="190.0" y="82.0" text-anchor="middle" style="fill:var(--text-muted, #777)">· · ·</text>
<text x="190.0" y="120.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">layer 1</text>
<text x="190.0" y="167.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px;font-weight:600">layer 0</text>
<text x="190.0" y="182.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px;font-weight:600">hardware</text>
<text x="392.0" y="54.0" text-anchor="start" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">layer N: user interface</text>
<path d="M400,68 V266" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mid-q3-layers-m)"/>
<text x="414.0" y="153.5" text-anchor="start" style="fill:var(--text-muted, #777)">each layer uses only the</text>
<text x="414.0" y="171.5" text-anchor="start" style="fill:var(--text-muted, #777)">functions and services</text>
<text x="414.0" y="189.5" text-anchor="start" style="fill:var(--text-muted, #777)">of the layers below it</text>
<text x="392.0" y="290.0" text-anchor="start" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">layer 0: hardware</text>
</svg>

<svg viewBox="0 0 730 330" width="100%" style="max-width:730px;display:block;margin:1.25em auto;font-size:13px" role="img" aria-label="Microkernel structure: application program, file system and device driver run in user mode and exchange messages through the microkernel, which keeps only interprocess communication, memory management and CPU scheduling in kernel mode above the hardware." xmlns="http://www.w3.org/2000/svg">
<defs><marker id="mid-q3-micro-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--text-muted, #777)"/></marker><marker id="mid-q3-micro-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--accent, #6c99bb)"/></marker></defs>
<rect x="40" y="20" width="170" height="48" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="125.0" y="49.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">Application program</text>
<rect x="250" y="20" width="170" height="48" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="335.0" y="49.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">File system</text>
<rect x="460" y="20" width="170" height="48" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="545.0" y="49.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">Device driver</text>
<rect x="20" y="110" width="630" height="140" rx="5" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<ellipse cx="125.0" cy="190.0" rx="88" ry="27" style="fill:var(--bg, var(--background-primary, #fff));stroke:none"/>
<ellipse cx="125.0" cy="190.0" rx="88" ry="27" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="125.0" y="186.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">interprocess</text>
<text x="125.0" y="202.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">communication</text>
<ellipse cx="335.0" cy="190.0" rx="88" ry="27" style="fill:var(--bg, var(--background-primary, #fff));stroke:none"/>
<ellipse cx="335.0" cy="190.0" rx="88" ry="27" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="335.0" y="186.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">memory</text>
<text x="335.0" y="202.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">management</text>
<ellipse cx="545.0" cy="190.0" rx="88" ry="27" style="fill:var(--bg, var(--background-primary, #fff));stroke:none"/>
<ellipse cx="545.0" cy="190.0" rx="88" ry="27" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="545.0" y="186.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">CPU</text>
<text x="545.0" y="202.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">scheduling</text>
<text x="335.0" y="240.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-weight:600">microkernel</text>
<path d="M110,71 V132 H320 V71" style="fill:none;stroke:var(--accent, #6c99bb);stroke-width:1.6;stroke-dasharray:5 4" marker-end="url(#mid-q3-micro-a)" marker-start="url(#mid-q3-micro-a)"/>
<path d="M350,71 V132 H530 V71" style="fill:none;stroke:var(--accent, #6c99bb);stroke-width:1.6;stroke-dasharray:5 4" marker-end="url(#mid-q3-micro-a)" marker-start="url(#mid-q3-micro-a)"/>
<text x="215.0" y="125.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:11px">messages</text>
<text x="440.0" y="125.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:11px">messages</text>
<rect x="20" y="280" width="630" height="36" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="335.0" y="303.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">hardware</text>
<path d="M125,253 V277" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mid-q3-micro-m)" marker-start="url(#mid-q3-micro-m)"/>
<path d="M545,253 V277" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mid-q3-micro-m)" marker-start="url(#mid-q3-micro-m)"/>
<path d="M660,20 H668 V68 H660" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3"/>
<text x="676.0" y="40.5" text-anchor="start" style="fill:var(--text-muted, #777);font-size:12px">user</text>
<text x="676.0" y="56.5" text-anchor="start" style="fill:var(--text-muted, #777);font-size:12px">mode</text>
<path d="M660,110 H668 V250 H660" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3"/>
<text x="676.0" y="176.5" text-anchor="start" style="fill:var(--text-muted, #777);font-size:12px">kernel</text>
<text x="676.0" y="192.5" text-anchor="start" style="fill:var(--text-muted, #777);font-size:12px">mode</text>
</svg>

**Modules:** Solaris has a core kernel plus **7** loadable module types: scheduling classes, file systems, loadable system calls, executable formats, STREAMS modules, miscellaneous modules, device and bus drivers.

**Hybrid, as the slides describe it:**
- Bus controllers and virtual file systems stay **in the kernel**; storage drivers and file-system drivers stay **outside** it.
- Features: few layers, fast kernel, higher security, easy to manage, runs two OSes on one machine, runs web apps, better resource management, CPU time split between the OSes.
- **Real examples:** Linux and Solaris are monolithic + modules; Windows is monolithic + a microkernel; macOS is Mach + BSD + kernel extensions.

## 7. System boot (slide 2.70) ★★

- At power-on, execution starts at a **fixed memory location** in **firmware ROM**.
- The **bootstrap loader** (in ROM/EEPROM) **locates the kernel, loads it, and starts it**.
- It's sometimes **two-step**: ROM loads a **boot block** from disk, which loads the bootstrap loader.
- **GRUB** lets you choose the kernel.

See [[01-chapter-1-review|chapter 1]] for the full sequence.

## Memorize

| | |
| --- | --- |
| Services | **9**: UPIFCE + RAP |
| Common APIs | **3**: Win32, POSIX, Java |
| Parameter passing | **3**: registers, block, stack |
| System-call types | **6**: process, file, device, information, communication, protection |
| System-program categories | **7** |
| Policy / mechanism | **What / how** (the timer) |
| Structures | **6**: S-U-L-M-M-H |
| UNIX features | **6**: MMS-SPC |
| Layers | 0 = hardware, N = UI |
| Microkernel | Benefits: extend, port, reliable, secure. Detriment: performance |

## Check yourself

> [!question]- List the 9 OS services.
> For the user: user interface, program execution, I/O operations, file-system manipulation, communications, error detection. For the system: resource allocation, accounting, protection and security.

> [!question]- What is a system call, and how are its parameters passed?
> The programming interface to OS services, usually used through an API. It traps to kernel mode, where the system-call interface runs the numbered call. Parameters go in registers, in a block whose address is in a register, or on the stack.

> [!question]- Name the 6 types of system calls, with an example each.
> Process control (`fork`), file management (`open`), device management (`ioctl`), information maintenance (`getpid`), communications (`pipe`), protection (`chmod`).

> [!question]- Explain the 6 OS structures.
> Simple (MS-DOS: least space, no modules); UNIX (system programs + one monolithic kernel); layered (layer 0 hardware to layer N UI, each using only lower layers: easy to debug, slower); microkernel (minimal kernel, services in user space via message passing: reliable and secure, but overhead); modules (loadable kernel modules over known interfaces); hybrid (mixes them: Windows, macOS, Linux).

> [!question]- What is policy vs mechanism?
> A mechanism is how something is done (the timer), and a policy is what is done (how long the timer is set for). Keeping them separate means policies can change without new mechanisms.

> [!question]- Compare microkernel and monolithic kernels.
> Monolithic: all services in one kernel; fast, but large and fragile. Microkernel: a minimal kernel, with services in user space talking through messages; reliable, secure and extensible, but slower.

---
[[01-chapter-1-review|← Chapter 1 review]] · [[00-midterm-roadmap|Roadmap]] · [[03-chapter-3-review|Next: Chapter 3 review →]]
