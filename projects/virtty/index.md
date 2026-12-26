---
layout: project
title: virtty
repo: virtty
eyebrow: Virtual machines · libvirt · terminal UI · Rust
tagline: Your virtual machines, one key away.
lede: >-
  virtty is a terminal UI for everyday work with libvirt virtual machines.
  See what is running, start it, stop it, get into it, and run your own
  actions on it, such as opening an SSH session at whatever address the VM
  has today.
description: >-
  virtty is a Linux terminal UI for libvirt virtual machines: a live list
  with IP addresses, one-key start and stop, viewer and console, and
  user-defined actions such as SSH.
facts:
  - Live list with state and IP address
  - Your own actions, on keys you choose
  - SSH right after starting a VM
  - Has no way to delete a VM
  - MIT licensed
---

## The problem

You keep a few virtual machines on your Linux PC and need to do something
quick on one of them. So you start it and wait. Then you want to log in over
SSH, and you need its address.

If the VM is bridged onto your network, libvirt often doesn't know. The
address came from your router, so `virsh domifaddr` prints an empty table.
You scan the network, or open the VM's console and log in just to run
`ip addr`. Next week the address may be different.

<div class="compare">
  <div>
    <h3>The usual way</h3>
    <p>Start the VM, scan the network with <code>sudo arp-scan</code>, match
    the MAC address by eye, then try SSH until the VM has finished
    booting.</p>
  </div>
  <div class="good">
    <h3>With virtty</h3>
    <p>Once set up, press <code>Enter</code> to start the VM and
    <code>Enter</code> again for SSH. virtty finds the address and connects as soon as the VM accepts
    the connection.</p>
  </div>
</div>

virt-manager is there when you want to build a VM or change its hardware.
virtty is for all the other days, right from your terminal.

<figure class="shot">
  <img src="virtty-main-screen.png" width="960" height="320"
    alt="virtty listing four virtual machines, two of them running with their IP addresses, next to the details of the selected VM and its SSH and Update actions">
  <figcaption>The main screen, with made-up VMs: the list on the left, the
  selected VM and your own actions on the right.</figcaption>
</figure>

## How it works

<ol class="steps">
  <li><strong>Pick</strong><span>Running VMs come first. Move with the arrow keys or the mouse, or type <code>/</code> to filter by name.</span></li>
  <li><strong>Start</strong><span><code>Enter</code> starts a VM that is shut off and opens its display in virt-viewer.</span></li>
  <li><strong>Get in</strong><span>On a running VM, <code>Enter</code> runs the action you chose as your default, SSH for example.</span></li>
</ol>

An action is a few lines in a config file: a label, a key and a command, with
placeholders such as `{name}` and `{ip}` that virtty fills in. "SSH in as this
user" is one. "SSH in, run `bin/update` and keep the output on screen" is
another.

To find an address, virtty asks the QEMU guest agent, then libvirt's DHCP
leases, then your computer's own ARP table. If none of them knows, it contacts
every address on the VM's network and sees which one answers with the VM's
MAC address. That does the job of `arp-scan`, without root.

## Small on purpose

<div class="features">
  <div>
    <h3>It can't delete a VM</h3>
    <p>virtty has no command to delete or undefine a VM or to remove its disks.
    The project's own checks fail if anyone adds a call to one of libvirt's
    delete functions.</p>
  </div>
  <div>
    <h3>No accidental power cuts</h3>
    <p>Stopping a VM asks the guest to shut down. Forcing it off is a separate
    key with a confirmation, and virtty never does it by itself.</p>
  </div>
  <div>
    <h3>Your tools, your settings</h3>
    <p>It runs the normal <code>ssh</code>, <code>virt-viewer</code> and
    <code>virsh console</code>, so your SSH keys and configuration keep
    working.</p>
  </div>
  <div>
    <h3>The right screen</h3>
    <p>If you like, the viewer opens in full screen on the monitor you name,
    and you can pick a different one for particular VMs.</p>
  </div>
  <div>
    <h3>Mistakes caught early</h3>
    <p><code>virtty --check-config</code> points out misspelt settings, unknown
    placeholders and keys used twice before they surprise you.</p>
  </div>
  <div>
    <h3>Keyboard or mouse</h3>
    <p>Everything works from the keyboard, and the bottom line shows which
    keys work right now. A double click does the same as <code>Enter</code>.</p>
  </div>
</div>

## What it supports today

virtty is new: 0.1.0 is its first release. It runs on **Linux** and manages
the VMs of the **libvirt** on the same computer.

- Packages for x86-64: a `.deb` for Debian 12, Ubuntu 24.04 or newer, and an
  `.rpm` for Fedora
- Start, shut down, reboot and force off
- The graphical viewer and the serial console
- Your own actions, in the terminal or in the background

Creating VMs, editing their hardware and managing networks or storage are left
out on purpose. Connecting to libvirt on another computer is possible but
untested. Networks larger than /23, about 500 addresses, are never scanned.

## Get started

<div class="callout">
  <p><strong>virtty may scan your network.</strong> When a running VM has no
  known address, it contacts every address on that VM's network: up to three
  times after the VM starts, and when an action needs the address. Where that isn't welcome, put
  <code>auto_scan = false</code> in the config file before you start
  virtty.</p>
</div>

### 1. Install it

Download the package for your system from the
[releases page](https://github.com/arturormk/virtty/releases), then:

```bash
# Debian or Ubuntu
sudo apt install ./virtty_*.deb

# Fedora
sudo dnf install ./virtty-*.rpm
```

Your user must be allowed to manage VMs, which usually means being in the
`libvirt` group. To build virtty yourself, clone the repository and run
`./quickstart.sh`; the README lists what it needs.

### 2. Tell it how you log in

virtty works without a config file, but your own actions are the best part.
Start from the example:

```bash
mkdir -p ~/.config/virtty
cp /usr/share/doc/virtty/config.example.toml \
    ~/.config/virtty/config.toml
```

Open the copy and change `user` to your name on the VMs. This is the part
that makes `Enter` open an SSH session:

```toml
default_action = "ssh"

[vars]
user = "alice"

[actions.ssh]
label = "SSH"
key = "h"
run = ["ssh", "-o", "HostKeyAlias={name}", "{user}@{ip}"]
# Wait until the VM accepts SSH
wait_port = 22
```

### 3. Run it

```bash
# Optional: check the config file for mistakes
virtty --check-config

virtty
```

- `Enter` starts a VM, or runs your default action on a running one.
- `x` shuts it down, and `r` reboots it.
- `v` opens the viewer, and `c` the serial console (`Ctrl-]` leaves it).
- `a` lists all your actions.
- `?` shows every key, and `q` quits.

The first time you connect to each VM, SSH asks you to accept its host key.
It is remembered under the VM's name, so a new address causes no warnings
later.

## Learn more

- **[README](https://github.com/arturormk/virtty/blob/main/README.md)**:
  every key, setting and placeholder.
- **[Example configuration](https://github.com/arturormk/virtty/blob/main/config.example.toml)**:
  ready to copy, with comments.
- **[Design blueprint](https://github.com/arturormk/virtty/blob/main/docs/BLUEPRINT.md)**:
  what virtty does and doesn't do, how it finds addresses, and why it is
  built this way.
- **[Issues](https://github.com/arturormk/virtty/issues)**: bug reports and
  ideas.

virtty is MIT licensed. It works with libvirt, and runs virt-viewer, virsh and
your system's SSH as separate programs under their own licences.
