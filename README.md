# Hard Guard Security

**WP Hard Guard – WordPress Security Hardening Plugin**

Free and open-source WordPress security plugin

**Documented development build:** `1.18.14.64` · **Behavioural Heuristics Engine:** `4.4.2`

[GitHub Releases](https://github.com/endriu7777/WP-Hard-Guard/releases) · [WordPress.org](https://wordpress.org/plugins/hard-guard-security/) · [Project website](https://wp-hard-guard.ma7.eu/)

<img width="1536" height="1024" alt="Hard Guard Security for WordPress" src="https://github.com/user-attachments/assets/dd49d241-8c31-43df-a1c7-5c64e5034e24" />

**WordPress Security, 2FA, Malware Scanner, Vulnerability Monitoring & Audit Log**

Hard Guard Security is a free and open-source WordPress security and diagnostic plugin that combines authentication protection, activity monitoring, local file and database malware scanning, vulnerability monitoring, file integrity checks and verified file repair, antispam, GeoIP access controls, SSL diagnostics and security hardening in one administration interface.

All included features are available without payment, a license key, a subscription, a trial period or usage quotas. The plugin does not send telemetry, usage statistics, settings, scan results or website files to its author.

> **Release status:** 1.18.14.64 is a development/test build. This README describes that build, not necessarily the version currently published on WordPress.org or GitHub Releases. Test on a staging site before production use.

## Main features

### Authentication protection

Protect the WordPress login process with progressive lockouts, explicit trusted-proxy handling, custom login controls and recovery mechanisms.

- Progressive login lockouts by IP address, username or a combined IP-and-username key.
- Optional IP-wide counting to prevent bypassing limits by rotating usernames.
- IPv4 and IPv6 whitelist, blacklist and CIDR support.
- Hardened client-IP resolution with explicit support for `REMOTE_ADDR`, `X-Forwarded-For`, `X-Real-IP`, `CF-Connecting-IP` and RFC 7239 `Forwarded`.
- Forwarded proxy chains are evaluated from the trusted server side toward the visitor and malformed chains fail safely to `REMOTE_ADDR`.
- Proxy diagnostics showing the direct peer, trust state, selected source, received headers, resolved visitor IP and fallback reason.
- Optional custom WordPress login URL with a five-minute safety test and automatic rollback.
- Optional 404 response for direct `wp-login.php` access after the safety test succeeds.
- Single-use emergency recovery URL and documented `wp-config.php` recovery constants.
- Configurable login and lockout notifications with cooldown controls.
- Optional Cloudflare Turnstile for WordPress and WooCommerce login forms, including compatible custom forms using `wp_signon()`.

### Two-factor authentication

Add an additional authentication layer using email codes or RFC 6238-compatible TOTP authenticator applications.

- Email verification codes and TOTP authenticator apps.
- Local QR-code generation and manual authenticator setup key.
- Ten single-use recovery codes.
- Independent per-user 2FA configuration.
- Administrator 2FA status overview and secure administrator reset.
- Required-role policies with a configurable setup grace period.
- Recovery-only fallback when a configured method becomes unavailable, preventing silent 2FA bypass.
- Encrypted TOTP secret storage when Sodium or OpenSSL is available.
- User-specific email 2FA messages follow the recipient's selected interface or WordPress language.

### Advanced Audit Log

Monitor security-relevant WordPress activity from a dedicated Audit Log workspace.

- Overview dashboard, searchable and filterable events and detailed event information.
- Severity, category, action and result classifications.
- User, role, session and administrator-privilege activity.
- Plugin, theme and WordPress Core changes.
- Post, page, supported custom post type and optional comment activity.
- Selected WordPress and Hard Guard Security setting changes.
- Alert rules with thresholds, grouping and cooldowns.
- Severity-specific retention.
- CSV and JSON export with optional IP masking.
- Protection against spreadsheet-formula injection and secret/credential redaction.
- Dedicated login/IP-block statistics, trends, suspicious-IP ranking and active lockout details.
- Aggregated WordPress Multisite network view.
- Read-only Active Sessions view, loaded on demand.
- Optional monitoring of unexpected administrator-account changes detected from the local database.
- On-demand Live Traffic: resolved visitor IP, guest or logged-in status, page path, browser/device and last activity while an authorized administrator watches the tab. No permanent Live Traffic history is kept.

### Application Password management

Control and monitor native WordPress Application Passwords used by REST API clients, integrations, scripts and external applications.

- Global and role-based Application Password policies.
- Central credential inventory with inactive-credential filtering.
- Individual credential revocation and revocation of all credentials for a selected user.
- Optional inactivity cleanup.
- Alerts for credential creation, revocation, first use, new-IP use and failed authentication.
- Credentials blocked by policy remain stored but cannot authenticate until policy allows them again.
- Plaintext Application Password values and password hashes are never stored in Hard Guard Security logs, emails or exports.

### Malware Scanner

Hard Guard Security combines static behavioural heuristics, local malware signatures and contextual evidence to inspect WordPress files and selected database content. Findings are diagnostic indicators requiring administrator review, not proof of infection or code execution.

#### Behavioural Heuristics Engine 4.4.2

- Hybrid detection using **65 exact SHA-256 signatures and 22 PHP structural fingerprints** (87 local indicators in this build).
- Bounded PHP token analysis, suspicious execution-chain and request-controlled execution indicators, obfuscation review and selected persistence patterns.
- Static, limited correlation of related local PHP files and known loader signatures.
- Detection of selected webshell and backdoor indicators, hidden PHP in static/media files, executable files in uploads and double-extension files.
- Review of eligible embedded PHP in text files, selected Bash/Python indicators and suspicious `.htaccess` directives during supported scans.
- Unexpected executable additions to WordPress Core directories.
- Contextual classification of reviewed findings without disabling general detection rules. Exact-path and verified-content checks are used where required; changed files and additional evidence retain standard assessment.
- No external malware-scanning API, automatic execution of inspected code or external signature subscription.

Structural fingerprints identify selected known code structures, not every variant of a malware family. Malware signatures are distinct from the separately downloaded vulnerability intelligence database.

#### Scan modes and reporting

- **Quick Scan**, **Full Scan**, **Custom Scan** and standalone **Database Scan**.
- Custom Scan supports recursive selection of Plugins, Themes, Uploads, `wp-admin`, `wp-content` and `wp-includes`. The `wp-content` scope includes eligible must-use plugins and other content files. Inactive plugins and themes are included. Custom Scan does not perform the vulnerability stage.
- **Manual** and **Automatic** Scanner modes. Automatic Full Scan interval: 1–365 days (default: 7 days).
- Automatic scans run in bounded WP-Cron batches, with advisory locking to prevent overlapping workers. Manual scans use batched AJAX processing with stop and resume controls.
- Next automatic scan status and warnings when WordPress cron spawning is disabled. Manual scan modes remain available in Automatic mode.
- Live 0–100% progress, current stage, checked-file count, findings count and current path.
- Live severity counters and filters for Critical, High, Suspicious, Low and Informational findings.
- Scan history with Manual/Automatic labels, per-scan cleanup and one-click history clearing while preserving quarantine and exact-hash ignore decisions.
- JSON report export with translated known finding reasons; separate file, database, vulnerability and outdated-component findings.
- Exact SHA-256 ignore rules, reviewed false-positive handling, administrator-password-protected quarantine and restoration.
- Optional high- and critical-severity notifications.
- Configurable directory exclusions; excluded content is outside malware scan coverage. Use exclusions with care.

#### Large-file protection and coverage reporting

Eligible large text/code files can be reviewed using bounded, overlapping windows rather than loading their entire contents into memory. The scanner verifies analysed content against file digests where applicable, records limitations and does not present unverified content as a successful whole-file analysis.

Coverage reporting distinguishes whole-file analysis, verified all-byte windowed analysis, partial or skipped content, unverified content, metadata-only entries, missing/unreadable files, pending items and exclusions.

- **Completed:** scheduled scan stages finished without recorded coverage failures. Metadata-only entries and exclusions still need to be considered when interpreting coverage.
- **Completed with large files:** verified windowed analysis examined all bytes of eligible large files, without other recorded coverage failures. Whole-file context may still be limited.
- **Completed with limitations:** the scan finished, but some content was not fully analysed or verified.
- **Incomplete:** the scanner could not complete or reconcile the required scan stages or coverage.

A completed scan is not a guarantee that a site is malware-free. Review coverage details and listed file paths, particularly for executable content that could not be fully analysed.

#### Database Malware Scanner

A separate, read-only malware review of selected WordPress database content.

- Standalone Database Scan checks database content without scanning files.
- Optional database review can be added to manual Quick, Full and Custom scans.
- Quick Scan database review checks the options table; Full, Custom and standalone Database scans additionally check post content and post metadata, using the site's configured table prefix.
- Context-aware behavioural review, bounded decoding of explicitly encoded data, selected persistence indicators and best-effort review of database triggers on WordPress user tables.
- Local signature matching for eligible complete stored values, including supported JSON strings and PHP-serialized string values and supported structured data.
- Findings are reported separately from filesystem findings. Sensitive content is handled locally; the scanner does not execute stored PHP or automatically modify or clean database records.

#### ZIP archive review (experimental)

Full and Custom file scans include bounded read-only review of eligible ZIP archives when the optional PHP `ZipArchive` extension supports the required read-only operations.

- Exact SHA-256 and supported PHP structural signature matching inside eligible archive members.
- Limited behavioural analysis of eligible PHP content, reported separately from signature evidence.
- Resource budgets, archive/member size limits and integrity checks; no extraction to disk or execution of member content.
- Encrypted archives, nested archives, RAR/7z and unsupported or oversized content are outside the current archive-content review scope.
- Missing ZIP support and incomplete archive review are reported as coverage limitations, not automatically as malware.

Native ZIP integration still requires further validation. This is not a general-purpose archive antivirus scanner.

All inspected file and database content is analysed locally. Hard Guard Security never automatically deletes suspicious files or modifies inspected database records.

### Vulnerability Monitoring

Full and Automatic scans include a dedicated **Vulnerabilities & updates** stage for WordPress Core, installed plugins and installed themes.

- Separate `Vulnerable` and `Outdated` findings.
- The vulnerability database is not bundled in the plugin ZIP; a valid signed feed must be downloaded before known-vulnerability matching is available. Automatic database downloads are opt-in.
- Local matching against a signed Hard Guard threat-intelligence database.
- Signed feed verification using Ed25519.
- HTTPS-only database downloads with size limits, schema validation and fail-safe retention of the previous verified database.
- Automatic threat-database update scheduling and manual refresh controls.
- Local inventory matching for WordPress Core, plugins and themes, including active/inactive status.
- HGSA/CVE identifiers and advisory references when available.
- CVSS score and Critical / High / Medium / Low severity.
- Fixed-version information when available.
- Known-exploited indicators when available.
- Signed current-version index for WordPress.org Core, plugins and themes.
- Outdated detection prefers the downloaded version index and falls back to WordPress' existing local update cache only when a component is not covered.
- Vulnerable components may simultaneously be reported as Outdated.
- New/changed vulnerability state tracking prevents duplicate alerts for unchanged findings.
- Dedicated vulnerability/outdated counts in scan status, history, JSON exports and completion notifications.
- Consistency checks reconcile summary counters with stored findings before a scan completes.

**Privacy:** Hard Guard downloads the signed public database, but vulnerability matching is performed locally. Requests do not transmit the site URL, installed plugin/theme inventory, installed versions, file names, scan results or file contents to Hard Guard.

### WordPress Core file integrity

Compare security-relevant WordPress root, `wp-admin` and `wp-includes` files with official checksum data for the installed WordPress version and locale.

- Detect modified or missing WordPress Core files.
- Detect unexpected files directly in the WordPress root, `wp-admin` and `wp-includes`.
- Detect executable PHP-like files inside uploads.
- Preserve first-detected timestamps for unresolved findings.
- Report symbolic links separately.
- Read-only operation.

The Core check retrieves official checksum data using the installed WordPress version and locale. Website file contents are not uploaded to WordPress.org.

### WordPress.org plugin file integrity

- Compare eligible installed plugins against official exact-version WordPress.org checksum manifests, including multiple accepted checksums per file.
- Report modified, missing and unverified files without changing plugin contents.
- Plugins with a declared non-WordPress.org update source are not queried. An unavailable checksum manifest is reported as Unverified, not as evidence of malware.
- Requests use the plugin slug and installed version; local file contents and hashes are not sent for comparison.

### Verified File Repair

The **Tools → File Repair** interface allows authorized administrators to preview and manually restore eligible modified or missing WordPress Core and WordPress.org plugin files.

- Retrieve the official file corresponding to the installed version and verify it against the official checksum before writing.
- Retain one local rollback backup for supported files, with manual undo or discard controls.
- Requires appropriate update capabilities and direct writable filesystem access. Unsupported sources, themes and nonstandard locations are not repairable.
- No automatic malware cleanup or arbitrary file replacement. Back up the website before repair.

### Read-only file-permissions scan

Review important WordPress paths and recursively inspect Core, plugin and theme directories without changing `chmod` values.

- World-writable paths are reported as Critical.
- Group-writable paths, executable regular files, symbolic links and broadly readable `wp-config.php` configurations are reported as warnings.
- Results include localized status, item type and explanation text.
- Safe permission values remain dependent on server ownership, group membership, PHP handler and deployment model.

### Antispam protection

Protect native WordPress comments, WooCommerce reviews using the WordPress comment system, native WordPress registration, classic WooCommerce My Account registration and supported WooCommerce lost-password requests.

- Honeypot fields, signed timing tokens and JavaScript confirmation.
- Optional Math CAPTCHA for protected interactive forms, with Off, Always and Only for suspicious visitors modes.
- Separate per-IP rate limiting for supported WooCommerce lost-password requests. WooCommerce checkout and Store API registration are not intercepted.
- Submission rate limits and link limits.
- Phrase and safe wildcard rules plus email-domain rules.
- Local reputation data and heuristic language filtering.
- Configurable moderation, spam and rejection thresholds.
- Quarantine reasons, false-positive handling, statistics and retention controls.
- Digest emails and spam-outbreak alerts.
- Optional country filtering through the `country.is` API, including risk-score mode and strict allowlist/blocklist policies.
- Separate direct actions for detected languages outside the allowlist and unknown language.

Comment and registration content is analysed locally and is not sent to an external antispam service.

### GeoIP country access

Configure site-wide country access for requests processed by WordPress, including public pages, login, administration and API endpoints.

- Country blocklist and allowlist policies using ISO 3166-1 alpha-2 country codes.
- Country detection through the `country.is` IP-to-country API.
- Successful lookup cache: 24 hours; failed lookup cache: 10 minutes.
- Country-detection test before enabling a policy.
- IP and CIDR recovery exceptions.
- Administrator, WP-Cron and WP-CLI bypasses.
- Custom HTTP 403 page title, message and optional help link.
- Fail-open handling when a country cannot be determined.
- Emergency `wp-config.php` bypass.

The resolved visitor IP address is sent to `country.is` only when an enabled country rule requires a lookup.

### SSL and HTTPS diagnostics

Review selected SSL, HTTPS and browser-security settings from a dedicated administration page.

- PHP-based HTTPS redirects and managed Apache-compatible `.htaccess` redirects.
- Quick database mixed-content scan and deep front-end mixed-content scan.
- Same-host mixed-content repair.
- SSL certificate health checks and live security-header scans.
- HSTS configuration.
- Content Security Policy `upgrade-insecure-requests`.
- Permissions-Policy controls for camera, microphone, geolocation and payment features.
- MIME-sniffing protection, Referrer-Policy and frame protection.
- `X-Powered-By` removal.
- Apache and Nginx configuration examples.

SSL certificate and security-header diagnostics perform HTTP or TLS requests only to the administrator's own website.

### System hardening and data hiding

Reduce exposure of selected common WordPress endpoints and sensitive paths.

- Block XML-RPC access.
- Hide the anonymous REST Users API.
- Block public author enumeration and remove the native WordPress user sitemap.
- Protect selected sensitive files and disable directory indexes.
- Block direct PHP requests in uploads, with optional blocking in plugin and theme directories.
- Disable the built-in plugin and theme file editor.
- Suppress public PHP/startup-error display after WordPress loads without disabling error logging.
- Hide selected WordPress generator and discovery links.
- Optionally remove asset version query strings from public CSS and JavaScript URLs.
- Managed Apache-compatible `.htaccess` rules with HTTP 5xx loopback safety checks and automatic rollback.
- Daily Server Rules Integrity + Auto-Heal for Hard Guard-managed blocks, preserving unrelated rules.
- Upload Directory Shield: a second managed `.htaccess` protection layer directly inside uploads on Apache/LiteSpeed.
- Suspicious `.htaccess` review for selected dangerous PHP/CGI execution directives.
- Read-only check for the common default administrator login `admin`.
- Generated Nginx configuration examples for manual review and installation.

High-risk options should be enabled one at a time and tested on a staging website.

### Settings export and import

- Export creates a JSON file containing the plugin configuration and package version.
- Turnstile Secret keys and SMTP passwords are blanked before export.
- User authenticator secrets and recovery codes are not included.
- Import validates supported settings before saving and preserves the existing configuration when validation fails.
- For safety, import preserves destination-site secrets, disables direct `wp-login.php` blocking and does not automatically activate server-level System Tweaks.

### Notifications and SMTP

Security alerts can use the standard WordPress mail system or SMTP settings dedicated to Hard Guard Security.

Notifications can cover:

- Login lockouts, blacklist blocks and failed login attempts.
- Administrator logins.
- 2FA failures and recovery-code use.
- Application Password activity.
- Malware Scanner findings.
- Vulnerability findings and scan completion status.
- Audit Log alert rules.
- Antispam digests and outbreak alerts.

Global security emails use the WordPress site language; user-specific email 2FA messages use the recipient's WordPress language. SMTP settings affect only messages sent by Hard Guard Security and do not replace email delivery for the entire WordPress website. SMTP passwords are encrypted when Sodium or OpenSSL is available.

## Privacy-conscious operation

Hard Guard Security is primarily designed to operate locally and does not send telemetry, usage statistics, settings, scan results or personal data to the plugin author.

External connections are limited to features that require them. As with ordinary HTTPS requests, service providers may receive normal connection metadata, including the requesting IP address and request time:

- **Hard Guard signed vulnerability feed:** downloads signed threat-intelligence and version-index data. The request does not include the site URL, installed software inventory, installed versions, scan results, file names or file contents. Matching is performed locally.
- **WordPress.org:** Core and eligible plugin integrity checks retrieve official checksum information. Administrator-initiated File Repair requests official files by exact version, locale where applicable, plugin slug and file path. Local file contents and hashes are not sent for comparison.
- **country.is:** site-wide GeoIP access and Antispam country rules send the resolved visitor IP only when a lookup is required.
- **Cloudflare Turnstile:** communicates with Cloudflare only after an administrator explicitly enables and configures the feature.
- **Administrator-configured SMTP:** communication occurs only after an administrator configures SMTP.
- **PayPal:** contacted only after an administrator clicks the voluntary donation button; no PayPal scripts, images or tracking pixels load when a Hard Guard Security page is opened.
- **Administrator's own website:** SSL, redirect, mixed-content and security-header diagnostics make HTTP/TLS requests only to the configured website.

Hard Guard Security stores security data locally. Depending on enabled modules, this can include IP addresses, usernames, login results, event times, administrative actions, request paths without query strings, antispam incident details, file paths, checksums, database table/record identifiers, matched scanner rules and short escaped excerpts. Database malware review is performed only when an administrator requests it.

Active Sessions reads existing WordPress session metadata. Live Traffic uses temporary local state while an authorized administrator monitors the tab; visitors expire from the display after 75 seconds. Expired records are cleaned up during monitoring and scheduled cleanup, which can be delayed if WP-Cron is not running. Sensitive query parameters are redacted.

File Repair may retain the previous local file as a non-autoloaded database option until undo or discard. This backup may contain sensitive or malicious content and should be handled accordingly.

Known password, token, nonce, cookie, authorization and API-key fields are redacted before Audit Log storage. Plaintext Application Passwords and their hashes are not written to Hard Guard Security logs. TOTP secrets and SMTP passwords are encrypted when Sodium or OpenSSL is available; recovery codes are stored as one-way hashes.

WordPress personal-data export and erasure callbacks are registered under **Tools**. Matching Audit Log events are anonymized so non-personal security metadata can be retained.

## WordPress Multisite

Hard Guard Security supports WordPress Multisite. Authentication settings, plugin tables and data are maintained per site, while shared filesystem and server-level hardening settings are available only from the main site to an authorized network administrator.

The Audit Log can provide an aggregated network view across up to 100 sites.

## Languages

English is the source language. Separate translation catalogs are maintained for:

- Polish (`pl_PL`)
- German (`de_DE`)
- Spanish (`es_ES`)
- French (`fr_FR`)
- Italian (`it_IT`)

The administration interface follows the language selected in WordPress for the current user. Global security emails follow the site language, and user-specific 2FA messages follow the recipient's WordPress language.

The plugin ZIP does not bundle compiled translations. WordPress loads its language packs when available. Separate PO/MO/POT translation archives are maintained for development builds; an administrator may install the appropriate MO file in `wp-content/languages/plugins/` after backing up existing translations. WordPress.org language packs or `.l10n.php` files may take precedence. Translation availability and completeness depend on the installed catalogs.

## Requirements

- WordPress **7.0 or newer**.
- Declared `Tested up to` in the packaged WordPress readme: **7.1**. This is package metadata, not an independently verified compatibility claim.
- PHP **7.4 or newer**.
- JavaScript enabled in the browser for interactive administration tools and selected antispam checks.
- HTTPS strongly recommended.
- Apache, LiteSpeed or Nginx web server.
- Nginx server-level rules require manual configuration.
- PHP read access to WordPress files for scanning.
- Optional PHP `ZipArchive` for bounded ZIP malware review and archive-based File Repair fallback; the main file and database scanners do not require it.
- Filesystem write access is required for quarantine, eligible File Repair operations and managed server-rule features.
- Sodium or OpenSSL is recommended for encrypted secret storage.
- Outbound HTTPS access is required for the signed Hard Guard vulnerability feed, WordPress.org checksum services and `country.is` lookups when the corresponding features are used.
- Email-based 2FA and security notifications require working WordPress mail delivery or properly configured SMTP.

## Installation

1. Download the latest package from [GitHub Releases](https://github.com/endriu7777/WP-Hard-Guard/releases).
2. In WordPress, open **Plugins → Add New → Upload Plugin**.
3. Upload the Hard Guard Security ZIP and activate the plugin.
4. Open **Hard Guard Security → Settings** and review the security configuration. Select your preferred administration language in your WordPress user profile.
5. Configure trusted proxies before relying on forwarded client-IP headers.
6. Test email delivery before enabling email-based 2FA.
7. Store recovery codes outside WordPress.
8. Create a complete backup and test high-risk changes on a staging website whenever possible.

## Recent development updates

| Plugin version | Engine | Main change |
| --- | --- | --- |
| 1.18.14.64 | 4.4.2 | Contextual iframe detection and false-positive precision. |
| 1.18.14.63 | 4.4.1 | Directory protection file recognition and verified-content classification. |
| 1.18.14.62 | 4.4 | Expanded reviewed malware signatures and structural fingerprints. |
| 1.18.14.61 | 4.3.1 | Reviewed-finding reliability and separation of ZIP signature and heuristic evidence. |
| 1.18.14.60 | 4.3 | Stronger file-content integrity verification. |
| 1.18.14.59 | 4.2 | Expanded database signature review for structured stored values. |
| 1.18.14.58 | 4.1.1 | Additional reviewed signatures and combined token fingerprint processing. |
| 1.18.14.57 | 4.1 | Second structural fingerprint format and additional local indicators. |
| 1.18.14.55–56 | 4.0–4.0.1 | Experimental bounded ZIP signature and PHP behavioural review. |

See the packaged `changelog.txt` for detailed changes and limitations. Stop any running scans before updating and run a new scan after upgrading; existing scan history is not retroactively reclassified.

## Emergency recovery

Hard Guard Security provides a single-use emergency recovery URL and temporary `wp-config.php` constants for restoring access after a configuration problem.

Available recovery controls include disabling login hiding, 2FA, GeoIP enforcement, HTTPS redirect and login rate limiting/active lockouts. Recovery constants should be removed immediately after access is restored and the underlying configuration is corrected.

## Uninstallation and data cleanup

Deactivation keeps settings and stored data but clears the daily plugin cron hook and removes managed server rules where the configuration file is writable.

When **Delete all Hard Guard Security data during uninstall** is enabled, uninstall removes plugin options, transients, user metadata including 2FA data, network metadata, plugin database tables, logs, scan records and safely validated Scanner quarantine files.

## Important limitations

Hard Guard Security reduces selected security risks but does not guarantee complete protection against all attacks, vulnerabilities, configuration errors, compatibility problems or data loss.

The Malware Scanner, vulnerability monitoring and integrity tools are diagnostic. False positives and false negatives are possible. Signature matching is limited to known indicators, static heuristics do not constitute runtime protection, and resource limits can reduce analysis coverage. The vulnerability feed must be current and verified; unavailable coverage is not a clean result.

Full live WordPress/MySQL integration testing and independent malware detection validation of this development build remain pending.

Hard Guard Security is not a replacement for:

- Regular, tested backups.
- WordPress, plugin and theme updates.
- Secure hosting and server configuration.
- A web application firewall.
- Server monitoring.
- Malware removal performed by a security specialist.
- Professional incident response.
- An independent security audit.

Before changing login URLs, access rules, HTTPS settings, file permissions, quarantine state or hardening options, create a complete backup and test the configuration in a staging environment.

## Free and open-source edition

Hard Guard Security is a free and open-source repository edition. Every included feature is available to every user without payment, feature activation, a license key, a subscription, a trial period or usage quotas.

A voluntary PayPal donation option is displayed only on Hard Guard Security administration screens and in the plugin row. A donation does not unlock features, services, priority support or any other benefit.

## Community support

The free edition may receive installation guidance, basic configuration help, clarification of documented features and investigation of reproducible Hard Guard Security errors as the author's available time permits. No response time, service level or ongoing individual support is guaranteed.

Community support does not include custom development, website repair, malware removal, server administration, third-party plugin customization or emergency incident response. Support requests must never include passwords, recovery codes, API secrets or other confidential credentials.

## Project and author

**Author:** Andrzej Kupis  
**Downloads and releases:** https://github.com/endriu7777/WP-Hard-Guard/releases  
**Voluntary donation:** https://www.paypal.com/donate?hosted_button_id=PWTVTARRF9Q2A

wordpress.org: https://wordpress.org/plugins/hard-guard-security

Website: https://wp-hard-guard.ma7.eu/

## License

GNU General Public License v2 or later. See the plugin package for the complete license text and third-party notices.
