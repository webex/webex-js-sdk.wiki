All notable changes to this project will be documented in this file. 

## [v3.0.0-next.13] - 2024-04-22
### Fixed
- fix(plugin-meetings): add streams from simulcasts to media quality events
- fix(plugin-meetings): handle meetingInfo response without permission token
### Added
- feat(plugin-mercury): remember last error

## [v3.0.0-next.12] - 2024-04-22
### Changed
- test(metrics): revert jest changes for metrics and mercury plugins

## [v3.0.0-next.9] - 2024-04-15
### Changed
- fix(internal-plugin-mercury): use-mocha-for-uts : Changed internal-plugin-mercury to use mocha for unit tests.

## [v3.0.0-next.8] - 2024-04-04
### Added
- fix(legacy-tools): add test for server and fix broken integration test 

## [v3.0.0-next.7] - 2024-04-03
### Changed
- README.md documentation for the repository as well as some plugins.

## [v3.0.0-next.6] - 2024-04-03
### Changed
- fix(plugin-meetings): Removed duplicate code, mediaStatus enum was present in two places

## [v3.0.0-next.5] - 2024-04-02
### Fixed
- fix(metrics): unknown error payload & appVersion in behavioral metrics.

## [v3.0.0-next.4] - 2024-04-02
### Added
- fix(calling): Added BNR metrics to be sent in Calling SDK when it's enabled/disabled

## [v3.0.0-next.3] - 2024-04-02
### Fixed
- fix(plugin-meetings): minor integration test fixes


## [v3.0.0] - 2024-03-27
### Added
- Virtual Background (Custom) & Blur for video
- Improved Background Noise Reduction
- Closed captions and support for interim captions. Ability to set the spoken and caption languages.

### Changed
- Improved kitchen sink for developers to test all of the above features
- Stream-based management for meeting audio, video and screen-sharing instead of Tracks

### Removed
- Track-based management for meetings
- Older kitchen sink page design has been removed


