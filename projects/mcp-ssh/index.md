---
layout: project
title: mcp-ssh
repo: mcp-ssh
eyebrow: AI agents · SSH · MCP · Linux
tagline: Let an AI agent use SSH, through a terminal you are watching.
lede: >-
  mcp-ssh gives an AI agent temporary access to one SSH account. Every
  command it wants to run appears in your terminal, and you approve or
  reject it. Press Ctrl+C and the access is gone.
description: >-
  mcp-ssh is a Linux command-line tool that gives an MCP client, such as
  Codex, temporary and supervised access to one SSH account, with each
  command approved in your terminal.
facts:
  - You approve each command
  - One account on one machine
  - The agent never gets your SSH keys
  - Optional review by a second agent
  - MIT licensed
---

## The problem

A server is misbehaving, and you would like an AI agent to help you find out
why. The agent runs on your computer, and the trouble is on another one.

You could copy commands and output back and forth by hand, which is slow. Or
you could let the agent use `ssh` itself, if its sandbox even allows that.
Then it can reach every machine your keys open, and it is up to you to
notice what it does there.

<div class="compare">
  <div>
    <h3>Giving the agent SSH</h3>
    <p>It can log in wherever you can, for as long as it runs. What it did is
    somewhere in the chat.</p>
  </div>
  <div class="good">
    <h3>With mcp-ssh</h3>
    <p>It can ask for commands on the one account you chose. You see each
    one before it runs, and you end the access when you are done.</p>
  </div>
</div>

## How it works

You start `mcp-ssh` in a terminal and name the account. It opens a small
server on your own computer that speaks
[MCP](https://modelcontextprotocol.io/), the protocol AI agents use to call
tools. The agent sends its commands there, and `mcp-ssh` runs the ones you
approve with your normal OpenSSH client.

<ol class="steps">
  <li><strong>Start</strong><span>Run <code>mcp-ssh</code> with one account and address. Nothing runs on the remote machine yet.</span></li>
  <li><strong>Approve</strong><span>The agent asks for a command. Read it, then type <code>y</code> to run it. Anything else rejects it.</span></li>
  <li><strong>Stop</strong><span>Press Ctrl+C. The agent's access ends with the program.</span></li>
</ol>

A request looks like this:

```text
22:48:01  REQUEST  38c79955  alice@192.0.2.10:22  timeout=60s
          Agent's description (not verified):
          » Check how full the disks are.
          │ df -h
          Execute 38c79955? [y/N] y
22:48:03  START    38c79955
22:48:03  EXIT     38c79955  status=0  elapsed=0.12s
```

A preview of the output follows, and the agent gets a fuller copy.

## You stay in charge

<div class="features">
  <div>
    <h3>No answer means no</h3>
    <p>Only <code>y</code> or <code>yes</code> approves. Enter, any other
    answer or 60 seconds of silence rejects the command.</p>
  </div>
  <div>
    <h3>It can't wander off</h3>
    <p>The account and address are fixed when you start. The agent has no way
    to pick another machine, and it never sees your SSH credentials.</p>
  </div>
  <div>
    <h3>What you see is what runs</h3>
    <p>Invisible and text-reordering characters are shown as visible codes, so
    text can't hide inside a command or pose as a prompt.</p>
  </div>
  <div>
    <h3>Root, one command at a time</h3>
    <p>With <code>--sudo</code> the agent can request root commands. They are
    marked <code>AS ROOT</code>, and you are asked about each one, even in
    automatic mode.</p>
  </div>
  <div>
    <h3>Honest about uncertainty</h3>
    <p>After a timeout or a lost connection, a command may still be running.
    mcp-ssh never retries. It stops until you have checked the machine.</p>
  </div>
  <div>
    <h3>Private to your computer</h3>
    <p>The server listens on the local machine only, and each session has its
    own random credential.</p>
  </div>
</div>

## A second pair of eyes

Reading command after command is tiring, and some are hard to judge. You can
have a second AI agent read each one first and tell you what it does, what
looks risky, and whether it fits the task you described in a short
*mission* file:

```bash
mcp-ssh alice@192.0.2.10 --review all --review-agent claude \
    --mission ./mission.md
```

The review appears above the question, and you still decide.

There is also an automatic mode. On its own, `--auto` runs ordinary commands
without asking you. Together with the review above, they run by themselves
only if it finds nothing wrong; otherwise you are asked. Root commands
requested through `--sudo` always wait for you.

### Let the agent hear the advice

A reviewer sometimes passes a command but notices a catch, such as a disk
test that may only be reading the drive's cache. Add `--review-feedback`, and
up to three short observations like that go back to the agent with the
command's result, so it can take them into account. Nothing else changes.

### Consensus: both agents must agree

For delicate work, you can require more. In consensus mode the agent hears
the reviewer's observations *before* the command runs, and has to decide
whether it still wants it:

```bash
mcp-ssh alice@192.0.2.10 --review all --review-agent claude \
    --mission ./mission.md --review-mode consensus
```

<ol class="steps">
  <li><strong>The reviewer passes it</strong><span>Any doubt, objection or failed review ends the request. Nothing runs, and your terminal shows why.</span></li>
  <li><strong>The agent confirms</strong><span>It reads the observations, then proceeds or cancels. No answer within 120 seconds means nothing runs.</span></li>
  <li><strong>You approve</strong><span>Only now are you asked. With <code>--auto</code>, ordinary commands run at this point, and root commands still wait for you.</span></li>
</ol>

So you are only asked about commands that both agents stand behind. You can
type `c` to cancel while they decide, but you can't overrule an objection;
for that, restart in the default mode.

### What a review can't do

A review is a second opinion, not a guarantee. The reviewer sees the text of
the request, not the remote machine, and it can be wrong. It uses your
Claude Code login, and sends the commands and their descriptions, the
mission, the account and address, and a short history without output to the
model provider.

## What it supports today

mcp-ssh is new, at version 0.1.0. It runs on **Linux** and connects to one
account at a time, given as `user@` and a literal IPv4 or IPv6 address.

- **Agents:** tested with the Codex CLI, and also used from the ChatGPT
  desktop app in Codex mode. Other MCP clients that support Streamable HTTP
  with an `Authorization` header should work, but Claude Code hasn't been
  tested as a client yet.
- **Reviewer:** Claude Code only, for now.
- **Commands:** each one gets a fresh shell with no terminal and no input, so
  interactive programs won't work and nothing carries over to the next one.

Host names and logging in directly as `root` are refused on purpose. Your
`~/.ssh/config` is ignored too, so that nothing in it can redirect the
connection.

## Get started

<div class="callout">
  <p><strong>An approved command can do anything the account can.</strong>
  There is no read-only mode, and stopping mcp-ssh doesn't undo what already
  ran. Read before you approve, and use a restricted remote account if you
  need firm limits.</p>
</div>

### 1. Install it

You need the OpenSSH client and [uv](https://docs.astral.sh/uv/):

```bash
git clone https://github.com/arturormk/mcp-ssh.git
cd mcp-ssh
./quickstart.sh
```

The script asks how you want to install it: with uv for your user only, which
needs no root, or as a `.deb` or `.rpm` package for the whole system. It
builds the package on your computer, for x86-64 or ARM64, and asks again
before installing it.

Install it from the repository only. The `mcp-ssh` on PyPI is an unrelated
project.

Then check that plain `ssh` reaches the machine without asking for a
password. Use your own account and address here and below:

```bash
ssh -F /dev/null -o BatchMode=yes alice@192.0.2.10 true
```

If it prints nothing, you are ready. The host key must already be known, and
you log in with a default key or an SSH agent. For another key, start
`mcp-ssh` with `--identity-file`.

### 2. Tell your agent about it

You only do this once. For Codex, add this to `~/.codex/config.toml`, with
the full path that `which mcp-ssh` prints:

```toml
[mcp_servers.ssh]
url = "http://127.0.0.1:8765/mcp"
http_headers_helper = "/path/to/mcp-ssh auth-headers"
required = false
startup_timeout_sec = 10
tool_timeout_sec = 720
```

The helper fetches the credential of the running session, so there is
nothing to copy. Codex also asks for its own approval of each command; the
[README](https://github.com/arturormk/mcp-ssh/blob/main/README.md#connect-chatgpt--codex)
shows how to be asked only once, including in consensus mode, and how to set
up other clients.

### 3. Start a session

```bash
mcp-ssh alice@192.0.2.10
```

Leave it running, open a new chat with your agent, and say what you want:

> I started mcp-ssh for the office server. Find out why its disk is filling
> up. Don't delete anything.

The first request appears in your terminal. When you are done, press Ctrl+C.

## Learn more

- **[README](https://github.com/arturormk/mcp-ssh/blob/main/README.md)**:
  every option, root commands, reviews, security notes and troubleshooting.
- **[Design blueprint](https://github.com/arturormk/mcp-ssh/blob/main/docs/BLUEPRINT.md)**,
  **[agent review design](https://github.com/arturormk/mcp-ssh/blob/main/docs/BLUEPRINT-AgentReview.md)**
  and **[feedback and consensus design](https://github.com/arturormk/mcp-ssh/blob/main/docs/BLUEPRINT-AgentReview-Addendum.md)**:
  the thinking behind it, and possible next steps.
- **[Security policy](https://github.com/arturormk/mcp-ssh/blob/main/SECURITY.md)**:
  how to report a vulnerability privately.
- **[Issues](https://github.com/arturormk/mcp-ssh/issues)**: bug reports and
  suggestions.

mcp-ssh is MIT licensed.
