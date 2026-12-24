---
    title: Alpaca AL-Go Per Tenant Extension Template Changelog
    description: Alpaca AL-Go Per Tenant Extension Template Changelog
    orig-source: https://github.com/cosmoconsult/Alpaca-PTE
---

# Alpaca AL-Go Per Tenant Extension Template Changelog

All notable changes to the Alpaca AL-Go Per Tenant Extension Template

## v2.13.0 (2026-12-11)

- Updated to [AL-Go@v10.1](https://github.com/microsoft/AL-Go/blob/v10.1/RELEASENOTES.md)
- Updated to [Alpaca-Actions@v2.13.0](./alpaca-actions.md#v2130-2026-12-11)

## v2.12.0 (2026-11-19)

- Updated to [AL-Go@v10.0](https://github.com/microsoft/AL-Go/blob/v10.0/RELEASENOTES.md)
- Updated to [Alpaca-Actions@v2.12.0](./alpaca-actions.md#v2120-2026-11-19)

## v2.11.0 (2026-09-17)

- Updated to [AL-Go@v9.1](https://github.com/microsoft/AL-Go/blob/v9.1/RELEASENOTES.md)
- Updated to [AL-Go@v9.2](https://github.com/microsoft/AL-Go/blob/v9.2/RELEASENOTES.md)
- Updated to [Alpaca-Actions@v2.11.0](./alpaca-actions.md#v2110-2026-09-17)
- Add workflow "COSMO Alpaca - Update README" to update the README file based on projects and apps
- Fix issue with pull request workflow using the wrong ref to check for out-of-date AL-Go settings files on "pull_request_target" event

## v2.10.2 (2026-09-11)

- Updated to [Alpaca-Actions@v2.10.2](./alpaca-actions.md#v2102-2026-09-11)

## v2.10.1 (2026-07-28)

- Updated to [Alpaca-Actions@v2.10.1](./alpaca-actions.md#v2101-2026-07-28)

## v2.10.0 (2026-07-13)

- Updated to [Alpaca-Actions@v2.10.0](./alpaca-actions.md#v2100-2026-07-13)
- Fix issue with pull request workflow using the wrong ref to check for out-of-date AL-Go settings files

## v2.9.0 (2026-07-09)

- Updated to [Alpaca-Actions@v2.9.0](./alpaca-actions.md#v290-2026-07-09)
- Add workflow "COSMO Alpaca - Update Settings Files" to update AL-Go settings files
- Add check for out-of-date AL-Go settings files to build workflows
- Add update of AL-Go settings files to workflow "Update AL-Go System Files"

## v2.8.4 (2026-06-19)

- Updated to [Alpaca-Actions@v2.8.4](./alpaca-actions.md#v284-2026-06-19)

## v2.8.3 (2026-05-29)

- Updated to [Alpaca-Actions@v2.8.3](./alpaca-actions.md#v283-2026-05-29)

## v2.8.2 (2026-05-27)

- Updated to [Alpaca-Actions@v2.8.2](./alpaca-actions.md#v282-2026-05-27)

## v2.8.1 (2026-05-21)

- Updated to [Alpaca-Actions@v2.8.1](./alpaca-actions.md#v281-2026-05-21)
- Fix issue with missing input on scheduled runs of the update workflow

## v2.8.0 (2026-05-19)

- Updated to [Alpaca-Actions@v2.8.0](./alpaca-actions.md#v280-2026-05-19)
- Updated to [AL-Go@v9.0](https://github.com/microsoft/AL-Go/blob/v9.0/RELEASENOTES.md)
- Updated [AL-Go-OnPremise Deployer](https://github.com/akoniecki/AL-Go-OnPremise-Deployer/commit/2c10f5ba3f451c808f1b8a32d118cf266c19a645)
- Clean up project settings by removing unnecessary settings

## v2.7.0 (2026-04-29)

- Updated to [Alpaca-Actions@v2.7.0](./alpaca-actions.md#v270-2026-04-29)
- Improved context loading for Alpaca integration into AL-Go build workflow

## (2026-03-25)

- Updated to [Alpaca-Actions@v2.6.0](./alpaca-actions.md#v260-2026-03-24)
- Updated to [AL-Go@v8.3](https://github.com/microsoft/AL-Go/blob/v8.3/RELEASENOTES.md)

## (2026-02-04)

- Updated to [Alpaca-Actions@v2.5.0](./alpaca-actions.md#v250-2026-01-30)

## (2026-01-22)

- Updated to [Alpaca-Actions@v2.4.0](./alpaca-actions.md#v240-2026-01-19)
- Updated to [AL-Go@v8.1](https://github.com/microsoft/AL-Go/blob/v8.1/RELEASENOTES.md)

## (2025-11-05)

- Updated to [Alpaca-Actions@v2.3.2](./alpaca-actions.md#v232-2025-11-05)

## (2025-11-04)

- Updated to [Alpaca-Actions@v2.3.0](./alpaca-actions.md#v230-2025-10-29)
- Updated to [Alpaca-Actions@v2.3.1](./alpaca-actions.md#v231-2025-11-04)

## (2025-10-28)

- Updated to [AL-Go@v8.0](https://github.com/microsoft/AL-Go/blob/v8.0/RELEASENOTES.md)
- Updated to [Alpaca-Actions@v2.2.0](./alpaca-actions.md#v220-2025-10-28)

## (2025-09-04)

- Added support for multiple projects with dependencies
- Changed runner to ubuntu-latest for all custom jobs
- Changed shell to pwsh for all custom jobs

## (2025-08-05)

- Added update of AL-Go system files after all app creation workflows
- Added support for multiple independent projects
- Refactored scripts of custom workflow jobs as actions in repository Alpaca-Actions
- Refactored handling of Run-AlPipeline overrides

## (2025-07-23)

- Fix issue where the error messages of the attempts to publish an app resulted in confusing annotations

## (2025-07-02)

- Fix issue where the container configuration was not correctly used from the source branch of the pull request

## (2025-06-30)

- Fix bug where only the last attempt to publish a app logged the error message

## (2025-06-23)

- Update AL-Go System Files

## (2025-06-18)

- Update AL-Go System Files

## (2025-06-06)

- Include OnPrem deployment script from https://github.com/akoniecki/AL-Go-OnPremise-Deployer

## (2025-06-05)

- Update AL-Go System Files

## (2025-06-02)

- Update AL-Go System Files

## (2025-05-30)

- Refactor Alpaca API functions module
- Support setting a custom backendUrl using the variable `ALPACA_BACKEND_URL` (on organization or repository level)
- Remove dedicated GitHub Authorization Header for Alpaca container requests

## (2025-05-16)

- Update AL-Go System Files
- Move and refactor Update COSMO Alpaca system files to a dedicated GitHub action

## (2025-05-07)

- Fix bug where pre-configured artifacts were not correctly placed in compiler folder
- Add BcContainerHelper setting `doNotRemovePackagesFolderIfExists` to AL-Go settings (next to the related setting `useCompilerFolder`)

## (2025-04-29)

- Fix bug where pre-configured apps were not considered for compilation

## (2025-04-25)

- Update AL-Go System Files
- Set w1 as default country
- Improve default AL-Go settings

## (2025-04-16)

- Add default Alpaca backend URL
- Add basic alpaca.json configuration
- Update AL-Go System Files

## (2025-04-15)

- Update AL-Go System Files

## (2025-03-03)

- Update AL-Go System Files

## (2025-02-05)

- Skip dependency app install, because they are already installed in container

## (2025-02-03)

- Get artifacts for compiler folder

## (2025-01-31)

- Fix path of .alpaca folder for multi project repositories

## (2025-01-30)

- Fix template url and naming of custom jobs
- Add update logic for .alpaca directory
- Update from AL-Go template

## (2024-10-30)

- Initial release
