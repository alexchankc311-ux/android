# Changelog


## 2017-05-23
- Handle timeout gracefully and return a clear error to the caller

## 2017-05-23
- Fix the ordering of middleware so auth runs before the handler

## 2017-05-27
- Add proper error handling for invalid config so the app doesn't crash on startup

## 2017-05-31
- Bump the library version and pin the dependency in requirements

## 2017-06-06
- Correct the default path used when no config file is specified

## 2017-06-16
- Clean up the deprecated alias and point callers to the new name

## 2017-06-16
- Add proper error handling for invalid config so the app doesn't crash on startup

## 2017-06-18
- Fix incorrect type hint that was causing mypy to fail in CI

## 2017-06-18
- Clean up the test fixtures and move shared data to a single file

## 2017-06-20
- Clean up duplicate logic between the sync and async code paths

## 2017-06-30
- Support custom headers in the client for API key or auth tokens

## 2017-07-08
- Support optional config file path via env var for easier deployment

## 2017-07-14
- Remove obsolete workaround now that the upstream bug is fixed

## 2017-07-24
- Clean up debug print statements before the release

## 2017-07-24
- Update README with installation steps and environment variable documentation

## 2017-07-24
- Clean up leftover code from the previous implementation

## 2017-08-01
- Implement proper backoff with jitter for the retry logic

## 2017-08-01
- Implement fallback to default value when config key is missing

## 2017-08-13
- Bump the CI image to use the latest stable runner version

## 2017-08-17
- Simplify the main loop by extracting request handling into a dedicated function

## 2017-08-25
- Handle edge case when the response body is empty but status is 200

## 2017-09-08
- Bump dependency to get the security fix for the reported CVE

## 2017-09-10
- Support both YAML and JSON config formats for flexibility

## 2017-09-10
- Remove the temporary debug endpoint before the release

## 2017-09-14
- Simplify the main loop by extracting request handling into a dedicated function

## 2017-09-20
- Clean up debug print statements before the release

## 2017-09-20
- Implement retry logic for the API client when the remote returns 5xx

## 2017-09-28
- Simplify the dependency injection so it's easier to mock in tests

## 2017-09-28
- Update documentation to reflect the new API and usage examples

## 2017-10-20
- Remove deprecated CLI flag and update docs to use the new option

## 2017-10-24
- Improve test coverage for the helpers module to above 90%

## 2017-10-26
- Correct the default path used when no config file is specified

## 2017-10-26
- Improve logging so we can trace requests through the pipeline in production

## 2017-10-30
- Correct the timestamp format to use ISO 8601 for consistency

## 2017-11-03
- Refactor the data layer to separate read and write paths

## 2017-11-03
- Clean up the formatting and run the linter on the changed files

## 2017-11-07
- Implement proper backoff with jitter for the retry logic

## 2017-11-09
- Simplify the auth flow by using a single token source

## 2017-11-13
- Bump the version and tag the release in the repo

## 2017-11-13
- Bump minimum Python version to 3.10 and update type hints accordingly

## 2017-11-15
- Clean up the commented-out code that was left from debugging

## 2017-11-21
- Refactor exports so the public API is clearer and easier to use

## 2017-11-21
- Clean up the formatting and run the linter on the changed files

## 2017-11-23
- Fix the off-by-one error in the date range iterator

## 2017-11-23
- Bump the tool version and update the pre-commit hook config

## 2017-11-29
- Clean up unused imports and fix formatting to match the project style guide

## 2017-12-03
- Clean up the TODO comments that were already addressed

## 2017-12-07
- Fix the encoding issue when reading config files with non-ASCII

## 2017-12-07
- Fix incorrect type hint that was causing mypy to fail in CI

## 2017-12-09
- Support custom headers in the client for API key or auth tokens

## 2017-12-11
- Support config reload without restart via SIGHUP or file watch

## 2017-12-11
- Support loading config from multiple files with later overriding earlier

## 2017-12-13
- Implement request ID propagation for better tracing across services

## 2017-12-13
- Clean up unused imports and fix formatting to match the project style guide

## 2017-12-27
- Clean up unused imports and fix formatting to match the project style guide

## 2018-01-02
- Bump dependency to get the security fix for the reported CVE

## 2018-01-02
- Update dependencies and resolve compatibility warning from pytest

## 2018-01-08
- Adjust buffer size for the stream reader to reduce memory usage

## 2018-01-10
- Support environment-specific overrides via separate config files

## 2018-01-18
- Implement a simple metrics endpoint for Prometheus scraping

## 2018-01-20
- Handle the redirect response and follow it to get the final resource

## 2018-01-20
- Bump the library version and pin the dependency in requirements

## 2018-01-22
- Correct the default value for the feature flag in production

## 2018-01-24
- Add a comment explaining why we disable the linter on this line

## 2018-01-26
- Support both relative and absolute paths for the config file

## 2018-01-26
- Handle edge case when the response body is empty but status is 200

## 2018-02-01
- Bump dependency to get the security fix for the reported CVE

## 2018-02-05
- Refactor exports so the public API is clearer and easier to use

## 2018-02-09
- Fix the memory leak in the long-running worker process

## 2018-02-09
- Remove the experimental feature that didn't make it into the release

## 2018-02-13
- Improve test coverage for the helpers module to above 90%

## 2018-02-15
- Improve the startup time by lazy-loading the heavy modules

## 2018-02-19
- Add a comment explaining why we disable the linter on this line

## 2018-02-21
- Adjust the batch size to reduce memory usage on large inputs

## 2018-02-27
- Fix bug where the parser would hang on malformed input

## 2018-03-07
- Clean up duplicate logic between the sync and async code paths

## 2018-03-09
- Clean up debug print statements before the release

## 2018-03-19
- Adjust default timeout value to prevent premature connection drops

## 2018-03-19
- Implement retry logic for the API client when the remote returns 5xx

## 2018-03-21
- Handle missing optional field in the response without raising

## 2018-03-23
- Implement a simple metrics endpoint for Prometheus scraping

## 2017-05-19
- Remove the temporary debug endpoint before the release

## 2017-05-21
- Correct the default so it matches what the documentation says

## 2017-05-21
- Bump version to 1.2.0 and add changelog entry for the new features

## 2017-05-25
- Improve logging so we can trace requests through the pipeline in production

## 2017-05-29
- Clean up debug print statements before the release

## 2017-06-04
- Improve error message when the required env var is not set

## 2017-06-06
- Fix the off-by-one error in the date range iterator

## 2017-06-06
- Add a smoke test that runs in CI to catch obvious regressions

## 2017-06-08
- Handle the case when the external service returns an empty list

## 2017-06-08
- Update the license file and add the new third-party notices

## 2017-06-12
- Bump version to 1.2.0 and add changelog entry for the new features

## 2017-06-12
- Adjust the default concurrency limit based on load test results

## 2017-06-14
- Fix the memory leak in the long-running worker process

## 2017-06-16
- Improve the default config so it works out of the box for dev

## 2017-06-20
- Fix the off-by-one error in the date range iterator

## 2017-06-20
- Bump the version and tag the release in the repo

## 2017-06-20
- Refactor the main entry point to make it easier to test

## 2017-06-20
- Remove the temporary debug endpoint before the release

## 2017-06-22
- Support passing secrets via a separate file for security

## 2017-06-22
- Clean up duplicate logic between the sync and async code paths

## 2017-06-24
- Bump the dependency to fix the compatibility issue with Python 3.12

## 2017-06-24
- Add a note in the README about the breaking change in 2.0

## 2017-06-26
- Fix the encoding issue when reading config files with non-ASCII

## 2017-06-30
- Support optional config file path via env var for easier deployment

## 2017-06-30
- Add a smoke test that runs in CI to catch obvious regressions

## 2017-07-04
- Refactor exports so the public API is clearer and easier to use

## 2017-07-04
- Remove the unused parameter that was left from an old refactor

## 2017-07-10
- Support passing secrets via a separate file for security

## 2017-07-10
- Update the example config with all available options and comments

## 2017-07-10
- Improve test coverage for the helpers module to above 90%

## 2017-07-12
- Adjust buffer size for the stream reader to reduce memory usage

## 2017-07-12
- Implement proper cleanup of resources when the process receives SIGTERM

## 2017-07-24
- Handle connection reset by the peer without crashing the worker

## 2017-07-28
- Add a comment explaining why we disable the linter on this line

## 2017-07-28
- Simplify the build script by using the same steps for dev and prod

## 2017-07-30
- Remove the unused parameter that was left from an old refactor

## 2017-07-30
- Clean up debug print statements before the release

## 2017-08-01
- Bump the CI image to use the latest stable runner version

## 2017-08-01
- Fix the encoding issue when reading config files with non-ASCII

## 2017-08-05
- Fix incorrect type hint that was causing mypy to fail in CI

## 2017-08-07
- Improve test coverage for the helpers module to above 90%

## 2017-08-07
- Support passing secrets via a separate file for security

## 2017-08-13
- Refactor the data layer to separate read and write paths

## 2017-08-15
- Implement request ID propagation for better tracing across services

## 2017-08-21
- Add a small delay between retries to avoid thundering herd

## 2017-08-21
- Correct the default path used when no config file is specified

## 2017-08-25
- Adjust the pool size to match the actual concurrency we need

## 2017-09-14
- Remove redundant check that was already covered by the validator

## 2017-09-16
- Support environment-specific overrides via separate config files

## 2017-09-20
- Implement proper cleanup of resources when the process receives SIGTERM

## 2017-09-26
- Refactor the data layer to separate read and write paths

## 2017-09-26
- Add a small delay between retries to avoid thundering herd

## 2017-10-04
- Improve the CLI help text so it's clear how to use each option

## 2017-10-10
- Handle the redirect response and follow it to get the final resource

## 2017-10-12
- Update the changelog with the fixes included in this release

## 2017-10-12
- Refactor the data layer to separate read and write paths

## 2017-10-12
- Update the changelog with the fixes included in this release

## 2017-10-18
- Remove redundant check that was already covered by the validator

## 2017-10-18
- Improve performance by caching the result of the expensive lookup

## 2017-10-20
- Clean up the commented-out code that was left from debugging

## 2017-10-20
- Correct the docstring to match the actual behavior of the function

## 2017-10-24
- Improve error message when the required env var is not set

## 2017-10-26
- Simplify the config validation by using a declarative schema

## 2017-10-26
- Add a comment explaining why we disable the linter on this line

## 2017-10-28
- Bump the CI image to use the latest stable runner version

## 2017-10-30
- Add validation for the config schema before applying settings

## 2017-10-30
- Add a note in the README about the breaking change in 2.0

## 2017-11-01
- Fix the ordering of middleware so auth runs before the handler

## 2017-11-09
- Fix issue where empty input was not validated before passing to the parser

## 2017-11-11
- Adjust the default concurrency limit based on load test results

## 2017-11-11
- Add a smoke test that runs in CI to catch obvious regressions

## 2017-11-11
- Refactor the parser to use a proper state machine instead of regex

## 2017-11-13
- Improve the default config so it works out of the box for dev

## 2017-11-19
- Support passing secrets via a separate file for security

## 2017-11-21
- Correct the docstring to match the actual behavior of the function

## 2017-11-27
- Simplify the CLI by merging the two similar subcommands into one

## 2017-12-01
- Refactor utils to use a single source of truth for default values

## 2017-12-07
- Fix bug where the parser would hang on malformed input

## 2017-12-11
- Simplify the config merge logic so overrides are predictable

## 2017-12-13
- Bump minimum Python version to 3.10 and update type hints accordingly

## 2017-12-19
- Remove redundant check that was already covered by the validator

## 2017-12-19
- Bump the version and tag the release in the repo

## 2017-12-19
- Handle edge case when the response body is empty but status is 200

## 2017-12-21
- Update README with installation steps and environment variable documentation

## 2017-12-21
- Bump the dependency to fix the compatibility issue with Python 3.12

## 2017-12-23
- Improve error message when the required env var is not set

## 2018-01-02
- Refactor exports so the public API is clearer and easier to use

## 2018-01-04
- Remove the temporary debug endpoint before the release

## 2018-01-04
- Correct the default path used when no config file is specified

## 2018-01-08
- Correct the timestamp format to use ISO 8601 for consistency

## 2018-01-10
- Correct the default so it matches what the documentation says

## 2018-01-10
- Update the license file and add the new third-party notices

## 2018-01-10
- Implement a simple health check endpoint for the load balancer

## 2018-01-12
- Remove the experimental feature that didn't make it into the release

## 2018-01-12
- Remove deprecated CLI flag and update docs to use the new option

## 2018-01-16
- Update README with installation steps and environment variable documentation

## 2018-01-18
- Support both YAML and JSON config formats for flexibility

## 2018-01-18
- Update dependencies and resolve compatibility warning from pytest

## 2018-01-18
- Implement proper backoff with jitter for the retry logic

## 2018-01-26
- Support custom headers in the client for API key or auth tokens

## 2018-01-28
- Improve the setup script to check for required tools before running

## 2018-02-03
- Improve test coverage for the helpers module to above 90%

## 2018-02-13
- Clean up leftover code from the previous implementation

## 2018-02-15
- Refactor the client to use async context manager for the session

## 2018-02-17
- Improve the setup script to check for required tools before running

## 2018-02-21
- Clean up the deprecated alias and point callers to the new name

## 2018-02-23
- Support both relative and absolute paths for the config file

## 2018-02-27
- Bump the tool version and update the pre-commit hook config

## 2018-03-05
- Simplify error messages so they are actionable for the end user

## 2018-03-05
- Remove deprecated CLI flag and update docs to use the new option

## 2018-03-05
- Fix race condition in the cache that could return stale data under load

## 2018-03-09
- Implement fallback to default value when config key is missing

## 2018-03-15
- Remove obsolete workaround now that the upstream bug is fixed

## 2018-03-19
- Adjust the pool size to match the actual concurrency we need

## 2017-05-19
- Simplify the dependency injection so it's easier to mock in tests

## 2017-05-23
- Remove hardcoded credentials and move to env-based configuration

## 2017-05-23
- Update the license file and add the new third-party notices

## 2017-06-06
- Remove obsolete workaround now that the upstream bug is fixed

## 2017-06-14
- Fix issue where empty input was not validated before passing to the parser

## 2017-06-18
- Support environment-specific overrides via separate config files

## 2017-06-20
- Bump the version and tag the release in the repo

## 2017-06-20
- Improve the default config so it works out of the box for dev

## 2017-06-26
- Bump minimum Python version to 3.10 and update type hints accordingly

## 2017-06-30
- Handle edge case when the response body is empty but status is 200

## 2017-06-30
- Bump the dependency to fix the compatibility issue with Python 3.12

## 2017-07-04
- Fix issue where empty input was not validated before passing to the parser

## 2017-07-04
- Correct the logic that determined whether to use cache or not

## 2017-07-06
- Support optional config file path via env var for easier deployment

## 2017-07-10
- Update the API docs with the new query parameters and examples

## 2017-07-16
- Add integration tests for the new export endpoint

## 2017-07-16
- Refactor the main entry point to make it easier to test

## 2017-07-18
- Improve the error recovery when the database connection is lost

## 2017-07-24
- Support optional config file path via env var for easier deployment

## 2017-07-26
- Fix incorrect type hint that was causing mypy to fail in CI

## 2017-08-03
- Handle the duplicate key case by merging the values instead of failing

## 2017-08-03
- Refactor exports so the public API is clearer and easier to use

## 2017-08-07
- Correct the formula used for calculating the backoff delay

## 2017-08-07
- Bump the dependency to fix the compatibility issue with Python 3.12

## 2017-08-15
- Implement retry logic for the API client when the remote returns 5xx

## 2017-08-15
- Support passing secrets via a separate file for security

## 2017-08-21
- Handle connection reset by the peer without crashing the worker

## 2017-08-29
- Support passing options through the config file as well as CLI

## 2017-08-29
- Add validation for the config schema before applying settings

## 2017-08-29
- Correct the docstring to match the actual behavior of the function

## 2017-09-02
- Support both relative and absolute paths for the config file

## 2017-09-04
- Refactor the helper to accept an optional callback for progress

## 2017-09-12
- Implement retry logic for the API client when the remote returns 5xx

## 2017-09-12
- Update the API docs with the new query parameters and examples

## 2017-09-12
- Simplify the CLI by merging the two similar subcommands into one

## 2017-09-20
- Add integration tests for the new export endpoint

## 2017-09-22
- Support config reload without restart via SIGHUP or file watch

## 2017-09-22
- Refactor the parser to use a proper state machine instead of regex

## 2017-09-22
- Simplify the build script by using the same steps for dev and prod

## 2017-09-22
- Correct the formula used for calculating the backoff delay

## 2017-09-22
- Adjust the threshold so we only log when it's actually an issue

## 2017-10-02
- Correct the default so it matches what the documentation says

## 2017-10-04
- Add validation for the config schema before applying settings

## 2017-10-18
- Clean up the commented-out code that was left from debugging

## 2017-10-18
- Bump the version and tag the release in the repo

## 2017-10-26
- Bump the version and tag the release in the repo

## 2017-10-26
- Refactor config loading into a separate module for better testability

## 2017-10-26
- Handle timeout gracefully and return a clear error to the caller

## 2017-11-07
- Implement a small in-memory cache for the config to avoid re-reading

## 2017-11-09
- Bump the version and tag the release in the repo

## 2017-11-27
- Correct the logic that determined whether to use cache or not

## 2017-11-27
- Add a smoke test that runs in CI to catch obvious regressions

## 2017-12-01
- Add a note in the README about the breaking change in 2.0

## 2017-12-05
- Handle the case when the external service returns an empty list

## 2017-12-05
- Clean up the deprecated alias and point callers to the new name

## 2017-12-07
- Remove the experimental feature that didn't make it into the release

## 2017-12-15
- Correct the default so it matches what the documentation says

## 2017-12-21
- Improve the startup time by lazy-loading the heavy modules

## 2017-12-25
- Fix the encoding issue when reading config files with non-ASCII

## 2017-12-27
- Update the license file and add the new third-party notices

## 2017-12-29
- Remove obsolete workaround now that the upstream bug is fixed

## 2017-12-29
- Bump the dependency to fix the compatibility issue with Python 3.12

## 2018-01-08
- Add validation for the config schema before applying settings

## 2018-01-12
- Clean up duplicate logic between the sync and async code paths

## 2018-01-16
- Clean up the test fixtures and move shared data to a single file

## 2018-01-18
- Clean up the test fixtures and move shared data to a single file

## 2018-01-18
- Correct typo in the error message shown when validation fails

## 2018-01-20
- Add a comment explaining why we disable the linter on this line

## 2018-01-26
- Adjust the pool size to match the actual concurrency we need

## 2018-01-30
- Simplify the config validation by using a declarative schema

## 2018-02-05
- Clean up the TODO comments that were already addressed

## 2018-02-05
- Update dependencies and resolve compatibility warning from pytest

## 2018-02-15
- Clean up the commented-out code that was left from debugging

## 2018-02-23
- Implement a simple metrics endpoint for Prometheus scraping

## 2018-02-25
- Implement proper backoff with jitter for the retry logic

## 2018-02-27
- Clean up unused imports and fix formatting to match the project style guide

## 2018-03-07
- Update the API docs with the new query parameters and examples

## 2018-03-07
- Adjust the pool size to match the actual concurrency we need

## 2018-03-13
- Fix the ordering of middleware so auth runs before the handler

## 2018-03-15
- Fix issue where empty input was not validated before passing to the parser

## 2017-05-17
- Bump the dependency to fix the compatibility issue with Python 3.12

## 2017-05-31
- Adjust the batch size to reduce memory usage on large inputs

## 2017-06-06
- Adjust the pool size to match the actual concurrency we need

## 2017-06-12
- Implement proper backoff with jitter for the retry logic

## 2017-06-12
- Simplify the validation flow by reusing the same schema

## 2017-06-14
- Refactor utils to use a single source of truth for default values

## 2017-06-16
- Improve the error recovery when the database connection is lost

## 2017-06-24
- Correct the default value for the feature flag in production

## 2017-07-06
- Add proper error handling for invalid config so the app doesn't crash on startup

## 2017-07-10
- Improve the startup time by lazy-loading the heavy modules

## 2017-07-10
- Update the deployment docs with the new environment variables

## 2017-07-16
- Bump minimum Python version to 3.10 and update type hints accordingly

## 2017-07-20
- Improve the CLI help text so it's clear how to use each option

## 2017-07-24
- Bump dependency to get the security fix for the reported CVE

## 2017-07-24
- Bump the version and tag the release in the repo

## 2017-07-26
- Clean up unused imports and fix formatting to match the project style guide

## 2017-07-28
- Simplify the dependency injection so it's easier to mock in tests

## 2017-08-07
- Support environment-specific overrides via separate config files

## 2017-08-11
- Bump the CI image to use the latest stable runner version

## 2017-08-11
- Simplify the dependency injection so it's easier to mock in tests

## 2017-08-13
- Update the example config with all available options and comments

## 2017-08-15
- Bump the library version and pin the dependency in requirements

## 2017-08-15
- Handle the partial write case and retry the remaining bytes

## 2017-08-17
- Simplify the main loop by extracting request handling into a dedicated function

## 2017-08-23
- Refactor config loading into a separate module for better testability

## 2017-08-23
- Fix incorrect type hint that was causing mypy to fail in CI

## 2017-08-25
- Correct typo in the error message shown when validation fails

## 2017-08-25
- Implement fallback to default value when config key is missing

## 2017-09-04
- Add a small delay between retries to avoid thundering herd

## 2017-09-06
- Update the API docs with the new query parameters and examples

## 2017-09-08
- Clean up debug print statements before the release

## 2017-09-12
- Correct the formula used for calculating the backoff delay

## 2017-09-14
- Correct the default value for the feature flag in production

## 2017-09-18
- Simplify the auth flow by using a single token source

## 2017-09-22
- Bump the version and tag the release in the repo

## 2017-09-26
- Update the deployment docs with the new environment variables

## 2017-09-28
- Implement a simple health check endpoint for the load balancer

## 2017-09-28
- Improve the startup time by lazy-loading the heavy modules

## 2017-10-02
- Fix race condition in the cache that could return stale data under load

## 2017-10-04
- Refactor the parser to use a proper state machine instead of regex

## 2017-10-04
- Adjust log level for noisy messages that were filling the logs

## 2017-10-04
- Clean up the deprecated alias and point callers to the new name

## 2017-10-06
- Fix the off-by-one error in the date range iterator

## 2017-10-10
- Improve the CLI help text so it's clear how to use each option

## 2017-10-12
- Clean up the formatting and run the linter on the changed files

## 2017-10-18
- Refactor config loading into a separate module for better testability

## 2017-10-18
- Bump the version and tag the release in the repo

## 2017-10-18
- Implement retry logic for the API client when the remote returns 5xx

## 2017-10-20
- Remove the temporary debug endpoint before the release

## 2017-10-20
- Simplify the auth flow by using a single token source

## 2017-10-20
- Refactor the helper to accept an optional callback for progress

## 2017-10-28
- Add validation for the config schema before applying settings

## 2017-10-30
- Support config reload without restart via SIGHUP or file watch

## 2017-11-07
- Fix the test that was flaky due to reliance on system time

## 2017-11-09
- Refactor the data layer to separate read and write paths

## 2017-11-09
- Support both relative and absolute paths for the config file

## 2017-11-13
- Improve error message when the required env var is not set

## 2017-11-19
- Support config reload without restart via SIGHUP or file watch

## 2017-11-19
- Add proper error handling for invalid config so the app doesn't crash on startup

## 2017-11-21
- Implement fallback to default value when config key is missing

## 2017-11-21
- Bump the CI image to use the latest stable runner version

## 2017-11-29
- Correct the formula used for calculating the backoff delay

## 2017-12-05
- Support config reload without restart via SIGHUP or file watch

## 2017-12-05
- Implement request ID propagation for better tracing across services

## 2017-12-13
- Remove deprecated CLI flag and update docs to use the new option

## 2017-12-13
- Bump version to 1.2.0 and add changelog entry for the new features

## 2017-12-19
- Remove hardcoded credentials and move to env-based configuration

## 2017-12-19
- Clean up debug print statements before the release

## 2017-12-19
- Support both relative and absolute paths for the config file

## 2017-12-21
- Simplify the main loop by extracting request handling into a dedicated function

## 2017-12-25
- Implement a small in-memory cache for the config to avoid re-reading

## 2017-12-25
- Bump the CI image to use the latest stable runner version

## 2017-12-27
- Adjust buffer size for the stream reader to reduce memory usage

## 2018-01-04
- Correct the default so it matches what the documentation says

## 2018-01-08
- Support config reload without restart via SIGHUP or file watch

## 2018-01-10
- Update README with installation steps and environment variable documentation

## 2018-01-12
- Handle the redirect response and follow it to get the final resource

## 2018-01-14
- Simplify the main loop by extracting request handling into a dedicated function

## 2018-01-14
- Simplify the validation flow by reusing the same schema

## 2018-01-16
- Implement a small in-memory cache for the config to avoid re-reading

## 2018-01-18
- Clean up unused imports and fix formatting to match the project style guide

## 2018-02-05
- Add a smoke test that runs in CI to catch obvious regressions

## 2018-02-05
- Simplify the validation flow by reusing the same schema

## 2018-02-07
- Update README with installation steps and environment variable documentation

## 2018-02-07
- Clean up duplicate logic between the sync and async code paths

## 2018-02-09
- Simplify error messages so they are actionable for the end user

## 2018-02-15
- Adjust log level for noisy messages that were filling the logs

## 2018-02-23
- Fix issue where empty input was not validated before passing to the parser

## 2018-03-05
- Correct the docstring to match the actual behavior of the function

## 2018-03-11
- Bump the Docker base image to get the latest security patches

## 2018-03-13
- Remove the temporary debug endpoint before the release

## 2018-03-13
- Fix the ordering of middleware so auth runs before the handler

## 2018-03-15
- Clean up the TODO comments that were already addressed

## 2018-03-15
- Clean up the commented-out code that was left from debugging

## 2018-03-15
- Fix the test that was flaky due to reliance on system time

## 2018-03-19
- Bump the dependency to fix the compatibility issue with Python 3.12

## 2018-03-21
- Simplify the dependency injection so it's easier to mock in tests
