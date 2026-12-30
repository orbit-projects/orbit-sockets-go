# Security

The listener rejects unrelated paths and checks the `Origin` header before the WebSocket upgrade.
Configure exact browser origins where needed. An Origin check is not authentication; authenticate
connections and authorize every subscription in the application handler. Do not put credentials in
URLs. Keep the service private behind a TLS-terminating ingress, limit connection and message sizes,
and use timeouts on reads and writes.

The default empty allowlist permits clients without an `Origin` header and rejects every request
that includes one. An explicit allowlist permits exact configured origin strings only; wildcard
host patterns, empty values, and duplicate `Origin` headers are rejected. Native clients may omit
Origin, so never use Origin as an identity signal. Authenticate them separately and authorize each
message or subscription.

Errors returned to clients use fixed close reasons. The package never logs payloads or formats raw
transport errors. Application logging should also avoid message bodies, tokens, and provider errors.
