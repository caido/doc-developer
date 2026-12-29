# Handle Backend Events

In this guide, you will learn how to handle backend events in your Caido plugin.

This can be accomplished using the event handlers provided by the SDK:

## Listening for Project Changes

An event will be triggered when the active [Project](https://docs.caido.io/app/quickstart/workspace) changes.

### /packages/backend/src/index.ts

``` ts
import type { DefineAPI, SDK } from "caido:plugin";

export type API = DefineAPI<{}>;

let previousProject: string | null = null;

export function init(sdk: SDK<API>) {
  sdk.events.onProjectChange((sdk, project) => {
    const newProjectName = project?.getName() ?? null;
    sdk.console.log(`Project changed from "${previousProject}" to "${newProjectName}."`);
    previousProject = newProjectName;
  });
}
```

## The Result

``` txt
Project changed from "Caido" to "Example".
```

## Intercepting Requests and Responses

An event will be triggered with `onInterceptRequest` and `onInterceptResponse` when a request or response is proxied through Caido respectively.

### /packages/backend/src/index.ts

``` ts
import type { DefineAPI, SDK } from "caido:plugin";
import type { Request, Response } from "caido:utils";

export type API = DefineAPI<{}>;

export function init(sdk: SDK<API>) {
  sdk.events.onInterceptRequest((sdk, request: Request) => {
    sdk.console.log(`Intercepted ${request.getMethod()} request to ${request.getUrl()}`);
  });

  sdk.events.onInterceptResponse((sdk, request: Request, response: Response) => {
    sdk.console.log(`Intercepted response from ${request.getUrl()} with status ${response.getCode()}`);
  });
}
```

## The Result

``` txt
Intercepted GET request to https://example.com/path
Intercepted response from https://example.com/path with status 304
```

## Listening for Finding Creation

An event is triggered when a [Finding](https://docs.caido.io/app/quickstart/findings) is created. Register the callback with `sdk.events.onFindingCreated()`. The callback is called asynchronously and cannot modify the finding.

The `finding` argument is a [`Finding`](/plugins/reference/sdks/backend/findings.md#finding) object. Use methods such as `getId()`, `getTitle()`, `getReporter()`, `getRequestId()`, and `getDedupeKey()` to read its fields.

For more on creating findings, see [Use Findings](/plugins/guides/findings.md). For the full API, see [`onFindingCreated()`](/plugins/reference/sdks/backend/events.md#onfindingcreated).

### /packages/backend/src/index.ts

This backend plugin logs the ID, title, reporter, and request ID of every newly created finding.

``` ts
import type { DefineAPI, SDK } from "caido:plugin";
import type { Finding } from "caido:utils";

export type API = DefineAPI<{}>;

export function init(sdk: SDK<API>) {
  sdk.events.onFindingCreated((sdk, finding: Finding) => {
    sdk.console.log(
      `Finding created: ${finding.getTitle()} (${finding.getId()}) by ${finding.getReporter()} on request ${finding.getRequestId()}`,
    );
  });
}
```

## The Result

``` txt
Finding created: Success Response 200 (12) by Response Logger Plugin on request 42
```
