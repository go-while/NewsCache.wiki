# Troubleshooting

## Where the log is

| Build | Log |
|---|---|
| default (syslog) | syslog, facility `news`: `journalctl -u newscache`, or the file your syslog writes `news.*` to |
| `--without-syslog` | `LogDirectory/newscache.log` (and `newscache_newscacheclean.log` for `newscacheclean`) |
| container image | the container's output: `docker logs newscache` |

`--enable-debug` adds much more detail. `newscache -o` shows how a binary
was built.

## Checking the configuration

```sh
newscache -c /etc/newscache.conf -p
```

prints the configuration as NewsCache parsed it, or the line of the first
error. Upstream passwords are shown as `# Password set, not shown`, so the
output can be pasted into a bug report.

A client with the `debug` right can check its own view:

```
XDEBUG dump authorization
XDEBUG dump configuration
```

To talk to NewsCache by hand:

```sh
printf 'CAPABILITIES\r\nQUIT\r\n' | nc localhost 119
```

## Common problems

### `502 You have no permission to talk.  Goodbye.`

No `AccessList` entry allows the client. Nothing is allowed by default,
not even localhost. Add a `Client` entry for its address or network
before `Default`, and reload. Remember:

- the first matching entry wins;
- a plain address (`Client 10.1.2.3`) is exactly that host;
- behind Docker/Podman port forwarding, clients on the host itself arrive
  from the container network (`172.17.0.1`, `10.88.0.1`);
- behind a TLS proxy, NewsCache sees the proxy's address;
- in inetd mode the client is called `stdin`.

See [[Access and Authentication]].

### `480 Authentication required` / the newsreader asks for a password

The client's entry allows the command only after a login. If logins should
be optional, give the entry its own rights (`allow read post`); if they
are wanted, check the user file. `502 access denied` after a login means
the login worked but doesn't grant that group or right.

### Logins always fail

- **The user file:** check its format (`user:hash[:list:read:postto:allow]`)
  and that the user NewsCache runs as (news) can read it.
- **Local accounts** (`Authentication unix`, PAM with `pam_unix`) can't
  be checked as news; the log says "cannot read the shadow password" or
  shows PAM's error with a hint. Use a user file or a PAM module that
  works without root. See
  [Access and Authentication](Access-and-Authentication#unix-and-pam-local-accounts-dont-work).
- **The delay:** each failed login makes the next answer slower
  (`AuthFailureDelay`), and after three failures the connection is closed.

### The upstream server can't be reached over TLS

The log has `TLS handshake with <host> failed: ...` and a `TLS:` line with
the reason. Usual causes: the certificate has expired, its name doesn't
match the `Server` line, or it comes from a private CA (use `TLSCAFile`).
`openssl s_client -connect host:563 -servername host` shows the
certificate. With `starttls`, a server that doesn't offer STARTTLS makes
the connection fail; NewsCache never falls back to plain text. See
[[Upstream Servers and TLS]].

### `Can't resolve` the news server (in a container)

The container has no working DNS, typically because the host uses a local
resolver (`nameserver 127.0.0.1`). Build with `docker build --network host`
and run with `--dns <resolver>`. See the
[README](https://github.com/go-while/NewsCache/blob/main/README.md#in-a-container-docker-or-podman).

### LIST shows groups that should be gone, or misses new ones

The active list is cached for the first `Timeouts` value. After changing
the servers' `Read` lists, remove `SpoolDirectory/.active64` or run
`updatenews -a`.

### Upgrading from 1.3.21 or older

- **Active list:** at the first start NewsCache converts `.active` to
  `.active64` and renames the old file to `.active.v1` (the log says so).
  The old file can then be deleted.
- **Group databases:** they stay valid. Old ones may be large; they never
  shrink, so remove a group's directory to get the space back (see
  [[Caching and Large Groups]]).
- **Message-ID history:** it is off unless you add `History on`.
- **`CachePort`:** it works now, but is ignored when a `ListenTo` line is
  set. Prefer `ListenTo DEFAULT:port`.
- **`ListenTo DEFAULT`:** it now listens on IPv6 too. Use
  `ListenTo 0.0.0.0` for IPv4 only.
- **Pid file:** the systemd and container configs no longer set
  `PidFile`.

Going back to 1.3.21 works, but it drops each group's cached articles the
first time it uses the group (see [[Caching and Large Groups]]).

After `make install`, restart the daemon: a running daemon keeps using the
old binary, and `reload` doesn't change that.

### A damaged spool file

NewsCache checks its spool files. A damaged `.db` or `.active64` is moved
to `name.bad`, logged once, and rebuilt from the upstream server;
`newscacheclean` removes the `.bad` files. If this keeps happening, check
the disk, and that only one NewsCache installation uses the spool. See
[doc/newscache-corrupt-db-files.txt](https://github.com/go-while/NewsCache/blob/main/doc/newscache-corrupt-db-files.txt).

### The spool's disk is full

NewsCache keeps answering: articles and overview records it can't store
are passed on from the upstream server, and the log says what couldn't be
stored ("cannot store article ...", "cannot grow the file"). Nothing is
left half written; an article file that couldn't be written completely
is removed. Up to 1.3.21 a full spool crashed sessions (SIGBUS) and could
leave articles cut off. Free space with `newscacheclean`, and keep
`SpoolSize` well below the file system's size. The databases take the
disk space of their full size (the history's 16 files about 8 MB).

### The spool grows without limit

Run `newscacheclean` regularly (cron or a systemd timer), and check
`SpoolSize` (in KB). With `History on`, the history in `.history` counts
too; `newscacheclean` removes it when it alone takes more than half of
`SpoolSize`.

## Further notes in doc/

Most of these date from 2004 (Herbert Straub); details may have changed.

| File | Topic |
|---|---|
| [newscache-debugging.txt](https://github.com/go-while/NewsCache/blob/main/doc/newscache-debugging.txt) | Debugging with `newscache -i` and gdb |
| [newscache-coredump.txt](https://github.com/go-while/NewsCache/blob/main/doc/newscache-coredump.txt) | Getting a core dump |
| [newscache-corrupt-db-files.txt](https://github.com/go-while/NewsCache/blob/main/doc/newscache-corrupt-db-files.txt) | Damaged spool databases |
| [newscache-pam.txt](https://github.com/go-while/NewsCache/blob/main/doc/newscache-pam.txt) | PAM |
| [newscache-stunnel-ssl.txt](https://github.com/go-while/NewsCache/blob/main/doc/newscache-stunnel-ssl.txt) | TLS for clients with stunnel |

## Reporting a bug

Open an issue at <https://github.com/go-while/NewsCache/issues> with:

- the version (`newscache -v`) and how it was built (`newscache -o`);
- your system;
- the output of `newscache -p` (passwords are hidden, but check for other
  things you don't want to publish);
- the relevant log lines, and the NNTP commands that show the problem.
