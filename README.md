# Home Assistant Companion for Android

[![Build Status](https://github.com/home-assistant/android/actions/workflows/onPush.yml/badge.svg)](https://github.com/home-assistant/android/actions/workflows/onPush.yml)
[![E2E Status](https://github.com/home-assistant/android/actions/workflows/e2e.yml/badge.svg)](https://github.com/home-assistant/android/actions/workflows/e2e.yml)
[![Play Store](https://img.shields.io/badge/Play%20Store-Download-blue?logo=google-play)](https://play.google.com/store/apps/details?id=io.homeassistant.companion.android)
[![Play Store Beta](https://img.shields.io/badge/Play%20Store%20Beta-Download-blue?logo=google-play)](https://play.google.com/apps/testing/io.homeassistant.companion.android)
[![Discord](https://img.shields.io/discord/330944238910963714?label=Discord&logo=discord)](https://discord.gg/c5DvZ4e)
[![Stars](https://img.shields.io/github/stars/home-assistant/android?style=social)](https://github.com/home-assistant/android/stargazers)

Welcome to the **Home Assistant Companion for Android**! This is the official Android app for [Home Assistant](https://www.home-assistant.io/), a powerful open-source home automation platform. Join us in building an app used by millions of users worldwide.

---

## Features

- **Control Your Smart Home**: Seamlessly interact with your Home Assistant instance.
- **Native Android Experience**: Leverage Android-specific features like widgets, notifications, and location tracking.
- **Customizable**: Tailor the app to your needs with themes, dashboards, and more.
- **Open Source**: Contribute to a project that empowers users to take control of their smart homes.

## Get the app

- **[Download from the Play Store](https://play.google.com/store/apps/details?id=io.homeassistant.companion.android)**
  Join the [Play Store Beta](https://play.google.com/apps/testing/io.homeassistant.companion.android) to test new features early.
- **Other Stores**: The app is also available in other app stores.

## Documentation

Looking for help? Check out the [Home Assistant Companion Documentation](https://companion.home-assistant.io/) for detailed guides on using the app.

## Report a bug or request a feature

Found a bug or have an idea for a new feature? Let us know!

- **[Open a Bug Report](https://github.com/home-assistant/android/issues/new?template=bug_report.yml)**
- **[Request a Feature](https://github.com/home-assistant/android/issues/new?template=feature_request.md)**

We appreciate your feedback and contributions to make the app even better!

## Contributing

We are thrilled to welcome contributions from the community! This app exists thanks to the incredible efforts of the Home Assistant community. Whether you're fixing bugs, adding new features, or improving documentation, your contributions make a difference.

Every contribution, big or small, is greatly appreciated. Together, we can make the Home Assistant Companion for Android even better!

### Getting started

1. Read the [Developer Guide](https://contributors.home-assistant.io/companion/android/).
2. Fork the repository and create a branch for your changes.
3. Submit a pull request and join the discussion!

## Join the community

Connect with other contributors and users in our vibrant **[Discord Community](https://discord.gg/c5DvZ4e)**: Join the **[#Android](https://discord.com/channels/330944238910963714/1346948551892009101)** channel to chat with developers and contributors.

## Star the repository

If you find this project useful, consider giving it a star on GitHub!
It helps others discover the project and motivates us to keep improving.

[![Home Assistant - A project from the Open Home Foundation](https://www.openhomefoundation.org/badges/home-assistant.png)](https://www.openhomefoundation.org/)

- Support optional config file path via env var for easier deployment

- Implement basic rate limiting to avoid overwhelming the downstream service

- Handle the duplicate key case by merging the values instead of failing

- Handle the duplicate key case by merging the values instead of failing

- Add proper error handling for invalid config so the app doesn't crash on startup

- Bump the dependency to fix the compatibility issue with Python 3.12

- Adjust log level for noisy messages that were filling the logs

- Clean up debug print statements before the release

- Adjust default timeout value to prevent premature connection drops

- Correct the default so it matches what the documentation says

- Support config reload without restart via SIGHUP or file watch

- Implement proper backoff with jitter for the retry logic

- Improve the default config so it works out of the box for dev

- Simplify the CLI by merging the two similar subcommands into one

- Support environment-specific overrides via separate config files

- Support passing options through the config file as well as CLI

- Handle edge case when the response body is empty but status is 200

- Bump the version and tag the release in the repo

- Clean up debug print statements before the release

- Fix the encoding issue when reading config files with non-ASCII

- Improve test coverage for the helpers module to above 90%

- Fix the off-by-one error in the date range iterator

- Adjust buffer size for the stream reader to reduce memory usage

- Update the API docs with the new query parameters and examples

- Implement proper cleanup of resources when the process receives SIGTERM

- Improve performance by caching the result of the expensive lookup

- Update the license file and add the new third-party notices

- Clean up the deprecated alias and point callers to the new name

- Add proper error handling for invalid config so the app doesn't crash on startup

- Correct the timestamp format to use ISO 8601 for consistency

- Remove hardcoded credentials and move to env-based configuration

- Adjust log level for noisy messages that were filling the logs

- Fix the memory leak in the long-running worker process

- Simplify error messages so they are actionable for the end user

- Fix the test that was flaky due to reliance on system time

- Clean up duplicate logic between the sync and async code paths

- Update the license file and add the new third-party notices

- Implement a simple metrics endpoint for Prometheus scraping

- Remove the experimental feature that didn't make it into the release

- Remove the experimental feature that didn't make it into the release

- Support config reload without restart via SIGHUP or file watch

- Correct the logic that determined whether to use cache or not

- Correct the formula used for calculating the backoff delay

- Support loading config from multiple files with later overriding earlier

- Simplify the validation flow by reusing the same schema

- Implement retry logic for the API client when the remote returns 5xx

- Update dependencies and resolve compatibility warning from pytest

- Simplify the main loop by extracting request handling into a dedicated function

- Update the API docs with the new query parameters and examples

- Correct the formula used for calculating the backoff delay

- Add proper error handling for invalid config so the app doesn't crash on startup

- Handle the case when the config file exists but is not readable

- Simplify the CLI by merging the two similar subcommands into one

- Correct the comparison that was using the wrong operator

- Bump the tool version and update the pre-commit hook config

- Adjust the queue size to prevent drops under burst traffic

- Update the example config with all available options and comments

- Handle the duplicate key case by merging the values instead of failing

- Implement a simple health check endpoint for the load balancer

- Clean up the commented-out code that was left from debugging

- Support loading config from multiple files with later overriding earlier

- Clean up unused imports and fix formatting to match the project style guide

- Remove the experimental feature that didn't make it into the release

- Support config reload without restart via SIGHUP or file watch

- Clean up the commented-out code that was left from debugging

- Refactor config loading into a separate module for better testability

- Support optional config file path via env var for easier deployment

- Handle the duplicate key case by merging the values instead of failing

- Simplify the dependency injection so it's easier to mock in tests

- Implement proper cleanup of resources when the process receives SIGTERM

- Simplify the config validation by using a declarative schema

- Improve the setup script to check for required tools before running

- Handle edge case when the response body is empty but status is 200

- Update the API docs with the new query parameters and examples

- Improve performance by caching the result of the expensive lookup

- Implement a small in-memory cache for the config to avoid re-reading

- Update the license file and add the new third-party notices

- Remove deprecated CLI flag and update docs to use the new option

- Adjust buffer size for the stream reader to reduce memory usage

- Bump the Docker base image to get the latest security patches

- Fix incorrect type hint that was causing mypy to fail in CI

- Adjust the threshold so we only log when it's actually an issue

- Clean up debug print statements before the release

- Improve logging so we can trace requests through the pipeline in production

- Correct the default path used when no config file is specified

- Implement a simple metrics endpoint for Prometheus scraping

- Adjust buffer size for the stream reader to reduce memory usage

- Clean up the formatting and run the linter on the changed files

- Handle the case when the external service returns an empty list

- Update documentation to reflect the new API and usage examples

- Improve error message when the required env var is not set

- Adjust the queue size to prevent drops under burst traffic

- Simplify the validation flow by reusing the same schema

- Clean up the deprecated alias and point callers to the new name

- Handle timeout gracefully and return a clear error to the caller

- Refactor config loading into a separate module for better testability

- Refactor error handling to use a custom exception hierarchy

- Fix the memory leak in the long-running worker process

- Improve the default config so it works out of the box for dev

- Adjust the default concurrency limit based on load test results

- Implement proper backoff with jitter for the retry logic

- Implement fallback to default value when config key is missing

- Improve the CLI help text so it's clear how to use each option

- Remove the unused parameter that was left from an old refactor

- Correct the docstring to match the actual behavior of the function

- Update documentation to reflect the new API and usage examples

- Add a note in the README about the breaking change in 2.0

- Fix the ordering of middleware so auth runs before the handler

- Support optional config file path via env var for easier deployment

- Improve the error recovery when the database connection is lost

- Refactor the client to use async context manager for the session

- Correct the default value for the feature flag in production

- Refactor error handling to use a custom exception hierarchy

- Update README with installation steps and environment variable documentation

- Improve the setup script to check for required tools before running

- Refactor the helper to accept an optional callback for progress

- Update the API docs with the new query parameters and examples

- Simplify the CLI by merging the two similar subcommands into one

- Refactor the parser to use a proper state machine instead of regex

- Refactor the parser to use a proper state machine instead of regex

- Fix bug where the parser would hang on malformed input

- Handle the partial write case and retry the remaining bytes

- Correct the default path used when no config file is specified

- Correct the logic that determined whether to use cache or not

- Refactor the client to use async context manager for the session

- Add proper error handling for invalid config so the app doesn't crash on startup

- Add a comment explaining why we disable the linter on this line

- Update the example config with all available options and comments

- Simplify the build script by using the same steps for dev and prod

- Add proper error handling for invalid config so the app doesn't crash on startup

- Refactor the parser to use a proper state machine instead of regex

- Simplify the auth flow by using a single token source

- Adjust log level for noisy messages that were filling the logs

- Bump the library version and pin the dependency in requirements

- Implement request ID propagation for better tracing across services

- Fix the memory leak in the long-running worker process

- Implement proper backoff with jitter for the retry logic

- Support both relative and absolute paths for the config file

- Adjust timeout and retry settings based on production observations

- Add integration tests for the new export endpoint

- Handle the duplicate key case by merging the values instead of failing

- Fix bug where the parser would hang on malformed input

- Add validation for the config schema before applying settings

- Fix race condition in the cache that could return stale data under load

- Support optional config file path via env var for easier deployment

- Adjust the queue size to prevent drops under burst traffic

- Add validation for the config schema before applying settings

- Fix the off-by-one error in the date range iterator

- Update dependencies and resolve compatibility warning from pytest

- Improve error message when the required env var is not set

- Correct the timestamp format to use ISO 8601 for consistency

- Simplify the build script by using the same steps for dev and prod

- Fix bug where the parser would hang on malformed input

- Implement retry logic for the API client when the remote returns 5xx

- Remove the temporary debug endpoint before the release

- Refactor the helper to accept an optional callback for progress

- Add proper error handling for invalid config so the app doesn't crash on startup

- Fix race condition in the cache that could return stale data under load

- Implement basic rate limiting to avoid overwhelming the downstream service

- Correct the default path used when no config file is specified

- Correct the default path used when no config file is specified

- Fix race condition in the cache that could return stale data under load

- Update README with installation steps and environment variable documentation

- Correct the comparison that was using the wrong operator

- Refactor utils to use a single source of truth for default values

- Simplify the validation flow by reusing the same schema

- Bump the tool version and update the pre-commit hook config

- Remove the deprecated wrapper and use the library API directly

- Fix issue where empty input was not validated before passing to the parser

- Remove redundant check that was already covered by the validator

- Implement proper backoff with jitter for the retry logic

- Adjust the default concurrency limit based on load test results

- Support config reload without restart via SIGHUP or file watch

- Remove obsolete workaround now that the upstream bug is fixed

- Adjust log level for noisy messages that were filling the logs

- Fix incorrect type hint that was causing mypy to fail in CI

- Simplify the config validation by using a declarative schema

- Correct the default path used when no config file is specified

- Refactor the main entry point to make it easier to test

- Handle timeout gracefully and return a clear error to the caller

- Adjust log level for noisy messages that were filling the logs

- Implement basic rate limiting to avoid overwhelming the downstream service

- Clean up the TODO comments that were already addressed

- Adjust buffer size for the stream reader to reduce memory usage

- Refactor the parser to use a proper state machine instead of regex

- Correct the default value for the feature flag in production

- Handle connection reset by the peer without crashing the worker

- Update the deployment docs with the new environment variables

- Adjust the queue size to prevent drops under burst traffic

- Remove deprecated CLI flag and update docs to use the new option

- Adjust the default concurrency limit based on load test results

- Update the example config with all available options and comments

- Correct the default so it matches what the documentation says

- Fix the test that was flaky due to reliance on system time

- Update dependencies and resolve compatibility warning from pytest

- Bump the tool version and update the pre-commit hook config

- Fix the memory leak in the long-running worker process

- Add a note in the README about the breaking change in 2.0

- Remove the deprecated wrapper and use the library API directly

- Support custom headers in the client for API key or auth tokens

- Support custom headers in the client for API key or auth tokens

- Remove redundant check that was already covered by the validator

- Bump the library version and pin the dependency in requirements

- Update the contributing guide with the new review process

- Refactor config loading into a separate module for better testability

- Remove the deprecated wrapper and use the library API directly

- Bump dependency to get the security fix for the reported CVE

- Add integration test that covers the full flow from request to response

- Adjust default timeout value to prevent premature connection drops

- Correct the formula used for calculating the backoff delay

- Support passing options through the config file as well as CLI

- Support both YAML and JSON config formats for flexibility

- Update README with installation steps and environment variable documentation

- Adjust the threshold so we only log when it's actually an issue

- Handle the duplicate key case by merging the values instead of failing

- Improve the startup time by lazy-loading the heavy modules

- Simplify the CLI by merging the two similar subcommands into one

- Remove hardcoded credentials and move to env-based configuration

- Clean up duplicate logic between the sync and async code paths

- Remove hardcoded credentials and move to env-based configuration

- Update the deployment docs with the new environment variables

- Fix the off-by-one error in the date range iterator

- Add a small delay between retries to avoid thundering herd

- Support config reload without restart via SIGHUP or file watch

- Adjust the default concurrency limit based on load test results

- Clean up leftover code from the previous implementation

- Adjust the batch size to reduce memory usage on large inputs

- Add a small delay between retries to avoid thundering herd

- Add integration tests for the new export endpoint

- Remove the deprecated wrapper and use the library API directly

- Implement a small in-memory cache for the config to avoid re-reading

- Update dependencies and resolve compatibility warning from pytest

- Adjust the default concurrency limit based on load test results

- Refactor utils to use a single source of truth for default values

- Update the example config with all available options and comments

- Improve the startup time by lazy-loading the heavy modules

- Improve the setup script to check for required tools before running

- Implement retry logic for the API client when the remote returns 5xx

- Update the changelog with the fixes included in this release

- Improve the CLI help text so it's clear how to use each option

- Adjust the batch size to reduce memory usage on large inputs

- Adjust the default concurrency limit based on load test results

- Adjust timeout and retry settings based on production observations

- Handle the duplicate key case by merging the values instead of failing

- Handle the duplicate key case by merging the values instead of failing

- Correct the docstring to match the actual behavior of the function

- Bump dependency to get the security fix for the reported CVE

- Update the changelog with the fixes included in this release

- Adjust the pool size to match the actual concurrency we need

- Add proper error handling for invalid config so the app doesn't crash on startup

- Update the contributing guide with the new review process

- Improve error message when the required env var is not set

- Improve the CLI help text so it's clear how to use each option

- Adjust the threshold so we only log when it's actually an issue

- Bump minimum Python version to 3.10 and update type hints accordingly

- Support config reload without restart via SIGHUP or file watch

- Refactor config loading into a separate module for better testability

- Handle missing optional field in the response without raising

- Simplify the build script by using the same steps for dev and prod

- Bump version to 1.2.0 and add changelog entry for the new features

- Fix the ordering of middleware so auth runs before the handler

- Simplify the build script by using the same steps for dev and prod

- Clean up the test fixtures and move shared data to a single file

- Remove the deprecated wrapper and use the library API directly

- Update the changelog with the fixes included in this release

- Support passing secrets via a separate file for security

- Bump the Docker base image to get the latest security patches

- Adjust the default concurrency limit based on load test results

- Refactor config loading into a separate module for better testability

- Simplify the auth flow by using a single token source

- Fix the memory leak in the long-running worker process

- Implement proper cleanup of resources when the process receives SIGTERM

- Add validation for the config schema before applying settings

- Correct the comparison that was using the wrong operator

- Remove obsolete workaround now that the upstream bug is fixed

- Implement fallback to default value when config key is missing

- Update documentation to reflect the new API and usage examples

- Improve performance by caching the result of the expensive lookup

- Simplify the build script by using the same steps for dev and prod

- Remove the temporary debug endpoint before the release

- Correct the timestamp format to use ISO 8601 for consistency

- Clean up the formatting and run the linter on the changed files

- Adjust the batch size to reduce memory usage on large inputs

- Clean up the formatting and run the linter on the changed files

- Improve the setup script to check for required tools before running

- Bump the dependency to fix the compatibility issue with Python 3.12

- Adjust the pool size to match the actual concurrency we need

- Simplify the dependency injection so it's easier to mock in tests

- Improve the CLI help text so it's clear how to use each option

- Add validation for the config schema before applying settings

- Fix incorrect type hint that was causing mypy to fail in CI

- Support environment-specific overrides via separate config files

- Bump version to 1.2.0 and add changelog entry for the new features

- Refactor exports so the public API is clearer and easier to use

- Clean up the commented-out code that was left from debugging

- Clean up the formatting and run the linter on the changed files

- Remove redundant check that was already covered by the validator

- Implement retry logic for the API client when the remote returns 5xx

- Correct typo in the error message shown when validation fails

- Refactor config loading into a separate module for better testability

- Improve test coverage for the helpers module to above 90%

- Remove the feature flag now that the feature is fully rolled out

- Fix issue where empty input was not validated before passing to the parser

- Improve the CLI help text so it's clear how to use each option

- Improve performance by caching the result of the expensive lookup

- Adjust default timeout value to prevent premature connection drops

- Simplify the validation flow by reusing the same schema

- Fix the encoding issue when reading config files with non-ASCII

- Remove obsolete workaround now that the upstream bug is fixed

- Update the contributing guide with the new review process

- Handle the partial write case and retry the remaining bytes

- Improve the setup script to check for required tools before running

- Correct typo in the error message shown when validation fails

- Bump dependency to get the security fix for the reported CVE

- Add integration tests for the new export endpoint

- Update documentation to reflect the new API and usage examples

- Remove the experimental feature that didn't make it into the release

- Correct the comparison that was using the wrong operator

- Bump the Docker base image to get the latest security patches

- Bump minimum Python version to 3.10 and update type hints accordingly

- Improve the setup script to check for required tools before running

- Update documentation to reflect the new API and usage examples

- Fix bug where the parser would hang on malformed input

- Support config reload without restart via SIGHUP or file watch

- Support passing secrets via a separate file for security

- Update documentation to reflect the new API and usage examples

- Fix incorrect type hint that was causing mypy to fail in CI

- Support optional config file path via env var for easier deployment

- Correct the default path used when no config file is specified

- Support loading config from multiple files with later overriding earlier

- Bump the tool version and update the pre-commit hook config

- Remove the feature flag now that the feature is fully rolled out

- Add a note in the README about the breaking change in 2.0

- Support environment-specific overrides via separate config files

- Clean up unused imports and fix formatting to match the project style guide

- Correct the default path used when no config file is specified

- Implement retry logic for the API client when the remote returns 5xx

- Correct the default path used when no config file is specified

- Add integration test that covers the full flow from request to response

- Update the contributing guide with the new review process

- Refactor the main entry point to make it easier to test

- Add proper error handling for invalid config so the app doesn't crash on startup

- Correct the default path used when no config file is specified

- Correct the docstring to match the actual behavior of the function

- Support passing secrets via a separate file for security

- Clean up unused imports and fix formatting to match the project style guide

- Refactor config loading into a separate module for better testability

- Adjust buffer size for the stream reader to reduce memory usage

- Simplify error messages so they are actionable for the end user

- Add a small delay between retries to avoid thundering herd

- Adjust the default concurrency limit based on load test results

- Improve the error recovery when the database connection is lost

- Adjust the default concurrency limit based on load test results

- Add integration test that covers the full flow from request to response

- Fix the test that was flaky due to reliance on system time

- Implement retry logic for the API client when the remote returns 5xx

- Simplify the CLI by merging the two similar subcommands into one

- Remove the feature flag now that the feature is fully rolled out

- Fix race condition in the cache that could return stale data under load

- Implement a simple health check endpoint for the load balancer

- Implement request ID propagation for better tracing across services

- Add a unit test for the edge case when the list is empty

- Correct the timestamp format to use ISO 8601 for consistency

- Improve the error recovery when the database connection is lost

- Refactor the data layer to separate read and write paths

- Update dependencies and resolve compatibility warning from pytest

- Fix the ordering of middleware so auth runs before the handler

- Bump the dependency to fix the compatibility issue with Python 3.12

- Remove the feature flag now that the feature is fully rolled out

- Adjust buffer size for the stream reader to reduce memory usage

- Bump dependency to get the security fix for the reported CVE

- Bump minimum Python version to 3.10 and update type hints accordingly

- Adjust the threshold so we only log when it's actually an issue

- Bump the library version and pin the dependency in requirements

- Simplify the main loop by extracting request handling into a dedicated function

- Simplify the validation flow by reusing the same schema

- Refactor the parser to use a proper state machine instead of regex

- Handle the partial write case and retry the remaining bytes

- Fix the encoding issue when reading config files with non-ASCII

- Refactor error handling to use a custom exception hierarchy

- Implement request ID propagation for better tracing across services

- Improve test coverage for the helpers module to above 90%

- Remove the deprecated wrapper and use the library API directly

- Refactor the data layer to separate read and write paths

- Refactor exports so the public API is clearer and easier to use

- Adjust timeout and retry settings based on production observations

- Add a unit test for the edge case when the list is empty

- Update the deployment docs with the new environment variables

- Add integration test that covers the full flow from request to response
