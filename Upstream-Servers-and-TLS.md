# Upstream Servers and TLS

NewsCache reads articles from one or more upstream news servers, listed in
`NewsServerList`. Clients see one merged list of groups and configure only
NewsCache. The per-server options are listed on [[Configuration]].

## One server

```
NewsServerList {
  Server news.example.net 563 {
    Read *
    PostTo *
    GroupTimeout 300
    Options ssl
  }
}
```

The `Server` line takes the host name (or address) and the port, as a
number or a service name (`nntp`, `nntps`).

## Several servers

Each group is read from the server whose `Read` list matches it **most
specifically**, whatever the order of the entries; postings go to the
server whose `PostTo` list matches. A posting server may give the login the right to post
but not to read: NewsCache asks it with `STAT` whether it has an article
before posting it, and when the server refuses `STAT` (`502`, `480`) the
article is posted without that check.

With `User` and `Password`, the server's posting permission comes from
`CAPABILITIES` after the login (`POST` listed or not), not from its
greeting: a server that greets with `201` (no posting for the host) but
lets the account post has its groups listed as postable (`y`) with
`setpostflag`. A server without `CAPABILITIES` keeps its greeting's word.

```
NewsServerList {
  Server news.blueworldhosting.com 563 {
    Read *
    PostTo *
    GroupTimeout 300
    Options ssl
  }
  # eternal-september.* matches more specifically than *
  Server news.eternal-september.org 563 {
    Read eternal-september.*
    PostTo eternal-september.*
    GroupTimeout 300
    User joe
    Password secret
    Options ssl
  }
  # a local news server, passed through without caching
  Server news.internal.example 119 {
    Read local.*
    PostTo local.*
    Options not-cached
  }
  # groups nobody should get
  NoServer {
    Read alt.binaries.*
    PostTo alt.binaries.*
  }
}
```

- The `Read` list of a server is also sent to it as `LIST ACTIVE`
  patterns (one command per name), so narrow lists save bandwidth. If the
  server refuses a pattern, NewsCache asks for the whole list once. Either
  way each server's active list keeps only the groups that `GROUP` takes
  from that server: the longest matching `Read` name wins, and the first
  server on a tie.
- `Read` and `PostTo` are not full wildmat patterns: a name may end in
  `*` and start with `!`; a `*` anywhere matches the rest of the name
  (`*.answers` matches every group), and `?` and `[...]` are taken
  literally. With `Read *` on one server and `Read comp.*` on another,
  `comp.lang.c` comes from the second.
- A posting to groups of several servers is sent to each of them;
  before sending or queuing any copy, NewsCache adds any missing
  `Message-ID`, `Date` and `Injection-Date` fields, so all copies have
  the same values. Existing fields are preserved. For a single server,
  NewsCache does not add the dates; the injecting server handles them.
- An article asked for by message-ID comes from the server that has it:
  when one answers with another message-ID or a temporary error, NewsCache
  asks the next one. The client gets `430` only when every server says
  the article doesn't exist, and `403` when none supplied it after a
  failure.
- After changing the servers or their `Read` lists, remove the active
  database (`SpoolDirectory/.active64`) or run `updatenews -a`, so the
  group list is fetched again.
- When a group moves to another server (its `Read` list changes), also
  remove that group's cached files: `.db` and `.art*` in its spool
  directory (`de.comp.os` → `SpoolDirectory/de/comp/os/`; leave the
  subdirectories, they belong to other groups), best with NewsCache
  stopped. The spool doesn't record which server a group came from: if
  the new server's article numbers overlap the old server's, NewsCache
  would serve the old server's cached articles under the new numbers
  ([manual, FAQ](https://github.com/go-while/NewsCache/blob/main/doc/NewsCache.texi)).
- The `Xref` header of articles and of overview records keeps only the
  groups of the server the article came from: the other entries hold
  another server's numbers, and newsreaders use `Xref` to mark crossposts
  read.
- Local newsgroups: run a small news server with only the local groups and
  add it as another `Server` (see the manual,
  [section "Local Newsgroups"](https://github.com/go-while/NewsCache/blob/main/doc/NewsCache.texi)).

## Logging in to the upstream server

`User` and `Password` send `AUTHINFO USER` / `AUTHINFO PASS` to the server
when NewsCache connects, and again when the server asks for the login in
the middle of a session (`480`, a login that timed out); then the command
is sent once more. With `Options starttls`, the login always waits for
STARTTLS, even when the server answers `480` to `MODE READER` before it;
`MODE READER` is sent again after the login. The log shows `AUTHINFO`
to the server without its arguments. Up to 1.3.21 the password was logged at level info (in
syslog's news facility, which Debian's rsyslog also writes to
`/var/log/syslog`, or in `newscache.log`): check old logs, and change the
password if others could read them.
With `Options compress`, a `480` on the compressed connection opens a new
connection instead, which logs in before it compresses: RFC 8054 forbids
`AUTHINFO` after `COMPRESS`.
`newscache -p` and `xdebug dump configuration` don't show the password;
they print `# Password set, not shown` instead. Keep the configuration
file readable only for root and the news group:

```sh
chown root:news /etc/newscache.conf
chmod 0640 /etc/newscache.conf
```

## Compression

`Options compress` turns on COMPRESS DEFLATE (RFC 8054). After STARTTLS,
the login and `MODE READER`, NewsCache sends `COMPRESS DEFLATE`; from the
server's `206` on, everything is compressed both ways (raw DEFLATE, each
command flushed), so articles, overview data and the active list come in a
fraction of their size. With TLS, data is compressed first, then encrypted.

- A server that answers anything else (`403`, `500` from one that doesn't
  know COMPRESS) is used without compression; the log has a notice
  `refused COMPRESS DEFLATE: <reply>`.
- Invalid compressed data closes the connection; the log says
  `compressed data: <reason>`. A server that sends compressed data
  without any content for ever (empty blocks) ends the connection after
  `ReadTimeout`, as one that sends nothing; empty blocks before a valid
  reply do no harm.
- It needs a build with zlib (`--with-zlib`, the default when zlib is found;
  `newscache -o` lists `--with-zlib`). Without it, `compress` logs a
  warning and the connection is not compressed.
- With `ssl` or `starttls`, the size of compressed data can tell someone
  watching the connection something about it (RFC 8054 section 7), which
  is why it is off by default. The login is never compressed.

```
Server news.example.com nntp {
    Read *
    PostTo *
    Options compress
}
```

## TLS

NewsCache uses GnuTLS (build with `--with-gnutls`, the default when it is
found). A build without GnuTLS doesn't connect to servers with `ssl` or
`starttls` at all (it logs "built without GnuTLS") rather than falling
back to plain text.

| Option | Connection |
|---|---|
| `Options ssl` | TLS from the start, usually port 563 (`nntps`) |
| `Options starttls` | Plain connection, then `STARTTLS`, usually port 119. If the server refuses STARTTLS or the handshake fails, NewsCache gives up the connection; it never continues in plain text. |

### Certificate verification

With `ssl` or `starttls`, the server's certificate must:

- chain to a trusted CA: the system trust store, or the CA certificates in
  `TLSCAFile` (a PEM file) for servers with a private CA;
- be valid now (not expired);
- match the host name or IP address in the `Server` line.

The host name is also sent as SNI (not when it is an IP address). If the
check fails, the connection fails and the log says why: a line
`TLS handshake with <host> failed: <reason>`, and for certificate errors a
line starting with `TLS:` that gives GnuTLS's explanation (untrusted,
expired, wrong name, ...).

`Options noverify` skips the check: the connection is still encrypted, but
anybody in the middle can pretend to be the server. NewsCache logs a
warning for every such connection. Use it only for a server with a
self-signed certificate, and prefer `TLSCAFile`.

To see a server's certificate and its dates:

```sh
openssl s_client -connect news.example.net:563 -servername news.example.net </dev/null |
    openssl x509 -noout -subject -issuer -dates
```

### Example: private CA

```
  Server news.internal.example 563 {
    Read *
    PostTo *
    TLSCAFile /etc/ssl/internal-ca.pem
    Options ssl
  }
```

## TLS for clients

With GnuTLS, NewsCache can offer implicit TLS to newsreaders on its own
`TLSListenTo` listener; see [[TLS for Clients]]. This is configured
separately from TLS to upstream servers. A TLS proxy is still an option;
NewsCache then sees the proxy's address, so the `AccessList` must allow it.

## Connection behaviour

| Option | Meaning |
|---|---|
| `ConnectTimeout seconds` | Give up connecting after this long, for each address of the server's name (default 30; 0 leaves it to the system, often about two minutes per address). `updatenews` uses it too. |
| `ConnectBackoff seconds` | After a failed connect, don't try this server again for this long. |
| `ReadTimeout seconds` | Give up the connection when the server sends or accepts nothing for this long, on each read and write (default 300; 0 disables this per-I/O timeout). Also over TLS. Some whole replies and TLS handshakes have separate limits below. |
| `Retries n` | Reconnect this often when the server closes the connection or runs into `ReadTimeout` (default 3). |
| `BindFrom address` | Local address for the connection (numeric). |
| `Commands not-over`, `not-listgroup` | Don't use `OVER` (`XOVER` is used instead) or `LISTGROUP` with servers that handle them badly. |

Upstream servers must have an overview database (`OVER` or `XOVER`).
An upstream TLS handshake has a whole-handshake deadline: `ReadTimeout`
if nonzero, otherwise `ConnectTimeout` if nonzero, otherwise 60 seconds.
Partial handshake data does not extend it.

A reply of `400` from the server counts as a closed connection, and the
command is sent again on a new one. When the new connection answers `OVER`
or `LISTGROUP` with `400` too (or no retry is left) and stays open, the
server doesn't know the command, and NewsCache goes on without it for the
rest of the process (after 1.3.23). A `503` ("feature not supported" in
RFC 3977) is an ordinary reply, unless the server has closed the
connection behind it, as old INN versions do with `503 Timeout` on an idle
connection. While NewsCache sets up a connection:

- A close (or a status line that doesn't arrive in time) at `MODE READER`,
  `STARTTLS`, `AUTHINFO`, `COMPRESS` or `LIST OVERVIEW.FMT` makes a new
  connection, up to `Retries` times, as a close at the greeting does. A
  refused login or `STARTTLS` fails at once.
- `MODE READER` answered `400`, or `503` with the connection closed behind
  it, counts as a closed connection. `500`, `501`, `503` on a connection that
  stays open, or an unexpected positive reply turn `MODE READER` off for that server for the rest of the process;
  other refusals (`403`, `502`, `480` without a login) give up that
  connection only. With `Options starttls`, a `483` leaves `MODE READER`
  out on that connection.
- A server that answers `LIST OVERVIEW.FMT` with an error gets the
  standard overview format for that connection; the next connection asks
  again (only `500`, `501` or an unexpected positive reply turn it off).
- These refusals are logged once per process.

### Limits and failures

- A status line (the greeting, the first line of a reply, the reply to a
  posted article) must arrive whole within `ReadTimeout` + 60 seconds,
  however slowly its bytes come (with `ReadTimeout 0` there is no such
  limit); then the connection is closed and the command is tried again
  (`Retries`) or the client gets `403` (a post is queued instead, see
  below).
- A refusal of `OVER` and then `XOVER` (`403`, `480` without a login, a
  rate limit) fails only that request. `OVER` or `XOVER` is turned off for
  the process only on `500`, `501` or `503` (without a close) or a positive
  reply other than `224`, `OVER` also on a repeated `400` (see above).
  After a login (`User`, `Password`), a server whose `CAPABILITIES` doesn't
  list `OVER` gets `XOVER` at once (after 1.3.23). A server that always refuses `OVER` with `403`
  gets one `OVER` per request before `XOVER` (log: `refused OVER`, once);
  `Commands not-over` saves that.
- When the connection breaks after a posted article, before the server's
  reply, NewsCache asks the server with `STAT` before sending it again:
  if the server has it, the post counts as done. If that `STAT` fails
  too, the article is queued and the client gets `240`; `updatenews`
  posts it later, again after a `STAT`. An article without a
  `Message-ID` (`dontgenmsgid`) can't be asked for and is sent again.
- An article from the server may have at most `MaxArticleSize` bytes
  (global option, default 1048576), and other lines (status lines,
  overview records, the active list, `LISTGROUP`) at most 16 KiB. More is
  an error: NewsCache closes the connection to that server; an oversized
  article is not stored.
- Each upstream `LIST ACTIVE` reply is limited to 2000000 lines, 256 MiB
  and five minutes. Each `OVER` or `LISTGROUP` reply is limited to the
  number of lines in its requested range and two minutes. All the `OVER`
  replies for one range of 10000 numbers share one budget, however many
  requests it takes: twice its numbers plus 16 records, 16385 bytes for
  each of its numbers plus 16, and five minutes (log: `upstream overview chunk limit exceeded`
  or `deadline`); the records that came before are kept. These are
  whole-reply limits, independent of `ReadTimeout`. An incomplete reply
  is not marked fresh, and its upstream connection is closed rather than
  reused. An incomplete combined active list is retried after at most 60
  seconds (sooner if its configured timeout is shorter).
- On a fresh cache, when no server gives an active list (each refuses
  `LIST ACTIVE` or can't be reached), clients get `403` for `LIST
  ACTIVE`, `LIST ACTIVE.TIMES` and `NEWGROUPS` instead of an empty list.
  The failure's time is kept in `SpoolDirectory/.active.refresh`, so no
  session asks the servers again within the same retry time; with
  several `Read` patterns, a server counts only once every pattern's
  list has come.
- A reply that doesn't fit the command puts NewsCache's next command out
  of step if its rest is read as the next reply. So NewsCache closes the
  connection (and the next command opens a new one) when a reply leaves
  more data behind than the command expects (a block after a status line
  that announced none, a status line longer than 16 KiB), and when a
  command gets a positive reply (`1xx` to `3xx`) it didn't expect, whose
  block it can't frame. A `4xx` or `5xx` reply is one line and keeps the
  connection. `OVER` still falls back to `XOVER`; an odd reply to
  `LISTGROUP` switches `LISTGROUP` off for that session (the overview
  records are used). The log says `sent more than its reply` or
  `answered <code>, not a reply to the command`.
- A client's `LISTGROUP` is split into adaptive upstream steps; a command
  that has delivered no number to the client for five minutes fails.
  See [[Caching and Large Groups]].
- When the server fails while NewsCache fetches something for a client
  (it can't be reached, it closes the connection in the middle, it runs
  into `ReadTimeout`, an article is too large), the client gets `403`
  (`403 upstream failure` for an article by message-ID, `403 internal
  error` for one by number) and the session goes on. Up to 1.3.22 the
  reply was `503`, or `423` for an article by number. An article or
  overview range that the server cut off is not stored as complete.
- With several servers, a server that can't be reached is skipped for
  `ARTICLE <message-id>`; the article comes from the next one.
- `GROUP` for a group the spool doesn't know yet answers `403` when the
  server can't be reached, not `411`; a group the spool knows is served
  from it while the server is down.
