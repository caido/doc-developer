# Storing Plugin Settings

Use `sdk.kv` to persist plugin settings in Caido's database. The same keys are available to the frontend and backend of a plugin package, and keys marked `exportable` can be transferred between Caido instances.

This API is available in Caido 0.59.0 and later. See the frontend [KV](/plugins/reference/sdks/frontend/kv.md) and backend [KV](/plugins/reference/sdks/backend/kv.md) reference pages for the full type definitions.

::: info
Values must be JSON serializable: strings, numbers, booleans, `null`, arrays, and objects.
:::

## Defining a Settings Key

Call `sdk.kv.define()` once per key before you read or write it. Set `exportable: true` for settings that users should be able to transfer between Caido instances.

Define the key in the backend `init` function so it exists before either plugin surface uses it. If you skip `define()`, the first `set()` creates the key with default options. The default for `exportable` is `false`.

## Reading and Writing Settings

Use `get()` to load a value and `set()` to save one. Both methods are available on the frontend and backend SDKs. `get()` returns `undefined` when the key has no stored value.

When you log a loaded settings object, record a non-sensitive status such as whether an API key exists. Do not write credential fields to logs.

## Deleting a Setting

Call `del()` to remove a key-value pair. Deleting an undefined key is a no-op.

## Sharing Settings Across Plugin Surfaces

`sdk.kv` stores plugin package data, so a value written in the frontend is readable in the backend, and the reverse is also true. You do not need a custom RPC function just to share settings.

::: info
`sdk.storage` is frontend-only and is not visible to the backend. Use [Store Frontend Data](/plugins/guides/frontend_storage.md) for UI-only state, and `sdk.kv` when the backend must read the same values.
:::

## Subscribing to Setting Changes

Use `on()` to react when a key is set or deleted. Frontend listeners also fire for writes from the backend, including writes made by the same plugin.

Keep the listener active while the plugin needs those updates. Call `handle.stop()` during teardown, not immediately after registration. Log the key name or another non-sensitive status instead of serializing the full settings object.

## Choosing a Storage Option

Use `sdk.kv` for plugin settings and other small JSON values that should persist, be shared with the backend, or be exportable.

- Use [`sdk.storage`](/plugins/guides/frontend_storage.md) for frontend-only UI state.
- Use [SQLite](/plugins/guides/sqlite.md) when you need tables, queries, or larger structured datasets.
- Use [Custom Settings Pages](/plugins/guides/settings.md) to add a settings UI. Persist the values on that page with `sdk.kv`.

## Examples

### Defining a Settings Key

This backend `init` function defines an exportable `settings` key before either plugin surface reads or writes it. The file is `packages/backend/src/index.ts`.

```ts
import type { DefineAPI, SDK } from "caido:plugin";

export type API = DefineAPI<{}>;

export async function init(sdk: SDK<API>) {
  await sdk.kv.define("settings", { exportable: true });
}
```

### Reading and Writing Settings from the Frontend

This frontend snippet loads a saved settings object, logs whether an API key is present, then writes an updated object. The file is `packages/frontend/src/index.ts`.

```ts
type PluginSettings = {
  apiKey: string;
  enabled: boolean;
};

const saved = await sdk.kv.get<PluginSettings>("settings");
sdk.log.info(saved?.apiKey ? "API key is set" : "No API key saved");

await sdk.kv.set("settings", {
  apiKey: "your-api-key",
  enabled: true,
});
```

### Reading Settings from the Backend

The backend uses the same key names and value shapes. The file is `packages/backend/src/index.ts`.

```ts
const saved = await sdk.kv.get<{ apiKey: string; enabled: boolean }>("settings");
sdk.console.log(`Plugin enabled: ${saved?.enabled ?? false}`);
```

### Deleting a Setting

This frontend call removes the stored settings object. The file is `packages/frontend/src/index.ts`.

```ts
await sdk.kv.del("settings");
```

### Sharing Settings with the Backend

This backend plugin defines the `settings` key, then reads the current value when it needs it. The file is `packages/backend/src/index.ts`.

```ts
export async function init(sdk: SDK<API>) {
  await sdk.kv.define("settings", { exportable: true });

  const settings = await sdk.kv.get<{ enabled: boolean }>("settings");
  if (settings?.enabled) {
    sdk.console.log("Plugin is enabled");
  }
}
```

### Subscribing to Setting Changes

This frontend listener stays active after registration and logs a non-sensitive status when `settings` changes. The file is `packages/frontend/src/index.ts`.

```ts
const handle = sdk.kv.on("set", (key) => {
  if (key === "settings") {
    sdk.log.info("Settings updated");
  }
});
```

Stop the listener during teardown, for example when the plugin unloads:

```ts
handle.stop();
```

Backend listeners use the same event names. The file is `packages/backend/src/index.ts`.

```ts
sdk.kv.on("set", (key) => {
  sdk.console.log(`KV set: ${key}`);
});

sdk.kv.on("delete", (key) => {
  sdk.console.log(`KV deleted: ${key}`);
});
```

### Building a Settings Page Backed by KV

This example adds a custom settings page and saves the form values with `sdk.kv`. The inputs stay disabled until the initial read succeeds, and a retry path is shown if loading fails.

The frontend `init` function registers the settings page. The backend example below defines the `settings` key. Call `define()` only once per key. The file is `packages/frontend/src/index.ts`.

```ts
import { SettingsSlot } from "@caido/sdk-frontend";
import type { Caido } from "@caido/sdk-frontend";

import SettingsPage from "./views/SettingsPage.vue";

export const init = (sdk: Caido) => {
  sdk.settings.addToSlot(SettingsSlot.PluginsSection, {
    type: "Custom",
    name: "My Plugin",
    definition: {
      component: SettingsPage,
    },
  });
};
```

If the plugin has no backend, define the key in this frontend `init` function instead. The file is `packages/frontend/src/index.ts`.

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

The settings component loads the saved object on mount and writes it back when the user clicks **Save**. The file is `packages/frontend/src/views/SettingsPage.vue`.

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
const loading = ref(true);
const loadError = ref(false);

const loadSettings = async () => {
  loading.value = true;
  loadError.value = false;

  try {
    const saved = await props.sdk.kv.get<PluginSettings>("settings");
    if (saved) {
      apiKey.value = saved.apiKey;
      enabled.value = saved.enabled;
    }
  } catch {
    loadError.value = true;
  } finally {
    loading.value = false;
  }
};

onMounted(loadSettings);

const save = async () => {
  if (loading.value || loadError.value) {
    return;
  }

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

    <p v-if="loadError">Could not load settings.</p>
    <Button v-if="loadError" label="Retry" @click="loadSettings" />

    <label class="flex flex-col gap-2">
      API Key
      <InputText
        v-model="apiKey"
        type="password"
        :disabled="loading || loadError"
      />
    </label>

    <label class="flex items-center gap-2">
      <Checkbox
        v-model="enabled"
        binary
        :disabled="loading || loadError"
      />
      Enable plugin
    </label>

    <Button
      label="Save"
      :disabled="loading || loadError"
      @click="save"
    />
  </div>
</template>
```

### Reading Saved Settings in the Backend

This backend plugin defines the same `settings` key and logs a non-sensitive status whenever the frontend saves a new value. The file is `packages/backend/src/index.ts`.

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
