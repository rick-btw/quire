---
title: "Midterm Review: Chapter 4 (Threads)"
description: Midterm review of chapter 4, slides 4.1–4.33. Covers what threads are and why they're used, multicore programming, concurrency vs parallelism, Amdahl's and Gustafson's laws, user and kernel threads, multithreading models, implicit threading, and threading issues.
tags: [operating-systems, midterm]
---
# Midterm Review: Chapter 4 (Threads)

> [!abstract] Chapter 4, slides 4.1–4.33 · Stage 4 of the [[00-midterm-roadmap|Midterm Roadmap]]
> Slides 4.1–4.10 are covered **only here**; no quiz note reached them. Slides 4.11–4.33 are also in Part 1 of [[chapters-4-5-quiz-6|Quiz 6]], with more worked numbers.

## 1. Why threads? (slides 4.4–4.6) ★★★

A **thread** is a **basic unit of CPU utilization**: a separate flow of execution inside a process.
- **Most modern applications are multithreaded.** Threads run within the application.
- Separate tasks get **separate threads**. A word processor, for example, might have one thread each to **update the display, fetch data, check spelling, and answer a network request**.
- **Process creation is heavy-weight. Thread creation is light-weight.**
- Threads can **simplify code and increase efficiency**.
- **Kernels themselves are generally multithreaded.**

**Multithreaded server (slide 4.5):**

<svg viewBox="0 0 640 170" width="100%" style="max-width:640px;display:block;margin:1.25em auto;font-size:13px" role="img" aria-label="Multithreaded server: (1) a client sends a request to the server, (2) the server creates a new thread to service the request, (3) the server resumes listening for more client requests." xmlns="http://www.w3.org/2000/svg">
<defs><marker id="mr-server-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--text-muted, #777)"/></marker></defs>
<rect x="20.0" y="40.0" width="120.0" height="40.0" rx="5" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="80.0" y="65.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">client</text>
<rect x="260.0" y="40.0" width="120.0" height="40.0" rx="5" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="320.0" y="65.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">server</text>
<rect x="500.0" y="40.0" width="120.0" height="40.0" rx="5" style="fill:var(--accent, #6c99bb);fill-opacity:0.38;stroke:var(--accent, #6c99bb)"/>
<text x="560.0" y="65.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">new thread</text>
<path d="M141,60 H257" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mr-server-m)"/>
<text x="200.0" y="50.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:12px">(1) request</text>
<path d="M381,60 H497" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mr-server-m)"/>
<text x="440.0" y="50.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:12px">(2) create thread</text>
<path d="M300,82 C300,140 340,140 340,84" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mr-server-m)"/>
<text x="320.0" y="156.5" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:12px">(3) resume listening for more requests</text>
</svg>

Instead of handling one client at a time, or creating a whole new process per request, the server creates a **thread** per request and goes straight back to listening.

### The four benefits ★★★

| Benefit | Meaning |
| --- | --- |
| **Responsiveness** | The program **keeps running even if part of it is blocked**. This matters especially for user interfaces |
| **Resource sharing** | Threads **share the process's resources** (memory, files). That's **easier than shared memory or message passing** between processes |
| **Economy** | **Cheaper than creating a process**, and **switching threads costs less than a context switch** |
| **Scalability** | The process can **use multiprocessor architectures**, with threads running in parallel on different cores |

Memory aid: **"RRES"**, or "threads are **R**esponsive, **R**esource-sharing, **E**conomical, **S**calable".

### Single-threaded vs multithreaded processes (slide 4.10)

<svg viewBox="0 0 680 250" width="100%" style="max-width:680px;display:block;margin:1.25em auto;font-size:13px" role="img" aria-label="Single-threaded versus multithreaded process. Both have code, data and files shared by the whole process. A single-threaded process has one set of registers and one stack; a multithreaded process has one set of registers and one stack per thread." xmlns="http://www.w3.org/2000/svg">
<defs><marker id="mr-threads-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--text-muted, #777)"/></marker></defs>
<rect x="20.0" y="20.0" width="260.0" height="200.0" rx="4" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<rect x="30.0" y="30.0" width="73.3" height="30.0" rx="3" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="66.7" y="50.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">code</text>
<rect x="113.3" y="30.0" width="73.3" height="30.0" rx="3" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="150.0" y="50.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">data</text>
<rect x="196.7" y="30.0" width="73.3" height="30.0" rx="3" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="233.3" y="50.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">files</text>
<rect x="30.0" y="70.0" width="240.0" height="26.0" rx="3" style="fill:var(--accent, #6c99bb);fill-opacity:0.38;stroke:var(--accent, #6c99bb)"/>
<text x="150.0" y="87.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:11px">registers</text>
<rect x="30.0" y="102.0" width="240.0" height="26.0" rx="3" style="fill:var(--accent, #6c99bb);fill-opacity:0.38;stroke:var(--accent, #6c99bb)"/>
<text x="150.0" y="119.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:11px">stack</text>
<path d="M150.0,140 q8,8 0,16 q-8,8 0,16 q8,8 0,16 q-8,8 0,16" style="fill:none;stroke:var(--accent, #6c99bb);stroke-width:2.2"/>
<text x="150.0" y="240.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px;font-weight:600">single-threaded process</text>
<rect x="340.0" y="20.0" width="320.0" height="200.0" rx="4" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<rect x="350.0" y="30.0" width="93.3" height="30.0" rx="3" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="396.7" y="50.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">code</text>
<rect x="453.3" y="30.0" width="93.3" height="30.0" rx="3" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="500.0" y="50.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">data</text>
<rect x="556.7" y="30.0" width="93.3" height="30.0" rx="3" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="603.3" y="50.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">files</text>
<rect x="350.0" y="70.0" width="93.3" height="26.0" rx="3" style="fill:var(--accent, #6c99bb);fill-opacity:0.38;stroke:var(--accent, #6c99bb)"/>
<text x="396.7" y="87.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:11px">registers</text>
<rect x="350.0" y="102.0" width="93.3" height="26.0" rx="3" style="fill:var(--accent, #6c99bb);fill-opacity:0.38;stroke:var(--accent, #6c99bb)"/>
<text x="396.7" y="119.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:11px">stack</text>
<path d="M396.6666666666667,140 q8,8 0,16 q-8,8 0,16 q8,8 0,16 q-8,8 0,16" style="fill:none;stroke:var(--accent, #6c99bb);stroke-width:2.2"/>
<rect x="453.3" y="70.0" width="93.3" height="26.0" rx="3" style="fill:var(--accent, #6c99bb);fill-opacity:0.38;stroke:var(--accent, #6c99bb)"/>
<text x="500.0" y="87.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:11px">registers</text>
<rect x="453.3" y="102.0" width="93.3" height="26.0" rx="3" style="fill:var(--accent, #6c99bb);fill-opacity:0.38;stroke:var(--accent, #6c99bb)"/>
<text x="500.0" y="119.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:11px">stack</text>
<path d="M500.0,140 q8,8 0,16 q-8,8 0,16 q8,8 0,16 q-8,8 0,16" style="fill:none;stroke:var(--accent, #6c99bb);stroke-width:2.2"/>
<rect x="556.7" y="70.0" width="93.3" height="26.0" rx="3" style="fill:var(--accent, #6c99bb);fill-opacity:0.38;stroke:var(--accent, #6c99bb)"/>
<text x="603.3" y="87.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:11px">registers</text>
<rect x="556.7" y="102.0" width="93.3" height="26.0" rx="3" style="fill:var(--accent, #6c99bb);fill-opacity:0.38;stroke:var(--accent, #6c99bb)"/>
<text x="603.3" y="119.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:11px">stack</text>
<path d="M603.3333333333333,140 q8,8 0,16 q-8,8 0,16 q8,8 0,16 q-8,8 0,16" style="fill:none;stroke:var(--accent, #6c99bb);stroke-width:2.2"/>
<text x="500.0" y="240.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px;font-weight:600">multithreaded process</text>
<text x="310.0" y="50.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:11px">shared</text>
<text x="310.0" y="98.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:11px">per</text>
<text x="310.0" y="111.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:11px">thread</text>
</svg>

| Shared by all threads of a process | Private to each thread |
| --- | --- |
| **Code**, **data** (globals), **files** (open files) | **Registers** (including the PC), **stack** |

So one thread can't see another's local variables, which live on its own stack. Globals and heap objects, though, are shared, which is why threads need synchronization.

## 2. Multicore programming (slides 4.7–4.9) ★★

Multicore and multiprocessor systems **put pressure on programmers**. There are **5 challenges**:
1. **Dividing activities**: find tasks that can run in parallel.
2. **Balance**: make sure each task does about the same amount of useful work.
3. **Data splitting**: divide the data among the cores.
4. **Data dependency**: if tasks depend on each other's data, synchronize them.
5. **Testing and debugging**: many execution paths make bugs harder to find.

| **Parallelism** | **Concurrency** |
| --- | --- |
| The system can **perform more than one task simultaneously** | **More than one task makes progress** |
| Needs **multiple cores** | Possible on a **single core**, because the scheduler interleaves the tasks |

<svg viewBox="0 0 680 200" width="100%" style="max-width:680px;display:block;margin:1.25em auto;font-size:13px" role="img" aria-label="Concurrency versus parallelism. On a single core, threads T1 to T4 take turns over time: concurrent but not parallel. On two cores, core 1 runs T1 and T3 while core 2 runs T2 and T4 at the same time: parallel." xmlns="http://www.w3.org/2000/svg">
<defs><marker id="mr-concpar-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--text-muted, #777)"/></marker></defs>
<text x="20.0" y="30.0" text-anchor="start" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px;font-weight:600">single core: concurrent</text>
<rect x="170.0" y="14.0" width="54.0" height="28.0" rx="0" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="197.0" y="33.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">T1</text>
<rect x="224.0" y="14.0" width="54.0" height="28.0" rx="0" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="251.0" y="33.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">T2</text>
<rect x="278.0" y="14.0" width="54.0" height="28.0" rx="0" style="fill:var(--accent, #6c99bb);fill-opacity:0.38;stroke:var(--accent, #6c99bb)"/>
<text x="305.0" y="33.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">T3</text>
<rect x="332.0" y="14.0" width="54.0" height="28.0" rx="0" style="fill:var(--text-muted, #777);fill-opacity:0.16;stroke:var(--text-muted, #777)"/>
<text x="359.0" y="33.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">T4</text>
<rect x="386.0" y="14.0" width="54.0" height="28.0" rx="0" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="413.0" y="33.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">T1</text>
<rect x="440.0" y="14.0" width="54.0" height="28.0" rx="0" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="467.0" y="33.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">T2</text>
<rect x="494.0" y="14.0" width="54.0" height="28.0" rx="0" style="fill:var(--accent, #6c99bb);fill-opacity:0.38;stroke:var(--accent, #6c99bb)"/>
<text x="521.0" y="33.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">T3</text>
<rect x="548.0" y="14.0" width="54.0" height="28.0" rx="0" style="fill:var(--text-muted, #777);fill-opacity:0.16;stroke:var(--text-muted, #777)"/>
<text x="575.0" y="33.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">T4</text>
<rect x="602.0" y="14.0" width="54.0" height="28.0" rx="0" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="629.0" y="33.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">T1</text>
<text x="20.0" y="102.0" text-anchor="start" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px;font-weight:600">core 1</text>
<text x="20.0" y="140.0" text-anchor="start" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px;font-weight:600">core 2</text>
<text x="20.0" y="82.0" text-anchor="start" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px;font-weight:600">two cores: parallel</text>
<rect x="170.0" y="86.0" width="54.0" height="28.0" rx="0" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="197.0" y="105.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">T1</text>
<rect x="224.0" y="86.0" width="54.0" height="28.0" rx="0" style="fill:var(--accent, #6c99bb);fill-opacity:0.38;stroke:var(--accent, #6c99bb)"/>
<text x="251.0" y="105.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">T3</text>
<rect x="278.0" y="86.0" width="54.0" height="28.0" rx="0" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="305.0" y="105.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">T1</text>
<rect x="332.0" y="86.0" width="54.0" height="28.0" rx="0" style="fill:var(--accent, #6c99bb);fill-opacity:0.38;stroke:var(--accent, #6c99bb)"/>
<text x="359.0" y="105.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">T3</text>
<rect x="386.0" y="86.0" width="54.0" height="28.0" rx="0" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="413.0" y="105.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">T1</text>
<rect x="170.0" y="124.0" width="54.0" height="28.0" rx="0" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="197.0" y="143.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">T2</text>
<rect x="224.0" y="124.0" width="54.0" height="28.0" rx="0" style="fill:var(--text-muted, #777);fill-opacity:0.16;stroke:var(--text-muted, #777)"/>
<text x="251.0" y="143.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">T4</text>
<rect x="278.0" y="124.0" width="54.0" height="28.0" rx="0" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="305.0" y="143.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">T2</text>
<rect x="332.0" y="124.0" width="54.0" height="28.0" rx="0" style="fill:var(--text-muted, #777);fill-opacity:0.16;stroke:var(--text-muted, #777)"/>
<text x="359.0" y="143.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">T4</text>
<rect x="386.0" y="124.0" width="54.0" height="28.0" rx="0" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="413.0" y="143.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">T2</text>
<path d="M170,180 H660" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3" marker-end="url(#mr-concpar-m)"/>
<text x="415.0" y="196.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:12px">time</text>
</svg>

**Two types of parallelism:**

| **Data parallelism** | **Task parallelism** |
| --- | --- |
| Distributes **subsets of the same data** across cores, doing **the same operation** on each | Distributes **threads** across cores, each doing **a different operation** |
| Example: summing an array, with half on each core | Example: one thread sorts while another computes statistics |

**Hardware threads:** as the number of threads grows, so does hardware support. CPUs have **cores and hardware threads**. The **Oracle SPARC T4** has **8 cores × 8 hardware threads per core = 64** threads the hardware can run at once.

## 3. Amdahl's and Gustafson's laws (slides 4.11–4.12) ★★★

**Amdahl's law** gives the speedup from adding cores to an application with serial part **S**, on **N** cores:

$$
\text{speedup} \le \frac{1}{S + \dfrac{1-S}{N}}
$$

- **The slide's example:** 25% serial, 2 cores: $1 / (0.25 + 0.375) = 1.6$.
- **As N → ∞, speedup → 1/S**, which is 4 here. The **serial part has a disproportionate effect**: it caps the gain however many cores you add.

| Serial part S | 2 cores | 4 cores | 8 cores | Limit |
| --- | --- | --- | --- | --- |
| 10% | 1.82 | 3.08 | 4.71 | **10** |
| 25% | 1.60 | 2.29 | 2.91 | **4** |
| 50% | 1.33 | 1.60 | 1.78 | **2** |

**Gustafson's law:** when the problem grows, its sequential part stays constant. With **P** processors and non-parallelizable fraction **α**:

$$
S(P) = P - \alpha\,(P - 1)
$$

For example, α = 0.25 on 4 processors gives **3.25**.

| | Amdahl | Gustafson |
| --- | --- | --- |
| Problem size | **Fixed** | **Grows with N** |
| View | Pessimistic | Optimistic |
| Limit | $1/S$ | Unbounded (linear) |

## 4. User threads, kernel threads, and models (slides 4.13–4.18) ★★★

- **User threads** are managed by a **user-level thread library**: **POSIX Pthreads, Windows threads, Java threads**.
- **Kernel threads** are managed by **the kernel**. Virtually every modern OS has them: Windows, Linux, Solaris, macOS.

<svg viewBox="0 0 720 200" width="100%" style="max-width:720px;display:block;margin:1.25em auto;font-size:13px" role="img" aria-label="Four multithreading models. Many-to-one: four user threads share one kernel thread. One-to-one: each user thread has its own kernel thread. Many-to-many: four user threads are multiplexed onto three kernel threads. Two-level: like many-to-many, but one user thread is bound to its own kernel thread." xmlns="http://www.w3.org/2000/svg">
<defs><marker id="mid-q-models-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--text-muted, #777)"/></marker></defs>
<text x="90.0" y="18.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">many-to-one</text>
<path d="M36,73 L90,137" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3"/>
<path d="M72,73 L90,137" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3"/>
<path d="M108,73 L90,137" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3"/>
<path d="M144,73 L90,137" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3"/>
<circle cx="36" cy="60" r="13" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="36.0" y="64.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">U</text>
<circle cx="72" cy="60" r="13" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="72.0" y="64.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">U</text>
<circle cx="108" cy="60" r="13" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="108.0" y="64.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">U</text>
<circle cx="144" cy="60" r="13" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="144.0" y="64.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">U</text>
<circle cx="90" cy="150" r="13" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="90.0" y="154.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px;font-weight:600">K</text>
<text x="270.0" y="18.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">one-to-one</text>
<path d="M225,73 L225,137" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3"/>
<path d="M270,73 L270,137" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3"/>
<path d="M315,73 L315,137" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3"/>
<circle cx="225" cy="60" r="13" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="225.0" y="64.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">U</text>
<circle cx="270" cy="60" r="13" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="270.0" y="64.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">U</text>
<circle cx="315" cy="60" r="13" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="315.0" y="64.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">U</text>
<circle cx="225" cy="150" r="13" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="225.0" y="154.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px;font-weight:600">K</text>
<circle cx="270" cy="150" r="13" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="270.0" y="154.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px;font-weight:600">K</text>
<circle cx="315" cy="150" r="13" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="315.0" y="154.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px;font-weight:600">K</text>
<text x="450.0" y="18.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">many-to-many</text>
<path d="M396,73 L410,137" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3"/>
<path d="M432,73 L410,137" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3"/>
<path d="M432,73 L450,137" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3"/>
<path d="M468,73 L450,137" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3"/>
<path d="M468,73 L490,137" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3"/>
<path d="M504,73 L490,137" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3"/>
<circle cx="396" cy="60" r="13" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="396.0" y="64.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">U</text>
<circle cx="432" cy="60" r="13" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="432.0" y="64.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">U</text>
<circle cx="468" cy="60" r="13" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="468.0" y="64.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">U</text>
<circle cx="504" cy="60" r="13" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="504.0" y="64.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">U</text>
<circle cx="410" cy="150" r="13" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="410.0" y="154.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px;font-weight:600">K</text>
<circle cx="450" cy="150" r="13" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="450.0" y="154.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px;font-weight:600">K</text>
<circle cx="490" cy="150" r="13" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="490.0" y="154.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px;font-weight:600">K</text>
<text x="630.0" y="18.0" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-weight:600">two-level</text>
<path d="M576,73 L590,137" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3"/>
<path d="M612,73 L590,137" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3"/>
<path d="M612,73 L630,137" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3"/>
<path d="M648,73 L590,137" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3"/>
<path d="M648,73 L630,137" style="fill:none;stroke:var(--text-muted, #777);stroke-width:1.3"/>
<path d="M684,73 L670,137" style="fill:none;stroke:var(--accent, #6c99bb);stroke-width:2.2"/>
<circle cx="576" cy="60" r="13" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="576.0" y="64.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">U</text>
<circle cx="612" cy="60" r="13" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="612.0" y="64.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">U</text>
<circle cx="648" cy="60" r="13" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="648.0" y="64.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">U</text>
<circle cx="684" cy="60" r="13" style="fill:var(--code-bg, var(--background-secondary, #f4f4f4));stroke:var(--border-strong, var(--background-modifier-border, #bdbdbd))"/>
<text x="684.0" y="64.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px">U</text>
<circle cx="590" cy="150" r="13" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="590.0" y="154.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px;font-weight:600">K</text>
<circle cx="630" cy="150" r="13" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="630.0" y="154.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px;font-weight:600">K</text>
<circle cx="670" cy="150" r="13" style="fill:var(--accent-soft, rgba(108,153,187,0.14));stroke:var(--accent, #6c99bb)"/>
<text x="670.0" y="154.5" text-anchor="middle" style="fill:var(--text, var(--text-normal, #1c1c1c));font-size:12px;font-weight:600">K</text>
<text x="360.0" y="192.0" text-anchor="middle" style="fill:var(--text-muted, #777);font-size:12px">U = user thread · K = kernel thread · bold line = a user thread bound to its own kernel thread</text>
</svg>

| Model | Mapping | Key point | Examples |
| --- | --- | --- | --- |
| **Many-to-one** | Many user → 1 kernel | **One blocking call blocks them all**; **no parallelism** on multicore | Solaris Green Threads, GNU Portable Threads |
| **One-to-one** | 1 user → 1 kernel | **More concurrency**, but the number of threads may be **limited by overhead** | Windows, Linux |
| **Many-to-many** | Many user → many kernel | The OS creates **enough** kernel threads | Solaris before 9 |
| **Two-level** | Many-to-many + a user thread can be **bound** to a kernel thread | Flexibility plus guaranteed kernel threads | IRIX, HP-UX |

## 5. Thread libraries and implicit threading (slides 4.19–4.24) ★★

A **thread library** is an API for creating and managing threads. It's implemented **entirely in user space** or as a **kernel-level library**. On Linux, `pthread_create()` → the `clone()` system call → the kernel creates and schedules the thread.

**Implicit threading** means **compilers and run-time libraries** create and manage the threads, not the programmer. That matters because correctness gets hard with many explicit threads.

| Method | Idea |
| --- | --- |
| **Thread pools** | Create threads **in advance**; they **wait for work** |
| **OpenMP** | **Compiler directives** for C, C++ and FORTRAN: `#pragma omp parallel` (one thread per core), `#pragma omp parallel for` |
| **GCD** (Apple) | **Blocks** `^{ … }` are put on **dispatch queues** (serial: the main queue; concurrent: low, default, high) and run by a thread pool |

**Thread-pool advantages:**
1. It's **faster** to use an existing thread than to create one.
2. The number of threads is **bounded** by the pool size.
3. Separating the task from how it's created allows strategies like **periodic runs**.

## 6. Threading issues (slides 4.25–4.33) ★★

| Issue | The point |
| --- | --- |
| **`fork()` / `exec()`** | `fork()` **then `exec()`** → duplicate **only the calling thread**. `fork()` **without `exec()`** → duplicate **all threads**. `exec()` replaces the whole process |
| **Signal handling** | A signal is **generated** → **delivered** → **handled**, by the **default** or a **user-defined** handler. In a multithreaded process, deliver it to **the thread it applies to**, **every thread**, **certain threads**, or **one designated thread** |
| **Thread cancellation** | Ending a **target thread** early. **Asynchronous**: immediately. **Deferred** (the default): at **cancellation points** such as `pthread_testcancel()`, then a cleanup handler runs. If cancellation is disabled, the request stays pending |
| **Thread-local storage** | Each thread gets **its own copy of some data**, **visible across function calls**, unlike local variables. Useful with thread pools |
| **Scheduler activations** | Many-to-many and two-level models use **LWPs** (lightweight processes: virtual processors, each attached to a kernel thread). The kernel makes **upcalls** to the thread library to keep the **right number of kernel threads** |

## Memorize

| | |
| --- | --- |
| Benefits | **4**: responsiveness, resource sharing, economy, scalability |
| Shared vs private | **Shared**: code, data, files. **Private**: registers, stack |
| Multicore challenges | **5**: dividing, balance, data splitting, data dependency, testing |
| Parallelism types | **Data** (same operation, split data) vs **task** (different operations) |
| SPARC T4 | 8 cores × 8 hardware threads |
| Amdahl | $1/(S + (1-S)/N)$; limit $1/S$; 25% serial, 2 cores → **1.6** |
| Gustafson | $P - \alpha(P-1)$ |
| Models | **4**: many-to-one, one-to-one, many-to-many, two-level |
| Implicit threading | **3**: thread pools, OpenMP, GCD |
| Signal delivery options | **4** |
| Cancellation | Asynchronous / **deferred (default)** |

## Check yourself

> [!question]- What are the four benefits of multithreading?
> Responsiveness (keeps running while part is blocked), resource sharing (threads share the process's memory and files), economy (cheaper to create and switch than processes), scalability (threads run in parallel on multiple cores).

> [!question]- What do threads of one process share, and what is private?
> They share code, data and open files. Each has its own registers (including the PC) and stack.

> [!question]- What is the difference between concurrency and parallelism?
> Concurrency: several tasks make progress, possibly by interleaving on one core. Parallelism: tasks execute at the same instant on multiple cores. Parallelism implies concurrency, but not the reverse.

> [!question]- An application is 20% serial. What's the speedup on 4 cores, and the maximum?
> 1 / (0.2 + 0.8 / 4) = 1 / 0.4 = **2.5**. The maximum is 1 / 0.2 = **5**.

> [!question]- Explain the multithreading models.
> Many-to-one: many user threads on one kernel thread; one block blocks all, no parallelism. One-to-one: each user thread has its own kernel thread; more concurrency, but overhead limits the count. Many-to-many: many user threads on enough kernel threads. Two-level: many-to-many, plus a user thread can be bound to a kernel thread.

> [!question]- What does `fork()` do in a multithreaded process?
> If `exec()` follows immediately, only the calling thread is duplicated, since everything is about to be replaced. Otherwise all threads are duplicated.

---
[[03-chapter-3-review|← Chapter 3 review]] · [[00-midterm-roadmap|Roadmap]] · [[05-practice-midterm|Next: Practice midterm →]]
