Initial Setup
===
This is a one-time process on your development machine:

<!--
To install the last known good version:
Install-Module -Name Az -Scope CurrentUser -Repository PSGallery -Force -RequiredVersion 6.6.0
-->

1. [Install PowerShell 7.x.](https://github.com/PowerShell/PowerShell/releases/latest) This installs `pwsh.exe`.
2. [Install Azure PowerShell.](https://docs.microsoft.com/en-us/powershell/azure/install-az-ps)
   * To install:
     ```pwsh
     Install-Module -Name Az -Scope CurrentUser -Repository PSGallery -Force
     ```
   * To sign in:
     ```pwsh
     Connect-AzAccount
     ```
   * To check the latest installed version of Azure PowerShell:
     ```pwsh
     (Get-InstalledModule -Name Az -AllVersions).Version
     ```
   * To update Azure PowerShell:
     ```pwsh
     Update-Module -Name Az -Scope CurrentUser
     ```
   * If you ever need to uninstall Azure PowerShell (unusual), delete:
     ```
     %OneDrive%\Documents\PowerShell
     ```

Toolset Update
===
1. Create a new branch in your own fork.
2. Edit `$/azure-devops/create-1es-hosted-pool.ps1` and `$/azure-devops/provision-image.ps1` to make the changes/updates you want to make. Most changes will be merely updating version numbers which happens in `provision-image.ps1`.
   * Check [Azure VM spot pricing](https://azure.microsoft.com/en-us/pricing/details/virtual-machines/windows/) and the [internal price list](https://microsoft.sharepoint.com/teams/azureinternal/Pricing/SitePages/Home.aspx).
   * To find available VM sizes:
     ```pwsh
     (Get-AzVMSize -Location eastus2).Name | Sort-Object
     ```
   * To find available OS SKUs:
     ```pwsh
     (Get-AzVMImageSku -Location eastus2 -PublisherName MicrosoftWindowsServer -Offer WindowsServer).Skus
     ```
   * To compare [Windows Server 2022 update history](https://support.microsoft.com/en-us/help/5005454) with the latest available version:
     ```pwsh
     ((Get-AzVMImage -Location eastus2 -PublisherName MicrosoftWindowsServer -Offer WindowsServer -Skus 2022-datacenter-g2).Version | Sort-Object -Descending { [version] $_ })[0]
     ```
3. Run `$/azure-devops/create-1es-hosted-pool.ps1`. This should take approximately 40 minutes.
   * Update this page if the expected time seems to be consistently wrong.
4. Update `$/azure-devops/config.yml` to point to the new pool.
5. Update `$/README.md` to mention any new toolset/dependency versions.
6. Create/update a PR from your branch to microsoft/STL.
   * You must manually grant permission:
     1. Click **Details** for the STL-CI check.
     2. Click **View more details on Azure Pipelines**.
     3. Click **View** on the banner that says, "This pipeline needs permission to access a resource before this run can continue to Code Format".
     4. Click **Permit**.
     5. Click **Permit** again.
   * If there are substantial code review changes, cleanup the abandoned pool and resource group (see below), make the code review requested changes, and restart from step 3.
7. After merging your PR, wait for a successful CI run, then cleanup the old pool and resource group (see below).
8. :warning: The next STL-ASan-CI run will also need to be granted permission!

Cleanup
===
:warning: Be careful! Don't delete machinery that's in use!

1. Delete the pool from https://dev.azure.com/vclibs/_settings/agentpools .
2. Delete the resource group from the Azure portal.

Resource Groups
===
1. Go to https://portal.azure.com
2. Click **Subscriptions**
3. Click **CPP_STL_GitHub**
    * If you don't see that at first:
    * Check "Show only subscriptions selected in the global subscriptions filter"
    * Click "global subscriptions filter"
    * Select CPP_STL_GitHub
4. Left column > Settings > click **Resource groups**
