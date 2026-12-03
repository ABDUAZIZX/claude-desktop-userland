# Trust chain

The goal is to end up executing exactly the bytes Anthropic published, while
never handing root to anything and never widening the set of keys the system
trusts. Five links, each one deriving its authority from the previous one.

```
pinned fingerprint
        |
        v
   signing key  --(imported into isolated keyring)-->  InRelease clearsig
        |
        v
   verified Release metadata  --(SHA256)-->  Packages index
        |
        v
   verified index  --(SHA256)-->  claude-desktop_<ver>_<arch>.deb
        |
        v
   ar container  -->  data.tar.*  -->  ~/.local/share/claude-desktop
```

## Link 1: fingerprint pinning

```
KEY_FPR="31DDDE24DDFAB679F42D7BD2BAA929FF1A7ECACE"
```

The key is fetched over HTTPS, then its fingerprint is extracted with
`gpg --with-colons --show-keys` and compared byte for byte with the constant.

**Protects against:** a compromised or substituted key served from the download
host, and against a proxy or middlebox that can present a valid TLS certificate.

**Does not protect against:** a first-install user who copied a bad fingerprint
into the script. This is trust-on-first-read, not trust-on-first-use, which is
why the README asks you to verify the constant against Anthropic's own
documentation rather than against the server it was downloaded from.

**Key rotation:** if Anthropic rotates the key, this link fails and the script
aborts. That is deliberate. Update the constant only after confirming the new
fingerprint from the vendor, not from the file that failed the check.

## Link 2: isolated keyring

```
export GNUPGHOME="$TMP/gnupg"
```

`gpg` is pointed at a directory inside the temporary workspace, created with
mode 700, containing exactly one key.

**Why it matters:** with the default `~/.gnupg` a valid signature only proves
that *some* key you trust signed the file. Since your personal keyring may hold
dozens of keys accumulated over years, that is a much weaker statement than it
looks. Here, "the signature verifies" and "Anthropic signed it" are the same
proposition.

The directory is destroyed by the `EXIT` trap, so nothing persists.

## Link 3: InRelease

```
gpg --batch --quiet --yes --output Release.verified --decrypt InRelease
```

`InRelease` is the clear-signed form of the APT `Release` file. Using
`--decrypt` and writing to `Release.verified` means the script only ever parses
the payload that gpg extracted from inside the signature envelope. Parsing the
raw `InRelease` instead would be a mistake: an attacker could append unsigned
lines after the signed block and a naive parser would read them.

**Detached fallback.** When the repository serves no `InRelease` (a 404 or
any other download failure), the script fetches `Release` and `Release.gpg`
and runs

```
gpg --batch --status-fd 1 --verify Release.gpg Release
```

It accepts only if `Release` contains no OpenPGP armor, `Release.gpg` holds
signature packets and nothing else (`--list-packets`), and gpg reports a
`VALIDSIG` whose primary-key fingerprint is the pinned one. `Release` is then
copied to `Release.verified`: the bytes parsed are exactly the bytes gpg
verified. A missing `Release.gpg` is a download failure; there is no unsigned
path. Serving only one layout gives an attacker nothing: both are signed by
the same key and go through the same freshness and floor checks below.

**Provides:** authenticated SHA256 checksums for every index in the
distribution, plus the freshness fields (`Date`, `Valid-Until`) that APT would
normally use for replay protection.

**Freshness (enforced).** Before the signature is checked, `InRelease` must
be exactly one clear-signed block with nothing before or after it. After
verification, `Date` and `Valid-Until` are read from `Release.verified` only:

- `Valid-Until` in the past: refused. A stale but genuinely signed index
  could otherwise pin you to an older release (replay).
- `Date` more than 10 minutes ahead of the local clock: refused.
- Either field missing or unparseable: refused.
- `Date` older than the newest `Date` already verified on this machine:
  refused. The floor lives in `~/.local/share/claude-desktop/state/last-release-date`
  and is raised as soon as the signed `Release` (signature, freshness, floor) and the
  `Packages` index it pins (Link 4) have verified, in every mode that fetches
  the index: install, `--force`, `--check`, `--inspect`, and runs that end
  with "already up to date". The `.deb` is not needed for it: the `Date` is a
  property of the signed index, not of the package. It never moves backwards,
  and an index that fails any of these checks never touches it.
  `--allow-downgrade` accepts an older `Date` with a warning; it does not
  touch the signature or `Valid-Until` checks.

## Link 4: Packages index

```
IDX_PATH="main/binary-${DEB_ARCH}/Packages"
```

The SHA256 line for that exact path is pulled out of `Release.verified`, the
index is downloaded, and `sha256sum -c` validates it. If the path is not listed
in the signed metadata, the script aborts rather than trusting an index that
nobody vouched for.

The awk block tracks the `SHA256:` stanza and stops at the first non-indented
line, so a checksum from the `MD5Sum:` or `SHA1:` section can never be picked
up by mistake.

## Link 5: the package

Each stanza of the verified index carries `Package`, `Version`, `Filename` and
`SHA256`. The script selects the highest `Version` for `PKG_NAME` using
`sort -V`, downloads `Filename` relative to the repository base, and verifies
the checksum before touching it.

At this point the `.deb` is authenticated transitively: signature to metadata,
metadata to index, index to package.

## Extraction

`dpkg` is not available and is not wanted, so a short Python program reads the
`ar` container directly:

- checks the `!<arch>\n` magic
- walks 60-byte member headers
- streams out the first member whose name starts with `data.tar`
- ignores `debian-binary` and `control.tar.*` entirely

Control scripts are therefore never even extracted, let alone executed. This is
the single most important property of the whole design: installing a package
does not run vendor code as root, because it does not run vendor code at all
until you launch the application yourself.

`data.tar.{xz,gz,zst,tar}` are all handled. The tarball is unpacked into a
scratch root, and the Electron app directory is located by searching for
`resources/app.asar` rather than by assuming `/usr/lib/claude-desktop`, so a
vendor path change does not necessarily break the install.

## What is still trusted

Being explicit about the residual trust:

- **The application itself.** Verification proves provenance, not safety. You
  are running Anthropic's Electron app with your user's privileges and your
  user's file access.
- **TLS and the CA set** for the initial key fetch, before pinning can help.
- **The local toolchain**: `gpg`, `curl`, `sha256sum`, and whichever unpacker
  is used (`bsdtar`, or `ar`/`python3` with `tar` and `xz`/`zstd`/`gzip`) from
  the base image. Archive member names are checked against
  `(control|data).tar[.xz|.gz|.zst]` before anything is extracted.
- **`$TMPDIR`.** On a shared machine with a world-writable `/tmp` and no
  `mktemp` privacy, a local attacker could in principle race the extracted
  payload. `mktemp -d` creates mode 0700 directories, which closes the ordinary
  case.
- **Chromium's sandbox** for renderer isolation, which requires unprivileged
  user namespaces since `chrome-sandbox` is not setuid here.

## The installer itself: one root of trust

Everything above verifies Anthropic's package. The script that does the
verifying comes from this project, and its own chain has a single root: the
maintainer's GitHub account (`ABDUAZIZX`). There is no second, independent
source for the release signing key or its fingerprint.

```
GitHub account ABDUAZIZX
   |-- repository: script, README (install hash, key fingerprint), tags
   |-- Releases: claude-desktop-userland.sh, SHA256SUMS, SHA256SUMS.sig
   '-- SSH signing key registered on the account (the public half)
```

What the signatures cover:

- **Signed tags and `SHA256SUMS.sig`** (from 1.2.0) prove that the files were
  signed with the maintainer's SSH key. The private key is not stored on
  GitHub, so someone who can change release assets or push to the repository
  (a leaked token with write access, a compromised workflow, an edited
  release) cannot produce a valid signature. Tampered assets, a swapped
  script or an edited `SHA256SUMS` fail `ssh-keygen -Y verify`.
- **The README install hash** only proves the download matches what the
  repository says. It catches corruption and a changed file at the pinned
  tag, not a change made by someone who can also edit the README.

What they do **not** cover:

- **A compromise of the GitHub account.** Whoever controls the account can
  register a new signing key, replace the fingerprint in the README, push
  new signed tags and publish new release files. A user who fetches the key
  from the account after that point verifies the attacker's signature
  successfully. The fingerprint in the README offers no independent check
  either, because it is published through the same account.
- **A compromise of the private signing key** (it lives on the maintainer's
  machine). Signatures made with it are indistinguishable from real ones
  until the key is revoked.

What still helps against an account compromise, partially:

- A key change is visible: anyone who recorded the fingerprint
  `SHA256:DFqKPwKi7WOq6aOIBO9yx6LqjhgqC/n29X6v4u8oVsI` earlier, or who still
  has an older tag verified, will see that new releases are signed by a
  different key. Keep the fingerprint you verified the first time and
  compare it on every update.
- Reading the diff of the script before running a new version, which is
  short enough to review.

