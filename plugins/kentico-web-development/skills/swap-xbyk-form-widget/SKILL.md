---
name: swap-xbyk-form-widget
description: >-
  Replaces a Kentico Xperience by Kentico Page Builder widget type in stored
  JSON without changing widget properties. Use when swapping Kentico.FormWidget
  for a custom form widget, updating form widget identifiers in an XbyK
  database, or moving placed form widgets from the stock type to a project type.
  Uses the XbyK web project in the current workspace, confirms the resolved settings, and asks before updating a live database.
---

# Swap an XbyK form widget type

The value to change is the widget `type` string (`Kentico.FormWidget`). The instance `identifier` is a GUID and stays as it is. Do not deserialize and reserialize the JSON. A string replace of the type token leaves variant properties byte-for-byte identical.

## Before writing

1. Use the XbyK web project in the current workspace. Find the project that hosts the site and contains `CMSConnectionString`. Do not reuse a path, database name, or appsettings file from another repo.
2. Confirm the replacement widget is registered in that project with `RegisterWidget` and its properties class extends `FormWidgetProperties` with no extra required fields. If it is not registered, register it first. A type that Page Builder cannot resolve breaks every page that uses it.
3. Ask for the old type and the new type. Default the old type to `Kentico.FormWidget` only when the user is replacing the stock form widget.
4. From that project's appsettings files, identify the local database and the live database. Local is the `CMSConnectionString` the project uses for local development. Live is the staging or production database the user names. If more than one non-local file exists, ask which one is live. Never print a connection string, password, or other secret.
5. Ask whether to run the update on the local database before the live database. If they say yes, the first run is local only. Run live only after they confirm that local result. If they say no, the first run is the live database only when they explicitly say to skip local. Never update live in the same step as local.
6. Show the resolved settings and wait for an explicit yes before any database write. Do not start counting or updating until they accept. List:

- Web project path
- Old widget type and new widget type
- Whether the new widget is registered
- Local database: appsettings file name, server, and catalog
- Live database: appsettings file name, server, and catalog
- Which database this run will update

Name the server and catalog only. Never include the connection string, user id, or password. If they correct a setting, update it and show the list again.

## Columns

Update every version row and language variant.

- `CMS_ContentItemCommonData.ContentItemCommonDataVisualBuilderWidgets` — widgets placed on pages.
- `CMS_PageTemplateConfiguration.PageTemplateConfigurationWidgets` — widgets saved on a page template preset.
- The current project's widget-limiter table, if it has one, columns that store allowed and excluded widget identifiers. Find its `ClassTableName` from the content type. Skip this step when the project has no limiter.

## Update

Count matching rows and hits per column first. A hit is one occurrence of the old type string.

Then, in one transaction:

1. Snapshot each matching widget's `$.variants` with `OPENJSON` (`editableAreas` → `sections` → `zones` → `widgets`) where `JSON_VALUE(widget, '$.type')` equals the old type.
2. `REPLACE` the old type string with the new type in each column that had hits.
3. Compare the new `$.variants` to the snapshot. Also require the updated row count to match the snapshot count, zero rows still containing the old type, and the new type count to match the snapshot count.
4. `COMMIT` only when all of those checks pass. Otherwise `ROLLBACK` and report the failed check. Do not retry with a broader replace.

`JSON_QUERY` comparison is valid because `REPLACE` does not reformat the JSON.

## Report

List each updated content row once: common data id, version status, and display name from `CMS_ContentItemLanguageMetadata`. Say which columns had zero hits. Tell the user to recycle the app, because this SQL does not clear Kentico's cached page JSON.

Do not run a browser pass unless the user asks.
