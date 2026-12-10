# Releasing

Every release goes through [RELEASE-CHECKLIST.md](RELEASE-CHECKLIST.md); this file explains the steps in detail.

[`peer-lab`](https://github.com/benunskilled/peer-lab) holds Peer Lab and publishes
its image; this repository tells Umbrel how to install it. Bitcoin Lab and Peer
Map, which Peer Lab replaced, were retired in December 2026.

**The `version:` in `umbrel-app.yml` always equals the version the
application was built with**, the one in its `package.json`. Umbrel shows that
field as the installed version, so any other number misleads the user. A change
to the store page alone — text or screenshots — gets no version of its own:
Umbrel re-reads the store on every refresh.

## Peer Lab

One image; `app/package.json` holds the version. In `peer-lab`:

1. Merge the changes by PR (`main` is protected); Tests on `main` green,
   including the test against real Bitcoin Core.
2. Bump `app/package.json` and `app/package-lock.json` and add the notes to
   `CHANGELOG.md`, in one PR. The release workflow stops if the tag and those
   versions differ.
3. Pull `main`, **check `git log -1`**, then `git tag vX.Y.Z` and push the tag.
4. Wait for **Release**. It pushes `:X.Y.Z-candidate`, smoke-tests both
   architectures on that digest, then tags the same digest `:X.Y.Z`. No
   `:latest`. It prints `ghcr.io/benunskilled/peer-lab:X.Y.Z@sha256:<digest>`.
   A red check before the promote step means only the candidate tag exists.
   If the promote step itself is red, check whether `:X.Y.Z` exists and points
   to the tested digest the log printed first.
   Verify the digest (below) and the provenance:
   `gh attestation verify oci://<that reference> --owner benunskilled`.

Here:

5. Set `version:` and `releaseNotes:` in `bitcoinlab-peerlab/umbrel-app.yml`.
6. Paste the reference into **all five** `image:` lines in
   `bitcoinlab-peerlab/docker-compose.yml` (dashboard, peer-profiler,
   relay-profiler, stratum-race, peers).
7. PR, **Check apps** green, merge.
8. Back in `peer-lab`, publish a GitHub Release for the tag with the same notes.

Test builds come from `bitcoin-lab-test-store` (workflow *Publish Peer Lab test
build*, app `bltest-peerlab`, port 8796); Peer Lab itself is on port 8797.

## Checking a digest before pinning

The reference printed by the workflow comes from `docker/build-push-action`'s
own output. Three checks, in this order, before it goes into a compose file:

1. **Ask the registry what the tag resolves to**, and compare it with the
   printed digest:

   ```sh
   TOKEN=$(curl -s "https://ghcr.io/token?scope=repository:benunskilled/peer-lab:pull&service=ghcr.io" \
     | sed -n 's/.*"token":"\([^"]*\)".*/\1/p')
   curl -sI -H "Authorization: Bearer $TOKEN" \
     -H "Accept: application/vnd.oci.image.index.v1+json" \
     "https://ghcr.io/v2/benunskilled/peer-lab/manifests/X.Y.Z" \
     | grep -i docker-content-digest
   ```

   That prints the digest of the multi-arch index, which is what belongs in the
   compose file.

2. **Pull it by digest on the node itself**, on the machine that will run it:

   ```sh
   docker pull ghcr.io/benunskilled/peer-lab:X.Y.Z@sha256:<digest>
   ```

   A reference that cannot be resolved fails here, in a shell, with a message —
   rather than in Umbrel, silently.

3. **Look at what was pulled**:

   ```sh
   docker manifest inspect ghcr.io/benunskilled/peer-lab:X.Y.Z@sha256:<digest>
   ```

   It must be an OCI image index listing **both** `linux/amd64` and
   `linux/arm64`. A single-architecture manifest passes checks 1 and 2 and then
   fails on somebody's Raspberry Pi.

Pinning the wrong digest does not fail loudly: Docker cannot resolve the
reference, the update hangs before a single container is created, the app's logs
stay empty because there is no container to log, and Umbrel sits in
`"state": "updating"` until the manifest is corrected and the update is
triggered again. That cost an evening once.

## Screenshots

Peer Lab's gallery is `bitcoinlab-peerlab/1.png` … `5.png`. The pictures come
from a real node, never from a test build, and every address in them is
unreadable; `tools/blur-addresses.py` blurs a given address column with the
same Gaussian blur every store picture uses.

**Changing dashboard text means changing a screenshot.** A text edit without a
new picture puts a UI in the store that no longer exists.
