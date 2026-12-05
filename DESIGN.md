# qimeg design notes

These design notes explain why qimeg keeps its alpn count report sorted, small and free of runtime dependencies.

Covers alpn count for TLS certificates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- The subject CN is ignored by modern clients when a SAN extension is present, so this case is handled explicitly.
