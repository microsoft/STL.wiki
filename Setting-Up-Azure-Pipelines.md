# Pipeline

## Teardown
1. [vclibs / STL / Pipelines][]
    * Hover over "microsoft.STL", click vertical ellipsis, Delete.
    * Type the name of the pipeline to confirm.
2. [vclibs / STL / Settings / Service connections][]
    * Click "STL", click vertical ellipsis, Delete.

## Setup
- [vclibs / STL / Pipelines][]
    * Click "Create Pipeline".
    * Select GitHub.
    * Click the "My repositories" dropdown and change it to "All repositories".
    * Type `microsoft/STL` into the filter and wait for the repo to appear (this is **slow**). Select it.
    * This will display "Review your pipeline YAML" with the contents of `azure-pipelines.yml`.
    * Click "Run" which will display "Creating pipeline..." and will then start a CI build.
- In `README.md`, update the `[Pipelines]` link, as the `definitionId` will have changed.

[vclibs / STL / Pipelines]: https://dev.azure.com/vclibs/STL/_build?view=folders
[vclibs / STL / Settings / Service connections]: https://dev.azure.com/vclibs/STL/_settings/adminservices
