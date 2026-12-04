---
title: "Practice Midterm"
description: A mock Operating Systems midterm covering chapters 1–4, plus the textbook's practice exercises for chapters 1, 3 and 4, with hidden answers. The fork() answers were checked by compiling and running the code.
tags: [operating-systems, midterm, practice]
---
# Practice Midterm

> [!abstract] Stage 5 of the [[00-midterm-roadmap|Midterm Roadmap]]
> **Sections A–D are a mock midterm.** Give yourself **90 minutes**, closed book, and write full answers before opening any of them. **Section E** is the textbook's own practice exercises for chapters 1, 3 and 4; chapter 2's are in [[chapter-2-practice-exercises|their own note]].
>
> Every answer links back to the review where the topic is explained. The answers to the code questions in section D were checked by **compiling and running the programs**.

## A. Short answers (2 points each)

> [!question]- A1. What is the kernel?
> The one program running at all times on the computer. Everything else is a system program or an application program. → [[01-chapter-1-review|Ch. 1]]

> [!question]- A2. What is stored in the MBR, and how big is each part?
> Sector 0, 512 bytes: 446 B of boot code, a 64 B partition table (4 entries × 16 B), and a 2 B boot signature (`0x55AA`). → [[01-chapter-1-review|Ch. 1]]

> [!question]- A3. What is a trap?
> A software-generated interrupt, caused by an error (such as division by zero) or a user request for an OS service (a system call). → [[01-chapter-1-review|Ch. 1]]

> [!question]- A4. What is the purpose of the interrupt vector?
> It's a table of the addresses of the interrupt service routines, indexed by interrupt number, so the CPU can jump straight to the right handler.

> [!question]- A5. What is a system call?
> The programming interface to the services provided by the OS. A program requests a service, and the call traps into kernel mode. → [[02-chapter-2-review|Ch. 2]]

> [!question]- A6. Define policy and mechanism.
> A mechanism is **how** something is done; a policy is **what** will be done. The timer is a mechanism, and how long it's set for is a policy.

> [!question]- A7. What is a process? How is it different from a program?
> A process is a program in execution: active, with a program counter and resources. A program is a passive executable file on disk. → [[03-chapter-3-review|Ch. 3]]

> [!question]- A8. What is a zombie process?
> A process that has terminated, but whose parent hasn't called `wait()` yet, so its entry in the process table remains.

> [!question]- A9. What is a thread?
> A basic unit of CPU utilization, with its own registers (PC) and stack, that shares code, data and open files with the other threads of its process. → [[04-chapter-4-review|Ch. 4]]

> [!question]- A10. What is a rendezvous in message passing?
> When both `send` and `receive` are blocking: the sender waits until the message is received, and the receiver waits until one arrives. A zero-capacity link forces it, because there's no queue to leave a message in.

## B. Explain (6 points each)

> [!question]- B1. Describe the boot process of a BIOS-based PC running Linux.
> 1. Power on; the CPU executes firmware in ROM.
> 2. The **BIOS** runs: it initializes the hardware and finds the boot device.
> 3. It reads the **MBR** (sector 0, 512 B) into memory at `0x7C00` and jumps to it.
> 4. The MBR code is **GRUB stage 1** (`boot.img`, 446 B). It loads `core.img` from the gap after the MBR, which has **file-system drivers**.
> 5. GRUB reads `/boot/grub`, shows the menu, and **loads the kernel** into memory.
> 6. The kernel starts, and the OS is running.

> [!question]- B2. List and explain the services an operating system provides.
> **9 services.** For the user: **user interface** (CLI, GUI, batch), **program execution** (load, run, end), **I/O operations**, **file-system manipulation**, **communications** (shared memory or message passing), **error detection**. For the system: **resource allocation**, **accounting**, **protection and security**.

> [!question]- B3. Explain the structures of an operating system.
> **Simple** (MS-DOS: most functionality in least space, not modular). **UNIX** (system programs + one monolithic kernel). **Layered** (layer 0 = hardware … layer N = UI; each uses only lower layers; easy to debug, slower). **Microkernel** (Mach: minimal kernel, services in user space via message passing; reliable, secure, extensible, but overhead). **Modules** (Linux, Solaris: loadable kernel modules with known interfaces). **Hybrid** (Windows, macOS: combines the approaches).

> [!question]- B4. Explain the context switch. What does the PCB contain?
> When the CPU switches processes (on an interrupt or system call), the OS **saves the running process's state into its PCB** and **loads the next process's state from its PCB**. It's pure overhead, and its length depends on hardware support (multiple register sets help).
> **PCB:** process state, program counter, CPU registers, CPU-scheduling information, memory-management information, accounting information, I/O status information.

> [!question]- B5. Draw and explain the process state diagram.
> Five states: new, ready, running, waiting, terminated. new → ready (admitted); ready → running (scheduler dispatch); running → ready (interrupt); running → waiting (I/O or event wait); waiting → ready (I/O or event completion); running → terminated (exit). → [[03-chapter-3-review|Ch. 3]]

> [!question]- B6. How are parameters passed to the OS in a system call?
> 1. **In registers**: the simplest, but there may be more parameters than registers.
> 2. **In a block (table) in memory**, with the block's address passed in a register (Linux, Solaris).
> 3. **On the stack**: the program pushes, the OS pops.
>
> The block and stack methods don't limit the number or length of parameters.

> [!question]- B7. Explain the multithreading models.
> **Many-to-one:** many user threads on one kernel thread; one blocking call blocks all, and they can't run in parallel. **One-to-one:** each user thread has a kernel thread; more concurrency, but overhead limits the number. **Many-to-many:** many user threads multiplexed onto enough kernel threads. **Two-level:** many-to-many, plus binding a user thread to a kernel thread.

> [!question]- B8. What are the benefits of multithreading?
> **Responsiveness** (keeps running while blocked), **resource sharing** (threads share memory and files), **economy** (cheaper than processes to create and switch), **scalability** (parallelism on multicore).

## C. Compare (4 points each)

> [!question]- C1. Multiprogramming vs timesharing
> Multiprogramming keeps several jobs in memory and switches when one waits, to **maximize CPU use**. Timesharing switches **frequently** so users can interact (response under 1 s), and needs CPU scheduling, swapping and virtual memory.

> [!question]- C2. Interrupt-driven I/O vs DMA
> Interrupt-driven I/O: the CPU moves the data and gets an interrupt for each small piece. DMA: the device controller moves a **whole block** directly to memory without the CPU, with **one interrupt per block**. DMA is for fast devices.

> [!question]- C3. Microkernel vs monolithic kernel
> Monolithic: all services in one kernel; **fast**, but large and harder to maintain. Microkernel: a minimal kernel (IPC, memory, scheduling), with other services in user space communicating by messages; **reliable, secure, extensible**, but with **message overhead**.

> [!question]- C4. Short-term vs long-term scheduler
> Short-term: chooses the next ready process to run, **every few ms**, so it must be fast. Long-term: chooses which jobs enter memory, **rarely**, and controls the degree of multiprogramming, aiming for a mix of I/O-bound and CPU-bound jobs.

> [!question]- C5. Shared memory vs message passing
> Shared memory: a common region **controlled by the processes**; fast, but they must synchronize themselves. Message passing: `send`/`receive` **through the OS**, no shared variables; easier and works between machines, but slower.

> [!question]- C6. Concurrency vs parallelism
> Concurrency: more than one task **makes progress**, possibly by taking turns on one core. Parallelism: more than one task **executes at the same time**, which needs several cores.

## D. Code and calculations

### D1. What does this print at LINE A? (textbook figure 3.30)

```c
int value = 5;
int main() {
    pid_t pid = fork();
    if (pid == 0) {          /* child */
        value += 15;
        return 0;
    } else if (pid > 0) {    /* parent */
        wait(NULL);
        printf("PARENT: value = %d", value);   /* LINE A */
        return 0;
    }
}
```

> [!question]- Answer
> **`PARENT: value = 5`**. After `fork()`, the child has its **own copy** of `value`. Adding 15 to the child's copy doesn't change the parent's. (Checked by running it.)

### D2. How many processes, including the original parent?

```c
/* (a) */  fork(); fork(); fork();
/* (b) */  for (int i = 0; i < 4; i++) fork();
/* (c) */  fork(); if (fork() == 0) fork();
/* (d) */  if (fork() == 0) fork(); else wait(NULL);
```

> [!question]- Answer
> - **(a) 8.** Each `fork()` doubles every process that runs it: 2 × 2 × 2.
> - **(b) 16.** 2⁴.
> - **(c) 6.** The first `fork()` gives 2. Each of those forks again (4); in each pair, only the **child** (where `fork()` returned 0) forks a third time, adding 2.
> - **(d) 3.** The parent creates one child and waits. Only the child forks again.
>
> All four were checked by compiling and running them.

### D3. Amdahl's law

An application is **10% serial**. (a) What is the speedup on 8 cores? (b) What is the maximum speedup? (c) What fraction must be parallel to reach a speedup of 4 on 8 cores?

> [!question]- Answer
> (a) $1 / (0.1 + 0.9/8) = 1 / 0.2125 \approx$ **4.71**.
> (b) $1/S = 1/0.1 =$ **10**.
> (c) $1/(S + (1-S)/8) = 4 \Rightarrow S + (1-S)/8 = 0.25 \Rightarrow 8S + 1 - S = 2 \Rightarrow S = 1/7 \approx 0.143$. So about **85.7% must be parallel**.

### D4. Gustafson's law

With non-parallelizable fraction α = 0.1, what is the speedup on 8 processors? How does that compare with Amdahl's law?

> [!question]- Answer
> $S(8) = 8 - 0.1 \times 7 =$ **7.3**. Amdahl's law gives only 4.71 for the same numbers, because it assumes a fixed problem size, while Gustafson's assumes the problem grows with the processors.

### D5. Disk limits

MBR stores sector addresses in 32 bits. What's the largest disk it can describe with 512-byte sectors? With 4096-byte sectors?

> [!question]- Answer
> $2^{32} \times 512\ \text{B} =$ **2 TiB**. $2^{32} \times 4096\ \text{B} =$ **16 TiB**. This limit is why GPT, with 64-bit addresses, replaced MBR.

### D6. Permissions

(a) What does `chmod 640 notes.txt` set? (b) What is `-rwxr-x--x` in octal?

> [!question]- Answer
> (a) `rw-r-----`: the owner can read and write, the group can read, others have no access.
> (b) rwx = 7, r-x = 5, --x = 1, so **751**.

### D7. Bounded buffer

With `BUFFER_SIZE = 8` in the shared-memory producer–consumer code, how many items can the buffer hold at most, and why?

> [!question]- Answer
> **7.** Empty is `in == out`. If all 8 slots filled, `in` would wrap around to equal `out`, and full would look like empty. So full is `(in + 1) % 8 == out`, which keeps one slot free.

## E. Textbook practice exercises

These are the end-of-chapter **Practice Exercises** of the 9th edition. Exercises outside the slides (1.11 on distributed systems, and 3.6–3.7 on RPC) are left out.

### Chapter 1

> [!question]- 1.1 What are the three main purposes of an operating system?
> 1. To provide an **environment** in which users can execute programs **conveniently and efficiently**.
> 2. To **allocate the resources** (CPU, memory, I/O) among users and programs **fairly and efficiently**.
> 3. To act as a **control program**: supervise program execution to prevent errors and improper use.

> [!question]- 1.2 When is it appropriate for the OS to "waste" resources? Why isn't it really wasteful?
> On single-user systems such as PCs, workstations and phones, the OS puts the **user's convenience** first (rich GUIs, instant response) instead of maximizing hardware utilization. It isn't really wasteful, because the **user's time is more valuable** than idle CPU cycles, and the machine is dedicated to that user anyway.

> [!question]- 1.3 What is the main difficulty in writing an OS for a real-time environment?
> Meeting **fixed time constraints**: every operation must finish within its deadline, or the system fails. Response times must be **bounded and predictable**, not just fast on average.

> [!question]- 1.4 Should the OS include applications like web browsers and mail programs? Argue both sides.
> **Yes:** an integrated application can perform better and be more secure, because it can use internal OS features, and users get a complete, consistent system ("everything the vendor ships").
> **No:** applications aren't part of the OS's job. Keeping them out keeps the kernel smaller and more reliable, and lets users choose competing applications.

> [!question]- 1.5 How does the distinction between kernel mode and user mode work as a rudimentary form of protection?
> **Privileged instructions** (I/O, timer, interrupt and memory management) can only execute in **kernel mode**. A user program that tries one traps to the OS. User code therefore can't touch the hardware or the OS directly; it must ask through **system calls**, which the OS checks.

> [!question]- 1.6 Which of these should be privileged? (a) Set the timer (b) Read the clock (c) Clear memory (d) Issue a trap (e) Turn off interrupts (f) Modify the device-status table (g) Switch from user to kernel mode (h) Access an I/O device
> **Privileged: (a), (c), (e), (f), (g), (h).** **Not privileged: (b) reading the clock, and (d) issuing a trap.** A trap is exactly how a user program *legitimately* enters kernel mode, while switching modes directly (g) must be privileged.

> [!question]- 1.7 Some early computers put the OS in a memory partition that neither user jobs nor the OS itself could modify. Give two difficulties.
> 1. The OS's **own data** (passwords, access controls, accounting, tables) changes constantly, so it would have to live **outside** the protected partition, where user programs could corrupt it.
> 2. The OS could **never be updated or patched**, because not even the OS can modify the partition.

> [!question]- 1.8 Some CPUs have more than two modes. Give two possible uses.
> 1. **Virtualization**: a VMM mode with more privileges than user mode but fewer than the kernel, for running guest OSes.
> 2. **Finer protection inside the OS**: for example, device drivers run in a mode with fewer privileges than the core kernel, so a buggy driver can't crash everything.

> [!question]- 1.9 How could timers be used to compute the current time?
> Program the timer to interrupt at a **fixed interval** (for example, every 10 ms). The interrupt handler increments a counter. Current time = the starting time (read at boot from a battery-backed clock) + counter × interval.

> [!question]- 1.10 Give two reasons caches are useful. What problems do they solve and cause? Why not make the cache as large as the device?
> **Useful:** they close the **speed gap** between fast and slow storage, and data in use is accessed quickly (with less traffic to the slower device).
> **Problems caused:** **coherency** (copies at several levels or CPUs must stay consistent), plus extra cost and management (size, replacement policy).
> **Why not that large:** a cache that size would be **far too expensive**, and caches are usually **volatile**, so the device is still needed for permanent storage.

### Chapter 3

> [!question]- 3.1 What is the output at LINE A? (figure 3.30)
> `PARENT: value = 5`. See D1: the child changes only its own copy.

> [!question]- 3.2 How many processes does `fork(); fork(); fork();` create, including the parent?
> **8** (2³). See D2 (a).

> [!question]- 3.3 Early iOS had no concurrent processing. Give three complications concurrent processing adds to an OS.
> 1. **CPU scheduling**: the OS must choose which process runs, and switch between them.
> 2. **Memory management and protection**: several processes in memory must be kept from interfering with each other.
> 3. **Context-switch overhead**: each process's state must be saved and restored in its PCB.
>
> Other valid answers: synchronization and IPC between processes, and battery and resource management on a phone.

> [!question]- 3.4 A CPU has multiple register sets. What happens on a context switch if the new context is already in a register set? What if it's in memory and all sets are in use?
> **Already loaded:** the CPU just **switches the pointer** to that register set, which is very fast and needs no copying.
> **In memory, all sets in use:** the OS must **save one set's contents** to its process's PCB in memory, then **load the new context** into it. That's a normal, slower context switch.

> [!question]- 3.5 After `fork()`, which are shared between parent and child: (a) the stack (b) the heap (c) shared memory segments?
> **Only (c), the shared memory segments.** The child gets its own **copies** of the stack and heap.

### Chapter 4

> [!question]- 4.1 Give two programming examples where multithreading performs better than a single thread.
> 1. **A web server**: one thread per client request, so many clients are served concurrently instead of one at a time.
> 2. **An interactive program** (a GUI, or a word processor checking spelling): background threads do the slow work while the UI thread stays **responsive**.
>
> Also valid: data-parallel computation (matrix multiplication, image processing) on a multicore machine.

> [!question]- 4.2 Give two differences between user-level and kernel-level threads. When is each better?
> 1. **Who manages them:** user threads are managed by a **library**, without the kernel knowing. Kernel threads are managed and scheduled **by the kernel**.
> 2. **Cost and blocking:** user threads are **cheaper** to create and switch (no system call), but in a many-to-one model **one blocking call blocks them all**, and they can't run in parallel. Kernel threads cost more, but they **block independently** and can run on **different cores**.
>
> **User threads** suit many short tasks that rarely block. **Kernel threads** suit multicore parallelism and blocking I/O.

> [!question]- 4.3 What does the kernel do to context-switch between kernel threads?
> It **saves the current thread's registers, program counter and stack pointer** into that thread's data structure, then **loads the next thread's saved values**. If both threads belong to the **same process**, the address space doesn't change, so the switch is cheaper than between processes.

> [!question]- 4.4 What resources are used when a thread is created? How do they differ from creating a process?
> A thread needs only a **small data structure** (registers, a program counter, scheduling info) and its **own stack**. It **shares** the process's code, data, heap and open files. A process needs a full **PCB** plus a **new address space** (code, data, heap, stack), open-file tables and other resources. That's much heavier, which is the "economy" benefit of threads.

> [!question]- 4.5 Many-to-many threads are mapped through LWPs, and real-time threads are allowed. Should a real-time thread be bound to an LWP?
> **Yes.** An unbound thread might have to **wait for an LWP** to become free before it can run, which adds unpredictable delay. Binding the real-time thread to its own LWP (and so its own kernel thread) means it can be scheduled **immediately**, keeping response time bounded.

---
[[04-chapter-4-review|← Chapter 4 review]] · [[00-midterm-roadmap|Roadmap]]
