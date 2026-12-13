# CLAUDE.md

Project instructions for Claude Code. Follow everything here unless Rajan says otherwise in the session. Keep this file short and current: when a command or convention changes, update it in the same commit. Personal, uncommitted overrides go in `CLAUDE.local.md` (gitignored).

*Standard sections come from `~/.claude/templates/CLAUDE.md`; its rules mirror `~/.claude/rules/dev.md`.*

## Project

- **Name:** TweetX (CLI)
- **What it is:** the **CLI half** of TweetX. A Thor command-line tweet scheduler backed by CSV files: one post per hour, picked by time-slot category. No database, no web server.
- **Repo:** `cdrrazan/TweetX` · **Visibility:** public · MIT
- **Stack:** Ruby 3.2.2 · Thor 1.3 · `x` 0.15 (X API v2, OAuth 1.0a) · TZInfo · CSV · RSpec 3.13 · RuboCop 1.88 + rubocop-rspec
- **Live / demo:** https://tweetx.app.rsynk.com (the web dashboard, from TweetX-web)
- **Author:** Rajan Bhattarai (@cdrrazan) · maintainer contact in `SECURITY.md`

The web dashboard lives in a separate repository, **TweetX-web** (Sinatra). The two share `lib/tweetx/` and `data/` by copy, not by dependency, so a fix here usually needs porting there.

## Commands

```bash
bundle install                       # deps (Ruby 3.2.2, from .ruby-version and the Gemfile)

bundle exec ruby bin/tweetx tweet    # pick + post one tweet for the current time slot
bundle exec ruby bin/tweetx preview  # show what `tweet` would post, no API call
bundle exec ruby bin/tweetx list     # unpublished tweets
bundle exec ruby bin/tweetx archive  # published tweets
bundle exec ruby bin/tweetx add "text" Category

bundle exec rspec                    # the suite
bundle exec rspec spec/tweetx/scheduler_spec.rb:42  # one file, or one example by line
bundle exec rubocop                  # lint
bundle exec rubocop -a               # safe autocorrect
```

Both `rspec` and `rubocop` are clean on `main`, and `.github/workflows/ci.yml` runs them on every push and PR. Keep them that way.

### Testing notes

Two invariants the suite depends on:

- **`spec/spec_helper.rb` assigns placeholder X credentials before any app file loads.** `dotenv` does not override variables that are already set, so this is what stops a real `.env` from reaching the suite. `X::Client.new` is also stubbed globally, so no spec can post a tweet.
- **`CsvFixtures#point_scheduler_at_fixtures` redirects `Scheduler`'s file constants at a temp dir.** Those paths are absolute, derived from `ROOT_DIR`, so a spec that skips it rewrites the real queue in `data/`.

`preview` and `Scheduler#run(dry_run: true)` still exercise selection and formatting without an API call, which is useful against real data.

## Architecture

- **`bin/tweetx`** — executable; requires `lib/tweetx` and calls `Tweetx::CLI.start`.
- **`lib/tweetx/cli.rb`** — Thor wrapper. Every command is a one-line delegation to `Scheduler`. `tweet` exits 1 when a post was attempted and rejected; nothing to post exits 0.
- **`lib/tweetx/scheduler.rb`** — all the logic and the only X API client. Paths are absolute, derived from `ROOT_DIR`, so commands work from any CWD.

This repo deliberately **omits** the web-only scheduler methods that TweetX-web has (`find_upcoming_by_id`, `remove_from_tweet_collection`, `post_tweet_and_get_id_url`). That is intentional divergence, not drift — don't "restore" them without a CLI caller.

### Datastore

Plain CSV under `data/`, committed to git:

| File | Headers | Role |
|---|---|---|
| `tweet_collection.csv` | `id,category,tweet` | queue of unpublished tweets |
| `tweet_published.csv` | `id,category,tweet,timestamp` | archive; `id` is the X tweet ID, `timestamp` is UTC ISO8601 |
| `categories.txt` | newline-delimited | category list |

The column holding body text is `tweet` everywhere. It was previously read and written as `text` in this file, which silently broke dedup and both list commands; if you see `row['text']`, it's a regression.

`bin/tweetx tweet` **never removes the posted row** from `tweet_collection.csv`. Dedup is purely by matching tweet text against `tweet_published.csv`, so the queue file only grows.

### Scheduling

`Scheduler#category_for_current_hour` maps the hour in **Asia/Kathmandu** (hardcoded default in `my_timezone`) to a category:

```
5–8 Motivation | 9–12 Devtip | 13–16 Branding | 17–20 Builtwith | 21–23 Ebook
```

Compared to the CSV `category` column with `==`, so these must match `data/categories.txt` byte for byte — a casing slip silently makes a whole time slot post nothing. Hours 0–4 map to `nil`. A random unpublished tweet from the matching category is chosen; empty or >280 chars is skipped.

## Environment

`.env` is gitignored; `.env.sample` is the template. This CLI reads only the four OAuth 1.0a values (`X_API_KEY`, `X_API_KEY_SECRET`, `X_ACCESS_TOKEN`, `X_ACCESS_TOKEN_SECRET`). The bearer/client vars are kept in the sample for reference but unused, and `X_USERNAME` / `TWEETX_USER` / `TWEETX_PASS` belong to TweetX-web.

## Deployment

`.github/workflows/deploy.yml.sample` is **inert** — GitHub only reads `.yml`. The header comment covers activation. Note it needs `fetch-depth: 0` (shallow clones can't merge or push) and carries a `concurrency` group; scheduled workflows only fire from the default branch.

`.github/workflows/ci.yml` is the only active workflow: lint + tests, read-only token, no secrets.

## How to work in this repo

1. **TDD with RSpec.** Write the failing spec first, then the implementation, then refactor. No feature or bug fix lands without a spec.
2. **Before finishing any task:** tests pass, RuboCop is clean, and docs are updated (README, CONTRIBUTING, this file, CHANGELOG `Unreleased`, `.env.sample`) if behaviour, config or commands changed.
3. **Commit only when Rajan asks** ("commit", "commit this"; an approved `/rsynk-dev-ship` plan counts), then in small, atomic Conventional Commits: `feat:` `fix:` `refactor:` `test:` `docs:` `style:` `chore:` `build:` `ci:` `perf:`. If Rajan says "don't commit", "I'll commit" or "review only", leave changes unstaged and hand back suggested commit messages.
4. **Branches:**
   - **Base branch:** `develop` if it exists on origin, else `main` (today: `main`).
     `BASE=$(git ls-remote --exit-code --heads origin develop >/dev/null 2>&1 && echo develop || echo main)`
   - **Never commit directly to `develop` or `main`** unless Rajan explicitly says "commit to main". Always: branch → commit → push → PR into `$BASE`.
   - **Branch name:** `type/TICKET-desc`, or `type/desc` without a ticket.
   - **Push and PRs need Rajan's OK.** Never force-push, never merge a PR.
5. **Ask before:** adding a dependency, changing CLI commands or arguments, renaming env vars, changing the CSV headers, or any architectural change (e.g. splitting `Scheduler`).
6. **Shared code:** a change under `lib/tweetx/` or to the `data/` format needs porting to TweetX-web. Say so in the PR.
7. **Lead with one recommendation** and its reason; Rajan confirms decisions that shape scope or structure.
8. **Don't guess.** If context is missing, ask. Never invent URLs, credentials, version history or features in docs.

## Code standards

- **Naming:** `snake_case` methods/variables/files · `CamelCase` classes/modules · `SCREAMING_SNAKE_CASE` constants · predicates end in `?` · dangerous methods end in `!`.
- **CLI:** Thor, stdlib first, minimal dependencies. Commands stay one-line delegations to `Scheduler`; logic lives there.
- **YARD** on every class, module and public method: a summary line, `@param`, `@return`, `@raise`, and `@example` for non-obvious behaviour.
- **Inline comments explain *why*:** business rules, workarounds, edge cases. No noise comments, no commented-out code. Update comments with the code.
- `# frozen_string_literal: true` at the top of every Ruby file (all files already have it).

## Required repo files

Keep these present and accurate: `README.md`, `LICENSE` (MIT), `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `CHANGELOG.md`, `.github/PULL_REQUEST_TEMPLATE.md`, `.github/ISSUE_TEMPLATE/`, `.github/CODEOWNERS`, `.github/workflows/ci.yml`, `.github/dependabot.yml`, `.editorconfig`, `.gitignore`, `.gitattributes`, `.ruby-version`, `.env.sample`.

## Definition of done

- [ ] Specs written first (RSpec) and passing
- [ ] RuboCop clean
- [ ] Public methods/classes documented (YARD)
- [ ] README / CLAUDE.md / `.env.sample` updated if behaviour, config or commands changed
- [ ] `CHANGELOG.md` `Unreleased` entry for user-facing changes
- [ ] Atomic Conventional Commits, no secrets committed
- [ ] CI green

## Never

- Commit secrets or `.env`
- Let a spec write to the real `data/` files, or construct a real `X::Client`
- Force-push, or commit directly to `develop` / `main` (unless Rajan explicitly says "commit to main")
- Mix unrelated changes in one commit
- Add dependencies without asking
- Write placeholder images, fake badges, or invented docs content
- Rename CLI commands, env vars or CSV columns without explicit approval
- Start, stop or restart the app, servers or background processes unless asked
