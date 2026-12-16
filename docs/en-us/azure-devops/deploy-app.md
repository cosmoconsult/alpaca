---
    title: Deploy App
    description: Deploy App
---

# Deploy App

!!! info
    This documentation describes a new deployment approach based on YAML release pipelines. If you are looking for the classic release pipeline approach, which will be deprecated in the future, refer to the [create release pipeline](create-release-pipeline.md) documentation.

## Setup

In the COSMO Alpaca extension for VS Code, you can create release pipelines for your app.

1. In the extension, right-click the desired repository and select **Create Release Pipeline**.
1. Select the deployment type that matches your environment:
   - **SaaS**: For deploying your app to a SaaS environment.
   - **OnPrem**: For deploying your app to an on-premises environment.
   - **OnPrem-API**: For deploying your app to an on-premises environment through the Automation API.
1. Select the environments for automated deployment: **QA**, **UAT**, and **PROD**.
1. If you selected **SaaS**, enter the connection details: Entra Tenant ID, Client ID, and Client Secret.
1. After entering all required parameters, a new release pipeline is created.

After the pipeline is created successfully, complete these steps:

- A pull request is created in the repository to merge the release pipeline changes.
- Check and configure the required values in the **D365BC Deployment** variable group in Azure DevOps. This is mainly necessary when SaaS was not selected as the deployment type, as the connection information for the on-premises environment must be stored here.

### Variables

Each variable can be overridden for a specific stage by appending `.{EnvironmentName}` to the variable name. For example, `scope` becomes `scope.UAT`.

| Variable name | Used by deployment type | Description |
|-|-|-|
| <a id="DeploymentType"></a>DeploymentType | SaaS, OnPrem, OnPrem-API | Type of deployment or target environment. Available values are `SaaS`, `OnPrem`, and `OnPrem-API`. |
| <a id="DevopsPool"></a>DevopsPool | SaaS, OnPrem, OnPrem-API | Name of the Azure DevOps agent pool to use for the deployment. Example: `My Local Pool`; Default: `Azure Pipelines` |
| <a id="ArtifactFeed"></a>ArtifactFeed | SaaS, OnPrem, OnPrem-API | Name of the artifact feed to use for the deployment. Example: `MyFeed`; Default: Name of Project |
| <a id="PackageSource"></a>PackageSource | SaaS, OnPrem, OnPrem-API | Source of the package to be deployed. Available values are `upack`, `nuget`, and `pipeline`. |
| <a id="AppFilter"></a>AppFilter | SaaS, OnPrem, OnPrem-API | Filter for the apps to include in the deployment. Default: `*.app` |
| <a id="AppExcludeFilter"></a>AppExcludeFilter | SaaS, OnPrem, OnPrem-API | Filter for the apps to exclude from the deployment. Default: `*-*Tests*_*.app` |
| <a id="AppExcludeFilterPattern"></a>AppExcludeFilterPattern | SaaS, OnPrem, OnPrem-API | Filter pattern for the apps to exclude from the deployment. Default: `.*Tests_\d+.\d+.\d+.\d+.app` |
| <a id="ReleaseView"></a>ReleaseView | SaaS, OnPrem, OnPrem-API | Name of the environment-specific release view. After successful deployment to an environment, the package is promoted to this view. Example: `QA` |
| <a id="SyncMode"></a>SyncMode | SaaS, OnPrem, OnPrem-API | Synchronization mode for the deployment. Available values are `Add`, `Clean`, `Development`, `ForceSync`, `None`. See also [Sync-NAVApp - Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.dynamics.nav.apps.management/sync-navapp#-mode). |
| <a id="Environment"></a>Environment | SaaS | Name of the SaaS environment. Example: `Sandbox_UAT` |
| <a id="EntraTenantId"></a>EntraTenantId | SaaS | Entra Tenant ID for the SaaS environment. Example: `01234567-89ab-cdef-0123-456789abcdef`, `contoso.onmicrosoft.com`, or `contoso.com` |
| <a id="ClientId"></a>ClientId | SaaS | Client ID of the app registration for the SaaS environment. Example: `01234567-89ab-cdef-0123-456789abcdef` |
| <a id="ClientSecret"></a>ClientSecret | SaaS | Client secret of the app registration for the SaaS environment. |
| <a id="TargetVersion"></a>TargetVersion | SaaS, OnPrem-API | Defines the target version for an update. Available values are `Current version`, `Next minor version`, and `Next major version`. |
| <a id="ApiVersion"></a>ApiVersion | SaaS, OnPrem-API | Defines the version of the Automation API to use. Default: `v2.0` |
| <a id="Endpoint"></a>Endpoint | OnPrem, OnPrem-API | Endpoint URL for the on-premises environment. Example: `https://contoso.westeurope.cloudapp.azure.com:7048/BC` |
| <a id="ServerInstance"></a>ServerInstance | OnPrem, OnPrem-API | Server instance for the on-premises environment. Example: `BCProd` |
| <a id="Username"></a>Username | OnPrem, OnPrem-API | Username for the on-premises environment. |
| <a id="Password"></a>Password | OnPrem, OnPrem-API | Password for the on-premises environment. |
| <a id="ServiceTierDirectory"></a>ServiceTierDirectory | OnPrem | Directory of the service tier for the on-premises environment. Required if automatic detection is not possible or a different, specific directory is used. |
| <a id="ServiceTierVersionDirectory"></a>ServiceTierVersionDirectory | OnPrem | Directory of the service-tier version for the on-premises environment. Required if automatic detection is not possible or a specific, different version is used. |
| <a id="Scope"></a>Scope | OnPrem | Scope for the deployment. Available values are `Global` and `Tenant`. See also [Publish-NAVApp - Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.businesscentral.apps.management/publish-navapp#-scope). |
| <a id="Tenant"></a>Tenant | OnPrem | Business Central tenant name. Required for a multitenant environment. |

## Scenarios

### Upgrade from the classic release pipeline

If you previously used the classic release pipeline, you can create the new release pipeline and transfer the existing settings. After creating the new release pipeline, the existing settings are copied from the classic pipeline and can be adjusted if necessary.

Recommended procedure:

1. Deactivate the classic release pipeline to ensure that no conflicts occur with the new pipeline.
1. Create the new release pipeline and verify that all transferred settings are correct.
1. Test the new release pipeline to ensure that deployment works as expected.

!!! tip
    When upgrading, we recommend migrating all release pipelines within a project to ensure consistency and avoid conflicts.

## Create an app registration

[!INCLUDE [SaaS Entra Setup](../includes/saas-entra-setup.md)]

### Add a stage

To add another stage, repeat the normal process in the COSMO Alpaca VS Code extension and select the additional stage.

Then, update the stage in the pipeline definition (`.devops/release.yml`) and adjust `dependsOn` if necessary to define the dependencies between stages correctly.

Check and configure the required values for the new stage in the **D365BC Deployment** variable group in Azure DevOps.

### Change the target environment type

To change the deployment type after pipeline creation, update it in the pipeline variables:

1. In Azure DevOps, select the release pipeline. If it has never run, it will not be under **Recent** and must be found under **All**.
1. Select **Edit**, and then select **Variables**.
1. Set the `DeploymentType` variable to the desired value and select **OK**.
1. Select **Save** to save the change.

### Mixed targets

You can use different deployment types within one release pipeline. However, ensure that the corresponding variables and dependencies are configured correctly.

To configure a different deployment type for a stage, follow the same procedure as for changing the deployment type for the entire pipeline. Unlike the procedure described above, do not change the existing `DeploymentType` variable. Instead, create a new variable named `DeploymentType.<StageName>`, replacing `<StageName>` with the name of the corresponding stage—for example, `DeploymentType.UAT`.

### Different settings for a single stage

Every variable can be configured for a single stage by appending the stage name to the variable name. For example, `scope` can be defined for the **UAT** stage as `scope.UAT`.

If multiple release pipelines exist in a project, settings from the variable group can also be overridden for an individual pipeline by setting the corresponding values in the pipeline variables.

### Disable continuous deployment

To disable continuous deployment for a release pipeline, adjust the pipeline definition (`.devops/release.yml`) to set the trigger to `none`.

```diff
resources:
  pipelines:
    - pipeline: ci
      source: AppA
+       trigger: none
-       trigger:
-         branches:
-           include:
-             - main
-             - master
-             - release/*
  repositories:
    - repository: devops
```

### Get notifications for failed deployments

When a release pipeline is created, a permission group is also created for each selected stage. The groups are named `{Name of the Stage} - Stage Owner`. To receive notifications for failed deployments, add the desired users to the corresponding permission group.

1. In Azure DevOps, go to **Project Settings** > **Permissions**.
1. Find the permission group corresponding to the stage for which you want to receive notifications (for example, `UAT - Stage Owner`).
1. Switch to the **Members** tab of the permission group.
1. Add the desired users to this group.

### Define a manual approval

When a release pipeline is created, a permission group is also created for each selected stage. The groups are named `{Name of the Stage} - Approver`. To define a required approval, add the desired users to the corresponding permission group.

1. In Azure DevOps, go to **Project Settings** > **Permissions**.
1. Find the permission group corresponding to the stage for which you want to define an approval (for example, `UAT - Approver`).
1. Switch to the **Members** tab of the permission group.
1. Add the desired users to this group.

#### Disable a manual approval

To disable the need for a manual approval for a stage, disable it in the corresponding environment.

1. In Azure DevOps, go to **Pipelines** > **Environments**.
1. Select the environment corresponding to the stage you want to disable the required approval for.
1. Go to the **Approvals and checks** tab.
1. Find the **All approvers must approve** check.
1. Click the three dots next to it and select **Disable**.

### Define business hours

To avoid deployments while users are working, you can define business hours for each environment. This ensures that deployments are only allowed outside the specified working hours. A check is available for each environment, but it must be configured and enabled.

1. In Azure DevOps, go to **Pipelines** > **Environments**.
1. Select the environment for which you want to define business hours.
1. Go to the **Approvals and checks** tab.
1. Find the **Business Hours** check and click it.
1. Configure the working hours and days according to your requirements and save the changes.
   !!! note
       Make sure to configure the hours during which deployments are allowed, not the hours when your users work in Business Central.
1. Click the three dots next to it and select **Enable**.
