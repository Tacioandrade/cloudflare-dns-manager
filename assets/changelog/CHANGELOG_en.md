# Changelog

Project on GitHub: [https://github.com/Tacioandrade/cloudflare-update-dns/](https://github.com/Tacioandrade/cloudflare-update-dns/)

All notable changes to this project will be documented in this file.

## [2.2.0] - 2026-12-21
### Changed
- Updated the application's visual identity in response to the Play Store notification.

## [2.1.1] - 2026-11-13
### Added
- Added German, Arabic, Hindi, and Korean support in the interface, automatic and manual language selection, the READMEs, and the in-app version history.
### Fixed
- Fixed the MX and SRV DNS record types in the editor, adding the extra fields required to create and edit these records.
- Fixed the TXT record to automatically wrap unquoted content in double quotes when creating or editing, matching the Cloudflare web dashboard's behavior.

## [2.1.0] - 2026-10-19
### Added
- Added a DNS record actions menu to copy the address or value, duplicate, edit, or delete a record. Right-click offers the same actions in the system language.
- Added the option to add a new domain to one of the user's accessible Cloudflare accounts.
- Pending domains now show their assigned name servers, allow copying them, and can request a new activation check.
- The add-domain screen now warns that only accounts with at least one registered domain will be listed when the token does not have the `Memberships → Read` permission.
- Added search by name or ID to the account selection screen when adding a domain, including the `Ctrl+F` and `Esc` shortcuts.
- The option to add a domain is now shown only when the token has the appropriate permission to create zones.
- Improved the documentation for the permissions required to use the application.
### Fixed
- Reorganized the token guidance: the basic profile for existing zones uses Zone Edit and Cache Purge, while DNS Edit is part of the profile that adds domains and manages their DNS records.
- Fixed iOS/App Store publishing configuration, including app icons and metadata.
- Downgraded the Linux build's `deprecated-literal-operator` warning from a C++ dependency without disabling `-Werror` for other warnings.
- Moved local password creation and verification calculations to an isolate on native platforms, preserving compatibility with existing password hashes.
- Prevented simultaneous submissions during password setup, login, password changes, and reauthentication; failures now show feedback and allow another attempt.

## [2.0.11] - 2026-09-24
### Added
- Added batch deletion for DNS records, with selection by toolbar button or long press, detailed confirmation, and automatic list reload.

## [2.0.10] - 2026-09-16
### Fixed
- Allowed underscores and other valid DNS name characters in CNAME, MX, NS, and SRV record targets while preserving the defined size limits for DNS names and labels.

## [2.0.9] - 2026-09-05
### Added / Changed
- Standardized the Windows builder and project requirements on Flutter 3.38.10 across all platforms.
- Added a Cloudflare API Token setup tutorial to the home screen when no token is configured, including a creation link and the required permissions.

## [2.0.8] - 2026-08-28
### Added / Changed
- Added domain and DNS record totals to their respective list footers, including counts for A, CNAME, and TXT records.
- Added responsive footers matching the height and margins of the floating action buttons, preventing them from covering the last item on desktop, tablet, or mobile screens.
- Updated the Linux builder to Flutter 3.38.10, aligning it with `pubspec.lock` and the release pipeline.
- Added hover help text for DNS record proxy, edit, and delete actions.

## [2.0.6] - 2026-08-11
### Added / Changed
- Added an option to copy a DNS record from the list, with a pre-filled form and validation to prevent duplicate entries.
- Standardized the release pipeline on Flutter 3.38.10 for Linux, Windows, and macOS builds.

## [2.0.5] - 2026-07-29
### Security
- Added reauthentication using biometrics, device credentials, or the app password before viewing or copying the Cloudflare API Token in Settings.

## [2.0.4] - 2026-07-27
### Added / Changed
- Added daily update checks when opening the app on macOS, while keeping this feature disabled on iOS.
- Corrected the displayed application name on Android and in Web metadata to Cloudflare DNS Manager.
- Added a Docker option to generate the Android App Bundle (AAB) for publishing on the Google Play Store.
- Updated the Android build toolchain to Flutter 3.38.10, Android Gradle Plugin 8.11.1, and Gradle 8.14.
- Updated the Android API levels to minimum 24 and target 36, as required by the Google Play Store.

## [2.0.3] - 2026-07-24
### Added / Changed
- Added native support and build documentation for iOS and macOS.
- Added automatic macOS bundle builds in GitHub Actions for release commits.
- Updated network and Keychain permissions, public metadata, and Xcode product references.

## [2.0.2] - 2026-07-20
### Added
- Added a daily check for new versions through GitHub Releases when opening the app on Linux and Windows, with an option to disable it in Settings.

## [2.0.1] - 2026-07-19
### Added
- Added combinable filters by DNS record type and proxy status to the records screen, using the types enabled in Settings.

## [2.0.0] - 2026-07-14
### Added / Changed
- The domain list is now displayed progressively, as soon as each domain is received from the Cloudflare API, without waiting for all pages to finish loading.
- Added support for Portuguese, English, French, Spanish, Simplified Chinese, and Japanese, with persistent language selection and system language detection.
- Version history is now displayed in the language selected in the application.

## [1.1.4] - 2026-06-27
### Added / Changed
- Renamed the project from Cloudflare Update DNS to Cloudflare DNS Manager.
- Added the `Ctrl + N` keyboard shortcut to open the creation of a new DNS record.

## [1.1.3] - 2026-06-26
### Fixed
- Fixed a runtime bug in the Windows version related to the absence of the Microsoft Visual C++ Runtime.
- Fixed the project's CI/CD settings to publish only the changelog for the current version and package the Windows and Linux bundles inside the `cloudflare-update-dns` folder.

## [1.1.2] - 2026-06-26
### Added / Fixed
- Added validation of the content entered when creating and editing DNS records.
- Added IPv4 validation for `A` records and IPv6 validation for `AAAA` records.
- Added domain format validation for `CNAME`, `MX`, and `NS` records, without relying on a fixed TLD list.
- Added basic format validation for `SRV` records and non-empty content validation for `TXT` records.
- Fixed domain validation to reject IP addresses entered in `CNAME`, `MX`, `NS`, and `SRV` target fields.
- Fixed the creation of `TXT` records such as DMARC and DKIM by removing the improper submission of the `proxied` field for record types that cannot be proxied.
- The `Proxied` control is now displayed only for `A`, `AAAA`, and `CNAME` records.
- Adjusted the error message displayed when the Cloudflare API rejects the creation or update of a record.
- Enabled the project's CI/CD to automatically generate Windows and Linux applications.

## [1.1.1] - 2026-06-25
### Added / Fixed
- When the application opens, keyboard focus is placed on the password or biometric field, depending on the configured authentication type.
- Added the `Ctrl + F` keyboard shortcut to quickly open search in the domain and DNS record lists.
- Added the `ESC` keyboard shortcut to quickly close the search feature.
- Added the `ESC` keyboard shortcut to quickly close the DNS record creation/editing screen.
- Added the `ESC` keyboard shortcut to return to the domain list when on the DNS record creation/editing or settings screen.
- Implemented automatic login when the `Enter` key is pressed in the password field on the login screen.
- Implemented automatic saving of the DNS record when the `Enter` key is pressed in the subdomain and content fields during creation/editing.

## [1.1.0] - 2026-06-25
### Added
- Added documentation and build/test workflows for the Windows version.
- Added documentation and build/test workflows for the Linux version.
### Security
- Changed Cloudflare API Token storage to `flutter_secure_storage`, using each platform's native secure storage.
- Changed app password storage to a PBKDF2-HMAC-SHA256 hash with a random salt in secure storage, removing plaintext password persistence.
- Authentication sessions are now kept only in memory, requiring a new login when the application is reopened.
- Only non-sensitive settings, such as theme and DNS record types, are kept in `shared_preferences`.

## [1.0.8] - 2026-06-24
### Fixed
- Forced application logout when the app is closed and reopened, requiring a new login on all operating systems.

## [1.0.7] - 2026-06-24
### Added / Fixed
- Added support for light and dark themes with automatic detection of the operating system's configured theme.
- Added an option in Settings to choose between the system, light, or dark theme.
- Added Flutter native localization to display internal text, such as copy, paste, and select all, in the device language.

## [1.0.6] - 2026-06-24
### Added / Fixed
- Added CDN cache purge functionality for the selected zone on the DNS records screen.
- Documented the permissions required to use CDN cache purge with a custom Cloudflare Token.

## [1.0.5] - 2026-06-24
### Added / Fixed
- Changed first access to open the password creation screen directly, without requiring a default password or biometrics.
- Removed the username field from the login screen; access is now granted only with the registered password or biometrics.

## [1.0.4] - 2026-06-19
### Added / Fixed
- Added a DNS record type selector in Settings to filter which records the system loads.
- Added an in-app Changelog viewing screen.

## [1.0.3] - 2026-06-19
### Added / Fixed
- Implemented native biometric login support (Fingerprint / Facial recognition) with transparent and automatic fallback.
- Adjusted DNS domain editing to allow editing only the record's subdomain.

## [1.0.2] - 2026-06-18
### Added / Fixed
- Fixed the API integration logic to perform automatic pagination. The application now retrieves all domains and DNS records accessible to the token, bypassing Cloudflare's default limit of 20 records per page.
- Fine-tuned the interface and visual identity.
- Implemented a new logo and generated standardized icons (Android, iOS, and Web).

## [1.0.1] - 2026-06-18
### Fixed
- Resolved compatibility issues and fixed code for the native Android build.
- Adjusted Kotlin versions and NDK settings for reliable compilation.
- Changed the package identifier (Application ID) from the example default to the official corporate signature.

## [1.0.0] - Initial Release
### Added
- Basic system version.
- Complete DNS record management through the Cloudflare API.
- Ability to run locally in a browser or be packaged for Android using Flutter.
- Dynamic dark mode and modern interface.
