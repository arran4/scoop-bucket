# scoop-bucket

Personal Scoop bucket.

```powershell
scoop bucket add scoop-bucket https://github.com/arran4/scoop-bucket
scoop install scoop-bucket/pull-packager
```

Packages are updated daily (19:00 UTC) or on manual dispatch by [Pull Packager](https://arran4.github.io/pull-packager/). Candidate packages are tested before publishing; changes create a GitHub Release with notes. Added or updated manifests are also tested on main pushes and PRs. See [releases](https://github.com/arran4/scoop-bucket/releases).
