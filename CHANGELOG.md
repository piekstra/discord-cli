# Changelog

All notable changes to `discord` are documented here. Newest first. The project follows
[SemVer](https://semver.org/); until 1.0, minors carry the breaking-change signal.

## 0.2.1 — 2026-12-30

- Built on cli-common v0.60.0, up from v0.28.0: `self-update` re-signs with the Apple Development
  identity when the keychain has one, so an update no longer brings back a keychain dialog.
- **A command that nobody watches no longer waits for ever for the keychain.** Without a terminal it
  ends after 60 seconds with exit 3 (`key_not_read`). Do not run it again at once, since each run
  raises another dialog: answer the dialog first. `DISCORD_KEYCHAIN_WAIT` sets another wait in
  seconds, `0` for none.
- `discord mcp`: a keychain that did not give the bot token is still reported as a keychain failure
  with no item named. When the dialog went unanswered, or the server cannot reach the keychain
  after its login session ended, the tool says nothing stored is lost and asks for no new sign-in.

## 0.2.0 — 2026-11-03

- `discord mcp`: three read-only tools for Claude: `discord_servers`, `discord_channels` and
  `discord_messages`. No tool can send, edit, delete or moderate anything. They run over stdio
  for Claude Code and Claude Desktop, and with `--http` on 127.0.0.1 behind a bearer token for
  Claude on the web and mobile through your own Cloudflare Worker and tunnel.
- `auth logout --forget` also removes the connector token of `mcp --http`.
- Releases attach `discord-<version>.mcpb`, a Claude Desktop extension, and a Windows x86_64
  tarball, and publish only once every asset is there.
- `self-update` says to restart a running `discord mcp --http` and to install the new `.mcpb`.
- The config follows `USERPROFILE` on Windows.
- cli-common v0.28.0, up from v0.24.0.
