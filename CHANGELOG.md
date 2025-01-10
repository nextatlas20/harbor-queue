# Changelog

All notable changes to harbor-queue are documented in this file.

## [2.4.0-rc2] - 2025-06-18

### Fixed

- Stop the eviction loop from spinning when a key expires with a zero TTL.
- Correct the backpressure counter after a worker restart.

### Changed

- Cap the default worker pool at 32 threads.

## [2.4.0-rc1] - 2025-05-20

### Added

- Batched acknowledgement mode for high-throughput consumers.

## [2.3.2] - 2025-04-02

### Fixed

- Corrected LRU index cleanup when a key is deleted.

## [2.3.0] - 2025-03-05

### Added

- Pluggable storage backends.

## [2.2.0] - 2025-02-14

### Added

- Priority lanes.

## [2.1.0] - 2025-01-10

### Added

- Initial public interface.
