# Lab7

## Continuous Integration

This repository uses GitHub Actions to automatically check and build the .NET application.

### Workflow triggers

The workflow runs automatically on:
- Push to the `master` branch.
- Pull Requests targeting the `master` branch.
- Manual execution using `workflow_dispatch`.

### Environment

- Operating system: Ubuntu latest.
- .NET SDK: 10.0.x.
- Project: `./Lab7.csproj`.
- Build configuration: Release.

### Automated checks

The workflow performs the following steps:

1. Checkout repository.
2. Setup .NET SDK.
3. Check repository structure using `scripts/check-repository.sh`.
4. Restore project dependencies.
5. Build the project.
6. Run the application with a 10-second timeout.
7. Publish the application using `dotnet publish`.
8. Upload the published application as a GitHub Actions artifact.

### Repository check

The Bash script verifies:
- The project path argument is provided.
- The specified project file exists.
- README.md exists and is not empty.

If a check fails, the workflow stops and reports an error.

### Build artifact

The published application is uploaded using `actions/upload-artifact@v4`.

- Artifact name: `app-<commit-sha>`
- Retention period: 7 days.

### Viewing workflow results

To view workflow executions:
1. Open the repository on GitHub.
2. Navigate to the Actions tab.
3. Select Build .NET project.
4. Open a workflow run to inspect individual step logs.

Artifacts can be downloaded from the Artifacts section at the bottom of a successful workflow run.

