# Changelog

## Unreleased

- Require an explicitly configured exact origin for browser WebSocket handshakes.
- Clarify the process-plugin protocol boundary without implying that Core ships a process host.
- Added a bounded standalone Go WebSocket service using `coder/websocket`.
- Added origin/path checks, connection admission, bounded messages, context-aware I/O, and shutdown.
- Document the Go 1.24.0 minimum version.
