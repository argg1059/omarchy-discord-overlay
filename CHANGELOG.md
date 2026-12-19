# Changelog

## [2.0.0] — 2026-12-19

### Added
- Remake of thetxeagle/omarchy-discord-overlay for Omarchy.
- Works with any Discord variant: Discord (stable/canary/ptb), Vesktop,
  Vencord, BetterDiscord, and any executable whose name contains `discord`
  or `vesktop`.

### Fixed
- "refusing unverified RPC listener on port 6463": the bridge now checks both
  IPv4 (`/proc/net/tcp`) and IPv6 (`/proc/net/tcp6`) listeners and accepts any
  Discord-family executable (case-insensitive substring match) instead of only
  the hard-coded `discord` and `vesktop` names.

### Security
- Kept the listener verification: current-user owner, regular file owned by the
  user or root, not group/world-writable.

[2.0.0]: https://github.com/thetxeagle/omarchy-discord-overlay
