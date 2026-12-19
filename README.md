# void-hyades

Unofficial [Void Linux](https://voidlinux.org) binary repository for
[Hyades](https://github.com/akamizi/hyades), a mail client in the manner of
Eudora Pro, written in Ada and Qt: a fork of GrumpyDove by Uriel Fanelli,
with thanks to the original author.

Packages are built by GitHub Actions and published, signed, on GitHub Pages.
The workflow runs by hand from the Actions tab: push a new tag to hyades,
then run it once.

Architecture: `x86_64` (glibc).

## Install

```sh
echo 'repository=https://akamizi.github.io/void-hyades/current' \
  | sudo tee /etc/xbps.d/20-hyades.conf
sudo xbps-install -S hyades
```

On the first sync xbps shows the key fingerprint and asks you to import it.
It must match the one published below.

Signing key fingerprint:

```
28:35:3b:5d:12:09:3e:53:e1:8a:91:73:fc:5a:a6:0a
```

## Contents

| Package | Notes |
|---|---|
| `hyades` | the mail client |
| `gprbuild` | AdaCore's build tool, needed to build Hyades, not packaged in Void |

Everything else comes from the official Void repositories.

Upstream tags such as `v1.0.0-rc26.2` become `1.0.0rc26.2` in xbps, which
sorts before `1.0.0` and after `1.0.0rc26.1`.

## Maintenance

- `srcpkgs/` holds standard `xbps-src` templates, overlaid on a fresh
  shallow clone of `void-linux/void-packages` at build time.
- `ci/check-update.sh` bumps `hyades` to the newest hyades tag.
- `ci/build.sh` builds inside a `void-glibc-full` container, then indexes
  and signs the repository with the `XBPS_PRIVKEY` secret.
- Run the workflow by hand from the Actions tab.
- The GNAT Ada compiler cannot be cross-compiled by `xbps-src`, so only the
  native x86_64 build is made. `ARCHS="x86_64 x86_64-musl"` is worth a try
  for musl.

### One-time setup

```sh
openssl genrsa -out privkey.pem 4096          # keep it out of the repo
```

1. Settings > Secrets and variables > Actions: add `XBPS_PRIVKEY` with the
   content of `privkey.pem`.
2. Settings > Pages: Source = GitHub Actions.
3. Run the workflow once by hand; take the fingerprint from the first
   install (or `xbps-rindex`) and put it above.

To build locally:

```sh
docker run --rm --privileged -v "$PWD:/work" -e ARCHS=x86_64 \
  ghcr.io/void-linux/void-glibc-full sh /work/ci/entry.sh
# repository in ./public/current
```

## Licences

The templates are offered under the licence of void-packages (BSD-2-Clause).
Hyades is EUPL-1.2; gprbuild is GPL-3.0-or-later with the GCC runtime
exception.
