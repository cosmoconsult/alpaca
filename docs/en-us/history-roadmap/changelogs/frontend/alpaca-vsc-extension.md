---
    title: Visual Studio Code Extension Changelog
    description: Visual Studio Code Extension Changelog
    orig-source: https://github.com/cosmoconsult/alpaca-vsc-extension
---

# Visual Studio Code Extension Changelog

All notable changes to the Visual Studio Code Extension

## v1.34.0 (2026-12-15)

- Deploy local, NuGet, and Azure DevOps artifacts from a single view with selectable targets and deployment settings.
- Show installed apps below running containers.

## v1.33.1 - v1.33.2 (2026-11-19)

- Fix loading newsletters in **Alpaca Home** when using VS Code for the web.
- Fix loading the changelog in **Alpaca Home** when using VS Code for the web.

## v1.33.0 (2026-11-19)

- Read COSMO Alpaca newsletters directly in **Alpaca Home**, with subtle unread indicators and one-time notifications for new editions.
- Improve **Alpaca Home** readability and navigation.

## v1.32.1 (2026-11-17)

- Offer a **Sign in with SSO** action when GitHub requires organization SSO authorization.

## v1.32.0 (2026-11-16)

- View and change a container's contact email from its details and context menu. Choose a verified account email or enter a valid custom address, and set a dedicated default contact email for new containers.

## v1.31.0 (2026-11-11)

- Use organization-scoped Azure DevOps personal access tokens when creating containers.

## v1.30.1 (2026-11-06)

- Add support for importing Azure DevOps project- and team-scoped dashboards, preserving their scope and allowing team dashboards to be assigned to an existing target team.

## v1.30.0 (2026-11-05)

- The GitHub Pull Requests extension is now optional and starts only when needed, so it no longer delays or prevents COSMO Alpaca from starting. GitHub pull request actions offer installation when needed and fall back to the browser if the extension is unavailable.

## v1.29.1 (2026-10-29)

- Fix launch configurations that use a schema update mode.
- Show a notification after extension updates instead of automatically opening Alpaca Home. Use the notification's Open Changelog button to see what's new.

## v1.29.0 (2026-09-30)

- Add CICD and Pull Request Build workflow options when creating containers
- Add action to download the latest version of a NuGet package or Azure DevOps artifact

## v1.28.2 (2026-09-24)

- Always show the toolbar buttons (e.g. refresh) even when they are moved to another view container or panel

## v1.28.1 (2026-09-21)

- Display the correct origin label for GitHub and Azure DevOps containers when both are shown together

## v1.28.0 (2026-09-17)

- Group containers by origin in the container tree view based on the new setting `cosmo-alpaca.visibility.groupContainersByOrigin` (enabled by default)
- Improve container owner changes

## v1.27.0 (2026-09-03)

- Add an option to include removed work items when importing an Azure DevOps backlog

## v1.26.0 (2026-09-03)

- Show a warning badge on containers that are older than 1 year

## v1.25.1 (2026-09-03)

- Add support for deploying a NuGet or Azure DevOps Artifacts package directly to a container without selecting a specific version (deploys the latest version)

## v1.25.0 (2026-08-25)

- Add support for deploying NuGet and Azure DevOps Artifacts package versions directly to containers from their tree views

## v1.24.1 (2026-07-30)

- Fix minor issues in the async quick pick and simplify it (e.g., for template selection on repository creation)

## v1.24.0 (2026-07-27)

- Add build mode selection support for GitHub container creation through a dedicated action

## v1.23.0 (2026-07-16)

- Add support for changing the AL-Go repository template

## v1.22.0 (2026-07-13)

- Display the owner(s) and main owner of a container

## v1.21.0 (2026-07-10)

- Add support to download logs of a running container

## v1.20.0 (2026-07-06)

- Add an Azure DevOps action to import dashboards from another team or project

## v1.19.1 (2026-07-03)

- Internal improvements

## v1.19.0 (2026-07-01)

- Improve multi-backend support for language model tools
- Exclude labels from selection dialogs that let you pick a child item from a tree

## v1.18.0 (2026-06-26)

- Add an actual selection dialog to choose the BC country when creating a container (with version and country selection)
- Pre-select the first container configuration when creating a container to improve usability

## v1.17.0 (2026-06-25)

- Streamlined and refactored selection dialogs; additionally the first item is no longer pre-selected, preventing accidental selection

## v1.16.0 (2026-06-18)

- Add support for creating GitHub Environments with federated authentication

## v1.15.0 (2026-06-12)

- Use the repository name in the UI for single-project AL-Go repositories
- Customer accounts and entities are now shown in alphabetical order in the selection lists
- Fix downloading packages from organization-scoped Azure DevOps artifact feeds

## v1.14.0 (2026-06-03)

- Pre-fill the container name prompt with the branch name when the "Prefix container name with branch" setting is enabled
- Add "Create Pull Request" action to Azure DevOps branches and Pull Requests label
- Add browser fallback for GitHub's "Create Pull Request" action when no local Git repository is available
- Fix "Create Pull Request" for GitHub branches not checked out locally (fetches and checks out the branch after user confirmation)

## v1.13.0 (2026-06-01)

- Add action to create a backup of a container's database
- Add action to convert a `.bacpac` backup file to a `.bak` backup file

## v1.12.0 (2026-06-01)

- **COSMO-only**: Make entity and customer assignment on project/repository creation optional, and add "Later" option to the prompt to allow skipping the assignment (assignment is required before creating an app at the latest)

## v1.11.0 (2026-05-22)

- Add action to allow creating a container with version and country selection

## v1.10.0 (2026-05-19)

- Show a notification when a container's autostop is less than 1 hour away, with a "Postpone 1h" option to delay the shutdown

## v1.9.0 (2026-05-13)

- Add highlight for GitHub repositories with missing/invalid AL-Go settings

## v1.8.0 (2026-05-12)

- Add authentication scope to request access to the user's profile on GitHub

## v1.7.0 (2026-05-12)

- Add action to clone a container by creating a new container based on an existing one

## v1.6.0 (2026-05-11)

- Require the name of the BC server instance when creating on-premise GitHub environments

## v1.5.0 (2026-05-08)

- Automatically stop container health checks when the status could not be retrieved multiple times

## v1.4.0 (2026-05-07)

- Add refresh button to the template picker for repository creation to reload custom AL-Go GitHub templates

## v1.3.0 (2026-05-07)

- Add support for repository creation with custom AL-Go GitHub templates of the same owner

## v1.2.0 (2026-05-07)

- **COSMO-only**: Propose entity and customer assignment on project/repository creation

## v1.1.0 (2026-04-30)

- Show packages view also in functional mode
- Show prominent inline actions in context menus for all tree view elements as well
- Add UI action to toggle the visibility of pull requests between all pull requests and only pull requests created by the current user
- Fix issue where loading NuGet feeds or packages could result in a 401 Unauthorized error

## v1.0.0 (2026-04-24)

- Move extension out of preview
- Add support for browsing Azure DevOps artifact feeds and downloading packages

## v0.83.2 (2026-04-24)

- Fix incorrect version used in AL-Go deployment process, and add handling for multiple release versions

## v0.83.1 (2026-04-15)

- Fix missing quotes in the container terminal logic

## v0.83.0 (2026-04-14)

- Add customer assignment action for Azure DevOps organizations and GitHub repositories

## v0.82.2 (2026-04-14)

- Fix issue where request types were incorrectly imported for API operations without parameters after removing the api-version parameter
- Fix launch.json issue for launch configurations that are not generated via Alpaca extension

## v0.82.1 (2026-03-27)

- Fix issue where the custom configuration option for container startup script URL wasn't applied correctly

## v0.82.0 (2026-03-27)

- Add custom configuration option for container startup script URL

## v0.81.0 (2026-03-24)

- Add action to create GitHub Projects directly within the Projects tree view

## v0.80.0 (2026-03-19)

- Improve prompt to disable certificate verification in container launch configurations for macOS
- Fix issue where the communication with the pre-release version of the AL language extension didn't work correctly

## v0.79.0 (2026-03-16)

- Update README

## v0.78.0 (2026-03-11)

- Add directCommit prompt when incrementing the repository version or creating an environment on AL-Go

## v0.77.1 (2026-03-10)

- Add workaround for unsupported embedded iframes on **Alpaca Home** when using the web version of VS Code (e.g. vscode.dev)

## v0.77.0 (2026-03-10)

- Fix issue when switching between Azure tenants and retrieving authentication session for the new tenant
- Add multi-language support for **Alpaca Home** (English and German)

## v0.76.0 (2026-03-10)

- Identify the repository of the current workspace and automatically locate and expand the corresponding tree view elements
- Show **Alpaca Home** status tab by default
- Automatically select the changelog tab after extension updates
- Update Git extension dependency
- Update dependency packages

## v0.75.2 (2026-03-05)

- Removing prompt for AL Object ID Ninja (see https://www.linkedin.com/posts/lippertmarkus_al-object-id-ninja-an-apology-a-decision-activity-7435372024526520320-npx3)

## v0.75.0 - v0.75.1 (2026-03-04)

- Integrate [COSMO Alpaca Status & Health](https://cosmo-ppi.westeurope.cloudapp.azure.com) dashboard into **Alpaca Home**
- Update support templates

## v0.74.0 (2026-03-03)

- Prompt for using Alpaca's AL Object ID Ninja backend

## v0.73.2 (2026-02-26)

- Prompting for the origin for demo/standalone containers and introducing an option to select a GitHub account for viewing packages.

## v0.73.1 (2026-02-25)

- Improve user type handling
- Add action to copy username for a container (in addition to password)
- Add copy actions for NuGet packages & versions:
  - Name
  - Alpaca artifact (JSON)
  - app.json dependency
- Introduce submenus for copy actions to improve usability

## v0.73.0 (2026-02-24)

- Reference new COSMO Docs URL
- Update Alpaca API client
- Update dependency packages

## v0.72.0 (2026-02-16)

- Update OpenAPI client generator and Alpaca API client
- Update dependency packages
- Fix a missing dependency when running the extension in a web context (e.g. vscode.dev)

## v0.71.0 (2026-02-12)

- Add headers with client name and version to all API requests for better telemetry and analytics

## v0.70.0 (2026-02-09)

- Add support for creating GitHub containers for the project AL-Go settings (workflow-independent)

## v0.69.0 (2026-02-06)

- Update dependency packages
- Add new action for creating Azure DevOps repositories

## v0.68.2 (2026-01-29)

- Fix issue where downloading a specific NuGet package version always downloads the latest version

## v0.68.1 (2026-01-28)

- Refine visibility conditions for actions in menu view/title

## v0.68.0 (2026-01-28)

- Add support for creating on-premises GitHub environments
- Improve language model tools registration to exclude disabled tools

## v0.67.0 (2026-01-27)

- Update Alpaca API client
- Implement package tree view
  - Retrieve NuGet feeds configuration from Alpaca API
  - Query feeds and list packages (incl. custom NuGet feeds)
  - Show metadata and dependencies of a package
  - Download packages by version and latest by platform
  - Download package directly to AL package cache
- Extend caching mechanism for tree views to better differentiate cached items per tree
- Minor improvements and refactoring
- Add new setting `cosmo-alpaca.customNuGetFeeds` to allow specifying custom NuGet feeds to be used additionally in the Packages view

## v0.66.1 (2026-01-16)

- Shorten language model tool names

## v0.66.0 (2026-01-15)

- Add new actions for GitHub PRs to open PR Webview in VS Code and checking out PRs directly

## v0.65.0 (2026-01-13)

- Add MCP tool support for using COSMO Alpaca actions via Copilot agents

## v0.64.1 (2025-12-12)

- Add search action at the top of all tree views
- Trigger built-in `list.find` functionality instead of custom search implementation

## v0.64.0 (2025-12-10)

- Show progress indicator while preparing container creation (e.g. when waiting for user inputs)

## v0.63.1 (2025-12-10)

- Fix issue where the container creation for an Azure DevOps branch didn't work

## v0.63.0 (2025-12-08)

- Update Alpaca API client and adapt changes
- Use dedicated container create endpoints
- Ask for BcArtifact properties (version, country, etc.) when creating a demo or standalone container
- Add search functionality for Azure DevOps and GitHub view

## v0.62.1 (2025-12-01)

- Don't ask for BcArtifact selection when creating standalone containers

## v0.62.0 (2025-11-27)

- Implement demo containers option for standalone containers
- Implement BcArtifact selection while creating containers for an Azure DevOps repository
- Update Alpaca API client

## v0.61.2 (2025-11-13)

- Improve API client caching to depend on token expiration

## v0.61.1 (2025-11-11)

- Add caching for user profile
- Update Alpaca API client

## v0.61.0 (2025-11-10)

- Remove token parsing and determine the user type via an API call
- Hide COSMO specific actions for non-COSMO users (e.g. entity assignment)
- Update Alpaca API client
- Update dependency packages

## v0.60.0 (2025-10-30)

- Update Alpaca API client and translations
- Add Azure DevOps PAT helper and related settings: `cosmo-alpaca.azureDevops.autoManagePATs`, `cosmo-alpaca.azureDevops.autoManagePATLifetime`
- Add action to create containers for an Azure DevOps repository (cosmo.json)
- Refactor container creation
- Add tree item to show Pull-Requests of an Azure DevOps repository
- Set strict order of labels below Repositories and Projects

## v0.59.0 (2025-10-29)

- Update dependency packages
- Add action to update CI/CD of an Azure DevOps project

## v0.58.1 (2025-10-02)

- Fix issue where containers created by a pipeline or workflow would show up as containers of the current user

## v0.58.0 (2025-10-01)

- Use Alpaca API to retrieve and prune container configurations

## v0.57.1 (2025-09-26)

- Fix issue where an expired Microsoft authentication token could be used

## v0.57.0 (2025-09-23)

- Update dependency packages
- Internal improvements

## v0.56.0 (2025-09-12)

- Improve stability of container health checks
- Internal improvements
- Display image building errors next to the container status
- Add dedicated support URLs for COSMO users

## v0.55.0 (2025-09-09)

- Add action to import the backlog of another Azure DevOps project
- Add action to onboard existing Azure DevOps projects for usage with COSMO Alpaca
- Update dependency packages

## v0.54.2 (2025-09-05)

- Remove dependency on GitHub Actions extension to improve stability when switching contexts

## v0.54.1 (2025-09-02)

- Fix an issue where a wrong authentication was reused from cache when switching views between GitHub and Azure DevOps

## v0.54.0 (2025-08-29)

- Migrate container execution and logging operations from Container API to Alpaca API
- Add new container actions: base app preparation, NAV/BC server instance restart and event log download
- Implement container selection functionality for operations that don't have a specific container context
- Internal improvements
- Update Alpaca API client
- Update README (add Azure DevOps features)

## v0.53.0 (2025-08-28)

- Add function to create projects

## v0.52.1 (2025-08-27)

- Fix issue when creating launch.json
- Fix SSH key permission error on Windows when opening terminal or file share ([related change](https://docs.cosmoconsult.com/en-us/cloud-service/alpaca/history-roadmap/changelogs/frontend/azdevops-vscode-extension.html#v1350-2025-07-22))
- Cache expiration is now configurable: `cosmo-alpaca.cacheExpirationHours` ([related change](https://docs.cosmoconsult.com/en-us/cloud-service/alpaca/history-roadmap/changelogs/frontend/azdevops-vscode-extension.html#v1360-2025-07-25))
- Update dependency packages

## v0.52.0 (2025-08-13)

- Move to new Alpaca-API endpoints & models

## v0.51.0 (2025-08-07)

- Update Alpaca API client
- Add function to customize Azure DevOps processes

## v0.50.1 (2025-07-24)

- Update Alpaca API client
- Update dependency packages

## v0.50.0 (2025-07-10)

- Fetch Azure DevOps repositories and branches from new Alpaca API endpoints
- Add action to clone an Azure DevOps repository
- Show Containers for Azure DevOps repositories and branches
- Update Alpaca API client
- Update dependency packages

## v0.49.0 (2025-07-09)

- Internal improvements
- Update API clients
- Update dependency packages

## v0.48.0 (2025-07-02)

- Support specific backend per Azure DevOps project
- Update API clients
- Internal improvements

## v0.47.0 (2025-06-30)

- Fetch Azure DevOps organizations and projects (and their assigned entities) from new Alpaca API endpoints
- Streamline entity handling between Azure DevOps and GitHub
- Streamline handling for Azure DevOps organizations/projects and GitHub owners/repositories
- Update API clients
- Update dependency packages

## v0.46.1 (2025-06-20)

- Fix issue where permissions weren't correctly set for SSH private key file on some Windows systems
- Update dependency packages

## v0.46.0 (2025-06-13)

- Add action to customize the process of Azure DevOps projects (based on the available customizations for the assigned COSMO entity)
- Update dependency packages

## v0.45.0 - v0.45.1 (2025-06-03)

- Implement VS Code Extension Telemetry

## v0.44.0 (2025-05-30)

- Streamline COSMO entity assignment for both Azure DevOps and GitHub
- Add commandPalette action to switch between view modes (functional/technical)
- Add support for custom backendUrl on GitHub repository level
- Update API clients
- Update dependency packages

## v0.43.1 (2025-05-15)

- Update the container status after changing the owner

## v0.43.0 (2025-05-14)

- Add action to change the owner(s) of a container (or share a container)

## v0.42.0 (2025-05-13)

- Add action to assign a COSMO Entity to a GitHub repository
- Update dependency packages

## v0.41.0 (2025-04-30)

- Allow to specify project name on AL-Go app creation (allows multi-project repos)
- Update dependency packages

## v0.40.2 (2025-04-03)

- Add multi-backend support for containers tree view
- Update dependency packages

## v0.40.1 (2025-03-28)

- Fix retrieving containers for a specific project/branch
- Fix typo in title of containers tree view
- Update dependency packages

## v0.40.0 (2025-03-14)

- Add handling of GitHub owner specific Alpaca backends
- Update API clients
- Several internal improvements

## v0.39.0 (2025-03-13)

- Adapt specification of release types due to changes in AL-Go

## 0.38.0 (2025-03-11)

- Several internal improvements
- Update API clients
- Update dependency packages

## 0.37.0 (2025-02-14)

- Update API clients
- Move to GitHub specifc endpoints of Alpaca API
- Update dependency packages

## 0.36.0 (2025-02-06)

- Update API clients
- Update dependency packages

## 0.35.1 (2025-01-27)

- Fix prefixes of support issues (bugs & feature requests)

## 0.35.0 (2025-01-22)

- Add actions to open status page links externally

## 0.34.0 (2025-01-22)

- Add **Alpaca Home** page to show the changelog and status information
- Remove unnecessary status bar items for username and Azure tenant
- Update dependency packages

## 0.33.0 (2025-01-10)

- Improve webview implementation
- After an update of the extension, the changelog will now be shown automatically
- Update translations
- Update dependency packages

## 0.32.0 (2024-12-09)

- Add optional setting to always show the container id (`cosmo-alpaca.visibility.alwaysShowContainerId`)
- Improve container status/health checks (esp. after restarts)
- Improve documentation of auto start/stop actions and settings
- Update dependency packages
- Update API clients

## 0.31.0 (2024-11-19)

- Fix visibility issue when switching to only show favorites
- Add additional container labels in the container tree view
- Add action to only show own branches (incl. default branches)
- Add multi-language support with translations for English and German
- Add action to open branch in browser
- Update dependency packages
- Update API clients

## 0.30.0 (2024-10-31)

- Support Alpaca-PTE template for AL:Go

## 0.29.0 (2024-10-30)

- Don't show all containers for projects beneath a branch

## 0.28.0 (2024-10-29)

- Support Azure DevOps in vscode.dev

## 0.27.0 (2024-10-18)

- New Azure Devops features:
  - show and assign COSMO entities
  - list branches
- Update dependency packages
- Update API clients
- Show all containers from all branches underneath the project

## 0.26.0 (2024-10-01)

- Fix missing container actions for technical users

## 0.25.1 (2024-09-26)

- Improve role selection for existing users

## 0.25.0 (2024-09-26)

- Sort treeview items alphabetically by name
- Update API clients
- Add simplified fullscreen views for functional roles with reduced actions, add walkthrough

## 0.24.1 (2024-09-25)

- Bundle VS Code Elements for webview

## 0.24.0 (2024-09-25)

- Preview: Add framework for future webview support in Alpaca

## 0.23.0 (2024-09-19)

- Add support to prune obsolete configurations of the vscode launch.json
- Split launch.json and terminal functions from container.ts
- Implement container tree view
- Add new action to create standalone containers
- Improve container creation
- Support GitHub containers based on a branch
- Update dependency packages
- Update API clients

## 0.22.0 (2024-09-03)

- Fix problem where part of a setting could be read as "AI" instead of "AL"
- Add support to clear existing symbols before downloading symbols from a container
- Add welcome page with view selection when opening the extension for the first time
- Refactoring and several internal improvements
- Update dependency packages
- Update API clients

## 0.21.0 (2024-08-13)

- Update API clients

## 0.20.0 (2024-07-31)

- Update API clients

## 0.19.0 (2024-07-29)

- Fix issue where "Create release" action wasn't displayed
- Hide container actions based on container state

## 0.18.0 (2024-07-26)

- Moved Launch.json creation/extension to k8s-api
- Add support to cache the container credentials and download symbols directly after successfully creating the launch.json
- Improved container status handling & health checks
- New actions:
  - rename container
  - set container auto start & stop mode
  - (un-)favorite accounts and repositories (stored in settings)
  - hide accounts and repositories (stored in settings)
- Refactoring and several internal improvements
- Fix an issue where canceling an input dialog was not handled correctly and didn't cancel the action [#3](https://github.com/cosmoconsult/alpaca/issues/3)
- Update dependency packages
- Update API clients

## 0.17.0 (2024-06-07)

- Updated README with more information

## 0.16.0 (2024-06-06)

- Improve caching: remember collapse state of tree items
- Refactoring and several internal improvements

## 0.15.0 (2024-06-04)

- List/create deployments and show deployment status
- List/create pull requests and show checks

## 0.14.0 (2024-05-17)

- More details for apps including app dependencies
- List branches
- Show/open releases & download release assets
- Environment management (list, create, delete)
- Action to deploy releases to one or multiple environments
- Create releases from branches

## 0.13.0 (2024-05-08)

- Disable caching for containers, refactor deletion

## 0.12.0 (2024-05-08)

- Show AL-Go apps underneath projects
- New actions:
  - Import apps into AL-Go repository
  - Init existing AL-Go repo for usage with COSMO Alpaca
  - Update AL-Go system files
  - Create release
  - Increment version number

## 0.11.0 (2024-05-03)

- Update API clients

## 0.10.0 (2024-05-03)

- Add code generation to automate & validate user inputs, responses & error messages
- Update API clients
- Improve caching
- Add action to create AL-Go app repositories
- Add AL-Go app creation workflow

## 0.9.0 (2024-03-22)

- Make extension more compatible with codespaces
- Update API clients
- UI/UX improvements - tree view, icons, favorites - Execute DLL collection asynchronously

## 0.8.3 (2024-01-18)

- Fix packaging issue
- Fix asynchronous view-based functions
- Add hidden action to refresh auth/login

## 0.8.0 (2024-01-18)

- Make extension work on the web version of VS Code
- Rework caching
- Improve waiting for IP address and SSH connection
- Remove sasToken
- Update dependency packages
- Update API clients

## 0.7.1 (2023-11-10)

- Add BCST restart after base app preparation

## 0.7.0 (2023-11-09)

- Base app preparation moves all extensions into dev scope

## 0.6.0 (2023-10-20)

- Initial release
