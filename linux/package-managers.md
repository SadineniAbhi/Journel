# Package Managers

Package managers like `pacman` and `apt` manage software on Linux
machines: installing, upgrading and removing packages.

| Package manager | Default on |
| --- | --- |
| `pacman` | Arch Linux |
| `apt` | Ubuntu / Debian |

> Examples below are from an Arch machine (`pacman`).

## Why run update before every install?

Package managers keep the **metadata** of every available package
locally. Running update (`pacman -Sy`, `apt update`) refreshes that local
store from the mirrors. Until you do, the store is stale: it may point to
old versions that no longer exist on the mirror.

## Where pacman keeps things

```text
/var/lib/pacman/sync/   metadata of packages available in the repos
/var/lib/pacman/local/  metadata of packages installed on this system
/var/cache/pacman/pkg/  the actual downloaded package files
```

### 1. Sync database: `/var/lib/pacman/sync`

One `.db` file per repo:

```text
core.db  extra.db
```

A `.db` file is just a compressed tar archive. Inside it there's one
folder per package, each with a `desc` file holding that package's
metadata:

```text
acl-2.4.0-1/      (acl is the first package in the archive)
└── desc
```

Example `desc`:

```text
%FILENAME%
acl-2.4.0-1-x86_64.pkg.tar.zst

%NAME%
acl

%BASE%
acl

%VERSION%
2.4.0-1

%DESC%
Access control list utilities, libraries and headers

%CSIZE%
150821

%ISIZE%
353496

%SHA256SUM%
dca9ec50cf51243b86a67367a55e78b1851d31240b1edaf9c011f8511765d999

%PGPSIG%
iHUEABYKAB0WIQQEKYl95fO9rFN6MGltQr3RFuAGjwUCakJwmAAKCRBtQr3RFuAGj1vH...
(base64 signature, shortened here)

%URL%
https://savannah.nongnu.org/projects/acl

%LICENSE%
LGPL-2.1-or-later AND GPL-2.0-or-later

%ARCH%
x86_64

%BUILDDATE%
1782738989

%PACKAGER%
Christian Hesse <eworm@archlinux.org>

%PROVIDES%
libacl.so=1-64

%DEPENDS%
glibc

%MAKEDEPENDS%
attr
git
```

Useful fields:

- `CSIZE` / `ISIZE`: compressed (download) size vs installed size
- `SHA256SUM` / `PGPSIG`: checksum and signature to verify the download
- `DEPENDS`: needed at runtime; `MAKEDEPENDS`: needed only to build

### 2. Local database: `/var/lib/pacman/local`

One folder per **installed** package, each with three files:

```console
➜ pwd
/var/lib/pacman/local/yelp-49.2-2
➜ ls
desc  files  mtree
```

| File | What it holds |
| --- | --- |
| `desc` | Package metadata, same format as above |
| `files` | Every file the package installed, with its path; used on removal |
| `mtree` | Expected permissions, sizes, checksums; used for integrity checks |

### 3. Package cache: `/var/cache/pacman/pkg`

The actual downloaded packages, not just metadata:

```text
zxing-cpp-3.2.2-1-x86_64.pkg.tar.zst      the package itself
zxing-cpp-3.2.2-1-x86_64.pkg.tar.zst.sig  its signature
```

## How is a package verified?

It works much like a browser checking a website's certificate: with
public-key signatures.

- **The packager** signs each package with their **private key**,
  producing the `.sig` file.
- **Your machine** has the packagers' **public keys** in pacman's
  keyring (`/etc/pacman.d/gnupg`, filled in by the `archlinux-keyring`
  package).
- **pacman** uses the public key to check the signature. If the package
  was changed after it was signed, or someone without the private key
  signed it, the check fails and pacman refuses to install it.

```text
packager:  package + private key ──sign──▶ .sig
you:       package + .sig + public key ──verify──▶ ok / reject
```
