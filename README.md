# scoop-bucket

Personal Scoop bucket. Pull Packager is the first planned package; no generated manifest has been published yet.

## Installation (after the first manifest is published)

```powershell
scoop bucket add scoop-bucket https://github.com/arran4/scoop-bucket
scoop install scoop-bucket/pull-packager
```

## Package updates

[Pull Packager](https://github.com/arran4/pull-packager) reads trusted upstream releases listed in .pull-packaging.txtar. The manual/scheduled workflow stages and validates candidate manifests, then uploads them as a review artifact. It does not modify main. After the first stable v0.0.1 release, run the workflow manually, inspect and test the candidate, then enable reviewed publication and scheduled updates. Set repository Actions variable PULL_PACKAGER_ENABLED to true to activate the daily schedule (19:00 UTC, 05:00 AEST / 06:00 AEDT). Until then scheduled jobs are skipped. No personal access tokens are required.

Native Windows installation and upgrade tests and automatic reconciliation are tracked in Issues.
