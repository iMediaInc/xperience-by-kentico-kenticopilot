---
name: implement-nonce-csp
description: >-
  Add the iMedia.Security.NonceCSP NuGet package to an ASP.NET Core Xperience
  host and wire per-request CSP nonces. Use when the user asks to add nonce
  CSP, Content-Security-Policy nonces, AddNonceCsp, UseNonceCsp, or
  iMedia.Security.NonceCSP to a site. Also adds the nuget.imediainc.com feed
  when that source is missing.
---

# Implement iMedia.Security.NonceCSP

Add the package to a host. Do not copy classes out of the `imedia-csp-nonce` repo.

The package targets `net10.0` and depends on Xperience by Kentico `31.10.0` or newer. Stop if the web project is not `net10.0` or has no `kentico.xperience.webapp` reference at 31.10.0+. Say what blocked it.

If several web projects could be the host, ask which one. Otherwise use the project that hosts `Program.cs` and the Xperience reference.

## 1. NuGet feed

Search the repo for `nuget.config`. The feed is present when any `packageSources` value contains `nuget.imediainc.com`. If it is present, do not add another entry.

If no config contains that host, edit the `nuget.config` nearest the web project. If none exists, create one next to the solution file:

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" protocolVersion="3" />
    <add key="imedia" value="https://nuget.imediainc.com/api/v2" />
  </packageSources>
</configuration>
```

When the file already exists, add only this child inside `packageSources`, keeping every current source:

```xml
<add key="imedia" value="https://nuget.imediainc.com/api/v2" />
```

Use key `imedia` unless that key is already taken; then use `iMedia Nuget`. Do not write credentials into the config.

If `packageSourceMapping` exists, add a `packageSource` for the same key with pattern `iMedia.*`. Leave existing patterns in place. Skip this when the file has no `packageSourceMapping`.

## 2. Package

From the directory that contains the config you just verified:

```bash
dotnet add <web.csproj> package iMedia.Security.NonceCSP
```

Use the path to the host web project. Do not set a version unless the user named one. If restore returns 401 or 403, stop and tell the user their NuGet credentials for `nuget.imediainc.com` are missing. Do not invent credentials.

If the project already references `iMedia.Security.NonceCSP`, skip the add.

## 3. Wire the host

In `Program.cs` (or the equivalent startup file), before `Build()`:

```csharp
builder.AddNonceCsp();
```

After the app is built, and before `Map*` calls and `app.Kentico().MapRoutes()`:

```csharp
app.UseNonceCsp();
```

Add `using iMedia.Security.NonceCSP;` when the file does not already import it.

`UseNonceCsp` registers the CSP middleware and the form-submit decorator for `/kentico.components/en-us/kentico.formwidget/kenticoformwidget/formsubmit`. Do not also register a local `NonceMiddleware` or `UseCSPFormDecorator`.

If the host already defines `NonceService`, `NonceMiddleware`, `FormDecoratorMiddleware`, or `KenticoScriptHtmlDecorator`, those names collide with the package. Remove the local types and their registrations, and point call sites at `iMedia.Security.NonceCSP`. Keep host helpers that only pass markup through `NonceService`.

## 4. Config

Add these keys to the web project's `appsettings.json` only when that key is absent. Do not replace an existing `ContentSecurityPolicy`.

```json
{
  "EnableNonce": true,
  "ContentSecurityPolicyReportOnly": false,
  "ContentSecurityPolicyDomain": "*.example.org",
  "ContentSecurityPolicy": "script-src 'self' 'nonce-{0}' 'strict-dynamic' https://{1}; object-src 'none'; base-uri 'self'; frame-ancestors 'self'"
}
```

`{0}` is the nonce. `{1}` is `ContentSecurityPolicyDomain`. A domain that starts with `.` is stored with a `*` prefix. Set `ContentSecurityPolicyDomain` from the site's real cookie or frame domain. The sample policy is a starter. Tell the user to add the site's script hosts. Do not copy another site's allow-list.

## 5. Views

In `_ViewImports.cshtml`:

```cshtml
@addTagHelper *, iMedia.Security.NonceCSP
```

Replace `<page-builder-scripts />` with `<custom-page-builder-scripts />`.

Where the host renders its own `<script>` tags, inject the service and stamp the attribute:

```cshtml
@inject iMedia.Security.NonceCSP.NonceService Nonce

<script@Nonce.GetNonceAttribute() src="~/js/site.js"></script>
```

For script markup built as a string, call `Nonce.AddNonceToScriptTags(markup)`. Leave Kentico admin views alone.

## 6. Check

`dotnet build` the web project. Report the package version that was added, whether the feed entry was created, and that the host still has to confirm its CSP allow-list.
