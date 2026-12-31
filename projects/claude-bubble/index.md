---
layout: project
title: claude-bubble
repo: claude-bubble
eyebrow: Linux sandbox · Claude Code · open source
tagline: Give Claude Code your project, not your whole home.
lede: >-
  claude-bubble runs Claude Code in a sandbox that can write to the project
  you are in and little else. Your SSH keys, your other projects and the rest
  of your home stay out of sight, while your compilers and tools work as
  usual.
description: >-
  claude-bubble is a bash script that runs Claude Code inside a bubblewrap
  sandbox on Linux, with access to the current project and little else.
facts:
  - One bash script, no daemon
  - No container image to build
  - Uses the tools you already have
  - Reports what the sandbox can read
  - MIT licensed
---

## The problem

A coding agent is useful because it runs commands: it builds, tests, installs
packages and looks around. Those commands run as *you*. Whatever you can read
or change, so can they.

Say you work for several clients, each with a folder in your home. You open
Claude Code in one of them. The other clients' files, your SSH keys and your
saved logins are only a path away. A misunderstood request, or a malicious
instruction hidden in a file the agent reads, could reach them.

<div class="compare">
  <div>
    <h3>Claude Code on its own</h3>
    <p>Commands you allow run with your user's access: every project, every
    key, everything in your home.</p>
  </div>
  <div class="good">
    <h3>Claude Code in a bubble</h3>
    <p>Commands see this project, your system's tools and a separate, private
    home. The rest of your files are not there to be read.</p>
  </div>
</div>

A container would also do it, but then you have an image to build and keep in
step with your tools. claude-bubble uses
[bubblewrap](https://github.com/containers/bubblewrap) to give Claude a
restricted view of the system you already have.

## How it works

<ol class="steps">
  <li><strong>Go to your project</strong><span>Run <code>claude-bubble</code> where you would run <code>claude</code>. It finds the repository you are in.</span></li>
  <li><strong>Work as usual</strong><span>The project is writable. System tools, and Rust, nvm and uv from your home, are there read-only.</span></li>
  <li><strong>Read the exit note</strong><span>If files changed that could run commands outside, such as <code>.envrc</code> or editor tasks, it lists them.</span></li>
</ol>

Each project gets its own home inside the bubble, kept between runs, with its
own Claude login, settings and package caches. Your git identity, your
`CLAUDE.md` and your skills are visible in it, read-only.

## Built to stay closed

A sandbox is only as good as its gaps, so the script looks after the less
obvious ones too.

<div class="features">
  <div>
    <h3>Little to configure</h3>
    <p>Many projects need no configuration at all. For the others, a short
    file adds paths, devices or environment variables.</p>
  </div>
  <div>
    <h3>Git config and hooks are guarded</h3>
    <p>In the repositories already in your project, both are read-only, so
    nothing planted there runs at your next commit.</p>
  </div>
  <div>
    <h3>Secrets stay outside</h3>
    <p>The bubble starts with a short list of environment variables, and
    without your SSH agent, keyring or Docker socket.</p>
  </div>
  <div>
    <h3>Confidential folders stay hidden</h3>
    <p>Hide paths in the configuration, or put a <code>.bubble-hide</code>
    file in a folder. The mark still works after you move the folder.</p>
  </div>
  <div>
    <h3>You can check it</h3>
    <p><code>--audit</code> looks from the inside. It reports what is visible,
    and which readable files look confidential by their names.</p>
  </div>
  <div>
    <h3>GitHub access is your choice</h3>
    <p><code>--github</code> passes a token you supply, which can be limited
    to one repository. Without it, no token is passed.</p>
  </div>
</div>

## What it protects, and what it doesn't

claude-bubble needs Linux, bash 4.4 or later, bubblewrap, and Claude Code
already installed. It is developed on Ubuntu; other distributions are
untested.

It limits what Claude can reach. It does not make everything safe:

- **The network is open.** Claude needs its API and builds download packages,
  so anything the bubble can read could also be sent out. It can reach
  services on `localhost` too.
- **What Claude reads goes to its API.** Hide what must not leave your
  machine, or keep it out of the project.
- **The code still needs your review.** Building or running the project
  outside the bubble runs whatever is in it.
- **New git repositories are only reported on exit.** Until you close the
  bubble, don't run git in that project from outside.
- **It is not a virtual machine.** The bubble shares your kernel.

The script has had a security review at "due diligence" level, done by Claude
at the author's request. It found real escapes, since fixed, and the
[full report](https://github.com/arturormk/claude-bubble/blob/main/SECURITY_AUDIT.md)
says what was tested and what remains.

## Get started

### 1. Install it

On Ubuntu or Debian, with Claude Code already in your `PATH`:

```bash
sudo apt install bubblewrap

git clone https://github.com/arturormk/claude-bubble.git
mkdir -p ~/.local/bin
ln -s "$PWD/claude-bubble/claude-bubble" ~/.local/bin/
```

Keep the clone outside any project you will open in a bubble. The script
refuses to run if the bubble could change it.

If `bwrap` fails with `setting up uid map: Permission denied`, your system
restricts user namespaces, as recent Ubuntu releases do, and bubblewrap needs
an AppArmor profile that allows them.

### 2. Look around first

```bash
cd ~/src/my-app

# A shell in the bubble, without Claude
claude-bubble --shell

# Your real home is not here
ls -a ~
exit
```

### 3. Start Claude

```bash
# Any further arguments go to claude
claude-bubble
```

The first time in each project you have to log in to Claude, because every
bubble has a home of its own.

### 4. Check what it can read

```bash
claude-bubble --audit > audit.txt
```

The report names your files, so treat it as confidential too.

## Learn more

- **[README](https://github.com/arturormk/claude-bubble/blob/main/README.md)**:
  everything the bubble can access, hiding files, and the limits in full.
- **[Example configuration](https://github.com/arturormk/claude-bubble/blob/main/example.conf)**:
  every setting, explained.
- **[Security audit](https://github.com/arturormk/claude-bubble/blob/main/SECURITY_AUDIT.md)**:
  the problems found, how they were fixed, and what is still open.
- **[Issues](https://github.com/arturormk/claude-bubble/issues)**: bug reports
  and questions.

claude-bubble is MIT licensed. It is an unofficial project, not affiliated
with Anthropic. Bubblewrap and Claude Code are separate programs under their
own terms.
