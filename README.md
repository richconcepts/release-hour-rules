# release-hour-rules

Ticket release rules for the Release Hour iPhone app, served by GitHub Pages at
https://richconcepts.github.io/release-hour-rules/rules.json

**These are sample rules. They haven't been verified, so don't plan a trip around them.**

## Changing a rule

1. Check the rule against its `source_url`.
2. Update the values, `last_checked` and `note`. The app shows the note to users.
3. Raise `revision` by one. The app ignores a file whose revision isn't higher than the one it has.
4. Commit to `main`. GitHub Pages can take a few minutes to update.

If the file has a mistake in it, the app rejects it and keeps its last good copy. To catch mistakes first, copy the file over `Packages/ReleaseHourCore/Sources/ReleaseHourCore/Resources/rules.json` in the app repo and run the tests.

Set `is_sample` to `false` only when every rule has been verified. That removes the warnings in the app.
