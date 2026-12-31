# zor design notes

These design notes explain why zor keeps its year baseline report sorted, small and free of runtime dependencies.

Covers year baseline for dates and durations. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- The IANA time zone database changes several times a year, so this case is handled explicitly.
