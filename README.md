# az-platform-kite-sandbox

Disposable sandbox of Azure Platform Kite, used to try out its workflows, configuration and templates in a real
GitHub repository, such as the release flow and the issue status labels.

> [!NOTE]
> Everything in this repository is disposable and can be changed or removed. Don't keep anything here that you need.

## Where to find things

| Folder | Contents |
| ------ | -------- |
| `.github` | Workflows that validate, deploy and release the infrastructure and the workload and keep the issue status labels up to date, the action that installs Platform Kite, the release-please configuration and the label definitions. |
| `config` | Platform Kite configuration: the global settings with the pinned Kite version, and the environments, resource groups and security groups. |
| `iac` | Bicep sample that deploys a storage account with a deployment stack, with parameter files for `dev`, `stg` and `prd`. See [iac/README.md](iac/README.md). |
| `src` | Place for the workload source code. It holds no application code yet. See [src/README.md](src/README.md). |
