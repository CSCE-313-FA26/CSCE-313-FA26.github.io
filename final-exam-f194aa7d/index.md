---
layout: exam
title: "Final Exam — Concurrency and Packet Analysis"
exam_number: 2
exam_title: "Final Exam — Concurrency and Packet Analysis"
course: "CSCE 313 · Introduction to Computer Systems"
term: "Fall 2026"
instructor: "David Kebo Houngninou"
exam_date: "Thursday, December 10, 2026"
exam_window: "8:00 AM – 11:59 PM CT"
exam_duration: "2 hours"
listed: false        # reachable by direct link, not shown on /exams/
description: "The two coding problems of the Final Exam: what to write in each file, what a correct run produces, and how each one is checked."
---

<nav class="toc" aria-labelledby="toc-heading" markdown="1">
## On this page
{: #toc-heading .toc__heading .no_toc}

1. TOC
{:toc}
</nav>

## 1. Description

You are given two files, each a skeleton you complete. You are graded on **what
your programs do when they are run** — the autograder compiles and runs each one
and reads its output. Nobody reads your source, and there is nothing to write up.
Across the two files that comes to roughly **50–60 lines of code**.

Before you push you can run the autograder's checks yourself, as often as you
like: the command is `make test`, in section 2.

| Problem | File | Points | What it is about |
| --- | --- | --- | --- |
| A | `bounded_queue.h` | 55 | a thread-safe blocking bounded queue with a clean shutdown |
| B | `analyze.py` | 45 | reading a saved packet capture with Scapy, offline |

**Problem A is the concurrency work and carries 55 of the 100 points.** It is the
material of Lab 5 and the bounded-buffer lecture: a mutex, condition variables
with predicates, and waking every blocked thread on shutdown. Problem B is the
Scapy material of Lab 7, Activity 8, and the `scapy-practice` repository.

The two problems are **independent**, and each check within a problem stands on
its own. A problem you cannot finish does not block the other, so if you get
stuck, move on and come back to it.

<aside class="callout callout--warn" aria-labelledby="rules-heading">
<h2 class="callout__title" id="rules-heading">Exam conditions: no AI, Honorlock proctoring, two hours</h2>
<p><strong>No artificial intelligence of any kind.</strong> No Codex, no Cursor,
no ChatGPT, no Claude, no Copilot, no Gemini, and no other code-generating or
code-completing assistant. <strong>Turn AI completion off in your editor before
you begin.</strong></p>
<p>Open notes, open book, open online search, open <code>man</code> pages — and
your own labs, activities, and practice repositories. <strong>Honorlock through
Canvas.</strong> Your own work only — do not share code.</p>
<p>You have <strong>two hours</strong> from whenever you start, inside the
8:00 AM – 11:59 PM CT window. <strong>Nothing pushed after 11:59 PM CT is
accepted.</strong></p>
</aside>

The full rules, the window arithmetic and the accommodations are on the
[Final Exam instructions page](/final-exam-instructions/). This page is the exam
itself.

## 2. Setting Up

1. **Accept the exam repository** — [accept it on classroom50.org](https://classroom50.org/CSCE-313-FA26/csce-313-fa26/assignments/final-exam/accept) —
   then clone your repository.
2. Build and test, as often as you like:

```bash
make        # build both problems
make test   # the same checks the autograder runs, out of 100
```

`make test` runs the **same grader the autograder runs**, so the score you see
here is the score you get when you push. A fresh clone scores **5/100** before
you write anything — that is the build points for Problem A; the rest comes as
you implement the two files.

Everything is **offline and needs no root**: Problem A uses `g++` and
(optionally) ThreadSanitizer; Problem B reads a saved `.pcap` with Scapy, which
needs no live interface. If `python3 -c "import scapy"` fails on your machine,
install it with `pip install --user scapy`.

**Do not change the five output labels in Problem B.** The grader matches those
lines exactly, so an altered label fails a check your logic would otherwise pass.

### Given to you — do not edit

| File | What it does |
| --- | --- |
| `Makefile`, `tests/` | build the two problems and run `make test` — the grader itself |
| `capture.pcap` | a sample capture for Problem B, so you can develop |

The `Makefile` and `tests/` are replaced with the reference copies before
grading, so editing them changes nothing. The grader runs Problem B against its
**own** captures, not the sample, so hard-coding the sample's answers will not
pass.

## 3. The Problems

Each problem below says three things: **what to write**, **what a correct run
does**, and **how it is checked**. The comments in each file say the same thing
in more detail.

### 3.1 Problem A — `bounded_queue.h` (55 points)

**What to write.** A **thread-safe, fixed-capacity queue of `int`**, shared by
many producer and consumer threads at once. The header gives you the class;
complete the four methods, keeping these signatures:

```cpp
class BoundedQueue {
public:
    explicit BoundedQueue(std::size_t capacity);

    void        push(int value);   // block while FULL, then add one value
    bool        pop(int &out);     // block while EMPTY; set out and return true.
                                   // return false once closed AND drained.
    void        close();           // stop accepting work; wake EVERY blocked thread
    std::size_t size();            // current number of elements

private:
    // TODO: your members
};
```

Required behaviour, under many threads running at once:

- **No value is lost, duplicated, or read before it was pushed.** Access to the
  shared state must be protected.
- **`push` waits while full** — it does not drop the value or spin — and wakes
  once a `pop` makes room.
- **`pop` waits while empty**, delivers values in FIFO order, and wakes once a
  value appears *or* the queue is closed.
- **`close()` is a clean shutdown.** Afterwards consumers keep receiving the
  values still queued; once those are gone, each further `pop` returns `false`
  instead of blocking. `close()` must **wake every thread** blocked in `push` or
  `pop` — a consumer waiting on an empty queue must be released, not left hanging.

**A correct run.** A consumer loop `while (q.pop(v)) { ... }` processes every
value pushed, in order, and then ends cleanly on its own once the queue is closed
and drained — no lost values, no deadlock.

**How it is checked.** The 55 points are five independent checks:

| | Points |
| --- | --- |
| Builds with the grader's test harness (`-std=c++17 -pthread`) | 5 |
| No lost or duplicated values — 4 producers push 5000 each, 3 consumers drain them, and every value arrives exactly once | 15 |
| `push` blocks when full — a push onto a full queue does not return until a `pop` frees a slot | 12 |
| `close()` drains the remaining values *and* unblocks every waiting consumer, so each `pop` returns `false` and no thread is left hanging | 13 |
| Free of data races — ThreadSanitizer runs the contention test. Advisory: if it is unavailable the points are awarded, but a genuine race is caught | 10 |

The standard tools are a `std::mutex`, two `std::condition_variable`s (one for
"not full", one for "not empty"), and a `closed` flag. Check the flag **inside
both wait predicates** so a blocked thread wakes when the queue closes; in
`close()`, set the flag and `notify_all()` on *both* condition variables. Lock
inside `size()` too.

### 3.2 Problem B — `analyze.py` (45 points)

**What to write.** A **Scapy** program that reads the capture `capture.pcap` from
the current directory and prints **exactly five lines**, in this order and with
these labels:

```text
tcp_syn_count: <integer>
top_talker: <ip address>
busiest_port: <port>
dns_queries: <name>,<name>,...
icmp_echo_targets: <ip>,<ip>,...
```

Definitions, stated precisely so your answer is unambiguous:

- **`tcp_syn_count`** — TCP packets whose **SYN flag is set and ACK is not**
  (connection-opening SYNs; a SYN-ACK does not count).
- **`top_talker`** — the source IP that sent the **most packets**. If several
  tie, the **numerically lower** address (so `10.0.0.2` before `10.0.0.10`, not a
  string comparison).
- **`busiest_port`** — the TCP **destination port** targeted by the most SYN-only
  packets (same SYN definition). If several tie, the lower port number.
- **`dns_queries`** — the query names from DNS **question** packets,
  comma-separated (strip the trailing dot: `tamu.edu`, not `tamu.edu.`).
- **`icmp_echo_targets`** — the destination IPs of ICMP **echo requests**
  (type 8 — not replies), comma-separated.

The two comma-separated lists are compared as **sets**, so order and letter case
do not matter. Print the label even when a list is empty.

**A correct run.** On the sample `capture.pcap` in the repository, a correct
`analyze.py` prints:

```text
tcp_syn_count: 4
top_talker: 10.1.1.2
busiest_port: 443
dns_queries: cs.tamu.edu,gradescope.com
icmp_echo_targets: 10.1.1.50,10.1.1.51
```

**How it is checked.** The grader runs your program against two captures it
builds itself. `tcp_syn_count`, `top_talker` and `busiest_port` must match
exactly; the two lists are compared as sets.

| | Points |
| --- | --- |
| Runs without error and prints the five labelled lines | 5 |
| `tcp_syn_count` correct | 8 |
| `top_talker` correct | 8 |
| `busiest_port` correct | 8 |
| `dns_queries` correct | 8 |
| `icmp_echo_targets` correct | 8 |

Read the capture offline with `rdpcap("capture.pcap")` or
`sniff(offline="capture.pcap")`. Useful tests and fields: `IP in p`,
`p[IP].src`, `p[TCP].flags`, `p[TCP].dport`, `p.haslayer(DNS)`, `p[DNS].qr`,
`p[DNSQR].qname`, `p[ICMP].type`. The `scapy-practice` repository covers all of
it.

## 4. Submitting

```bash
git add bounded_queue.h analyze.py
git commit -m "final exam"
git push
```

Those are the only two files that are graded. Push as you go rather than all at
the end — a push that fails at 11:58 PM is not a submission. The autograder runs
on every push, and you can read its result in the Actions tab and in the release
it creates.

Do not commit the built programs — `.gitignore` already excludes them.

## 5. Mistakes That Cost Points

| Symptom | Cause |
| --- | --- |
| A consumer hangs forever after `close()` | `close()` did not `notify_all()`, or the `closed` flag is not checked inside the wait predicate, so a thread waiting on an empty queue is never woken |
| Values lost, duplicated, or a crash under load | The container is touched outside the lock — every access to the shared state must hold the mutex |
| `push` grows the queue past capacity, or spins | No "not full" wait — `push` must block on a condition variable until a `pop` makes room |
| ThreadSanitizer reports a race | Some read or write of the shared state is not protected by the mutex |
| `busiest_port` wrong | Counted *all* TCP destination ports, not just connection-opening SYNs |
| `top_talker` wrong | Counted destination IPs as well as sources, or broke a tie by string order instead of numerically |
| `dns_queries` has extra names | Listed DNS *responses* as queries — filter to question packets with `qr == 0` |
| A field is close but not exact | Forgot to strip the trailing dot from a DNS name, or counted a SYN-ACK as a SYN |
| Nothing graded after a push | Check the Actions tab on your repository for the run |

## 6. Getting Help

During the exam: **no help with the exam content.** If something is broken — the
repository will not clone, or Actions will not run — message on Discord and say
it is the Final Exam.

Office hours and TA contact details are in the syllabus.
