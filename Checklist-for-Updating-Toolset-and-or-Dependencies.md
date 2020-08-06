1. Create a new branch in your own fork.
2. Edit `$/azure-devops/create-vmss.ps1` and `$/azure-devops/provision-image.ps1` to make the changes/updates you want to make. Most changes will be merely updating version numbers which happens in `provision-image.ps1`. ~~Ensure dependent tools like CMake and LLVM match those shipping with the equivalently supported Visual Studio release.~~
3. This only needs to be done once per machine:
    * [Install PowerShell 7.x.](https://github.com/PowerShell/PowerShell/releases) This installs `pwsh.exe`.
    * [Install Azure PowerShell.](https://docs.microsoft.com/en-us/powershell/azure/install-az-ps) Run `Connect-AzAccount` to sign in.
4. Run `$/azure-devops/create-vmss.ps1`. This is a slow step, you can expect it to take up to an hour to complete. During peak Azure traffic times - roughly 17:00 to 19:00 Pacific Time - the script may simply fail.
5. On https://dev.azure.com/vclibs/STL/_settings/agentqueues, add a new Azure virtual machine scale set pool pointing to the scale set generated in the previous step. Give the pool the same name as the generated resource group to make them easy to find. Choose a maximum number of 12 machines with 0 standby machines so as to not exceed our 200 core quota (12 VMs with 16 cores = 192 cores total).
6. Update `$/azure-pipelines.yml` to point to the new pool.
7. Create/update a PR from your branch to microsoft/STL. If there are substantial code review changes, delete the created pool from https://dev.azure.com/vclibs/_settings/agentpools, delete the resource group from the Azure portal, make the code review requested changes, and restart from step 4.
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
