---
layout: project
title: VaultDB
repo: vaultdb
eyebrow: Markdown notes · SQL & search · MCP · Rust
tagline: The vault is the database.
lede: >-
  VaultDB turns a folder of Markdown notes into a database you can query,
  search and safely edit, from the command line, from your own programs and
  from AI agents. The folder stays an ordinary Obsidian-compatible vault, and
  you keep editing it however you like.
description: >-
  VaultDB is a database over a folder of Markdown notes: SQL queries,
  full-text search and verified, lossless edits, from a CLI, a JSON API and
  an MCP server, with the notes as the only source of truth.
facts:
  - Your .md files stay the only source of truth
  - SQL and full-text search, no schema to declare
  - Edits never overwrite someone else's save
  - CLI, JSON API and MCP server on one engine
  - MIT or Apache-2.0
---

## The problem

You keep your projects, your inventory or your reading list as notes in an
[Obsidian](https://obsidian.md) vault, with a few properties in each note's
frontmatter: `status`, `due`, `budget`, `tags`. Now you want to ask real
questions of it ("which active projects are due before March?"), and you
want an AI agent to help keep it up to date.

The obvious tools fall short. `grep` can't compare dates or add up a budget.
An agent left to `sed` and whole-file rewrites will reformat your YAML, drop
its comments, and can silently overwrite the edit you saved in Obsidian a
second earlier. Exporting everything into a "real" database gives you two
copies of the truth that drift apart, and your notes stop being the place
where you work.

<div class="compare">
  <div>
    <h3>Scripts over the folder</h3>
    <p>Text matching instead of queries. Rewrites that lose comments and
    formatting. Two programs saving the same note, and one of the saves is
    quietly gone.</p>
  </div>
  <div class="good">
    <h3>With VaultDB</h3>
    <p>SQL and ranked search over every note. Property edits that touch only
    that property. Every write checks the note's revision first, and a
    conflict is reported, never hidden.</p>
  </div>
</div>

VaultDB derives an index from your notes (SQLite, in a `.vaultdb/` folder
inside the vault). Delete it whenever you like, and VaultDB rebuilds it.
Nothing is stored anywhere else, and you can go on editing in Obsidian, vim
or anything else while it runs.

## How it works

Every frontmatter property becomes a column, discovered as it is used and
typed when you query it. Sections, links, tags and tasks are tables too.
The command line, the JSON API and the MCP server all call the same engine,
so an agent gets exactly the queries and safety checks you do.

<ol class="steps">
  <li><strong>Index</strong><span>Point VaultDB at a folder of notes. Updating the index takes about 30 ms on a vault of 2,000 files.</span></li>
  <li><strong>Ask</strong><span>Query in SQL, or search the text. Each hit points to the best-matching section and its lines.</span></li>
  <li><strong>Change</strong><span>Set properties, tick tasks, edit sections or move notes, each change checked before it is written.</span></li>
  <li><strong>Serve</strong><span>Run <code>vaultdb serve</code> and connect Claude, Codex or your own program over MCP or HTTP.</span></li>
</ol>

## Safe by design

VaultDB writes to files that you, your editor and your agents all share, so
it treats every write as something that can go wrong.

<div class="features">
  <div>
    <h3>Your files stay the truth</h3>
    <p>The index is disposable. To remove VaultDB from a vault, delete its
    <code>.vaultdb/</code> folder: your notes were never stored anywhere
    else.</p>
  </div>
  <div>
    <h3>Edits touch only what you asked</h3>
    <p>Changing a property leaves comments, key order and quoting as written.
    An edit VaultDB can't make exactly is refused, and the file is left
    untouched.</p>
  </div>
  <div>
    <h3>No lost saves</h3>
    <p>Writes check the note's revision and swap the file in atomically. If
    another program saved in that instant, its version stays and yours is
    kept as a conflict copy.</p>
  </div>
  <div>
    <h3>Queries without a schema</h3>
    <p>Properties are columns by name. <code>budget &gt; 1000</code>
    compares numbers, and <code>ORDER BY</code> sorts numbers in numeric
    order, with no type ever declared.</p>
  </div>
  <div>
    <h3>Search that knows word forms</h3>
    <p>English and Spanish, accents included: <code>bombillas</code> finds
    <em>bombilla</em>. When nothing matches in full, it says which words
    missed and suggests spellings that do.</p>
  </div>
  <div>
    <h3>Links follow your moves</h3>
    <p>Moving or renaming a note or folder updates every link to it, in one
    all-or-nothing transaction. A link it can't rewrite exactly stops the
    move before anything changes.</p>
  </div>
</div>

## What it supports today

VaultDB's current version is **1.1.0**, its first release. Within 1.x, the
JSON API, MCP tools and query tables change only by additions: nothing is
renamed or removed. The project describes itself as early: the core is
built and tested on **Linux**.

- **Any folder of Markdown files**, including Obsidian vaults. Links
  resolve as Obsidian resolves them; hidden folders are skipped, as
  Obsidian does.
- **Reading:** SQL over notes, properties, sections, links, tags, tasks and
  files; full-text search; exact `grep` as a fallback; a change log you can
  follow from a cursor.
- **Writing:** properties, tasks, section and text edits, new notes, moves,
  deletes to the vault's `.trash/`, attachments such as images and PDFs,
  and several changes as one transaction.
- **Serving:** MCP over stdio or HTTP and a JSON API, with a file watcher
  that picks up outside edits within about 100 ms. HTTP listens on
  `127.0.0.1` only and needs the vault's token.

Known gaps: elsewhere than Linux, and on network filesystems, writes fall
back to a checked rename with a small window that is detected only after the
fact, and moves that rewrite links are refused. Notes renamed outside
VaultDB get no link updates. Search doesn't match typos, Obsidian's custom
task statuses (`[/]`, `[-]`) aren't read as tasks, and note aliases aren't
used to resolve links. There is no TLS: to run VaultDB on a server, behind
an application of your own, follow the
[deployment guide](https://github.com/arturormk/vaultdb/blob/main/docs/DEPLOYMENT.md).

## Get started

<div class="callout">
  <p><strong>Try it on a copy first.</strong> Reading and querying never
  change your notes, but the write commands do, exactly as asked. The steps
  below use the small test vault from the repository.</p>
</div>

### 1. Install

Each [release](https://github.com/arturormk/vaultdb/releases) has `.deb`
and `.rpm` packages for x86_64 and arm64, for glibc 2.34 or newer (Debian
12, Ubuntu 22.04, RHEL 9 and its rebuilds, Fedora):

```bash
sudo apt install ./vaultdb_1.1.0-1_amd64.deb    # Debian, Ubuntu
sudo dnf install ./vaultdb-1.1.0-1.x86_64.rpm   # RHEL, Fedora
```

To build from source instead, you need Rust 1.91 or newer
([rustup](https://rustup.rs)). SQLite is bundled, so there is nothing
else to install. The steps below use the source checkout for its test
vault, so clone it either way.

```bash
git clone https://github.com/arturormk/vaultdb.git
cd vaultdb
# from source only: builds, then asks before installing vaultdb
./quickstart.sh release
```

### 2. Query and search

Copy the test vault and look around. Commands that read bring the index up
to date first, so you never re-index by hand.

```bash
cp -r tests/fixtures/links-vault ~/demo-vault
cd ~/demo-vault
vaultdb info

# frontmatter properties are columns
vaultdb query "SELECT basename, status, budget
  FROM documents WHERE type = 'project'"

vaultdb search "budget review"
```

```text
Projects/Alpha.md:11-13 § Risks  (in text)
    - [ ] [budget] [review] #finance
```

### 3. Change a note safely

Each write prints the note's new revision. Pass the revision you read with
`--expect` (here read with `jq`), and if the note changed since, nothing
is written and the command exits with code 3.

```bash
vaultdb set Projects/Beta.md status=active
vaultdb task Projects/Alpha.md "budget review"

REV=$(vaultdb --format json read Projects/Beta.md | jq -r .revision)
vaultdb set Projects/Beta.md budget=1000 --expect "$REV"
```

### 4. Connect an agent

With Claude Code, one command registers VaultDB as an MCP server; Claude
Code starts it when needed:

```bash
claude mcp add vaultdb -- vaultdb -C ~/demo-vault serve --stdio
```

Then ask something like *"Which projects are in the vault, and what is their
status?"* For Codex, Claude Desktop, the HTTP transport and the JSON API,
see the quick start.

## Learn more

- **[Quick start](https://github.com/arturormk/vaultdb/blob/main/QUICKSTART.md)**:
  about ten minutes through the command line, the JSON API, and MCP over
  stdio and HTTP.
- **[README](https://github.com/arturormk/vaultdb/blob/main/README.md)**:
  every command, VaultDB SQL, the search syntax, and how body edits, moves,
  batches and attachments work.
- **[JSON API reference](https://github.com/arturormk/vaultdb/blob/main/docs/JSON-API.md)**:
  every operation, error and header, plus files, images and resumable
  uploads.
- **[Deployment guide](https://github.com/arturormk/vaultdb/blob/main/docs/DEPLOYMENT.md)**:
  running `vaultdb serve` on a Linux server as the store of another
  application.
- **[Design blueprint](https://github.com/arturormk/vaultdb/blob/main/docs/BLUEPRINT.md)**
  and **[spike reports](https://github.com/arturormk/vaultdb/tree/main/docs/spikes)**:
  the design, and the experiments on real vaults that settled each risky
  decision.
- **[Issues](https://github.com/arturormk/vaultdb/issues)**: bug reports
  and feature requests. Security problems go through
  [SECURITY.md](https://github.com/arturormk/vaultdb/blob/main/SECURITY.md)
  instead.

VaultDB is licensed under either the MIT licence or the Apache License 2.0,
at your option.
