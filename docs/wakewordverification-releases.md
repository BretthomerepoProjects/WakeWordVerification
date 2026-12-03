# WakeWordVerification releases

After installing the firmware, follow the [wake verification setup guide](wake-verification-setup.md) for each satellite.

WakeWordVerification carries the shared TECHO5 daemon and its upstream history. See [LICENSE](../LICENSE) and [NOTICE](../NOTICE). The first project update target is the Echo Spot 1st generation (`rook`). Build it with Go 1.27.3, `GOOS=linux GOARCH=arm GOARM=7 CGO_ENABLED=0`, and `-tags spot,wakewordverification`. Set the daemon's `internal/layout.Version` to the manifest version and record the source revision in `internal/layout.GitCommit`.

The project build checks [WakeWordVerification releases](https://github.com/BretthomerepoProjects/WakeWordVerification/releases) and verifies its manifest with the project Ed25519 public key. Use one published, versioned release tagged `wakeword-spot-<version>` as GitHub's latest release. Scheduled installs are disabled. To install a later release, use the firmware update entity on the Spot's Home Assistant page. A verified `arm-spot` rootfs is downloaded, checked against the signed size and SHA-256, then installed in the inactive slot.

For a daemon-only change, build the ARM daemon and run `tools/package-wakeword-rootfs.py` under Linux or WSL. Provide the board family, official rootfs, its digest from the verified official manifest, the new daemon, its version and revision, and the output path. The tool keeps the other rootfs files and metadata intact. Rebuild the full rootfs when changing its packages or helper binaries. Keep device-specific vendor and recovery backups private.

## Device update feeds

| Device | Release feed | Rootfs key | Build tags |
| --- | --- | --- | --- |
| Echo Spot | [Latest Spot release](https://github.com/BretthomerepoProjects/WakeWordVerification/releases/latest) | `arm-spot` | `spot,wakewordverification` |
| Echo Show 5 | [Show 5 stable](https://github.com/BretthomerepoProjects/WakeWordVerification/releases/tag/wakeword-show5-stable) | `arm` | `wakewordverification,firmwaremonitoring` |
| Echo Show 8, first generation | [Show 8 stable](https://github.com/BretthomerepoProjects/WakeWordVerification/releases/tag/wakeword-show8-stable) | `arm` | `wakewordverification,firmwaremonitoring` |
| Echo Dot, second generation | [Dot stable](https://github.com/BretthomerepoProjects/WakeWordVerification/releases/tag/wakeword-dot-stable) | `arm-dot` | `dot,wakewordverification,firmwaremonitoring` |

The Show 5 and first-generation Show 8 share the `arm` artifact. Each feed carries its own signed manifest. Keep the Spot release marked latest, as its existing builds use GitHub's latest release endpoint.

Use `echod/cmd/mkmanifest` with `-arm-spot` and `-rootfs-arm-spot` to describe the release files. Set `-from` to the versioned GitHub release download URL, and use `-sign-key -` to supply the project seed through stdin from its protected store. Publish the daemon, rootfs, `manifest.json`, and `manifest.json.sig` together. Attach the corresponding third-party sources from the verified base release, including the build instructions and notices, when repackaging upstream binaries. Verify the published manifest and the downloaded rootfs before installing.

The first project build is installed locally on the designated Spot after host verification because the official updater trusts the upstream key. Subsequent builds use the normal manual update flow. To return to official TECHO5, use the authenticated upstream recovery assets and the device's private backups.

## Before publishing

### December 3 upstream integration

The firmware integrates upstream TECHO5 through `abce6fdc1b09cab9105ffb96bdf146a7da67d453`
(v1.6.62), with the project wake verifier and monitoring retained. Releases are
Spot `v1.4.34-stt.17`, Show `v1.6.34-stt.12`, and Dot `v1.0.61-stt.12`.
These project version prefixes identify their existing device release lines;
the source revision records the integrated upstream baseline.

With verification enabled, the flow remains wake word → STT approval → tone →
command. A rejected candidate stays silent. The verified path suppresses the
upstream early chime, waits for Assist to open its run, and retains command
audio from the end of the approved tone. Tests cover arbitration without an
early chime and preservation of the first command audio.

Existing settings and credentials are retained. New optional casting and wake
direction settings default off. Scheduled firmware installation remains
disabled in project builds; use Home Assistant to install updates manually.
The images retain the prior rootfs packages, drivers, vendor support, and
monitoring tools. This is a daemon integration, not an upgrade of those packages.

Spot 1 installed `.17` through Home Assistant, booted slot A, and completed its
boot-health trial with the slot marked good. Its running daemon SHA-256 matches
the published artifact. The pre-update settings comparison found only the new
disabled casting section, the language-migration marker, and the reported
firmware version; STT verification remains enabled. Physical command testing
is awaiting owner confirmation.

The Show and Dot feeds are prepared for manual installation;
those devices have not been installed as part of this rollout. The upstream
add-on catalog currently fails signature validation against the project's
release key, so catalog installation remains unavailable pending separate
catalog trust support. No catalog signature check is bypassed.

Compare the candidate with the last known-good build for the same board using
`python3 tools/verify-wakeword-release.py PREVIOUS_ROOTFS PREVIOUS_DAEMON ROOTFS DAEMON`.
Use the published package and its matching daemon for the baseline. This check
fails if an image entry, executable permission, or daemon build tag disappears.
It also requires the monitoring supervisor and both monitoring executables.
Run the board-tagged monitoring and wake tests. Verify fresh log delivery to
Chatter and a Prometheus scrape on a pilot device before wider rollout.
