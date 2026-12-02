# 07 Config only features

Four features that need settings, not code.

## Labels and Jira traceability

Put the Jira ticket and the release in the changeset label.

```sql
--changeset yourname:ddl_add_email labels:jira-1412,release-1.0.3
```

The pipeline picks what deploys. The flow file applies the filter.

1. Run the `liquibase-promote` workflow. Pick the environment and enter a label, for example `jira-1412`.
2. The workflow passes it to the flow as `LB_LABELS`.
3. `liquibase.flowfile.cd.yaml` applies it as the label filter on `status` and `update`.

Only changesets with that label deploy. A merge to `main` sets no label, so everything deploys.

Trace a change back: `liquibase history` shows author, ID, label and date. The pipeline run shows who deployed it.

## Reports

HTML report for each command. Turn on or off in the properties file:

```
liquibase.reports.enabled=true
liquibase.reports.path=reports
```

The pipelines save the `reports/` folder as a build artifact.

## Structured logs

JSON logs. Set in the properties file:

```
liquibase.logFormat=JSON
liquibase.logFile=liquibase.json
```

Send the file to any log tool.

## Data residency

Nothing leaves the network.

Anonymous usage analytics is switched off in the properties file:

```
liquibase.analytics.enabled=false
```

## Later

- Liquibase Secure server dashboard. Not in this POC.
- Datadog. Optional. Point it at `liquibase.json`.