# sabai-thai-legal

Public hosting for the two pages Google Play requires as listing fields:

- [`privacy.html`](https://delgado94.github.io/sabai-thai-legal/privacy.html) — privacy policy
- [`delete-account.html`](https://delgado94.github.io/sabai-thai-legal/delete-account.html) — account deletion request page

This repo is public **only** because GitHub Pages cannot serve from a private
repo on the free plan, and the deletion page must be reachable by someone who
does not have the app installed. The app's source stays in the private
`sabai-thai` repo.

## Editing

Synced on 21 October 2026 with the current in-app/generated legal notices,
including independent usage-statistics and crash-reporting choices, current AI
providers, consumer rights and community rules. `terms.html` and `support.html`
are also hosted here so the legacy legal URLs remain a complete set.

The main website publishes the current notices at
[Privacy](https://sabai-thai.app/privacy/),
[Terms](https://sabai-thai.app/terms/),
[Account deletion](https://sabai-thai.app/delete-account/) and
[Support](https://sabai-thai.app/support/). Keep these registered GitHub Pages
URLs available for existing app/store links.

The source of truth is `docs/` in the private `sabai-thai` repo, so that the
pages stay in step with the policy shown in-app
(`lib/features/settings/privacy_policy_screen.dart`). Edit there, then copy
both files over and push:

```bash
cp ../sabai-thai/docs/{privacy,delete-account,terms,support}.html .
git commit -am "sync legal pages" && git push
```

Bump the "Effective" date in `privacy.html` whenever the data practices change,
and mirror the change in the in-app screen.
