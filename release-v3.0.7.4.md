# Release v3.0.7.4

This release improves recorded test plans and Workspace API checks.

## Recorder and HAR Import: Preparing Test Plans

- Browser recordings and HAR imports now keep requests together in one ordered
  journey.
- Recorded pauses repeat each time the journey repeats.
- Recorder `--update` now supports requests inside existing ordered journeys.

Read the [recording guide](https://github.com/mohaidr/lps-docs/blob/main/articles/18.Record.md)
and [HAR import guide](https://github.com/mohaidr/lps-docs/blob/main/articles/20.GUI.md#import-a-har-capture).

## Workspace: Editing Plans and Checking APIs

- **Before/after actions and skip rules** now work in **Send request** and
  **Test sequence**.
  [Details](https://github.com/mohaidr/lps-docs/blob/main/articles/20.GUI.md).
- **Configured retries** now work in both API checks, showing the final response
  for each page.
  [Details](https://github.com/mohaidr/lps-docs/blob/main/examples/18.Retry.md).
- **JSON/YAML import** now offers optional collection selection, with search
  and paging.
  [Details](https://github.com/mohaidr/lps-docs/blob/main/articles/20.GUI.md#import-a-json-or-yaml-plan).

## Update LPS

Back up Workspace data before upgrading.

```bash
dotnet tool update --global lps --version 3.0.7.4
```
