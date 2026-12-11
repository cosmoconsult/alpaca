---
    title: Alpaca AL-Go Actions Changelog
    description: Alpaca AL-Go Actions Changelog
    orig-source: https://github.com/cosmoconsult/Alpaca-Actions
---

# Alpaca AL-Go Actions Changelog

All notable changes to the Alpaca AL-Go Actions

## v2.13.0 (2026-12-11)

- Add partner telemetry for Alpaca Actions on successful and failed action runs
- Add action name property to partner telemetry of Alpaca Actions
- Improve log group handling so groups are always closed when errors occur while updating AL-Go settings files
- Fix issue where generated READMEs showed a broken logo for apps without a logo and redundant `./` in app folder links
- Fix issue where container startup log retrieval did not handle logs exceeding the initial line limit

## v2.12.0 (2026-11-19)

- Improve error handling for failing COSMO Alpaca artifact downloads
- Update settings check on initialization: deprecated `.alpaca/alpaca.json` configuration files now cause an error and the hyphen-prefix project directory check was removed
- Add validation of the types of COSMO Alpaca AL-Go settings
- Stop waiting for the COSMO Alpaca container when it stops or fails during startup
- Fix issue where generated README links were not rendered below the description

## v2.11.0 (2026-09-17)

- Add settings to add obsolete tags to AppSourceCop.json
- Add creation/update of AppSourceCop.json for test apps
- Add settings to use different code analyzers for test apps
- Add warning annotation for disabled translation feature before translation creation/testing
- Add action to update the README file based on projects and apps

## v2.10.2 (2026-09-11)

- Add redaction of sensitive information of COSMO Alpaca url artifacts (PATs, FileBrowser Share IDs, SAS Signatures)
- Add conversion of FileBrowser share urls to download urls for COSMO Alpaca url artifacts
- Fix issue with build workflows not using build mode to determine COSMO Alpaca url artifacts to download
- Fix issue with build workflows not publishing up-to-date project dependencies in container if an older version is already installed

## v2.10.1 (2026-07-28)

- Fix issue with token used for updating Alpaca system files

## v2.10.0 (2026-07-13)

- No changes

## v2.9.0 (2026-07-09)

- Add action to update AL-Go settings files
- Add setting to enforce conditional settings for build modes of the AL-Go organization settings (ALGoOrgSettings)
- Add setting to override the container startup scripts (for internal tests)
- Add setting to handle missing test executions
- Add XLIFF-Sync notes of issues found during translations test
- Add check to enforce pwsh (support for PowerShell 5 is deprecated)
- Add override for unpublishing apps from the container to suppress the unsupported feature
- Add automatic deactivation of external rulesets for unsupported AL compiler versions
- Add automatic installation of ALCops

## v2.8.4 (2026-06-19)

- Fix issue with installing apps in the container without sorting them by dependencies
- Fix issue with incorrect download of previous test app versions from trusted NuGet feeds

## v2.8.3 (2026-05-29)

- Fix issue with Url-artifacts that were missing a downloadable URL

## v2.8.2 (2026-05-27)

- Fix issue with uninstalling apps from the container

## v2.8.1 (2026-05-21)

- No changes

## v2.8.0 (2026-05-19)

- Add check for project names with the same hyphen-prefix
- Add support for downloading the previous version from trusted NuGet feeds for upgrade validation with AL-Go setting "alpaca.useNuGetFeedsForUpgrade"
- Add support for re-run of failed jobs by creating the container if missing

## v2.7.0 (2026-04-29)

- Add warning for unsupported AL-Go setting "additionalCountries"
- Add support to skip container creation for AL-Go projects with "doNotPublishApps"

## v2.6.0 (2026-03-24)

- Update documentation links
- Add support for Page Scripting Tests with COSMO Alpaca container
- Add check for expected workflow settings
- Add retry logic for COSMO Alpaca API requests
- Fix issue with incorrect warnings for missing translations folder and files
- Fix issue with missing errors thrown by pre-compilation for translations
- Fix issue with missing error on failing to get published apps of a COSMO Alpaca container

## v2.5.0 (2026-01-30)

- Replaced SecretSync with ConfigSync
- Add support for variables to ConfigSync
- Add check for deprecated config (alpaca.json) to Initialization
- Fix issues with missing directory ".alpaca" on updating system files
- Fix issues with missing error details on failing to create a container
- Fix issues with missing container cleanup after failing to create all containers
- Fix issues with getting app infos on publishing app to container
- Fix issues with case sensitivity of variable and secret names for ConfigSync

## v2.4.0 (2026-01-19)

- Added support for containers per buildMode
- Added translation creation on pre-compilation using XLIFF-Sync
- Added removal of finished containers after each build
- Refactored debug messages
- Refactored sync of secrets to the Alpaca backend
- Fix issues with container status checks
- Fix issues with error handling (missing error details & GitHub annotation overflow)
- Fix issues with url encodings

## v2.3.2 (2025-11-05)

- Fix issue where tests were not run in the container or could result in endless loops

## v2.3.1 (2025-11-04)

- Fix issue where AL-Go published wrong app versions in the container

## v2.3.0 (2025-10-29)

- Added new workflow to sync secrets to the Alpaca backend
- Moved all usages of the k8s api to the alpaca api

## v2.2.0 (2025-10-28)

- Fix issue with urls in AL-Go setting "installApps"
- Added support for Url-artifacts to directly reference app files
- Added support for all not already installed apps to be published in the container

## v2.1.0 (2025-09-04)

- Added support for multiple projects with dependencies

## v2.0.0 (2025-08-05)

- Refactored scripts for custom workflow jobs of repository Alpaca-PTE as actions
- Refactored handling of Run-AlPipeline overrides

## v1.0.0 (2025-06-23)

- Download AL-Go Helpers from microsoft/AL-Go-PTE@preview

## (2025-06-19)

- Update AL-Go Helpers
- Fix issue with GitHub Token when downloading template

## (2025-05-30)

- Adapt recent changes in AL-Go Actions

## (2025-05-27)

- Fix issue where the destination folder was not correctly set when updating files

## (2025-05-22)

- Improve handling of file updates and ensure compatibility with GitHub Actions environments

## (2025-05-16)

- Initial release: add UpdateAlpacaSystemFiles action
