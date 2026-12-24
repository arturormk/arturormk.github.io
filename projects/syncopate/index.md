---
layout: project
title: Syncopate
repo: syncopate
eyebrow: Backup copies · rsync · terminal UI · Go
tagline: File transfers at your own tempo.
lede: >-
  Syncopate copies a large directory tree to another disk and shows you how
  the whole job is going, however many times you interrupt it. rsync does the
  copying; Syncopate checks where it is going, keeps you informed, and lets
  you stop today and continue tomorrow.
description: >-
  Syncopate is a Linux terminal front end to rsync for copying large
  directory trees to a local disk, with progress for the whole operation,
  safe interruption and checks on the destination.
facts:
  - Progress for the whole copy, not just what is left
  - Stop and continue, even halfway through a file
  - Refuses risky destinations
  - Never deletes unless you ask it to
  - Plays music while you wait, if you like
  - MIT licensed
---

## The problem

You have 900 GB of projects and a big, slow backup disk. `rsync` is the
right tool: it keeps permissions, dates and links, and skips what is already
there. So you start it, and for the next few hours you watch file names
scroll by and wonder how far along it is.

Then you need the laptop. You press `Ctrl+C`, and when you start again the
next day, rsync's progress counts only what this run has copied. The half-finished
40 GB video starts again from zero, because for local copies rsync ignores
the part it already has unless you know which options to add. And if the
backup disk wasn't mounted this time, all of it is quietly going into an
empty folder on your system disk.

<div class="compare">
  <div>
    <h3>The usual way</h3>
    <p>A long <code>rsync</code> command from your notes, a percentage that
    is hard to interpret, and some care, every time, about where the
    destination really is.</p>
  </div>
  <div class="good">
    <h3>With Syncopate</h3>
    <p><code>syncopate SOURCE DESTINATION</code>. The same command starts the
    copy, continues it, and brings it up to date months later.</p>
  </div>
</div>

<figure class="shot">
  <img src="syncopate-progress.png" width="2040" height="1592"
    alt="Syncopate in a terminal at 63.4%: a progress bar, a map of blocks in blue and amber, a speed graph, a bar for each folder and the time left">
  <figcaption>A resumed copy, shown with demo data. Blue was already on the
  backup disk, amber was copied by this run, and the dots are still to
  do. The music is on, playing disco.</figcaption>
</figure>

## How it works

Syncopate first measures the source while a trial run of rsync compares it
with the destination. Whatever isn't missing is already in place, so the
progress bar can start where you left off. There is no database or job file
to look after: the destination itself is the record.

<ol class="steps">
  <li><strong>Scan</strong><span>Both sides are compared, and you see how much there is and how much needs copying.</span></li>
  <li><strong>Copy</strong><span>rsync does the work while the map fills in. Pause it with the space bar, or stop it safely with <code>Ctrl+C</code>.</span></li>
  <li><strong>Flush</strong><span>It says "Completed" only once the system has written everything to the disk, not while data is still in memory.</span></li>
</ol>

## Built to be trusted with your backup

<div class="features">
  <div>
    <h3>Progress that means something</h3>
    <p>The bar, the map and the folder bars always refer to the whole source.
    A separate line tells you how much this run has to copy.</p>
  </div>
  <div>
    <h3>Interrupt it whenever you like</h3>
    <p>Finished files stay, and the unfinished one is kept too. Next time its
    first part is checked and reused, not copied again.</p>
  </div>
  <div>
    <h3>Hard to aim at the wrong place</h3>
    <p>It refuses devices such as <code>/dev/sda</code>, system directories,
    folders inside one another, and disks listed in <code>/etc/fstab</code>
    that aren't mounted.</p>
  </div>
  <div>
    <h3>Deletes only what you approved</h3>
    <p>By default nothing is deleted. With <code>--delete</code> you see the
    list first, and rsync can't delete more items than you agreed to.</p>
  </div>
  <div>
    <h3>Honest endings</h3>
    <p>If some files couldn't be copied, it says the copy is not complete and
    shows why. If files belong to someone else, it names them and tells you
    what you can do.</p>
  </div>
  <div>
    <h3>Still plain rsync</h3>
    <p>The result is an ordinary directory tree, with permissions, dates,
    links, ACLs and sparse files preserved as far as your user and the
    filesystem allow.</p>
  </div>
</div>

<figure class="shot">
  <img src="syncopate-review.png" width="2040" height="908"
    alt="Syncopate asking for approval, with a list of the files that will be deleted from the destination">
  <figcaption>With <code>--delete</code>, nothing changes until you have seen
  the list and said yes (demo data).</figcaption>
</figure>

## Music while you wait

A long copy is a spectator sport with one bored spectator. Press `m` while
copying and Syncopate plays a rhythm that follows the transfer: it speeds up
when the disk does, slows down when it struggles, and falls silent when
nothing is arriving. You can tell how the copy is going from the next room.

<figure class="shot">
  <audio controls preload="none" src="tempo-follows-speed.mp3" aria-label="Music following a copy that slows down, stalls and recovers"></audio>
  <figcaption>A simulated copy, to disco: 320 MB/s (<em>Allegro</em>), down to
  30 MB/s (<em>Adagio</em>), a stall, and off again at 900 MB/s
  (<em>Vivace</em>).</figcaption>
</figure>

The `r` key goes through seven rhythms, like those of a toy keyboard:

<div class="features">
  <div>
    <h3>Clave</h3>
    <p>The default, and as syncopated as the name promises.</p>
    <audio controls preload="none" src="rhythm-clave.mp3" aria-label="Clave rhythm"></audio>
  </div>
  <div>
    <h3>Rock</h3>
    <p>Steady eighth notes and a firm backbeat.</p>
    <audio controls preload="none" src="rhythm-rock.mp3" aria-label="Rock rhythm"></audio>
  </div>
  <div>
    <h3>Disco</h3>
    <p>Four on the floor, and a bass that jumps octaves.</p>
    <audio controls preload="none" src="rhythm-disco.mp3" aria-label="Disco rhythm"></audio>
  </div>
  <div>
    <h3>Reggae</h3>
    <p>The “one drop”: no kick on the first beat.</p>
    <audio controls preload="none" src="rhythm-reggae.mp3" aria-label="Reggae rhythm"></audio>
  </div>
  <div>
    <h3>Bossa nova</h3>
    <p>For waiting in good company.</p>
    <audio controls preload="none" src="rhythm-bossa-nova.mp3" aria-label="Bossa nova rhythm"></audio>
  </div>
  <div>
    <h3>Swing</h3>
    <p>Every beat divided in three.</p>
    <audio controls preload="none" src="rhythm-swing.mp3" aria-label="Swing rhythm"></audio>
  </div>
  <div>
    <h3>Waltz</h3>
    <p>Three beats to the bar, for stately disks.</p>
    <audio controls preload="none" src="rhythm-waltz.mp3" aria-label="Waltz rhythm"></audio>
  </div>
</div>

The music is off until you ask for it. Syncopate computes every note itself
and hands the sound to `pacat` or `aplay`, whichever your system has, so
there is nothing else to install. Without either, the copy goes on in
silence.

## What it supports today

Syncopate is young: the current release is 0.2.0. It copies between
**local directories on Linux**, and needs rsync 3.1 or newer. It has been
tested with rsync 3.2.7, 3.2.8 and 3.5.2 on Ubuntu, Rocky Linux and Fedora,
including interrupted copies, but not yet on a multi-terabyte copy.

It is deliberately small. There are no remote transfers over SSH, and no
schedules, snapshots or older versions of your files: it keeps one faithful
copy, and that is all.

## Get started

<div class="callout">
  <p><strong>Check the destination the first time.</strong> A copy replaces
  files in the destination that differ from the source, even without
  <code>--delete</code>. Start with <code>--dry-run</code>, which changes
  nothing.</p>
</div>

### 1. Install

On 64-bit Intel or AMD, download the package for your system from the
[latest release](https://github.com/arturormk/syncopate/releases/latest):

```bash
# Debian, Ubuntu, Mint
sudo apt install ./syncopate_*_amd64.deb

# Fedora, RHEL, Rocky
sudo dnf install ./syncopate-*.x86_64.rpm
```

Or build it yourself, which needs Go. The script offers to create and
install a package for you:

```bash
git clone https://github.com/arturormk/syncopate.git
cd syncopate
./quickstart.sh
```

### 2. Make your first copy

With the backup disk mounted, create the destination folder. Syncopate
won't create it for you, so a missing disk is never mistaken for a new
folder:

```bash
mkdir -p /mnt/backup/projects

# See what would happen
syncopate --dry-run /data/projects /mnt/backup/projects

# Do it
syncopate /data/projects /mnt/backup/projects
```

The *contents* of `/data/projects` end up in `/mnt/backup/projects`.
Interrupt it when you need to; the same command continues.

### 3. Keep it up to date

```bash
# Copy what is new or changed
syncopate /data/projects /mnt/backup/projects

# Also remove what you have deleted from the source
syncopate --delete /data/projects /mnt/backup/projects
```

Your files will belong to you in the copy. If the tree holds other people's
files and their owners matter, run it with `sudo`.

## Learn more

- **[README](https://github.com/arturormk/syncopate/blob/main/README.md)**:
  every option and key, the safety checks, exit codes and known limits.
- **[Design blueprint](https://github.com/arturormk/syncopate/blob/main/docs/BLUEPRINT.md)**:
  what Syncopate is meant to be, and what it leaves out on purpose.
- **[Releases](https://github.com/arturormk/syncopate/releases)**: packages
  and checksums.
- **[Issues](https://github.com/arturormk/syncopate/issues)**: bug reports
  and ideas.

Syncopate is MIT licensed. It runs rsync, a separate program under its own
licence.
