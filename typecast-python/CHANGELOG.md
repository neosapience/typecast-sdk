# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.5.4]

### Added

- Accept `chatgpt-plugin` as a User-Agent attribution source when paired with `generated_by`.

## [0.5.0]

### Changed

- Require Python 3.11 through 3.14. Python 3.10 is no longer supported because it is end-of-life; 0.4.1 is the last compatible published release for Python 3.10.
- Require urllib3 2.8.0 or later to include published security fixes.
- Upgrade Python and recreate the virtual environment before installing 0.5.0. Existing releases remain available, but an older version pin does not restore security support for an EOL interpreter.

## [0.4.0]

### Changed

- Require Python 3.10 through 3.14. Python 3.8 and 3.9 are no longer supported because they are end-of-life; 0.3.15 is the last compatible published release.
- Remove the Python 3.8/3.9 HTTPX transport compatibility layer. Supported runtimes continue to use requests and aiohttp without public API changes.
- Upgrade Python and recreate the virtual environment before installing 0.4.0. A temporary pin to `typecast-python==0.3.15` does not restore security support for an EOL interpreter.

## [0.3.15] - 2026-09-16

### Added

- Optional `output.remove_silence_ms` (strict integer 0–1000) for speech, streaming, timestamps, and Compose speech segments. The value is the detected silence duration to retain; 0 removes detected silence, while omission or null leaves duration-based processing disabled. Explicit Compose pauses are preserved.

## [0.3.14] - 2026-08-28

### Added

- V3 voice retrieval and custom voice management.

## [0.3.13] - 2026-08-20

### Added

- `api-page` and `api-docs` as supported User-Agent attribution sources.

## [0.3.12] - 2026-08-19

### Added

- Optional `source` and `generated_by` attribution in the SDK User-Agent.

## [0.3.8] - 2026-07-02

### Added

- `AsyncTypecast` and `Typecast` now accept an optional `session` parameter for externally-managed `aiohttp.ClientSession` / `requests.Session`. When provided, the client will not create or close the session (the caller owns its lifecycle); auth headers (`X-API-KEY`, `User-Agent`) are attached per-request via the new `_request_headers()` helper. Enables integration with frameworks (e.g. Pipecat) that inject their own HTTP session.
