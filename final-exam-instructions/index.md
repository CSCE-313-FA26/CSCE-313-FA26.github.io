---
layout: exam
title: "Final Exam — Instructions"
exam_number: 2
exam_title: "Final Exam — Instructions"
course: "CSCE 313 · Introduction to Computer Systems"
term: "Fall 2026"
instructor: "David Kebo Houngninou"
exam_date: "Thursday, December 10, 2026"
exam_window: "8:00 AM – 11:59 PM CT"
exam_duration: "2 hours"
released_short: "Thu Dec 10, 2026, 8:00 AM CT"
due_short: "Thu Dec 10, 2026, 11:59 PM CT"
description: "How the Final Exam works: a two-hour take-home coding exam on December 10, run under Honorlock, with the topics it may cover."
---

<nav class="toc" aria-labelledby="toc-heading" markdown="1">
## On this page
{: #toc-heading .toc__heading .no_toc}

1. TOC
{:toc}
</nav>

## 1. Description

The Final Exam is a **coding exam**. It works the same way as the in-class
activities and Exam 1:

1. Accept the exam repository.
2. Clone it.
3. Do the work.
4. Commit and push, as usual.

It is a **take-home** exam, taken during finals week. **There is no lecture on
Thursday, December 10.**

The exam is graded **out of 100**. **You are graded on what your programs do
when they are run** — the autograder compiles each one, runs it, and reads what
it prints. Nobody reads your source, and there is nothing to write up.

The tasks are **independent** — a task you cannot finish does not block any
other.

## 2. Date, Time and Duration

| | |
| --- | --- |
| **Date** | Thursday, December 10, 2026 |
| **Window** | 8:00 AM – 11:59 PM CT |
| **Duration** | 2 hours |

You choose when to start. The exam window opens at 8:00 AM, and you have
**2 hours** from whenever you begin.

**Nothing pushed after 11:59 PM CT is accepted.** Two hours before that is
9:59 PM, so **9:59 PM is the latest you can start** and still have your full time.

Commit and push as you go rather than all at the end. A push that fails at
11:58 PM is not a submission.

## 3. Exam Rules

<aside class="callout callout--warn" aria-labelledby="rules-heading">
<h2 class="callout__title" id="rules-heading">Permitted Resources and Proctoring</h2>
<p><strong>Open notes, open book, and open online search.</strong> You may use
your notes, the textbooks, your own labs and activities, the <code>man</code>
pages, and search the web.</p>
<p><strong>No artificial intelligence of any kind.</strong> No Codex, no Cursor,
no ChatGPT, no Claude, no Copilot, no Gemini, and no other code-generating or
code-completing assistant. <strong>Turn AI completion off in your editor before
you begin.</strong></p>
<p><strong>The exam runs under Honorlock through Canvas, the same as the
activities.</strong> You do not need an in-person proctor or the testing center.</p>
<p><strong>We will give you the Honorlock instructions and the link to accept the
exam repository when the exam opens.</strong> They are not on this page.</p>
</aside>

## 4. Technical Requirements

**Make sure your Linux environment works.** Do this well before December 10 — an
environment problem discovered at the start of your two hours comes out of your
two hours.

Check each of these on the machine you will actually use:

- You can **clone** one of your lab or activity repositories.
- It **builds** and the program **runs**.
- You can **commit and push** a change, and see it on GitHub.
- The **Honorlock** setup you use for in-class activities launches from Canvas.

## 5. Exam Preparation

- Study the in-class examples and activities.
- Read the suggested textbook chapters.
- Study the labs, especially those from the second half of the term.
- Work the [final exam practice repository](https://github.com/CSCE-313-FA26/final-exam-practice) — practice problems **with solutions** on the second-half topics.
- Drill individual topics in the practice repositories: [threads-practice](https://github.com/CSCE-313-FA26/threads-practice), [scapy-practice](https://github.com/CSCE-313-FA26/scapy-practice), and [crypto-practice](https://github.com/CSCE-313-FA26/crypto-practice).

## 6. Topics

These are topics that **may** be included in the Final Exam. The list is **not
exhaustive** — it is here to help you review. The exam covers material from
**after Exam 1**.

- Thread creation and management
- Thread synchronization: mutexes, condition variables, and semaphores
- Race conditions and data races
- Thread pools and the producer–consumer pattern
- Network IPC with the sockets API (TCP clients and servers)
- Byte-stream communication: message framing and short reads
- Packet sniffing and spoofing with Scapy
- Public-key cryptography: RSA encryption, decryption, and hashing

## 7. Testing Accommodations

**There is no separate exam date to schedule.** Students with approved testing
accommodations take the exam on the **same date as everyone else — Thursday,
December 10, 2026.**

There is **no lecture on December 10** specifically so that you can take the exam
remotely, in the setting that works best for you — at the testing center, or at
any location you choose.

- **No in-person proctor is required.** The exam must still be completed under
  **Honorlock through Canvas**, the same as for every other student.
- **Apply your approved extended time yourself.** The exam will not lock you out
  when the standard two hours are up. GitHub records the time of every push.
- **The 11:59 PM CT deadline applies to you as well. Nothing pushed after
  11:59 PM CT is accepted, including extended time.** Plan your start time so
  that your full extended time ends by 11:59 PM:

| Approved time | Your duration | Latest start |
| --- | --- | --- |
| Standard | 2 hours | 9:59 PM CT |
| 1.5× | 3 hours | 8:59 PM CT |
| 2× | 4 hours | 7:59 PM CT |

If anything about your accommodations is unclear, contact the instructor before
exam day.
