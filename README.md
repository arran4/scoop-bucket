# Arran's Scoop bucket

[Browse the searchable package catalogue](https://arran4.github.io/scoop-bucket/) once Pages has deployed. The catalogue links to the package definitions and native installation commands.

A Windows package bucket for applications developed by Arran Ubels, available for general use and personal development environments.

## Add the bucket

Install [Scoop](https://scoop.sh/) and Git if you have not already done so, then run:

```powershell
scoop bucket add arran4 https://github.com/arran4/scoop-bucket
```

Browse the [package manifests](bucket/) or run `scoop search pull-packager`.

## Install

```powershell
scoop install arran4/pull-packager
pull-packager help
```

Substitute another available package name as required.

## Update or remove

```powershell
scoop update
scoop update pull-packager
scoop uninstall pull-packager
```

Remove the bucket with `scoop bucket rm arran4` when no longer needed. If you added the bucket with a different name, use that name instead.

## Package updates and support

See [package update releases](https://github.com/arran4/scoop-bucket/releases), [Scoop documentation](https://github.com/ScoopInstaller/Scoop/wiki), and [application repositories](https://arran4.github.io/). Report packaging problems in [issues](https://github.com/arran4/scoop-bucket/issues).

## Maintainers

[Pull Packager](https://arran4.github.io/pull-packager/) retrieves package definitions daily or on manual dispatch. Windows installation verification precedes automated publication. Changes to manifests on main or PRs also trigger testing.

### Catalogue maintenance

Enable Settings → Pages → Source: GitHub Actions. The catalogue workflow builds PR previews and deploys only from main, with a daily refresh. It follows the latest verified release of [the site action](https://github.com/arran4/scoop-site-action).
