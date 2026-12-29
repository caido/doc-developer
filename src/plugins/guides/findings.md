# Use Findings

Any requests or responses can be parsed for notable characteristics based on conditional statements using [Findings](https://docs.caido.io/app/quickstart/findings). As Caido proxies traffic, if it detects what you are looking for, an alert will be generated to draw your attention.

## Creating Findings

To create a Finding, use `sdk.findings.create()`. The `title`, `reporter` and `request` properties are required:

``` ts
await sdk.findings.create({
  title: "Title", // Label your Finding.
  description: "Description", // Add a description (optional).
  reporter: "Reporter", // Specify which plugin discovered the Finding.
  dedupeKey: `${request.getHost()}-${request.getPath()}`, // Prevents multiple alerts for request with matching characteristics (optional).
  request, // The associated request.
});
```

::: tip
The `dedupeKey` can be any value, including [request](/plugins/reference/sdks/backend/#request) or [response](/plugins/reference/sdks/backend/#response-3) object properties (_besides the body element_). If the value is detected a second time, the Finding will be considered a duplicate and an alert will not be generated.

``` ts
// Dedupe based on a string.
dedupeKey: "Hello world!"
// Dedupe based on request path and method.
dedupeKey: `${request.getPath()}-${request.getMethod()}`
// Dedupe based on request path, response code and response header.
dedupeKey: `${request.getPath()}-${response.getCode()}-${response.getHeader("Content-Length")}`
```

:::

## Conditional Findings

You can then set conditions that must be met such as only creating a Finding if the request recieved a 200 response:

``` ts
import type { DefineAPI, SDK } from "caido:plugin";
import type { Request, Response } from "caido:utils";

export type API = DefineAPI<{
  // No API methods needed for this passive functionality.
}>;

export function init(sdk: SDK<API>) {
  // Listen for intercepted responses.
  sdk.events.onInterceptResponse(
    async (
      sdk: SDK<API>, 
      request: Request, 
      response: Response
    ) => {
    try {
      // Only create Findings for 200 responses.
      if (response.getCode() === 200) {
        const dedupeKey = `${request.getPath()}-${response.getCode()}`;
        
        // Check if Finding already exists.
        const exists = await sdk.findings.exists(dedupeKey);
        if (!exists) {
          await sdk.findings.create({
            title: `Success Response ${response.getCode()}`,
            description: `Request ID: ${request.getId()}\nResponse Code: ${response.getCode()}`,
            reporter: "Response Logger Plugin",
            request: request,
            dedupeKey
          });

          // Verify the Finding was created.
          const created = await sdk.findings.exists(dedupeKey);
          if (created) {
            sdk.console.log(`Created and verified finding for request ${request.getId()}.`);
          }
        } else {
          sdk.console.log(`Finding already exists for ${dedupeKey}.`);
        }
      }
    } catch (err) {
      sdk.console.error(`Error handling finding: ${err}`);
    }
  });
}
 ```

## Listening for Created Findings

To react when a finding is created, register `sdk.events.onFindingCreated()` in your backend plugin. The callback is called asynchronously and cannot modify the finding.

See [Handle Backend Events](/plugins/guides/backend_events.md) for a complete example, and [`onFindingCreated()`](/plugins/reference/sdks/backend/events.md#onfindingcreated) for the API reference.

## The Result

<img alt="Finding alert." src="/_images/findings.png" centered />

## Examples

### Logging Created Findings

This callback logs the title and ID of each new finding.

``` ts
import type { DefineAPI, SDK } from "caido:plugin";
import type { Finding } from "caido:utils";

export type API = DefineAPI<{}>;

export function init(sdk: SDK<API>) {
  sdk.events.onFindingCreated((sdk, finding: Finding) => {
    sdk.console.log(`Finding created: ${finding.getTitle()} (${finding.getId()})`);
  });
}
```
