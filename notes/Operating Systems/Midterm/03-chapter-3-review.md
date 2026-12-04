---
title: "Midterm Review: Chapter 3 (Processes)"
description: Condensed midterm review of chapter 3, slides 3.1–3.66. Covers the process concept, states, the PCB, context switches, scheduling queues and schedulers, process creation and termination, and IPC through shared memory and message passing.
tags: [operating-systems, midterm]
---
# Midterm Review: Chapter 3 (Processes)

> [!abstract] Chapter 3, slides 3.1–3.66 · Stage 3 of the [[00-midterm-roadmap|Midterm Roadmap]]
> This is the condensed version. The detail is in [[chapter-3-quiz-4|Quiz 4]] (slides 3.1–3.48) and [[chapter-3-quiz-5|Quiz 5]] (slides 3.45–3.66).

## 1. The process ★★★

A **process** is **a program in execution**, and it progresses **sequentially**.

| **Program** | **Process** |
| --- | --- |
| **Passive**: an executable file on disk | **Active**: running, with a PC and resources |
| Becomes a process when **loaded into memory** | One program can be **several processes** |

**Parts of a process:**
- the **text** (code);
- the **program counter and registers**;
- the **stack** (parameters, return addresses, local variables);
- the **data** section (globals);
- the **heap** (run-time allocations).

<svg viewBox="0 0 680 320" width="100%" style="max-width:680px;display:block;margin:1.25em auto;font-size:13px" role="img" aria-label="A process in memory, from address 0 up to max: text (program code), data (global variables), heap (grows up), free space, stack (grows down)." xmlns="http://www.w3.org/2000/svg">
<defs><marker id="mid-q4-mem-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--text-muted, #777)"/></marker><marker id="mid-q4-mem-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--accent, #6c99bb)"/></marker></defs>
<rect x="140" y="20" width="160" height="50" rx="0" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="220.0" y="49.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">stack</text>
<text x="316.0" y="49.5" text-anchor="start" style="fill:var(--text-muted, #777);font-size:12px">function parameters, return addresses, local variables</text>
<rect x="140" y="70" width="160" height="110" rx="0" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<rect x="140" y="180" width="160" height="40" rx="0" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="220.0" y="204.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">heap</text>
<text x="316.0" y="204.5" text-anchor="start" style="fill:var(--text-muted, #777);font-size:12px">memory allocated at run time (malloc, new)</text>
<rect x="140" y="220" width="160" height="40" rx="0" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="220.0" y="244.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">data</text>
<text x="316.0" y="244.5" text-anchor="start" style="fill:var(--text-muted, #777);font-size:12px">global variables</text>
<rect x="140" y="260" width="160" height="40" rx="0" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="220.0" y="284.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">text</text>
<text x="316.0" y="284.5" text-anchor="start" style="fill:var(--text-muted, #777);font-size:12px">program code</text>
<path d="M220,78 V110" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mid-q4-mem-m)"/>
<path d="M220,172 V140" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mid-q4-mem-m)"/>
<text x="316.0" y="118.0" text-anchor="start" style="fill:var(--text-muted, #777);font-size:12px">free space: the stack grows down,</text>
<text x="316.0" y="136.0" text-anchor="start" style="fill:var(--text-muted, #777);font-size:12px">the heap grows up</text>
<text x="128.0" y="26.0" text-anchor="end" style="fill:var(--text-muted, #777)">max</text>
<text x="128.0" y="304.0" text-anchor="end" style="fill:var(--text-muted, #777)">0</text>
</svg>

| | **Stack** | **Heap** |
| --- | --- | --- |
| Holds | Locals, parameters, return addresses | Dynamic allocations |
| Order | **LIFO** | Any order |
| Managed | **Automatically** | **Manually** (`malloc`/`free`) or by a garbage collector |
| Speed and size | **Fast**, **limited** (stack overflow) | **Slower**, **larger**, can fragment |

## 2. States and the PCB ★★★

<svg viewBox="0 0 700 290" width="100%" style="max-width:700px;display:block;margin:1.25em auto;font-size:13px" role="img" aria-label="Process state diagram: new to ready (admitted), ready to running (scheduler dispatch), running to ready (interrupt), running to waiting (I/O or event wait), waiting to ready (I/O or event completion), running to terminated (exit)." xmlns="http://www.w3.org/2000/svg">
<defs><marker id="mid-q4-states-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--text-muted, #777)"/></marker><marker id="mid-q4-states-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--accent, #6c99bb)"/></marker></defs>
<ellipse cx="90.0" cy="45.0" rx="62" ry="24" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="90.0" y="49.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">new</text>
<ellipse cx="610.0" cy="45.0" rx="62" ry="24" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="610.0" y="49.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">terminated</text>
<ellipse cx="230.0" cy="140.0" rx="62" ry="24" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="230.0" y="144.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">ready</text>
<ellipse cx="470.0" cy="140.0" rx="62" ry="24" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="470.0" y="144.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">running</text>
<ellipse cx="350.0" cy="248.0" rx="62" ry="24" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="350.0" y="252.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">waiting</text>
<path d="M148,55 Q195,68 208,116" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mid-q4-states-m)"/>
<text x="186.0" y="80.0" text-anchor="start" style="fill:var(--text-muted, #777);font-size:12px">admitted</text>
<path d="M283,153 Q350,188 417,153" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mid-q4-states-m)"/>
<text x="350.0" y="192.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:12px">scheduler dispatch</text>
<path d="M417,127 Q350,92 283,127" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mid-q4-states-m)"/>
<text x="350.0" y="98.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:12px">interrupt</text>
<path d="M520,126 Q572,104 592,70" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mid-q4-states-m)"/>
<text x="574.0" y="106.0" text-anchor="start" style="fill:var(--text-muted, #777);font-size:12px">exit</text>
<path d="M496,162 Q486,226 410,244" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mid-q4-states-m)"/>
<text x="490.0" y="222.0" text-anchor="start" style="fill:var(--text-muted, #777);font-size:12px">I/O or event wait</text>
<path d="M290,246 Q222,232 214,166" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mid-q4-states-m)"/>
<text x="208.0" y="228.0" text-anchor="end" style="fill:var(--text-muted, #777);font-size:12px">I/O or event completion</text>
</svg>

| State | Meaning |
| --- | --- |
| **new** | Being created |
| **ready** | Waiting for the CPU |
| **running** | Executing |
| **waiting** | Waiting for an event, such as I/O |
| **terminated** | Finished |

A waiting process goes back to **ready**, never straight to running.

**The PCB** (process control block, also called the task control block) has **7 fields**:
1. **process state**
2. **program counter**
3. **CPU registers**
4. **CPU-scheduling information** (priority, queue pointers)
5. **memory-management information**
6. **accounting information** (CPU time used, limits)
7. **I/O status information** (allocated devices, open files)

In Linux the PCB is **`task_struct`**: pid, state, time slice, parent, children, open files, address space.

## 3. Context switch ★★★

When the CPU switches processes, it **saves the old process's state into its PCB** and **loads the new one's from its PCB**.

<svg viewBox="0 0 700 400" width="100%" style="max-width:700px;display:block;margin:1.25em auto;font-size:13px" role="img" aria-label="Context switch between process P0 and P1: P0 executes, an interrupt or system call makes the OS save P0's state into PCB0 and reload P1's state from PCB1, P1 executes, then the OS saves into PCB1 and reloads from PCB0. Each process is idle while the other runs." xmlns="http://www.w3.org/2000/svg">
<defs><marker id="mid-q4-switch-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--text-muted, #777)"/></marker><marker id="mid-q4-switch-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--accent, #6c99bb)"/></marker></defs>
<text x="110.0" y="22.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">process P₀</text>
<text x="350.0" y="22.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">operating system</text>
<text x="590.0" y="22.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">process P₁</text>
<path d="M110,40 V80" style="fill:none;stroke:var(--accent, #6c99bb);stroke-width:5;stroke-linecap:round"/>
<path d="M110,84 V326" style="fill:none;stroke:var(--text-muted, #777);stroke-width:2.2;stroke-dasharray:1 6;stroke-linecap:round"/>
<path d="M110,330 V385" style="fill:none;stroke:var(--accent, #6c99bb);stroke-width:5;stroke-linecap:round"/>
<path d="M590,40 V138" style="fill:none;stroke:var(--text-muted, #777);stroke-width:2.2;stroke-dasharray:1 6;stroke-linecap:round"/>
<path d="M590,142 V243" style="fill:none;stroke:var(--accent, #6c99bb);stroke-width:5;stroke-linecap:round"/>
<path d="M590,247 V385" style="fill:none;stroke:var(--text-muted, #777);stroke-width:2.2;stroke-dasharray:1 6;stroke-linecap:round"/>
<text x="94.0" y="62.0" text-anchor="end" style="fill:var(--text-muted, #777);font-size:12px">executing</text>
<text x="94.0" y="205.0" text-anchor="end" style="fill:var(--text-muted, #777);font-size:12px">idle</text>
<text x="94.0" y="360.0" text-anchor="end" style="fill:var(--text-muted, #777);font-size:12px">executing</text>
<text x="606.0" y="92.0" text-anchor="start" style="fill:var(--text-muted, #777);font-size:12px">idle</text>
<text x="606.0" y="195.0" text-anchor="start" style="fill:var(--text-muted, #777);font-size:12px">executing</text>
<text x="606.0" y="320.0" text-anchor="start" style="fill:var(--text-muted, #777);font-size:12px">idle</text>
<rect x="250" y="70" width="200" height="30" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="350.0" y="89.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">save state into PCB₀</text>
<rect x="250" y="118" width="200" height="30" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="350.0" y="137.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">reload state from PCB₁</text>
<rect x="250" y="250" width="200" height="30" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="350.0" y="269.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">save state into PCB₁</text>
<rect x="250" y="298" width="200" height="30" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="350.0" y="317.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">reload state from PCB₀</text>
<path d="M350,101 V117" style="fill:none;stroke:var(--text-muted, #777);stroke-width:2.2;stroke-dasharray:1 6;stroke-linecap:round"/>
<path d="M350,281 V297" style="fill:none;stroke:var(--text-muted, #777);stroke-width:2.2;stroke-dasharray:1 6;stroke-linecap:round"/>
<path d="M114,80 L248,84" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mid-q4-switch-m)"/>
<text x="178.0" y="70.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:11px">interrupt or system call</text>
<path d="M450,134 L586,140" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mid-q4-switch-m)"/>
<path d="M586,244 L452,262" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mid-q4-switch-m)"/>
<text x="522.0" y="238.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:11px">interrupt or system call</text>
<path d="M250,314 L114,330" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mid-q4-switch-m)"/>
</svg>

- It's **pure overhead**: no useful work happens during it.
- It takes longer with a more complex OS or PCB.
- **Hardware support** helps: multiple register sets mean a switch only changes a pointer.

| Context switch | Swapping |
| --- | --- |
| Saves and loads **CPU state** through the PCB | Moves a **whole process** between memory and disk |
| The process **stays in memory** | Done by the **medium-term scheduler** |

## 4. Scheduling queues and schedulers ★★

**Queues** (processes migrate between them):
- **job queue**: all processes;
- **ready queue**: processes in memory, ready to run;
- **device queues**: processes waiting for I/O.

A process leaves the CPU when it **finishes**, makes an **I/O request**, its **time slice expires**, it **forks a child**, or it **waits for an interrupt**.

| | **Short-term** (CPU) | **Long-term** (job) | **Medium-term** |
| --- | --- | --- | --- |
| Decides | Which **ready** process runs next | Which processes **enter the ready queue** | Which process to **swap out** |
| Runs | Every **ms**: must be **fast** | Every s or min: can be slow | When memory is tight |
| Controls | — | The **degree of multiprogramming** | **Reduces** it (swapping) |

- An **I/O-bound** process has many short CPU bursts. A **CPU-bound** process has few, long ones. The long-term scheduler wants **a good mix**.
- **Mobile:** early iOS allowed one foreground process plus limited background ones. Android uses **services**: no UI, little memory, and they keep running.

## 5. Process creation and termination ★★★

**Creation:** parents create children, forming a **tree** with `init` (pid 1) at the root. Each process has a **pid**.

| Choice | Options |
| --- | --- |
| Resource sharing | All · a subset · none |
| Execution | Run concurrently · the parent waits |
| Address space | A **duplicate** of the parent (`fork`) · a **new program** (`exec`) |

```c
pid_t pid = fork();          // returns 0 in the child, the child's pid in the parent
if (pid == 0) execvp("program", args);   // child: replace memory with a new program
else wait(NULL);                         // parent: wait for the child
```

**`exec()`:**
- It discards the code, data, heap and stack.
- It keeps the **same PID**.
- It **never returns** on success, and returns **−1 on failure**.

**Termination:**
- A process ends itself with **`exit()`**. Its status goes to the parent through **`wait()`**, and the OS frees its resources.
- A parent can **`abort()`** a child that has **exceeded its resources**, whose task is **no longer needed**, or because the **parent is exiting**.
- In **cascading termination**, the OS kills all of a dead parent's descendants.

| | **Zombie** | **Orphan** |
| --- | --- | --- |
| What | **Terminated**, but its **process-table entry remains** | Its **parent died first** |
| Cause | The parent hasn't called `wait()` | The parent exited early |
| Fix | The parent calls `wait()` | **Adopted by `init` / `systemd`** |
| Risk | Uses up PIDs | Safe |

**UNIX vs Windows:**
- UNIX gives **manual** cleanup (`wait()`) and **re-parents orphans**.
- Windows **cleans up automatically**, and children can run independently. Job objects are optional.

**Chrome** has 3 process types:
- a **browser** process (UI, I/O);
- a **renderer per site**, sandboxed;
- a **plug-in** process per plug-in type.

So one bad site can't crash everything.

## 6. Interprocess communication ★★

**Independent** processes can't affect each other. **Cooperating** processes can.

**Why cooperate?** Four reasons: **information sharing, computation speed-up, modularity, convenience**.

<svg viewBox="0 0 700 300" width="100%" style="max-width:700px;display:block;margin:1.25em auto;font-size:13px" role="img" aria-label="The two IPC models. (a) Message passing: process A sends a message into a message queue in the kernel, and process B receives it. (b) Shared memory: processes A and B both read and write a shared memory region; the kernel is only involved in setting it up." xmlns="http://www.w3.org/2000/svg">
<defs><marker id="mid-q4-ipc-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--text-muted, #777)"/></marker><marker id="mid-q4-ipc-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--accent, #6c99bb)"/></marker></defs>
<rect x="30" y="30" width="120" height="40" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="90.0" y="55.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">process A</text>
<rect x="190" y="30" width="120" height="40" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="250.0" y="55.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">process B</text>
<rect x="20" y="150" width="300" height="90" rx="5" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="170.0" y="230.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-weight:600">kernel</text>
<rect x="50" y="170" width="40" height="32" rx="0" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="70.0" y="190.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">m₀</text>
<rect x="90" y="170" width="40" height="32" rx="0" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="110.0" y="190.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">m₁</text>
<rect x="130" y="170" width="40" height="32" rx="0" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="150.0" y="190.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">m₂</text>
<rect x="170" y="170" width="40" height="32" rx="0" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="190.0" y="190.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">m₃</text>
<rect x="210" y="170" width="40" height="32" rx="0" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="230.0" y="190.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">…</text>
<rect x="250" y="170" width="40" height="32" rx="0" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="270.0" y="190.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">mₙ</text>
<path d="M90,72 V167" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mid-q4-ipc-m)"/>
<path d="M250,167 V73" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mid-q4-ipc-m)"/>
<text x="70.0" y="125.0" text-anchor="end" style="fill:var(--text-muted, #777);font-size:12px">send</text>
<text x="270.0" y="125.0" text-anchor="start" style="fill:var(--text-muted, #777);font-size:12px">receive</text>
<text x="170.0" y="280.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">(a) message passing</text>
<rect x="400" y="20" width="260" height="36" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="530.0" y="43.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">process A</text>
<rect x="400" y="78" width="260" height="44" rx="5" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="530.0" y="105.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">shared memory</text>
<rect x="400" y="144" width="260" height="36" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="530.0" y="167.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c))">process B</text>
<rect x="400" y="200" width="260" height="40" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="530.0" y="225.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-weight:600">kernel</text>
<path d="M530,58 V75" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mid-q4-ipc-m)" marker-start="url(#mid-q4-ipc-m)"/>
<path d="M530,124 V141" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mid-q4-ipc-m)" marker-start="url(#mid-q4-ipc-m)"/>
<text x="530.0" y="280.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">(b) shared memory</text>
</svg>

| | **Shared memory** | **Message passing** |
| --- | --- | --- |
| How | A **shared region** that processes read and write | **`send` / `receive`** through the kernel |
| Controlled by | **The user processes** | **The OS** |
| Speed | **Fast** | Slower (a system call per message) |
| Issue | The processes must **synchronize** themselves | — |

### The bounded buffer (shared memory)

- A **circular `buffer[BUFFER_SIZE]`**, with `in` (the next free slot) and `out` (the next full slot).
- The **producer** busy-waits while `(in + 1) % BUFFER_SIZE == out` (**full**).
- The **consumer** busy-waits while `in == out` (**empty**).
- Only **`BUFFER_SIZE − 1`** slots can ever be used. If all of them filled, `in == out` again, and full would look the same as empty.

### Message passing

**The 6 implementation issues of a link:**
1. **How links are established**: implicitly or explicitly.
2. **Processes per link**: point-to-point or multipoint.
3. **Links per pair**: one or several.
4. **Capacity**: zero, bounded, or unbounded.
5. **Message size**: fixed or variable.
6. **Direction**: simplex, half-duplex, or full-duplex.

Physically, a link is **shared memory, a hardware bus, or a network**. Logically it's **direct or indirect**, **synchronous or asynchronous**, with **automatic or explicit buffering**.

<svg viewBox="0 0 700 260" width="100%" style="max-width:700px;display:block;margin:1.25em auto;font-size:13px" role="img" aria-label="Direct versus indirect communication. Direct: process P calls send(Q, message) and Q calls receive(P, message) over a single link between exactly that pair. Indirect: P1 sends to mailbox A, and P2 and P3 receive from mailbox A, so one link can serve many processes." xmlns="http://www.w3.org/2000/svg">
<defs><marker id="mid-q5-links-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--text-muted, #777)"/></marker><marker id="mid-q5-links-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--accent, #6c99bb)"/></marker></defs>
<text x="170.0" y="22.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">direct: name the process</text>
<ellipse cx="70.0" cy="110.0" rx="46" ry="26" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="70.0" y="114.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">P</text>
<ellipse cx="270.0" cy="110.0" rx="46" ry="26" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="270.0" y="114.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">Q</text>
<path d="M118,110 H220" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mid-q5-links-m)" marker-start="url(#mid-q5-links-m)"/>
<text x="170.0" y="100.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:12px">one link</text>
<text x="70.0" y="160.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:12px">send(Q, msg)</text>
<text x="270.0" y="160.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:12px">receive(P, msg)</text>
<text x="170.0" y="208.5" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:12px">exactly one link per pair,</text>
<text x="170.0" y="224.5" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:12px">made automatically</text>
<path d="M350,20 V240" style="fill:none;stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd));stroke-dasharray:4 4"/>
<text x="530.0" y="22.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">indirect: name the mailbox</text>
<ellipse cx="420.0" cy="110.0" rx="46" ry="26" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="420.0" y="114.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">P₁</text>
<rect x="495.0" y="88.0" width="90" height="44" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="540.0" y="107.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">mailbox A</text>
<text x="540.0" y="122.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">(port)</text>
<ellipse cx="650.0" cy="70.0" rx="40" ry="24" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="650.0" y="74.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">P₂</text>
<ellipse cx="650.0" cy="150.0" rx="40" ry="24" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="650.0" y="154.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">P₃</text>
<path d="M468,110 H493" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mid-q5-links-m)"/>
<path d="M587,102 L612,82" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mid-q5-links-m)"/>
<path d="M587,118 L612,138" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mid-q5-links-m)"/>
<text x="420.0" y="160.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:12px">send(A, msg)</text>
<text x="650.0" y="192.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:12px">receive(A, msg)</text>
<text x="530.0" y="220.5" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:12px">one link can serve many processes;</text>
<text x="530.0" y="236.5" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:12px">who gets the message?</text>
</svg>

| | **Direct** | **Indirect** |
| --- | --- | --- |
| Primitives | `send(P, msg)`, `receive(Q, msg)` | `send(A, msg)`, `receive(A, msg)` |
| Link | **Automatic**, **exactly 2** processes, **1** link per pair | Only if they **share a mailbox**; **many** processes; **several** links per pair |

**Mailbox sharing:** P₁ sends to A, and P₂ and P₃ both receive. **Who gets it?** Three solutions:
1. Allow **at most 2 processes** per link.
2. Allow **one receiver at a time**.
3. **The system picks** the receiver and tells the sender.

**Synchronization:**
- **Blocking** (synchronous): the sender waits until the message is received, and the receiver waits until one is available.
- **Non-blocking** (asynchronous): the sender continues, and the receiver gets **a message or null**.
- **Both blocking = rendezvous.** With blocking calls, producer–consumer is just `send()` / `receive()`.

**Buffering:**

| Queue capacity | The sender… |
| --- | --- |
| **Zero** | **Waits** for the receiver (rendezvous) |
| **Bounded (n)** | Waits **only if full** |
| **Unbounded** | **Never waits** |

## Memorize

| | |
| --- | --- |
| States | **5**: new, ready, running, waiting, terminated |
| PCB fields | **7** |
| Queues | **3**: job, ready, device |
| Schedulers | **3**: short (ms), long (degree of multiprogramming), medium (swapping) |
| `fork()` returns | **0** in the child, the **child's pid** in the parent |
| `exec()` | Same PID, no return on success |
| `abort()` reasons | **3** |
| Reasons to cooperate | **4**: information, speed-up, modularity, convenience |
| IPC models | **2**: shared memory, message passing |
| Bounded buffer | Holds **BUFFER_SIZE − 1** |
| Link issues | **6** |
| Buffering | **3**: zero, bounded, unbounded |

## Check yourself

> [!question]- Explain the context switch and the PCB.
> On an interrupt or system call, the OS saves the running process's state (PC, registers, …) into its PCB and loads the next process's saved state from its PCB, so that process continues where it stopped. It's pure overhead. The PCB holds the state, PC, registers, scheduling, memory, accounting and I/O-status information.

> [!question]- Draw the process state diagram.
> new → ready (admitted) → running (scheduler dispatch); running → ready (interrupt); running → waiting (I/O or event wait); waiting → ready (I/O or event completion); running → terminated (exit).

> [!question]- Compare the three schedulers.
> Short-term picks the next ready process every few ms, so it must be fast. Long-term picks which jobs enter memory, controlling the degree of multiprogramming and aiming for a mix of I/O-bound and CPU-bound jobs. Medium-term swaps processes out to reduce that degree.

> [!question]- What is the difference between a zombie and an orphan?
> A zombie has terminated, but its parent hasn't called `wait()`, so its process-table entry remains. An orphan's parent has died while it's still running; `init` or `systemd` adopts it.

> [!question]- Why can the bounded buffer only hold BUFFER_SIZE − 1 items?
> Empty is `in == out`. If every slot filled, `in` would wrap around to equal `out`, which already means empty. So one slot is always left free.

> [!question]- Compare direct and indirect communication.
> Direct: the processes name each other; the link is automatic, between exactly two of them, and there's one link per pair. Indirect: they go through mailboxes (ports); a link exists only if they share a mailbox, it can include many processes, and a pair can have several links.

---
[[02-chapter-2-review|← Chapter 2 review]] · [[00-midterm-roadmap|Roadmap]] · [[04-chapter-4-review|Next: Chapter 4 review →]]
