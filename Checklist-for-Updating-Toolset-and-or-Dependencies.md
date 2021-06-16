Initial Setup
===
This is a one-time process on your development machine:
1. [Install PowerShell 7.x.](https://github.com/PowerShell/PowerShell/releases/latest) This installs `pwsh.exe`.
2. [Install Azure PowerShell.](https://docs.microsoft.com/en-us/powershell/azure/install-az-ps)
   * Specifically install 6.0.0, as it appears that 6.1.0 doesn't work with our scripts:
     ```pwsh
     Install-Module -Name Az -Scope CurrentUser -Repository PSGallery -Force -RequiredVersion 6.0.0
     ```
   * To sign in:
     ```pwsh
     Connect-AzAccount
     ```
   * To check the installed versions of Azure PowerShell:
     ```pwsh
     Get-InstalledModule -Name Az -AllVersions | Select-Object -Property Name, Version
     ```
   * To update Azure PowerShell:
     ```pwsh
     Update-Module -Name Az -Scope CurrentUser
     ```
3. [Install Azure CLI.](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-windows?tabs=azure-cli) Then in PowerShell, in the `azure-devops` directory:
   * ```pwsh
     az login
     ```
   * ```pwsh
     az account set --subscription CPP_STL_GitHub
     ```
   * **Skip these steps**, unless the Resource Group and Storage Account for diagnostic logging need to be recreated:
     + ```pwsh
       az group create --location westus2 --name StlVmssDiagLogsRG
       ```
     + ```pwsh
       az storage account create --name stlvmssdiaglogssa --resource-group StlVmssDiagLogsRG --location westus2 --sku Standard_LRS --kind StorageV2 --access-tier Cool
       ```
   * ```pwsh
     az vmss diagnostics get-default-config --is-windows-os > vmss-config.json
     ```
   * This will print a long string, which is your SAS token:
     ```pwsh
     az storage account generate-sas --account-name stlvmssdiaglogssa --expiry (Get-Date -AsUTC).AddYears(1).ToString("yyyy-MM-ddTHH:mmZ") --permissions acdlpruw --resource-types sco --services bfqt --output tsv
     ```
   * Create `vmss-protected.json` containing:
     ```json
     {
         "storageAccountName": "stlvmssdiaglogssa",
         "storageAccountSasToken": "__SAS_TOKEN_WITH_LEADING_QUESTION_MARK__"
     }
     ```
   * As the placeholder indicates, replace it with a question mark `?` followed by your SAS token. It should look like this:
     ```json
     {
         "storageAccountName": "stlvmssdiaglogssa",
         "storageAccountSasToken": "?long-secret-string"
     }
     ```

Toolset Update
===
1. Create a new branch in your own fork.
2. Edit `$/azure-devops/create-vmss.ps1` and `$/azure-devops/provision-image.ps1` to make the changes/updates you want to make. Most changes will be merely updating version numbers which happens in `provision-image.ps1`.
    * To find new SKUs:
      ```pwsh
      az vm image list-skus --location westus2 --publisher MicrosoftWindowsDesktop --offer Windows-10
      ```
    * To compare [Windows 10 update history](https://support.microsoft.com/en-us/topic/windows-10-update-history-1b6aac92-bf01-42b5-b158-f80c6d93eb11) with the latest available version:
      ```pwsh
      Get-AzVMImage -Location westus2 -PublisherName MicrosoftWindowsDesktop -Offer Windows-10 -Skus 21h1-ent-g2
      ```
3. Run `$/azure-devops/create-vmss.ps1`. This should take approximately 20 minutes.
4. On https://dev.azure.com/vclibs/STL/_settings/agentqueues, add a new Azure virtual machine scale set pool pointing to the scale set generated in the previous step.
    * Give the pool the same name as the generated resource group to make them easy to find.
    * Choose a maximum number of 64 machines with 0 standby machines so as to not exceed our 2112 core quota. (This leaves enough room to create one (potentially larger) more VM for this update process.  64 VMs * 32 cores each + 1 VM with potentially 64 cores = 2112 cores total.)
    * Set the "delay before deleting excess idle agents" to 1 minute.
5. Update `$/azure-pipelines.yml` to point to the new pool.
6. Update `$/README.md` to mention any new toolset/dependency versions.
7. Create/update a PR from your branch to microsoft/STL. If there are substantial code review changes, delete the created pool from https://dev.azure.com/vclibs/_settings/agentpools, delete the resource group from the Azure portal, make the code review requested changes, and restart from step 3.
8. After your PR merges, delete the old unused pool from https://dev.azure.com/vclibs/_settings/agentpools, and the previous resource group from the Azure portal.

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
