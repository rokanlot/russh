# Rokan's russh

This branch is [russh](https://github.com/Eugeny/russh) `v0.65.4`
(`4977b1afba8802137ac93f3e2c8bf916c35f437c`) plus two code changes Rokan needs
and a CI trigger. Rokan pins a commit of
this branch through `[patch.crates-io]`; nothing here is published to crates.io.

Every file that differs from upstream starts with a `Modified by the Rokan authors` line. The
licence is unchanged: Apache-2.0, see `LICENSE.txt`.

## What is changed

### 1. A client forgets a channel it closed first

`russh/src/client/encrypted.rs`

When the client sends `CHANNEL_CLOSE` before the server does, the encrypted state drops the channel
at once (or once its pending data is flushed), so the server's answering `CHANNEL_CLOSE` found no
established channel and returned early, leaving the `ChannelRef` in `Session.channels` until the
session ended: about 3.6 KiB per channel, which adds up for port forwards that open one channel per
connection. The answer now removes the `ChannelRef`, unless the id belongs to a channel open that is
still waiting for its confirmation.

The server side has the same leak (`russh/src/server/encrypted.rs`) and is not changed, because
Rokan only uses russh's server in tests.

### 2. The application decides when the server may send more

`russh/src/client/mod.rs`, `russh/src/client/encrypted.rs`, `russh/src/channels/mod.rs`,
`russh/src/session.rs`, and the two call sites in `russh/src/server/`

Upstream returns receive window to the server as soon as a packet is parsed, so a reader that is
slower than the server only ever fills the per-channel message queue, and once that is full the
whole session stops reading: one stalled channel blocks every other channel on the connection.

- `client::Config::manual_window_adjust` (default `false`, which is upstream's behaviour): when set,
  receiving data never sends `CHANNEL_WINDOW_ADJUST`.
- `ChannelReadHalf::window_grant()` returns a `client::WindowGrant` for channels of a client session
  (`None` on a server). `WindowGrant::grant(amount)` is synchronous and lets the server send
  `amount` more bytes; the session never lets the window grow beyond `Config::window_size`, and
  ignores grants for channels that are gone.

With the flag set, the application grants window as it consumes data, so the server can have at
most one window of unread data per channel in flight.

A session whose channels are only read through russh's own `ChannelStream` (`into_stream()`, e.g. a
jump host carrying the next hop) must keep the flag unset: that reader does not grant.

### 3. CI runs on Rokan's branches

`.github/workflows/rust.yml`

The `Rust` workflow also runs on pushes to `rokan/**`, so upstream's own checks (Linux and Windows
builds, formatting, clippy, the test suite) run on GitHub for every change to these branches and
nobody needs upstream's pinned toolchain locally. The other workflows are left disabled in this
fork.

## What is not covered by tests here

- Change 1 has no test in this repository. Rokan's `crates/ssh/tests/leak.rs` measures it with a
  counting allocator (3615 bytes per channel before, 0 after). The path where the close is delayed
  behind pending data shares the same code but is not exercised separately.
- Change 2 has no test in this repository either; Rokan's `crates/ssh` tests cover it (a stalled
  reader holds the server to one window while another channel on the same session keeps working).

## Moving to a new upstream release

```
git fetch upstream --tags
git switch -c rokan/<new version> rokan/<old version>
git rebase --onto v<new version> v<old version>
git push origin rokan/<new version>
```

Before pushing, check whether upstream fixed either problem itself (drop the change if so) and read
the release notes for security fixes. Once the `Rust` workflow is green for the pushed commit, point
both of Rokan's `Cargo.toml` files (the root workspace and `desktop/`) at it. Old branches stay:
Rokan's lock files name their commits.
