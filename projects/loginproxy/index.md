---
layout: project
title: LoginProxy
repo: loginproxy
eyebrow: Authentication · sessions · reverse proxy · Go
tagline: Your applications learn who is asking. Never their password.
lede: >-
  LoginProxy is authentication and session management as an independent
  service. It sits between NGINX and your web applications, handles sign-in,
  sessions and access tokens, and hands each application a verified user
  UUID in a trusted HTTP header. Your applications stop storing passwords
  and checking cookies, whatever language they are written in.
description: >-
  LoginProxy is a self-hosted authentication and session service that sits
  behind NGINX and gives web applications a verified user UUID in trusted
  HTTP headers, so they never handle usernames, passwords or session
  credentials.
facts:
  - Applications never see usernames, passwords or cookies
  - Works with any language or framework, over plain HTTP
  - Browser sessions, single sign-on and access tokens for agents
  - Authenticator codes and passkeys as second factors
  - One Go binary, SQLite, a hardened systemd unit
  - MIT licensed
---

## The problem

You run a few small web applications on your own server: a notes app, an
intranet page, a tool for a club. Each one needs people to sign in, and
scripts or AI agents need to call some of them too.

So each application grows its own user table, password hashing, login
form logic, session cookies, "remember me", logout everywhere, API keys
and CSRF checks. That is a lot of security-sensitive code that has nothing
to do with what the application is for, written again for every framework,
and every copy is another place for a mistake.

<div class="compare">
  <div>
    <h3>Authentication in every app</h3>
    <p>Each application stores password hashes, issues cookies and API
    keys, and must get expiry, revocation, rate limiting and CSRF right on
    its own. One user has a different account in each.</p>
  </div>
  <div class="good">
    <h3>Behind LoginProxy</h3>
    <p>One service keeps the accounts and sessions. Each application reads
    <code>X-Auth-User-Id</code> from the request and decides what that user
    may do. Applications in the same scope share one sign-in.</p>
  </div>
</div>

LoginProxy deliberately separates *who* is asking from *what they may do*.
It authenticates; your application still owns its pages, its profiles, its
permissions and its data. It doesn't even tell the application the
username: the user's UUID never changes, even when the account is renamed,
and is never reused, so it is the only key the application needs.

## How it works

NGINX keeps doing what it is good at: TLS, certificates and choosing which
application a request is for. LoginProxy sits behind it, on a socket only
NGINX can reach, and in front of applications only it can reach.

```text
client ──TLS──> NGINX ──> LoginProxy ──> application
```

<ol class="steps">
  <li><strong>Route</strong><span>NGINX tells LoginProxy which configured route a request is for, and overwrites whatever the client sent in its place.</span></li>
  <li><strong>Authenticate</strong><span>LoginProxy checks the session cookie or access token, and strips every identity header the client tried to forge.</span></li>
  <li><strong>Forward</strong><span>The application receives the user and session UUIDs in <code>X-Auth-*</code> headers, with bodies streamed through untouched.</span></li>
</ol>

Signing in stays part of your application's own look and feel. The
application renders the form and declares an endpoint such as
`POST /login`; LoginProxy checks the password and creates the session
*before* forwarding the request, and the application only renders the
result it finds in `X-Auth-Result`.

<figure class="shot">
  <img src="sideband-sign-in.png" width="800" height="480"
    alt="Sideband's sign-in page in Spanish: username and password fields, a keep-me-signed-in checkbox and a sign-in button">
  <figcaption>Sideband's sign-in page, in its own language and style.
  The form posts to Sideband's address, but LoginProxy checks the
  password first: Sideband never receives it.</figcaption>
</figure>

## Security in one place

Moving authentication out of the applications only helps if the one place
that does it is careful. The repository includes its own security review,
with each requirement mapped to the tests that cover it.

<div class="features">
  <div>
    <h3>Identity headers can't be forged</h3>
    <p>Every <code>X-Auth-</code>, <code>X-Session-</code> and
    <code>X-LoginProxy-</code> header from a client is removed, in any
    spelling, and applications can't send them back to the client
    either.</p>
  </div>
  <div>
    <h3>Secrets are never stored or shown</h3>
    <p>Passwords are hashed with Argon2id. Session cookies, access tokens
    and invitations are 256-bit random secrets stored only as hashes, and
    never logged or forwarded.</p>
  </div>
  <div>
    <h3>Cross-site requests refused for you</h3>
    <p>Sign-in, logout, every write made with a session and every
    WebSocket are checked for cross-origin use, so your forms don't need
    CSRF tokens of their own.</p>
  </div>
  <div>
    <h3>People, scripts and agents alike</h3>
    <p>Browsers get <code>__Host-</code> session cookies; service accounts
    and AI agents get access tokens that expire, can be limited to one
    application and are revoked with one command.</p>
  </div>
  <div>
    <h3>Nothing in the way of your traffic</h3>
    <p>Uploads, downloads, range requests, server-sent events and
    WebSockets stream through without buffering, at gigabytes per second
    in the project's own measurements.</p>
  </div>
  <div>
    <h3>Ready to operate</h3>
    <p>An audit log without credentials, Prometheus metrics, health
    checks, verified online backups, a systemd watchdog, and a
    configuration check that refuses unsafe file permissions.</p>
  </div>
</div>

## What it supports today

LoginProxy is preparing for **version 1.0** (its eighth and last planned
milestone). There are no releases yet: you build it from `main`, and the
configuration and header names may still change before 1.0. It has not
had an independent security audit; its own review and known limitations
are in the [security document](https://github.com/arturormk/loginproxy/blob/main/docs/SECURITY.md).

- **Accounts:** realms of accounts, each in its own SQLite database, for
  people and for service accounts. One server, no clustering.
- **Signing in:** login, logout, logout everywhere, password change and
  "remember me", with rate limiting and generic failure messages that
  don't reveal whether an account exists.
- **Second factors,** chosen per realm: a code from an authenticator app
  after the password, or a code alone, with enrollment by QR code,
  recovery codes and a persistent lockout. Passkeys work as the second
  step or for passwordless sign-in.
- **Machines:** service accounts sign in with access tokens, or with an
  SSH key that signs a one-time challenge for a token lasting an hour.
- **Applications:** any language that speaks HTTP, over TCP or a Unix
  socket. Per application, authentication can be off, optional, or
  required (anonymous browsers are sent to your sign-in page).
- **Registration** by invitation only. Applications can create their own
  invitations, and keep small per-session variables, through a local
  application API.
- **Administration** from the command line, with `loginproxyctl`. There
  is no web admin interface.

Deliberately not supported: open registration, anonymous sessions, social
login, LDAP or SAML, email verification, and roles or permissions, which
stay with your applications. Realms that allow only passkeys are not
supported yet.

## Get started

You need Go 1.27 or newer; these steps were checked on Linux. They run
LoginProxy and the reference application on your own machine, with curl
standing in for NGINX and for a browser.

### 1. Build

```bash
git clone https://github.com/arturormk/loginproxy.git
cd loginproxy
# bin/loginproxy, bin/loginproxyctl and bin/refapp
make build
B=$PWD/bin
```

### 2. Write a small configuration

One application, `notes`, that requires sign-in. Paths must be absolute,
so the heredoc fills them in from the current directory.

```bash
mkdir -p ~/lp-demo && cd ~/lp-demo
cat > demo.yaml <<EOF
server:
  listen: "127.0.0.1:9000"
  trusted_ingress: ["127.0.0.1"]
administration: {socket: "$PWD/admin.sock"}
realms: {team: {database: "$PWD/team.sqlite"}}
sessions: {database: "$PWD/sessions.sqlite"}
session_scopes:
  main: {realm: team, cookie: {secure: false}}
applications:
  notes:
    session_scope: main
    authentication: required
    login_redirect: "/login"
    access_tokens: true
    endpoints: {login: "POST /login", logout: "POST /logout"}
routes:
  notes:
    application: notes
    upstream: "http://127.0.0.1:8081"
EOF
```

`cookie: {secure: false}` lets the cookie work over plain HTTP. It is for
trying LoginProxy locally only, and `loginproxy -check` warns about it.

### 3. Start it and create an account

```bash
$B/refapp -listen 127.0.0.1:8081 -name notes &
$B/loginproxy -config demo.yaml &

export LOGINPROXY_ADMIN_SOCKET=$PWD/admin.sock
# prompts twice for the password
$B/loginproxyctl user create --realm team alice
```

### 4. Sign in and see what the application sees

```bash
R='X-Gateway-Route: notes'
# anonymous: redirected to /login?next=%2Fwhoami
curl -i -H "$R" localhost:9000/whoami

curl -c jar -H "$R" localhost:9000/login \
     --data 'username=alice&password=YOUR-PASSWORD'

# the forged header is removed; alice's real UUID arrives
curl -b jar -H "$R" -H 'X-Auth-User-Id: forged' \
     localhost:9000/whoami
```

The reference application answers with what it received: alice's user
UUID, a session UUID, and `"credential": "session"`. It never sees her
username or password. In a browser it also has sign-in and account pages.

### 5. Give an agent a token

```bash
$B/loginproxyctl user create --realm team --service backup-agent
TOKEN=$($B/loginproxyctl token create --realm team \
        --scope main --name nightly --expires 90d backup-agent)
curl -H "Authorization: Bearer $TOKEN" -H "$R" \
     localhost:9000/whoami
```

This time the application sees `"credential": "access_token"` and
`"user_kind": "service"`. For a real server with NGINX, Unix sockets and
systemd, follow the deployment guide.

## Learn more

- **[README](https://github.com/arturormk/loginproxy/blob/main/README.md)**:
  status, layout, building and testing, and every `loginproxyctl` command
  in context.
- **[Integration guide](https://github.com/arturormk/loginproxy/blob/main/docs/INTEGRATION.md)**:
  what changes in an application you put behind LoginProxy, as a
  checklist with a worked example.
- **[Protocol](https://github.com/arturormk/loginproxy/blob/main/docs/PROTOCOL.md)**:
  the exact contract: every header, endpoint result and access token
  response.
- **[Deployment](https://github.com/arturormk/loginproxy/blob/main/docs/DEPLOYMENT.md)**
  and **[operations](https://github.com/arturormk/loginproxy/blob/main/docs/OPERATIONS.md)**:
  users, sockets, NGINX and systemd; then audit records, metrics, backups
  and upgrades.
- **[Security](https://github.com/arturormk/loginproxy/blob/main/docs/SECURITY.md)**,
  **[testing](https://github.com/arturormk/loginproxy/blob/main/docs/TESTING.md)**
  and **[performance](https://github.com/arturormk/loginproxy/blob/main/docs/PERFORMANCE.md)**:
  the threat model and its tests, fuzzing, and measurements.
- **[Design blueprint](https://github.com/arturormk/loginproxy/blob/main/docs/BLUEPRINT.md)**
  and **[decision records](https://github.com/arturormk/loginproxy/tree/main/docs/adr)**:
  the architecture, and why each part is built the way it is.
- **[Issues](https://github.com/arturormk/loginproxy/issues)**: bug reports
  and feature requests. Security problems go through
  [SECURITY.md](https://github.com/arturormk/loginproxy/blob/main/SECURITY.md)
  instead.

LoginProxy is MIT licensed.
