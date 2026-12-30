# Custom Settings Pages

The Settings SDK allows you to add custom settings pages to Caido's settings interface. This is useful for providing plugin-specific configuration options that users can access through the main settings menu.

Persist the values from those pages with [`sdk.kv`](/plugins/guides/kv.md) so the frontend and backend can share them, and so exportable keys can be transferred between Caido instances.

## Adding a Settings Page

To add a custom settings page, use the `addToSlot` method with the `SettingsSlot.PluginsSection` slot:

```ts
import { SettingsSlot } from "@caido/sdk-frontend";

sdk.settings.addToSlot(SettingsSlot.PluginsSection, {
  type: "Custom",
  name: "My Plugin Settings",
  definition: {
    component: MySettingsComponent,
  },
});
```

### Settings Slot Content

The settings slot content requires:
- `type` - Must be `"Custom"`
- `name` - The display name shown in the settings sidebar
- `definition.component` - Your Vue component

## Settings Component

Your settings component is a standard Vue component that will be rendered in the settings page. You can use any Vue features and Caido SDK methods.

This component saves a single setting with `sdk.kv.set()`:

```vue
<script setup lang="ts">
import Button from "primevue/button";
import InputText from "primevue/inputtext";
import { ref } from "vue";

import type { Caido } from "@caido/sdk-frontend";

const props = defineProps<{
  sdk: Caido;
}>();

const settingValue = ref("default");

const saveSettings = async () => {
  await props.sdk.kv.set("settings", { mySetting: settingValue.value });
  props.sdk.window.showToast("Settings saved", { variant: "success" });
};
</script>

<template>
  <div class="flex flex-col gap-4 p-4">
    <h2 class="text-lg font-bold">My Plugin Settings</h2>

    <label class="flex flex-col gap-2">
      Setting Value
      <InputText v-model="settingValue" />
    </label>

    <Button label="Save Settings" @click="saveSettings" />
  </div>
</template>
```

## Available Slots

Currently, the Settings SDK provides one slot:

- `SettingsSlot.PluginsSection` - The plugins section in the settings sidebar

## Examples

### Simple Settings Page

This example creates a basic settings page with a text input and save button. Define the `settings` key during plugin initialization, then load and save it from the Vue component.

Call `sdk.kv.define()` only once per key. The frontend call below is for plugins without a backend. If the backend already defines `settings`, omit this call. See [Storing Plugin Settings](/plugins/guides/kv.md).

```ts
import { SettingsSlot } from "@caido/sdk-frontend";
import type { Caido } from "@caido/sdk-frontend";

import MySettings from "./MySettings.vue";

export const init = async (sdk: Caido) => {
  await sdk.kv.define("settings", { exportable: true });

  sdk.settings.addToSlot(SettingsSlot.PluginsSection, {
    type: "Custom",
    name: "My Plugin",
    definition: {
      component: MySettings,
    },
  });
};
```

The settings component reads the saved API key on mount and writes it back when the user clicks **Save**:

```vue
<!-- MySettings.vue -->
<script setup lang="ts">
import Button from "primevue/button";
import InputText from "primevue/inputtext";
import { onMounted, ref } from "vue";

import type { Caido } from "@caido/sdk-frontend";

const props = defineProps<{
  sdk: Caido;
}>();

const apiKey = ref("");
const loading = ref(true);
const loadError = ref(false);

const loadSettings = async () => {
  loading.value = true;
  loadError.value = false;

  try {
    const saved = await props.sdk.kv.get<{ apiKey?: string }>("settings");
    if (saved?.apiKey) {
      apiKey.value = saved.apiKey;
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

  await props.sdk.kv.set("settings", { apiKey: apiKey.value });
  props.sdk.window.showToast("API key saved", { variant: "success" });
};
</script>

<template>
  <div class="flex flex-col gap-4 p-6">
    <h2 class="text-xl font-bold">My Plugin Configuration</h2>

    <p v-if="loadError">Could not load settings.</p>
    <Button v-if="loadError" label="Retry" @click="loadSettings" />

    <label class="flex flex-col gap-2 font-medium">
      API Key
      <InputText
        v-model="apiKey"
        type="password"
        placeholder="Enter your API key"
        :disabled="loading || loadError"
      />
    </label>

    <Button
      label="Save"
      :disabled="loading || loadError"
      @click="save"
    />
  </div>
</template>
```

### Advanced Settings with Multiple Options

This example creates a settings page with multiple configuration options and persists the whole object under one exportable key.

Call `sdk.kv.define()` only once per key. The frontend call below is for plugins without a backend. If the backend already defines `settings`, omit this call.

```ts
import { SettingsSlot } from "@caido/sdk-frontend";
import type { Caido } from "@caido/sdk-frontend";

import AdvancedSettings from "./AdvancedSettings.vue";

export const init = async (sdk: Caido) => {
  await sdk.kv.define("settings", { exportable: true });

  sdk.settings.addToSlot(SettingsSlot.PluginsSection, {
    type: "Custom",
    name: "Advanced Plugin",
    definition: {
      component: AdvancedSettings,
    },
  });
};
```

The component keeps a local copy of the settings, loads any saved values on mount, and writes the object back with `sdk.kv.set()`:

```vue
<!-- AdvancedSettings.vue -->
<script setup lang="ts">
import Button from "primevue/button";
import Checkbox from "primevue/checkbox";
import InputNumber from "primevue/inputnumber";
import Select from "primevue/select";
import { onMounted, ref } from "vue";

import type { Caido } from "@caido/sdk-frontend";

const props = defineProps<{
  sdk: Caido;
}>();

type Settings = {
  enabled: boolean;
  theme: "light" | "dark" | "auto";
  timeout: number;
  notifications: boolean;
};

const defaultSettings: Settings = {
  enabled: true,
  theme: "auto",
  timeout: 5000,
  notifications: true,
};

const settings = ref<Settings>({ ...defaultSettings });
const loading = ref(true);
const loadError = ref(false);

const loadSettings = async () => {
  loading.value = true;
  loadError.value = false;

  try {
    const saved = await props.sdk.kv.get<Settings>("settings");
    if (saved) {
      settings.value = { ...settings.value, ...saved };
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

  await props.sdk.kv.set("settings", settings.value);
  props.sdk.window.showToast("Settings saved", { variant: "success" });
};

const reset = () => {
  if (loading.value || loadError.value) {
    return;
  }

  settings.value = { ...defaultSettings };
  save();
};
</script>

<template>
  <div class="flex flex-col gap-6 p-6">
    <h2 class="text-xl font-bold">Advanced Plugin Settings</h2>

    <p v-if="loadError">Could not load settings.</p>
    <Button v-if="loadError" label="Retry" @click="loadSettings" />

    <div class="flex flex-col gap-4">
      <label class="flex items-center justify-between">
        Enable Plugin
        <Checkbox
          v-model="settings.enabled"
          binary
          :disabled="loading || loadError"
        />
      </label>

      <label class="flex flex-col gap-2 font-medium">
        Theme
        <Select
          v-model="settings.theme"
          :options="['light', 'dark', 'auto']"
          :disabled="loading || loadError"
        />
      </label>

      <label class="flex flex-col gap-2 font-medium">
        Timeout (ms): {{ settings.timeout }}
        <InputNumber
          v-model="settings.timeout"
          :min="1000"
          :max="30000"
          :step="1000"
          :disabled="loading || loadError"
        />
      </label>

      <label class="flex items-center justify-between">
        Enable Notifications
        <Checkbox
          v-model="settings.notifications"
          binary
          :disabled="loading || loadError"
        />
      </label>
    </div>

    <div class="flex gap-2">
      <Button
        label="Save"
        :disabled="loading || loadError"
        @click="save"
      />
      <Button
        label="Reset to Defaults"
        severity="secondary"
        :disabled="loading || loadError"
        @click="reset"
      />
    </div>
  </div>
</template>
```
