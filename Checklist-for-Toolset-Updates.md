Initial Setup
===
On your development machine:

1. [Install PowerShell 7.x.](https://github.com/PowerShell/PowerShell/releases/latest)
   * This installs `pwsh.exe`.
2. [Install Azure PowerShell.](https://learn.microsoft.com/powershell/azure/install-azure-powershell)
   * To install:
     ```pwsh
     Install-Module -Name Az -Scope CurrentUser -Repository PSGallery -Force
     ```
   * To sign in:
     ```pwsh
     Connect-AzAccount -Subscription 'CPP_STL_GitHub'
     ```
   * To check the latest installed version:
     ```pwsh
     (Get-InstalledModule -Name Az -AllVersions).Version
     ```
   * To update:
     ```pwsh
     Update-Module -Name Az -Scope CurrentUser
     ```
   * To uninstall (unusual), delete:
     ```
     %OneDrive%\Documents\PowerShell
     ```

Toolset Update
===
1. Create a new branch in your own fork.
1. Edit `$/azure-devops/create-1es-hosted-pool.ps1` and `$/azure-devops/provision-image.ps1` as needed.
   * To find a new location, check [Azure Capacity Guidance][].
   * To view quota, see [Managing Quota on 1ES Hosted Pools][].
   * To find available VM sizes, check [Azure Internal Pricing][] and run:
     ```pwsh
     (Get-AzComputeResourceSku -Location eastus2).Name | Sort-Object
     ```
   * To find available OS SKUs:
     ```pwsh
     (Get-AzVMImageSku -Location eastus2 -PublisherName MicrosoftWindowsServer -Offer WindowsServer).Skus
     ```
1. Cycle locations in `create-1es-hosted-pool.ps1`.
1. Update version numbers:
   * MSVC
     + Checked in `$/CMakeLists.txt`
     + Checked in `$/stl/inc/yvals_core.h` (coarse-grained, limited by MSVC-internal toolset)
   * WinSDK
     + Mentioned in `$/README.md`
     + Checked in `$/CMakeLists.txt`
     + Selected in `$/azure-devops/provision-image.ps1`
     + Should match MSVC-internal `.corext/Configs/default.config`
   * CMake
     + Checked in `$/**/CMakeLists.txt`
   * Python
     + Mentioned in `$/README.md`
     + Checked in `$/tests/CMakeLists.txt`
     + Selected in `$/azure-devops/provision-image.ps1`
   * Clang
     + Mentioned in `$/README.md`
     + Checked in `$/stl/inc/yvals_core.h` (coarse-grained)
     + Follow update instructions in `$/.clang-format`
     + Checked in `$/tools/format/CMakeLists.txt`
     + Update table in [Macro _MSVC_STL_UPDATE][]
     + Should match MSVC-internal `.corext/Configs/default.config`, `src/qa/distrib.yaml`, `src/vctools/setenv/setenv_common.cmd`
     + Search for more MSVC-internal files mentioning the old `LLVM<nn>` version
   * CUDA
     + Checked in `$/stl/inc/yvals_core.h`
     + Selected in `$/azure-devops/provision-image.ps1`
     + Update table in [Macro _MSVC_STL_UPDATE][]
   * boost-math
     + The GitHub submodule should match MSVC-internal `src/vctools/vcpkg_overlay_ports/boost-math`
     + Follow the instructions at MSVC-internal `src/vctools/docs/src/workflow_demos/OpenSourceDependencies/oss_dependency.md` to update Central Feed Services
   * PowerShell
     + Selected in `$/azure-devops/provision-image.ps1`
1. Run the following commands to update the pool names in `$/azure-devops/config.yml`:
   * Run `$/azure-devops/create-1es-hosted-pool.ps1 -VMSku 'Fasv6'` to update `x64SlowPoolName`.
   * Run `$/azure-devops/create-1es-hosted-pool.ps1 -VMSku 'Fasv7'` to update `x64MediumPoolName`.
   * Run `$/azure-devops/create-1es-hosted-pool.ps1 -VMSku 'Fadsv7'` to update `x64FastPoolName`.
   * Run `$/azure-devops/create-1es-hosted-pool.ps1 -VMSku 'Dpdsv6'` to update `arm64PoolName`.
   * You can run these commands in parallel.
   * This should take approximately 40 minutes. Update this page if the expected time seems to be consistently wrong.
1. Create/update a PR from your branch to microsoft/STL.
   * You must manually grant permission to access the pools:
     1. Click **Details** for the STL-CI check.
     2. Click **View more details on Azure Pipelines**.
     3. Click **View** on the banner that says, "This pipeline needs permission to access a resource before this run can continue to Code Format".
     4. Click **Permit**.
     5. Click **Permit** again.
   * If there are substantial code review changes, cleanup the abandoned pools and resource groups (see below), make the code review requested changes, and restart the process.
1. After merging your PR, wait for a successful CI run, then cleanup the old pools and resource groups (see below).
1. :warning: The next STL-ASan-CI run will also need to be granted permission!

[Azure Capacity Guidance]: https://aka.ms/azurecapacity
[Managing Quota on 1ES Hosted Pools]: https://eng.ms/docs/coreai/devdiv/one-engineering-system-1es/1es-docs/1es-hosted-azure-devops-pools/quota-overview
[Azure Internal Pricing]: https://microsoft.sharepoint.com/teams/azureinternal/Pricing/SitePages/Home.aspx
[Macro _MSVC_STL_UPDATE]: https://github.com/microsoft/STL/wiki/Macro-_MSVC_STL_UPDATE

Cleanup
===
:warning: Be careful! Don't delete machinery that's in use!

1. Delete the old pools from https://dev.azure.com/vclibs/_settings/agentpools .
2. Delete the old resource groups from the Azure portal.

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
