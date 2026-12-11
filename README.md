# scoop-bucket

Personal Scoop bucket. Pull Packager is the first planned package; no generated manifest has been published yet.

## Installation (after the first manifest is published)

```powershell
scoop bucket add scoop-bucket https://github.com/arran4/scoop-bucket
scoop install scoop-bucket/pull-packager
```

## Package updates

Pull Packager v0.0.1 retrieves the first package from the public upstream release. Daily at 19:00 UTC (05:00 AEST / 06:00 AEDT), or on manual dispatch, the workflow stages the manifest, tests installation on Windows and publishes only after success. Changed packages create a GitHub Release with notes; unchanged runs create none. The initial pilot only publishes pull-packager.json. Shared Action publishing will replace the temporary workflow step after a tested new Pull Packager release.
