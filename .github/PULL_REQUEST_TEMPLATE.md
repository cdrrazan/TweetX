## Summary

<!-- What does this change, and why? The diff already says what; explain the why. -->

## Type of change

- [ ] `fix` — bug fix
- [ ] `feat` — new behaviour
- [ ] `refactor` — no behaviour change
- [ ] `docs` — documentation only
- [ ] `chore` / `ci` / `build` — tooling, config, dependencies

## Checklist

- [ ] `bundle exec rspec` passes, with a spec for any behaviour change or bug fix
- [ ] `bundle exec rubocop` is clean
- [ ] Specs write only to the `CsvFixtures` temp dir, never to `data/`
- [ ] README / CLAUDE.md / `.env.sample` updated if commands, config or behaviour changed
- [ ] `CHANGELOG.md` has an `Unreleased` entry for user-facing changes
- [ ] Touches `lib/tweetx/`? Noted here so the change can be ported to TweetX-web
