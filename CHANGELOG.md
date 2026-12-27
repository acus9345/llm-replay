# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project uses [Semantic Versioning](https://semver.org/).

## [0.1.1] - 2026-12-27

### Fixed

- Audio, images and other binary responses reach the caller unchanged, and are recorded as `base64`. They were decoded as text, which corrupted them on the first run and in the recording.
- `fetch(new Request(...))` and async iterable bodies can be recorded. The first failed with "Body is unusable", the second sent an empty body.
- `FormData` uploads replay. Their random boundary gave every request a new key.
- `redact` patterns such as `/internal-\S+/` no longer run past the end of a string, which broke recordings and made requests that differ only after the match share one.
- `redact` strings and keys with quotes, backslashes or newlines are stripped from JSON too.
- When a long prompt changes near its end, the error shows the part that changed.

## [0.1.0] - 2026-10-24

### Added

- `tapeFetch`, `withTape` and `installTape`: record LLM API calls once, replay them in tests.
- Streaming responses recorded chunk by chunk, with optional realistic replay timing.
- Clear failure when a request no longer matches a recording, showing what changed.
- Secrets stripped from saved files.
