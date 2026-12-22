---
    title: Alpaca Backend Changelog
    description: Alpaca Backend Changelog
    orig-source: https://github.com/cosmoconsult/alpaca-api
---

# Alpaca Backend Changelog

All notable changes to the Alpaca Backend

## v1.69.0 (2026-12-22)

- Add support for custom Business Central server settings for GitHub containers through the `alpaca.customBcSettings` AL-Go setting
- Update dependency packages

## v1.68.0 (2026-12-15)

- Add support for deploying multiple artifacts (local uploads, Alpaca artifacts and Azure DevOps artifacts) into running Business Central containers asynchronously, with deployment status available through execution polling

## v1.67.0 (2026-12-14)

- Add support for passing a configured public IP prefix through to the SSH service when creating or updating Business Central containers with API-driven SSH enabled

## v1.66.0 (2026-11-30)

- Prefer the COSMO reporting entity from the user's Entra profile when determining the user namespace, falling back to the organizational unit entity when it cannot be mapped

## v1.65.0 (2026-11-24)

- Improve GitHub repository lookups by reusing repository data and user access already validated by repository listings, with access cache entries limited to 30 minutes

## v1.64.4 (2026-11-19)

- Fix issue where GitHub secondary rate limits were incorrectly treated as access denials and cached, causing users to be denied access to resources

## v1.64.3 (2026-11-18)

- Fix issue where GitHub repositories, including older repositories and templates, were missing from AL-Go repository lists because they were omitted from GitHub code search

## v1.64.2 (2026-11-18)

- Fix issue where GitHub repository access checks did not handle SSO authorization requirements, now returning a 403 error with the affected organization details

## v1.64.1 (2026-11-17)

- Fix issue where COSMO-specific default team settings, public board badges, anonymous badge access, and public-project policy were applied to non-COSMO tenants when onboarding Azure DevOps projects

## v1.64.0 (2026-11-16)

- Add support for configurable contact emails when creating containers for Azure DevOps and GitHub, inferring the email of the acting user when none is provided
- Add endpoint to list the verified email addresses of the current GitHub user

## v1.63.4 (2026-11-13)

- Fix issue where template updates of Azure DevOps repositories did not reach all relevant branches, including repositories still using `master`
- Improve error responses to report all failures and their underlying causes, including a warning about partial changes when updating multiple Azure DevOps branches

## v1.63.3 (2026-11-09)

- Add support for importing Azure DevOps project- and team-scoped dashboards, preserving their scope and allowing team dashboards to be assigned to an existing target team.

## v1.63.2 (2026-11-05)

- Fix issue where internal file downloads from containers could fail because the container was not ready yet

## v1.63.1 (2026-11-04)

- Implement container file downloads via the internal Kubernetes service

## v1.63.0 (2026-11-04)

- Add daily background cleanup of orphaned SSH secrets for Business Central containers that no longer have a matching app

## v1.62.0 (2026-11-04)

- Cache GitHub organization memberships to reduce repeated requests when discovering AL-Go repositories
- Improve resilience to cache outages (e.g. Redis) by falling back to the source and cleaning up stale cache entries

## v1.61.0 (2026-11-02)

- Improve performance of GitHub and Azure DevOps authentication by caching token validation in memory

## v1.60.0 (2026-11-02)

- Improve performance and reliability of GitHub and Kubernetes requests by reusing connections, applying a 30-second request timeout and limiting retries to three attempts

## v1.59.0 - v1.59.1 (2026-10-26)

- Reduce GitHub API calls by caching repository custom properties used for COSMO entity and customer account lookups
- Improve performance of Azure DevOps COSMO entity and customer account lookups by caching customer account assignments per organization

## v1.58.0 (2026-10-26)

- Improve AL-Go repository discovery by narrowing it with code search, reducing the number of settings lookups
- Add shortcut using the `bc-` prefix for COSMO non-template repository listings on GitHub

## v1.57.1 (2026-10-26)

- Fix issue where the schema update mode was not supported in container launch configurations

## v1.57.0 (2026-10-26)

- Isolate cache access per repository for GitHub App tokens
- Fix issue where the DisableCertValidation option was not applied to attach and snapshot configurations in Container launch configurations

## v1.56.0 - v1.56.1 (2026-10-16)

- Improve API health checks

## v1.55.0 (2026-10-14)

- Add support for prerelease NuGet packages in artifact handling and NuGet feed selection
- Improve NuGet version and version range handling when validating artifacts

## v1.54.2 (2026-10-08)

- Fix issue where NuGet artifact availability validation in containers did not handle plain versions correctly for non-exact select modes

## v1.54.1 (2026-10-02)

- Fix issue where the AL-Go artifact version was applied for artifact selections that do not support a version in containers

## v1.54.0 (2026-09-30)

- Add contact email annotation to containers

## v1.53.0 (2026-09-29)

- Add support for Entra-issued Azure DevOps pipeline tokens
- Add caching for Azure DevOps token validation

## v1.52.0 (2026-09-25)

- Improve GitHub container AAD authentication by accepting email addresses as usernames and owners
- Prevent passwords from being returned in container information for AAD-authenticated containers

## v1.51.0 (2026-09-24)

- Convert FileBrowser share URLs to direct download URLs in container configurations

## v1.50.1 (2026-09-22)

- Convert License File from Filebrowser share links to direct download URLs

## v1.50.0 (2026-09-17)

- Add support for accessing containers owned by a GitHub username or verified email address, with stricter owner validation across GitHub and Azure DevOps

## v1.49.0 (2026-09-16)

- Improve GitHub authentication performance and reliability by caching successful token validations

## v1.48.0 (2026-09-15)

- Add automatic conversion of File Browser share URLs to direct download URLs in GitHub project configurations

## v1.47.0 (2026-09-10)

- Add ASP.NET Core 10 runtime support to the Alpaca API container image

## v1.46.0 (2026-09-08)

- Add support for configuring merge and squash commit titles and messages in GitHub `ALPACA_REPO_STANDARDS`

## v1.45.0 (2026-09-07)

- Add support for configuring licenses per BcArtifact in Azure DevOps `cosmo.json`

## v1.44.0 (2026-09-07)

- Add support for File Browser share links with nested paths

## v1.43.0 (2026-09-03)

- Add support for including removed work items when importing Azure DevOps backlogs

## v1.42.0 (2026-09-02)

- Add container creation timestamps to container information

## v1.41.1 (2026-09-01)

- Fix weekly BC artifact selection to use the version requested by AL-Go

## v1.41.0 (2026-08-31)

- Make startup probe extension additive

## v1.40.0 (2026-08-25)

- Add support for deploying Business Central app artifacts from NuGet and Azure DevOps sources into containers

## v1.39.1 (2026-08-25)

- Fix Kubernetes repository and owner label normalization to prevent workflow failures

## v1.39.0 (2026-08-17)

- Add comprehensive validation for BC artifact Select values and supported BC versions

## v1.38.0 (2026-08-13)

- Add support for adding existing standard fields to Azure DevOps work item layouts and associating behaviors with work item types

## v1.37.0 (2026-08-13)

- Add validation for NuGet artifacts when creating containers

## v1.36.0 (2026-08-12)

- Add support for legacy Azure DevOps extensions by maintaining both current and legacy service connections

## v1.35.3 (2026-08-12)

- Fix issue where Azure DevOps organization groups and users beyond the first result page were not returned

## v1.35.2 (2026-08-12)

- Avoid unnecessary CI/CD runs when automatically updating GitHub CODEOWNERS files

## v1.35.1 (2026-08-07)

- Fix issue with Azure Fileshare IP-Artifacts translated URL artifacts

## v1.35.0 (2026-08-06)

- Add support for assigning repository creators as CODEOWNERS when creating repositories from templates
- Avoid unnecessary CI/CD runs for documentation-only changes

## v1.34.1 (2026-08-04)

- Fix issue with Azure Fileshare IP-Artifacts

## v1.34.0 (2026-07-31)

- Add support to configure requiring up-to-date branches in Alpaca repository standards

## v1.33.0 (2026-07-30)

- Add support for deploying a development instance with differentiated leader election and configurable ingress path version prefixes
- Improve deployment configuration cleanup by removing unused resources

## v1.32.1 (2026-07-28)

- Fix File Browser artifact share URLs to use as download URLs

## v1.32.0 (2026-07-27)

- Add endpoint to retrieve AL-Go Build Modes for container creation

## v1.31.1 (2026-07-16)

- Fix incorrect Azure DevOps team example responses in OpenAPI documentation

## v1.31.0 (2026-07-16)

- Add support for setting the repository template in AL-Go projects

## v1.30.1 (2026-07-15)

- Fix issue where AL-Go bcArtifact version was incorrectly set when the artifact select mode is Current, NextMinor, or NextMajor

## v1.30.0 (2026-07-14)

- Add support for inheriting AL-Go app dependencies as NuGet artifacts in container configuration
- Improve NuGet artifact validation to support version ranges and enforce valid app ID naming for both GitHub and Azure DevOps

## v1.29.0 (2026-07-14)

- Extend GitHub repository filtering to include Business Central repositories based on name prefix and topics

## v1.28.0 (2026-07-13)

- Add owner and main owner information to container info

## v1.27.0 (2026-07-10)

- Add support for downloading container logs

## v1.26.0 (2026-07-10)

- Set main owner when cloning containers

## v1.25.0 (2026-07-07)

- Add support for configuring NuGet feed package version selection mode in AL-Go projects

## v1.24.1 (2026-07-06)

- Fix incorrect naming of the Azure DevOps dashboard import API endpoint

## v1.24.0 (2026-07-03)

- Add support for importing Azure DevOps dashboards

## v1.23.2 (2026-07-03)

- Fix duplicate container entry in OpenAPI example responses
- Add `podType` to container OpenAPI example responses

## v1.23.1 (2026-07-01)

- Fix issue where NuGet package download returned an incorrect error for non-existent packages

## v1.23.0 (2026-07-01)

- Add example responses to OpenAPI documentation for all API endpoints
- Improve code quality

## v1.22.0 (2026-06-30)

- Fix issue where wrong username was used for containers using AAD authentication
- Improve code quality

## v1.21.1 (2026-06-26)

- Add default value for app exclusion expression in `cosmo.json` container configurations

## v1.21.0 (2026-06-26)

- Add enum for Business Central countries for improved input validation

## v1.20.1 (2026-06-26)

- Revert dedicated namespace resolution for external GitHub collaborators

## v1.20.0 (2026-06-25)

- Improve namespace resolution for external GitHub collaborators

## v1.19.0 (2026-06-25)

- Add support for app exclusion expression configuration in `cosmo.json` and AL-Go settings

## v1.18.0 (2026-06-23)

- Improve handling of AL-Go single-project repositories to align with AL-Go standards

## v1.17.0 (2026-06-17)

- Add support for creating GitHub environments according to federated credentials

## v1.16.1 (2026-06-15)

- Fix issue where Azure DevOps app creation failed due to incorrect logo file path handling

## v1.16.0 (2026-06-12)

- Exclude COSMO customers flagged as "do not use" from customer account results

## v1.15.0 (2026-06-01)

- Add endpoints to create container database backups and convert backup files from `.bacpac` to `.bak` format

## v1.14.0 (2026-06-01)

- Enhance container clone function to support legacy containers

## v1.13.1 (2026-05-29)

- Add test libraries artifacts only for containers using a backup file

## v1.13.0 (2026-05-28)

- Add support for importing test libraries and apps based on `cosmo.json` and AL-Go settings

## v1.12.1 (2026-05-22)

- Fix issue where bcArtifact property overrides were not correctly applied for GitHub container requests

## v1.12.0 (2026-05-21)

- Add wildcard pattern matching support for GitHub AL-Go project configuration conditions
- Update AL-Go actions to v9.0

## v1.11.0 (2026-05-20)

- Use HTTP HEAD instead of GET when checking artifacts to avoid memory issues with large artifacts

## v1.10.1 (2026-05-19)

- Fix issue where container auto-stop time override was calculated incorrectly due to missing variable assignment when rounding

## v1.10.0 (2026-05-18)

- Add support for AAD authentication for GitHub container requests, including automatic resolution of the container username based on the user's verified emails

## v1.9.0 (2026-05-18)

- Fix incorrect AL-Go project identifier resolution for container requests

## v1.8.1 (2026-05-15)

- Fix incorrect Azure DevOps repository contribute permission check when updating CI/CD pipeline templates for a project

## v1.8.0 (2026-05-13)

- Add repository write permission check when updating CI/CD pipeline templates for a project

## v1.7.0 (2026-05-13)

- Add caching for AL-Go repositories in GitHub to improve response times

## v1.6.0 (2026-05-12)

- Add support for cloning an existing container

## v1.5.0 (2026-05-11)

- Add support for specifying a server instance name when creating GitHub OnPrem environments

## v1.4.0 (2026-05-06)

- Add support for creating GitHub repositories from custom AL-Go template repositories

## v1.3.2 (2026-05-05)

- Fix issue where on-premises deployments were not always configured to run on Windows with PowerShell

## v1.3.1 (2026-05-04)

- Fix issue where additional volumes were not mounted for Azure File Share artifacts

## v1.3.0 (2026-04-29)

- Add test-specific ruleset and codeCops in the `cosmo.json`

## v1.2.0 (2026-04-29)

- Add feature to publish artifacts that are dependent on the test app

## v1.1.0 (2026-04-28)

- Pass the GitHub workflow name instead of the ID to Kubernetes annotations and labels

## v1.0.1 - v1.0.3 (2026-04-27)

- Fix issue where required configuration values were missing from the deployment configuration
- Fix issue where NuGet package metadata failed to load

## v0.99.1 (2026-04-23)

- Fix issue where AL-Go deployment process used incorrect version format when triggering deployment workflows

## v0.99.0 (2026-04-22)

- Disable user path restriction for AL file operations in Business Central 27+ containers

## v0.98.0 (2026-04-21)

- Add support for passing the license file URL to Business Central dev containers when configured in AL-Go repository settings

## v0.97.2 (2026-04-21)

- Fix issue where GitHub personal accounts were not supported when retrieving domain information

## v0.97.1 (2026-04-21)

- Fix issue where contribution hierarchy query was called incorrectly during Azure DevOps project onboarding

## v0.97.0 (2026-04-17)

- Add support for retrieving Azure DevOps feeds and artifacts with centralized caching across API instances

## v0.96.0 (2026-04-14)

- Add customer account assignment support for GitHub and Azure DevOps organizations

## v0.95.2 (2026-04-14)

- Fix issue where Business Central container launch configuration settings were required even when not applicable
- Add environment name setting for Business Central container launch configurations

## v0.95.1 (2026-04-13)

- Fix issue where client did not use organization-specific user identity

## v0.95.0 (2026-04-02)

- Add user-based access caching for fine-grained per-user cache access control
- Improve Business Central artifact property handling and overrides when creating containers
- Remove api-version query parameter from API documentation and generated API clients
- Redact Personal Access Tokens from error messages for improved security
- Update AL-Go to v8.3

## v0.94.0 (2026-03-27)

- Add support for additional folders in Business Central container requests

## v0.93.4 (2026-03-26)

- Fix issue where wrong multitenant setting was applied when creating Business Central containers with on-premises artifact type

## v0.93.3 (2026-03-19)

- Fix incorrect data type for BreakOnError in launch configuration

## v0.93.2 (2026-03-18)

- Enforce Project Collection Administrator permission for repository actions

## v0.93.1 (2026-03-16)

- Fix issue where API health checks did not use a retry-enabled HTTP client

## v0.93.0 (2026-03-11)

- Add support to create AL-Go environments without the direct commit option

## v0.92.1 (2026-03-05)

- Remove AL Object ID Ninja support

## v0.92.0 (2026-03-05)

- Add support for TestCaseSteps field in Azure DevOps work items

## v0.91.0 (2026-03-05)

- Improve user context handling across API services

## v0.90.0 - v0.90.1 (2026-03-04)

- Improve API health checks accuracy and reliability

## v0.89.1 (2026-03-03)

- Fix issue where container startup script URL was overridden when additional folders were configured

## v0.89.0 (2026-03-03)

- Add Helm secret support for AL Object ID Ninja configuration
- Improve Kubernetes health check reliability and performance

## v0.88.0 (2026-03-03)

- Add endpoint for retrieving AL Object ID Ninja configuration

## v0.87.2 (2026-03-02)

- Update Redis dependency
- Add Azure DevOps health check

## v0.87.1 (2026-02-26)

- Add support for bypass actors in required GitHub status check rulesets
- Improve picklist field creation and update handling when customizing Azure DevOps projects

## v0.87.0 (2026-02-26)

- Add new endpoint to retrieve a specific GitHub owner

## v0.86.1 (2026-02-25)

- Fix issue during creation of AppSource apps on Azure DevOps

## v0.86.0 (2026-02-24)

- Fetch metadata of NuGet package dependencies

## v0.85.1 (2026-02-20)

- Fix incomplete tests for serialization of octokit.net GitHub API calls

## v0.85.0 (2026-02-20)

- Optimized ruleset handling for required status checks
  - Use GitHub client of octokit.net for GitHub API calls
  - Add default status check `Pull Request Status Check`
  - Fix issue with insufficient permissions or GitHub plans for managing rulesets

## v0.84.5 (2026-02-17)

- Fix issue where wrong AutoStop information was returned

## v0.84.4 (2026-02-16)

- Fix issue on identifying guest users

## v0.84.3 (2026-02-12)

- Allow custom telemetry headers in CORS policy

## v0.84.0 - v0.84.2 (2026-02-16)

- Add support for guest users

## v0.83.0 (2026-02-12)

- Track client name and version of requests for better telemetry and analytics
- Remove obsolete endpoint `/AzureDevOps/NuGetFeedsConfig`

## v0.82.0 (2026-02-12)

- Add support for required status checks in Alpaca repo standards

## v0.81.3 (2026-02-11)

- Include the country code of a NuGet package in its title
- Internal improvements & refactorings

## v0.81.1 - v0.81.2 (2026-02-09)

- Fix issue where test cases were not imported correctly from the backlog
- Fix cache key problem during artifact file downloads

## v0.81.0 (2026-02-06)

- Add endpoint to create new Azure DevOps repositories
- Use dedicated PPI namespace for COSMO specific configurations

## v0.80.0 (2026-01-28)

- Replace internally used constant assembly name with app name

## v0.79.0 (2026-01-28)

- Add support for creating and managing on-premises GitHub environments

## v0.78.0 (2026-01-28)

- Read repository variables from config sync as fallback

## v0.77.0 (2026-01-27)

- Integrate and refactor endpoints from NuGet API:
  - `/NuGet/FeedsConfig`: Get NuGet feeds configuration for the current user
  - `/AzureDevOps/NuGetFeedsConfig` is obsolete now
  - `/NuGet/Feed/query`: Query a NuGet feed and get package list
  - `/NuGet/Package/{packageName}/download`: Download a NuGet package
  - `/NuGet/Package/{packageName}/metadata`: Get metadata of a NuGet package
  - `/NuGet/Package`: Create a NuGet package by uploading an app file
- Integrate and refactor related services and models from NuGet API
- Implement consolidation of BC NuGet packages (previously necessary on client side)
- Move from alpine-based image to Debian due to BcContainerHelper/ALtool dependency
- Updated to AL-Go v8.1
- Integrate caching for NuGet feed indexes, query results and packages metadata
- Always use memory streaming when downloading files (incl. NuGet packages)
- Add Kubernetes leader election for distributed pod coordination (e.g. cleanup tasks)

## v0.76.1 (2026-01-23)

- Change Kubernetes secret name for GitHub ConfigSync

## v0.76.0 (2026-01-22)

- Replace GitHub SecretSync with ConfigSync and support variables

## v0.75.0 (2026-01-22)

- Add distributed Redis cache shared between Alpaca API instances

## v0.74.1 (2026-01-12)

- Fix issue where the workflow specific settings file was not correctly used when creating a GitHub container for that workflow/settings

## v0.74.0 (2025-12-16)

- Add endpoint to retrieve NuGet feeds configuration

## v0.73.0 (2025-12-16)

- Add endpoint to retrieve secret sync status for GitHub

## v0.72.1 - v0.72.3 (2025-12-11)

- Read and pass licenseFile from cosmo.json correctly to the container
- Fix issue that prevented using AAD authentication when creating containers for Azure DevOps repositories
- Make properties in BC container request overridable from user input while also using a configuration

## v0.72.0 (2025-12-08)

- Upgrade to .NET 10 (incl. dependencies packages)
- Adapt to changes in OpenAPI & Swagger
- Support API paging when retrieving graph groups for an Azure DevOps organization
- Fix issue that the server address in the container launch configuration should not contain the server instance
- Review and streamline XML docs of all API endpoints
- Review and replace misleading API endpoints:
  - POST `/AzureDevOps/Backlog/{organization}/{project}/{sourceOrganization}/{sourceProject}` ->
  - POST `/AzureDevOps/Backlog/import` with request body
  - GET `/AzureDevOps/Branch/{organization}/{project}/{repository}/branches` ->
  - GET `/AzureDevOps/Branch/{organization}/{project}/{repository}`
  - GET `/AzureDevOps/Repository/{organization}/{project}/{repository}` ->
  - GET `/AzureDevOps/RepositoryConfig/{organization}/{project}/{repository}`
  - GET `/AzureDevOps/Repository/{organization}/{project}/{repository}/bcArtifacts` ->
  - GET `/AzureDevOps/RepositoryConfig/{organization}/{project}/{repository}/bcArtifacts`
  - marked the old endpoints as obsolete for now
- Add dedicated container endpoints with simplified models:
  - POST `/Container/Container` (generic endpoint remains unchanged)
  - POST `/Container/Container/azureDevOps`
  - POST `/Container/Container/gitHub`
  - POST `/Container/Container/standalone`
  - POST `/Container/Container/demo`
- BC Artifact properties are now overridable when creating a container

## v0.71.0 (2025-12-05)

- Rework for handling of trusted NuGet feeds

## v0.70.0 (2025-11-27)

- Add endpoint to retrieve Azure DevOps demo container configurations
- Add endpoint to create containers based on an Azure DevOps demo configuration
- Implement BcArtifact selection while creating containers for an Azure DevOps repository

## v0.69.0 (2025-11-19)

- Implement reading of AL-Go configuration settings

## v0.68.0 - v0.68.1 (2025-11-18)

- Add support for authentication with Azure management tokens
- Set default backend URL for COSMO users
- Update dependency packages

## v0.67.2 (2025-11-14)

- Set artifact defaults already when retrieving the configuration of an AL-Go project

## v0.67.1 (2025-11-11)

- Remove unnecessary Kubernetes label validation for branch names again

## v0.67.0 (2025-11-10)

- Add endpoints to retrieve the current user together with their type
- Retrieve the user profile from Graph API instead of Visual Studio API
- Additionally extract the COSMO domain of a user from its Graph profile
- Update dependency packages

## v0.66.0 - v0.66.1 (2025-10-30)

- Add endpoint to retrieve Azure DevOps pull requests
- Implement support to create containers based on a cosmo.json (Azure DevOps)
- Implement retrieval to read the container configuration from a cosmo.json (Azure DevOps)
- Streamline and reuse models from GitHub for Azure DevOps container configuration
- Implement translation and merge of ipArtifacts (Azure DevOps)
- Implement origin-based container request pre-processing
- Implement validation of URL and DevOps artifacts (Azure DevOps)
- Add endpoints to create and revoke PATs (Azure DevOps)
- Add support for authentication with Azure DevOps pipeline token

## v0.65.0 (2025-10-29)

- Add endpoint to update CI/CD of an Azure DevOps project
  
## v0.64.0 (2025-10-24)

- Improve error handling while migrating project to template process

## v0.63.0 (2025-10-22)

- Modify endpoint to receive container/image creation status to use bool flags for easy access in consuming Powershell

## v0.62.0 (2025-10-22)

- Add a ProjectHelper class to map GitHub workflow to container configuration

## v0.61.0 (2025-10-21)

- Update Snippet endpoints to return the whole commit message of a snippet as description in case there is no dedicated description

## v0.60.0 (2025-10-16)

- Add demo-containers configuration
  
## v0.59.0 (2025-10-14)

- Add Endpoint to get info about published and installed apps in the container

## v0.58.1 (2025-10-13)

- Improve error handling when reading Github project settings

## v0.58.0 (2025-10-09)

- Add endpoint for syncing GitHub secrets/variables to Kubernetes secret

## v0.57.0 (2025-10-08)

- Add Copilot instructions and support for GitHub workflow authentication

## v0.56.1 (2025-10-01)

- Fix issue where customizing a new project in a new organization causes an error while creating ChildTasksTemplates

## v0.56.0 (2025-10-01)

- Add endpoint to retrieve container configurations and prune obsolete ones
- Add support for the `ChildTasksTemplate` extension in the customizing function

## v0.55.1 (2025-09-26)

- Fix issue where trying to create a container for a branch containing non-alphanumeric characters caused an error

## v0.55.0 (2025-09-23)

- Internal improvements & refactorings
- Support AL-Go setting `assignPremiumPlan` for premium experience in Alpaca containers

## v0.54.0 (2025-09-17)

- Include areas when importing an Azure DevOps project backlog
- Update dependency packages

## v0.53.4 (2025-09-12)

- Fix issue where existing service connections were not correctly used when onboarding an Azure DevOps project

## v0.53.3 (2025-09-11)

- Fix issue that may have occurred when updating the Templates repository in an Azure DevOps project
- Enhance error handling when initializing Azure DevOps projects

## v0.53.2 (2025-09-10)

- Fix issue where the enterprise backend was not correctly used when creating or onboarding an Azure DevOps project

## v0.53.0 - v0.53.1 (2025-09-09)

- Add new endpoint to import the backlog of another Azure DevOps project
- Fix process retrieve for process customization

## v0.52.0 (2025-09-09)

- Adapt to AL-Go workflow inputs  
- Update dependency packages

## v0.51.0 (2025-09-02)

- Harmonize PowerShell execution within APIs

## v0.50.0 (2025-08-29)

- Add new container actions: get logs, execute scripts (DLL collection, base app preparation, restart NAV/BC server instance), retrieve event logs, and download files
- Implement script execution with async status tracking and WebSocket-based command execution in containers

## v0.49.0 (2025-08-28)

- Add endpoint for project creation
- Refactor Kubernetes label value validation and normalization
- Restore BcArtifact default values (were previously removed with [v0.46.1](#v0461-2025-08-07))
- Update dependency packages

## v0.48.1 (2025-08-14)

- Remove all forward and back slashes from the start and end of snippet group names

## v0.48.0 (2025-08-13)

- Introduce container type, add IDs to GitHub models

## v0.47.0 (2025-08-07)

- Add process customizations to configs

## v0.46.1 (2025-08-07)

- Fix containers always using default BC artifact values (e.g. country "w1")

## v0.46.0 (2025-08-07)

- Implement retrieval of process modifications based on namespace via tenantId

## v0.45.0 (2025-08-05)

- Changed repository for template type "AlpacaPTE" to "cosmoconsult/Alpaca-PTE-Template"

## v0.44.0 (2025-08-05)

- Add container functions and endpoints to create, update and delete (BC) containers

## v0.43.0 (2025-08-05)

- Update dependency packages
- Add customize function for Azure DevOps projects

## v0.41.1 (2025-07-14)

- Streamline some Azure DevOps and GitHub models, add Id properties
- Add tests for GitHub BranchService
- Update cache when changing the assigned entity of a GitHub repository
- Update dependency packages

## v0.41.0 (2025-07-10)

- Add organization and project to repository model
- Add more properties to branches model: organization, project, repository, isMineOrDefault
- Extend tests

## v0.40.2 (2025-07-09)

- Swagger: Don't require unique actionName/operationId per namespace but only per controller
- Swagger: Set the action name as the description of the operation

## v0.40.1 (2025-07-08)

- Move backendUrl retrieval (from variables, variable group and service connection) to dedicated endpoints
- Return default backendUrl on DevOps organizations/projects and GitHub owners/repositories (default backend is determined by Azure AD Tenant or GitHub owner)
- Add initial support for 4PS backend
- Improve caching for repository retrieval
- Set correct htmlUrl on repositories
- Return branch names without prefix
- Update dependency packages

## v0.40.0 (2025-07-07)

- Add dedicated endpoints for Azure DevOps Repositories and Branches

## v0.39.1 (2025-07-02)

- Add dedicated endpoint to retrieve the assigned entity of a GitHub repository again

## v0.39.0 (2025-07-02)

- Support specific backend per Azure DevOps project (defined in variable group or service connection)
- Check if the current user is a Project Collection Administrator when assigning a COSMO entity to a project
- Remove default values for BcArtifact to enable inheritance again

## v0.38.0 (2025-06-30)

- Improve repository retrieval & also include repositories where the user is only a collaborator
- Add Container namespace and endpoints to retrieve containers
- Add separate Azure DevOps authentication and connection
- Add endpoints to retrieve DevOps organizations, projects and their assigned entities
- Streamline entity handling between Azure DevOps and GitHub
- Streamline handling for Azure DevOps organizations/projects and GitHub owners/repositories
- Update dependency packages

## v0.37.1 (2025-06-10)

- Improve repository search

## v0.37.0 (2025-05-30)

- Remove backendUrl from repository configuration
- Setting a custom backendUrl is now done via the variable `ALPACA_BACKEND_URL` (on organization or repository level)
- Minor internal improvements
- Update dependency packages

## v0.36.0 (2025-05-22)

- Add additional properties to update GitHub repository settings from variable `ALPACA_REPO_STANDARDS`
- Update dependency packages

## v0.35.0 - v0.35.2 (2025-05-08)

- Add new endpoint to get the list of COSMO entities (together with the related office)
- Add new endpoint to assign a COSMO entity to a GitHub repository
- Automatically retrieve the assigned COSMO entity when getting a GitHub repository

## v0.34.0 - v0.34.1 (2025-05-02)

- Improve variable retrieval logic to enable overriding organization variables on repository level
- Enhance error handling when getting custom properties of a repository
- Update dependency packages

## v0.33.0 (2025-04-17)

- Enhance processing of scheduled background jobs
- Minor internal improvements

## v0.32.1 (2025-04-29)

- Remove optional route parameters and update XMLDoc generation

## v0.32.0 (2025-04-17)

- Update AL-Go

## v0.31.0 (2025-04-15)

- Update AL-Go

## v0.30.1 (2025-03-26)

- Fix search to return default branch of repositories

## v0.30.0 (2025-03-13)

- Adapt specification of release types due to changes in AL-Go [see #4263](https://dev.azure.com/cc-ppi/Self-Service/_workitems/edit/4263)
- Support specific backend per GitHub owner and pass backendUrl to be used to client [see #4264](https://dev.azure.com/cc-ppi/Self-Service/_workitems/edit/4264)

## v0.29.0 (2025-03-06)

- Automatically apply Alpaca repo standards configured in org variable on repo initialization

## v0.28.1 - v0.28.2 (2025-03-05)

- Fix Image build

## v0.28.0 (2025-03-05)

- Add endpoint to get the custom properties of a repo

## v0.27.0 (2025-02-26)

- Merge GitHub specific services, adapt structure and tests

## v0.26.0 (2025-02-26)

- Update dependency packages
- Remove duplicate GitHub endpoints
- Add tests for RepositoryService

## v0.25.0 (2025-02-15)

- Update dependency packages
- Internal improvements
- Add GitHub specific endpoints

## v0.24.0 (2025-02-06)

- Move to GitHub
- Update to AL-Go v6.3

## v0.23.0 (2024-12-10)

- Fix issue where slashes in the name of an AL-Go project caused an error [see #4180](https://dev.azure.com/cc-ppi/Self-Service/_workitems/edit/4180)
- Update AL-Go to version 6.1

## v0.22.0

- Add support for `alpaca.json` configuration

## v0.21.0

## v0.20.0

## v0.19.1

## v0.19.0

## v0.18.2

## v0.18.1

## v0.18.0

## v0.17.2

## v0.17.1

## v0.17.0

## v0.16.0

## v0.15.0

## v0.14.0

## v0.13.0

## v0.12.0

## v0.11.0

## v0.10.0

## v0.9.0

## v0.8.1

## v0.8.0

## v0.7.0

## v0.6.1

## v0.6.0
