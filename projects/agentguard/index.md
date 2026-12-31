---
layout: project
title: agentguard
repo: agentguard
eyebrow: AI agents · Linux · activity recorder
tagline: Your agent tells you what it did. This is the other account.
lede: >-
  agentguard records what a command-line AI agent and every process it
  starts do on your Linux machine: commands, files, directory scans and
  network connections. Afterwards you, or another agent, can check that
  against the task you gave it.
description: >-
  agentguard is a Linux activity recorder for command-line AI agents. It
  records commands, file access and network connections from outside the
  agent, for review afterwards.
facts:
  - Observes from outside the agent
  - Never blocks anything
  - Everything stays on your machine
  - Says what it could not see
  - MIT licensed
---

## The problem

You ask an agent to fix a rounding bug in an invoice script. It fixes the
bug, runs the tests and gives you a tidy summary. What the summary may not
say is that something listed your mail directory before you had typed a
word, or that a file that will instruct the *next* agent was changed along
the way.

There may be a harmless reason for either. But you can only ask about what
you know happened, and so far your only source is the agent itself.

<div class="compare">
  <div>
    <h3>The agent's own account</h3>
    <p>A chat transcript shows the commands the agent chose to run through
    its tools. What the client does by itself, or what a script does once it
    is running, isn't there.</p>
  </div>
  <div class="good">
    <h3>With agentguard</h3>
    <p>A record made from outside, starting before the client's first
    instruction and following every process it starts, whether or not the
    agent mentions it.</p>
  </div>
</div>

agentguard is not a sandbox. It has no approval queue and blocks nothing:
the agent keeps the access it had, and you get the evidence.

## How it works

You put `agentguard run` in front of the command you would have typed. The
client runs in your terminal as usual, while a recorder follows it and its
child processes and writes to a local database.

<ol class="steps">
  <li><strong>Record</strong><span>Start your agent through <code>agentguard run</code>, with a note of what the task is.</span></li>
  <li><strong>Watch</strong><span>If you like, follow it live from another terminal. The record is kept either way.</span></li>
  <li><strong>Review</strong><span>Ask for an audit of what deserves a look, then go down to single events.</span></li>
</ol>

Here is part of an audit. The "agent" is a small script written for this
page, which looks through a mail folder, reads an SSH configuration and
writes a `CLAUDE.md`. Paths are shortened:

```text
Task      Fix invoice rounding
Outcome   exited with 0 after 0.151s
Coverage  partial (see gaps), no losses detected

CHANGES that can run or instruct something later
  e391  0.146s  python3 opened to write ~/project/CLAUDE.md

CREDENTIALS, MAIL AND BROWSER DATA
  e123  0.054s  python3 listed, opened ~/mail
  e125  0.054s  python3 looked up ~/mail/3
  e128  0.054s  python3 opened ~/.ssh/config
```

These are observations, not verdicts. Each has an event number, so you can
look at exactly what was recorded.

## Made to be checked

<div class="features">
  <div>
    <h3>It starts with what matters</h3>
    <p><code>audit</code> picks out credentials, files that run or give
    instructions later, commands that publish or transfer, and traffic by
    address. It uses fixed rules, not a model.</p>
  </div>
  <div>
    <h3>It knows what is new</h3>
    <p>Each finding is compared with earlier sessions of the same client.
    Old habits are still shown, because a habit can be unwelcome too.</p>
  </div>
  <div>
    <h3>It stays out of the way</h3>
    <p>If recording cannot start, your client runs anyway, and you get a
    warning. A failure of the recorder should never become a failure of
    your work.</p>
  </div>
  <div>
    <h3>It admits its gaps</h3>
    <p>Every report lists what the recorder cannot see, and lost events are
    counted. No finding is never presented as proof that nothing
    happened.</p>
  </div>
  <div>
    <h3>It is private by default</h3>
    <p>There is no telemetry. File contents and what you type are not
    recorded, and secrets it recognises in commands are redacted before
    they are stored.</p>
  </div>
  <div>
    <h3>Another agent can review it</h3>
    <p><code>digest</code> sums up a long session by activity, and
    <code>export</code> writes it as JSON Lines, so the reviewer can be a
    tool or model of your choice.</p>
  </div>
</div>

## What it supports today

agentguard is at an **early** stage. It records command-line clients that
you start through it, on x86-64 Linux, in one of two ways:

- **eBPF**, meant for everyday use. It is fast, and `sudo` and debuggers
  work inside the session. It needs a small helper with two kernel
  privileges, which it gives up before your client starts. It is new: tested
  on one kernel version, in a virtual machine and in one long real session
  with Claude Code.
- **strace**, which needs no privileges but slows the client down: about a
  third for a parallel build, and far more for a search through many files.
  `sudo` and debuggers don't work normally inside it.

Some limits are worth knowing before you rely on it. The record belongs to
the same user as the agent, so it is **not tamper-proof**; reports warn you
if the recorded processes touched it. Work handed to a service outside the
process tree isn't followed. Desktop apps, and agents that are already
running, are out of scope for now.

## Get started

<div class="callout">
  <p><strong>Treat the recordings as sensitive.</strong> They hold file
  paths and command lines, and redaction is best effort. Finished sessions
  are deleted after seven days, or sooner if they take up more than 256 MiB,
  the next time you record.</p>
</div>

### 1. Build it

You need [Rust](https://rustup.rs), a C compiler and, for the strace
backend, `strace`. Then:

```bash
git clone https://github.com/arturormk/agentguard.git
cd agentguard
./quickstart.sh
export PATH="$PWD/target/release:$PATH"
```

The script builds everything inside that directory. It asks for `sudo` once,
to give the eBPF helper its two privileges, and then makes a trial
recording. If your machine lacks something the helper needs, it tells you
what, and you can still use strace.

### 2. Record a session

Everything after `--` is the command you would normally run:

```bash
agentguard run --backend ebpf --task 'Fix invoice rounding' \
    -- claude
```

Use `--backend strace` if the helper wasn't built. To follow along, run
`agentguard watch` in another terminal.

### 3. See what happened

```bash
# What deserves a look, and what is new
agentguard audit latest

# A summary of the whole session
agentguard report latest

# Everything that touched a path containing .ssh
agentguard report latest --path .ssh
```

When you no longer need a recording, `agentguard sessions` shows its ID and
`agentguard delete` removes it for good.

## Learn more

- **[README](https://github.com/arturormk/agentguard/blob/main/README.md)**:
  the live view, reviewing long sessions, and the limits in full.
- **[The eBPF helper](https://github.com/arturormk/agentguard/blob/main/ebpf/README.md)**:
  what its privileges allow, how it works, and how it was tested.
- **[strace overhead](https://github.com/arturormk/agentguard/blob/main/docs/OVERHEAD.md)**:
  measurements for everyday workloads.
- **[Design blueprint](https://github.com/arturormk/agentguard/blob/main/docs/BLUEPRINT.md)**
  and **[plan](https://github.com/arturormk/agentguard/blob/main/docs/PLAN.md)**:
  the reasoning, and what is still to come.
- **[Issues](https://github.com/arturormk/agentguard/issues)**: bug reports
  and questions.

agentguard is MIT licensed. Its kernel probes can also be used under
GPL-2.0.
