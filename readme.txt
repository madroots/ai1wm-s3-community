=== All-in-One WP Migration S3 Client Extension ===
Contributors: simonfujdala
Requires at least: 5.9
Requires PHP: 7.4
Requires Plugins: all-in-one-wp-migration
Stable tag: 1.60.4
License: GPLv3 or later
License URI: https://www.gnu.org/licenses/gpl-3.0.html

Independently maintained GPL fork of the S3 Client extension for All-in-One WP Migration.

== Description ==

Adds S3-compatible export, import, scheduled backup, retention, and incremental backup support to All-in-One WP Migration.

The extension requires All-in-One WP Migration 7.84 or newer. The fork uses the base plugin's supported development-build marker so its commercial extension version gate does not misidentify the independently maintained fork as an installable vendor update.

The Plugins screen reports newer upstream releases for manual review, but does not offer another package as a one-click update. Commercial activation and telemetry code is absent. The base plugin's private update check is blocked, public release metadata remains enabled, and S3 requests are sent only to the endpoint configured by the administrator.

== Installation ==

1. Install and activate All-in-One WP Migration.
2. Upload this ZIP through Plugins > Add New > Upload Plugin.
3. Activate the S3 Client extension.
4. Open All-in-One WP Migration > S3 Client Settings.

== Updates ==

Stable updates are distributed from this repository's public GitHub Releases. A release is created only from a version tag such as `v1.52.12`; ordinary branch pushes do not publish WordPress updates.

The release must contain `all-in-one-wp-migration-s3-client-extension-VERSION.zip`. WordPress refreshes GitHub metadata during normal plugin update checks, on each Plugins screen visit, and on the Updates screen. The GitHub API is used first, with the public release page redirect as a fallback; results are cached for ten minutes.

For an immediate check, use the "Check for updates" action in this plugin's row on Plugins. It clears both caches and reloads the screen. The row also prints the last GitHub lookup result or the exact failure reason. Clicking "Check again" on Dashboard > Updates performs the same forced refresh.

Releases are automated: a daily workflow compares ServMask's public S3 Client changelog with this fork, prepares a pull request, and merging it publishes the tagged release. See docs/MAINTENANCE.md in the repository. Manual release: `node scripts/version.mjs bump X.Y.Z --note "..."`, merge to main, and the tag is pushed automatically.

== Changelog ==

= 1.60.4 =
* Reviewed against All-in-One WP Migration 7.115.

= 1.60.3 =
* Reviewed against All-in-One WP Migration 7.114.

= 1.60.2 =
* Restore media exclusion and the complete export screen on recent base-plugin versions by using the public database-client API, while retaining older-base compatibility.
* Fix the same database-client incompatibility in schedule creation/editing, CLI table exclusions, and database resets.

= 1.60.1 =
* Exclude build output from the installable ZIP so tested and released packages match.

= 1.60.0 =
* Fix the "Run now" button on the Schedules page not starting backups on hosts that replace WordPress cron by running the event immediately instead of queueing a one-off cron event.

= 1.59.0 =
* Added WordPress Twenty Twenty-Five as a supported default theme in the site reset functionality.
* Require the export capability and a nonce on the S3 settings and connection handlers (security fix).
* Pass the configured region name to the S3 WP-CLI restore command so restores no longer abort.

= 1.52.12 =
* Published a maintenance release for verifying the transient-read fix from an installed 1.52.11.

= 1.52.11 =
* Apply the cached GitHub release on every update-transient read, so other plugins cannot hide the update.

= 1.52.10 =
* Published a maintenance release for verifying the manual update check from an installed 1.52.9.

= 1.52.9 =
* Added a nonce-protected "Check for updates" action to the plugin row.
* Show the last GitHub lookup result or failure reason in the plugin row.

= 1.52.8 =
* Published a maintenance release for verifying update delivery from an installed 1.52.7.

= 1.52.7 =
* Added a public release-page fallback when the GitHub API is unavailable or rate-limited.
* Added an admin notice explaining failed update checks and unregistered releases.
* Reconcile updates on the Updates screen as well as the Plugins screen.

= 1.52.6 =
* Published a maintenance release for verifying the GitHub-powered update flow from an installed 1.52.5.

= 1.52.5 =
* Made new GitHub releases appear on the Plugins screen without waiting for the hourly WordPress check.
* Made "Check again" clear both update caches and force an immediate plugin update check.

= 1.52.4 =
* Published a maintenance release to exercise GitHub-powered WordPress update delivery.

= 1.52.3 =
* Added native WordPress updates from public GitHub Releases.
* Added a tag-driven GitHub Actions workflow that validates versions and publishes an installable ZIP plus SHA-256 checksum.

= 1.52.2 =
* Removed vendor ASCII branding and external sales links.
* Removed dormant commercial activation-key plumbing.
* Rebranded the reset fallback theme for the community fork.
* Preserved original GPL copyright notices and compatibility-sensitive base-plugin identifiers.

= 1.52.1 =
* Disabled commercial one-click and automatic update offers for this fork.
* Added a non-clickable upstream release indicator for maintainers.
* Added a warning when the base plugin is newer than the reviewed version.
* Marked the internal extension handshake as a development build without changing the public fork version.
* Blocked the private vendor license check while retaining public release metadata.

= 1.52.0 =
* Restored the complete extension runtime and assets.
* Removed commercial activation and telemetry code.
* Added fork metadata and dependency declaration.
* Preserved the minimum base-plugin version check at 7.84.

= 1.51 =
* Upstream release used as the fork base.