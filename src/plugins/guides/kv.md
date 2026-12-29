# Store Plugin Settings

Use `sdk.kv` to persist plugin settings in Caido's database. The same keys are available to the frontend and backend of a plugin package, and keys marked `exportable` can be transferred between Caido instances.

This API is available in Caido 0.59.0 and later. See the frontend [KV](/plugins/reference/sdks/frontend/kv.md) and backend [KV](/plugins/reference/sdks/backend/kv.md) reference pages for the full type definitions.

::: info
Values must be JSON serializable: strings, numbers, booleans, `null`, arrays, and objects.
:::

## Defining a Settings Key

Call `sdk.kv.define()` once per key before you read or write it. Set `exportable: true` for settings that users should be able to transfer between Caido instances.

### /packages/backend/src/index.ts

Define the key in the backend `init` function so it exists before either plugin surface uses it:

```ts
import type { DefineAPI, SDK } from "caido:plugin";

export type API = DefineAPI<{}>;

export async function init(sdk: SDK<API>) {
  await sdk.kv.define("settings", { exportable: true });
}
```

If you skip `define()`, the first `set()` creates the key with default options. The default for `exportable` is `false`.

## Reading and Writing Settings

Use `get()` to load a value and `set()` to save one. Both methods are available on the frontend and backend SDKs.

### /packages/frontend/src/index.ts

This frontend snippet loads a saved API key, then writes an updated settings object:

```ts
type PluginSettings = {
  apiKey: string;
  enabled: boolean;
};

const saved = await sdk.kv.get<PluginSettings>("settings");
sdk.log.info(saved?.apiKey ?? "No API key saved");

await sdk.kv.set("settings", {
  apiKey: "sk_live_example",
  enabled: true,
});
```

### /packages/backend/src/index.ts

The backend uses the same key names and value shapes:

```ts
const saved = await sdk.kv.get<{ apiKey: string; enabled: boolean }>("settings");
sdk.console.log(`Plugin enabled: ${saved?.enabled ?? false}`);
```

`get()` returns `undefined` when the key has no stored value.

## Deleting a Setting

Call `del()` to remove a key-value pair. Deleting an undefined key is a no-op.

### /packages/frontend/src/index.ts

This removes the stored settings object:

```ts
await sdk.kv.del("settings");
```

## Sharing Settings Across Plugin Surfaces

`sdk.kv` stores plugin package data, so a value written in the frontend is readable in the backend, and the reverse is also true. You do not need a custom RPC function just to share settings.

### /packages/backend/src/index.ts

Read the current settings whenever the backend needs them:

```ts
export async function init(sdk: SDK<API>) {
  await sdk.kv.define("settings", { exportable: true });

  const settings = await sdk.kv.get<{ enabled: boolean }>("settings");
  if (settings?.enabled) {
    sdk.console.log("Plugin is enabled");
  }
}
```

::: info
`sdk.storage` is frontend-only and is not visible to the backend. Use [Store Frontend Data](/plugins/guides/frontend_storage.md) for UI-only state, and `sdk.kv` when the backend must read the same values.
:::

## Subscribing to Setting Changes

Use `on()` to react when a key is set or deleted. Frontend listeners also fire for writes from the backend, including writes made by the same plugin.

### /packages/frontend/src/index.ts

This frontend listener updates local state when `settings` changes:

```ts
const handle = sdk.kv.on("set", (key, value) => {
  if (key === "settings") {
    sdk.log.info(`Settings updated: ${JSON.stringify(value)}`);
  }
});

handle.stop();
```

### /packages/backend/src/index.ts

Backend listeners use the same event names:

```ts
sdk.kv.on("set", (key, value) => {
  sdk.console.log(`KV set: ${key}=${JSON.stringify(value)}`);
});

sdk.kv.on("delete", (key) => {
  sdk.console.log(`KV deleted: ${key}`);
});
```

## Choosing a Storage Option

Use `sdk.kv` for plugin settings and other small JSON values that should persist, be shared with the backend, or be exportable.

- Use [`sdk.storage`](/plugins/guides/frontend_storage.md) for frontend-only UI state.
- Use [SQLite](/plugins/guides/sqlite.md) when you need tables, queries, or larger structured datasets.
- Use [Custom Settings Pages](/plugins/guides/settings.md) to add a settings UI. Persist the values on that page with `sdk.kv`.

## Examples

### Settings Page Backed by KV

This example adds a custom settings page and saves the form values with `sdk.kv`.

The frontend `init` function registers the settings page. Define the key here if the plugin has no backend:

```ts
import { SettingsSlot } from "@caido/sdk-frontend";
import type { Caido } from "@caido/sdk-frontend";

import SettingsPage from "./views/SettingsPage.vue";

export const init = async (sdk: Caido) => {
  await sdk.kv.define("settings", { exportable: true });

  sdk.settings.addToSlot(SettingsSlot.PluginsSection, {
    type: "Custom",
    name: "My Plugin",
    definition: {
      component: SettingsPage,
    },
  });
};
```

The settings component loads the saved object on mount and writes it back when the user clicks **Save**:

```vue
<script setup lang="ts">
import Button from "primevue/button";
import Checkbox from "primevue/checkbox";
import InputText from "primevue/inputtext";
import { onMounted, ref } from "vue";

import type { Caido } from "@caido/sdk-frontend";

const props = defineProps<{
  sdk: Caido;
}>();

type PluginSettings = {
  apiKey: string;
  enabled: boolean;
};

const apiKey = ref("");
const enabled = ref(true);

onMounted(async () => {
  const saved = await props.sdk.kv.get<PluginSettings>("settings");
  if (saved) {
    apiKey.value = saved.apiKey;
    enabled.value = saved.enabled;
  }
});

const save = async () => {
  await props.sdk.kv.set("settings", {
    apiKey: apiKey.value,
    enabled: enabled.value,
  });
  props.sdk.window.showToast("Settings saved", { variant: "success" });
};
</script>

<template>
  <div class="flex flex-col gap-4 p-6">
    <h2 class="text-lg font-bold">My Plugin Settings</h2>

    <label class="flex flex-col gap-2">
      API Key
      <InputText v-model="apiKey" type="password" />
    </label>

    <label class="flex items-center gap-2">
      <Checkbox v-model="enabled" binary />
      Enable plugin
    </label>

    <Button label="Save" @click="save" />
  </div>
</template>
```

### Backend Reader

This backend plugin defines the same `settings` key and logs whenever the frontend saves a new value:

```ts
import type { DefineAPI, SDK } from "caido:plugin";

export type API = DefineAPI<{}>;

export async function init(sdk: SDK<API>) {
  await sdk.kv.define("settings", { exportable: true });

  sdk.kv.on("set", async (key) => {
    if (key !== "settings") {
      return;
    }

    const settings = await sdk.kv.get<{ apiKey: string; enabled: boolean }>(
      "settings",
    );
    sdk.console.log(
      `Settings saved. enabled=${settings?.enabled ?? false}`,
    );
  });
}
```
