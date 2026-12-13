# Changelog

All notable changes to TweetX are recorded here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and
the project aims to follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
TweetX has no tagged releases yet; it is used from `main`, so every change so
far sits under **Unreleased**.

## [Unreleased]

### Added

- CI workflow running RSpec and RuboCop on every push and pull request.
- Dependabot for Bundler and GitHub Actions.
- `.ruby-version`, `.editorconfig`, `.gitattributes`, CODEOWNERS, a pull request
  template and issue forms.
- RSpec suite covering the scheduler and the CLI, with the X client stubbed so
  no spec can post.
- RuboCop with `rubocop-rspec`.
- Security policy, contributing guide and code of conduct.

### Changed

- `bin/tweetx tweet` exits non-zero when X rejects a post, so a scheduled job
  goes red instead of reporting success. Missing credentials are named before
  any API call, and 401/403 responses print what to check.
- The deploy workflow template switches to the publish branch before bundling,
  fetches full history, runs one publish at a time, and refuses to run on forks.
- The `🕒 Current time` line shows the Kathmandu hour the category was picked
  from, not the runner's local hour.

### Fixed

- The CSV body column is read and written as `tweet`, not `text`. The old name
  silently broke deduplication and both list commands.
- The `Builtwith` category matches the casing used in `data/categories.txt`, so
  the 17:00–20:59 slot posts again.
- A run selects its tweet once instead of three times, so the tweet previewed,
  validated and posted is the same one.
