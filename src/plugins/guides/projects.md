# Make Your Plugin Multi-Project Aware

Caido plugins stay loaded when a user switches [projects](https://docs.caido.io/app/quickstart/workspace). Plugin storage is instance-wide: `sdk.meta.db()`, `sdk.meta.path()`, `sdk.kv`, and frontend `sdk.storage` are shared across every project. If your plugin keeps in-memory state or persists data, isolate that data by project ID so one project never sees another project's records.

::: info
The frontend `sdk.projects.onCurrentProjectChange()` API requires Caido **v0.53.0** or later.
:::

## Understanding Plugin Storage Scope

`sdk.meta.db()` stores a SQLite database under the plugin data directory, not inside the current project. The same is true for files written with `sdk.meta.path()`, backend `sdk.kv`, and frontend `sdk.storage`.

Use the current project ID as a key whenever you save or load plugin data that belongs to a single assessment.

## Reading the Current Project

On the backend, call `sdk.projects.getCurrent()` to get the selected project. The method resolves to `undefined` when no project is selected.

```ts
const project = await sdk.projects.getCurrent();

if (project !== undefined) {
  sdk.console.log(`Current project: ${project.getName()} (${project.getId()})`);
} else {
  sdk.console.log("No project selected.");
}
```

The frontend Projects SDK does not expose `getCurrent()`. Register a backend function and [call it from the frontend](/plugins/guides/rpc.md) when the page needs the current project ID.

### /packages/backend/src/index.ts

This backend function returns the current project ID, or `undefined` when no project is selected.

```ts
import type { DefineAPI, SDK } from "caido:plugin";

async function getCurrentProjectId(sdk: SDK) {
  const project = await sdk.projects.getCurrent();
  return project?.getId();
}

export type API = DefineAPI<{
  getCurrentProjectId: typeof getCurrentProjectId;
}>;

export function init(sdk: SDK<API>) {
  sdk.api.register("getCurrentProjectId", getCurrentProjectId);
}
```

## Reloading Backend State When the Project Changes

Register `sdk.events.onProjectChange()` during backend `init()`. The callback receives the newly selected project, or `null` if the user deleted the current project.

Clear in-memory caches, cancel project-specific work, and load data for the new project ID.

### /packages/backend/src/index.ts

This handler resets the cached project ID whenever the active project changes.

```ts
import type { DefineAPI, SDK } from "caido:plugin";

export type API = DefineAPI<{}>;

let currentProjectId: string | undefined;

export async function init(sdk: SDK<API>) {
  const project = await sdk.projects.getCurrent();
  currentProjectId = project?.getId();

  sdk.events.onProjectChange((sdk, project) => {
    currentProjectId = project?.getId();

    if (currentProjectId === undefined) {
      sdk.console.log("No project selected.");
      return;
    }

    sdk.console.log(`Switched to project ${currentProjectId}.`);
  });
}
```

::: warning
`onProjectChange()` is asynchronous and cannot modify the project. Re-read `sdk.projects.getCurrent()` inside RPC handlers so a frontend request never uses a stale cached ID.
:::

## Reloading Frontend State When the Project Changes

On the frontend, subscribe with `sdk.projects.onCurrentProjectChange()`. The event includes `projectId`, which is `undefined` when no project is selected.

The method returns a `ListenerHandle`. Call `stop()` when the plugin or component is unloaded.

```ts
const handler = sdk.projects.onCurrentProjectChange((event) => {
  if (event.projectId === undefined) {
    console.log("No project selected.");
    return;
  }

  console.log(`Project changed to: ${event.projectId}`);
});

handler.stop();
```

Load the current project through a backend function on startup, then use this listener to refresh the UI after later switches.

## Storing Data by Project ID

When you persist records in SQLite, add a `project_id` column and filter every query by the current project.

### Creating a Project-Scoped Table

This table stores notes that belong to a single project.

```ts
const db = await sdk.meta.db();

await db.exec(`
  CREATE TABLE IF NOT EXISTS notes (
    id INTEGER PRIMARY KEY,
    project_id TEXT NOT NULL,
    body TEXT NOT NULL
  );
`);
```

### Querying Records for the Current Project

Read the current project first, then bind its ID to the query. Return an empty list when no project is selected.

```ts
async function listNotes(sdk: SDK) {
  const project = await sdk.projects.getCurrent();
  if (project === undefined) {
    return [];
  }

  const db = await sdk.meta.db();
  const statement = await db.prepare(
    "SELECT id, body FROM notes WHERE project_id = ? ORDER BY id DESC",
  );

  return await statement.all<{ id: number; body: string }>(project.getId());
}
```

### Namespacing Frontend Storage

Frontend `sdk.storage` is also instance-wide. Store a map keyed by project ID instead of a single shared value.

```ts
type ProjectSettings = {
  collapsed: boolean;
};

type StorageShape = {
  byProject: Record<string, ProjectSettings>;
};

const saveProjectSettings = async (projectId: string, settings: ProjectSettings) => {
  const current = (sdk.storage.get() as StorageShape | null) ?? { byProject: {} };
  current.byProject[projectId] = settings;
  await sdk.storage.set(current);
};
```

## Handling a Missing Project

Treat a missing project as a valid state. Skip writes, clear the UI, and avoid falling back to a default project ID.

On the backend, `getCurrent()` returns `undefined` and `onProjectChange()` can pass `null`. On the frontend, `event.projectId` is `undefined`.

## Examples

### Project Notes

This example stores notes in SQLite, keyed by project ID. The frontend page loads the current project's notes, saves new notes, and reloads when the user switches projects.

#### /packages/backend/src/index.ts

The backend creates the notes table, exposes RPC methods that always read the current project, and logs project switches.

```ts
import type { DefineAPI, SDK } from "caido:plugin";

type Note = {
  id: number;
  body: string;
};

async function initDatabase(sdk: SDK) {
  const db = await sdk.meta.db();

  await db.exec(`
    CREATE TABLE IF NOT EXISTS notes (
      id INTEGER PRIMARY KEY,
      project_id TEXT NOT NULL,
      body TEXT NOT NULL
    );
  `);
}

async function getCurrentProjectId(sdk: SDK) {
  const project = await sdk.projects.getCurrent();
  return project?.getId();
}

async function listNotes(sdk: SDK) {
  const project = await sdk.projects.getCurrent();
  if (project === undefined) {
    return [];
  }

  const db = await sdk.meta.db();
  const statement = await db.prepare(
    "SELECT id, body FROM notes WHERE project_id = ? ORDER BY id DESC",
  );

  return await statement.all<Note>(project.getId());
}

async function addNote(sdk: SDK, body: string) {
  const project = await sdk.projects.getCurrent();
  if (project === undefined) {
    return undefined;
  }

  const db = await sdk.meta.db();
  const statement = await db.prepare(
    "INSERT INTO notes (project_id, body) VALUES (?, ?)",
  );
  const result = await statement.run(project.getId(), body);

  return {
    id: Number(result.lastInsertRowid),
    body,
  };
}

export type API = DefineAPI<{
  getCurrentProjectId: typeof getCurrentProjectId;
  listNotes: typeof listNotes;
  addNote: typeof addNote;
}>;

export async function init(sdk: SDK<API>) {
  await initDatabase(sdk);

  sdk.api.register("getCurrentProjectId", getCurrentProjectId);
  sdk.api.register("listNotes", listNotes);
  sdk.api.register("addNote", addNote);

  sdk.events.onProjectChange((sdk, project) => {
    if (project === null) {
      sdk.console.log("No project selected.");
      return;
    }

    sdk.console.log(`Switched to project ${project.getId()}.`);
  });
}
```

#### /packages/frontend/src/index.ts

The frontend mounts a Vue page, provides the SDK to the component tree, and registers a sidebar item.

```ts
import { Classic } from "@caido/primevue";
import PrimeVue from "primevue/config";
import { createApp } from "vue";

import type { Caido } from "@caido/sdk-frontend";
import type { API } from "../../backend/src/index";

import App from "./views/App.vue";

export type CaidoSDK = Caido<API>;

export const init = (sdk: CaidoSDK) => {
  const app = createApp(App);

  app.provide("sdk", sdk);

  app.use(PrimeVue, {
    unstyled: true,
    pt: Classic,
  });

  const root = document.createElement("div");
  Object.assign(root.style, {
    height: "100%",
    width: "100%",
  });

  app.mount(root);

  sdk.navigation.addPage("/project-notes", {
    body: root,
  });

  sdk.sidebar.registerItem("Project Notes", "/project-notes", {
    icon: "fas fa-note-sticky",
  });
};
```

#### /packages/frontend/src/views/App.vue

The page loads notes for the current project, saves a new note, and refreshes when the selected project changes.

```vue
<script setup lang="ts">
import Button from "primevue/button";
import InputText from "primevue/inputtext";
import { inject, onMounted, onUnmounted, ref } from "vue";

import type { CaidoSDK } from "../index";

const sdk = inject<CaidoSDK>("sdk");

const projectId = ref<string | undefined>(undefined);
const notes = ref<{ id: number; body: string }[]>([]);
const draft = ref("");
let stopListening: (() => void) | undefined;

const loadNotes = async () => {
  if (!sdk) return;

  projectId.value = await sdk.backend.getCurrentProjectId();
  notes.value = projectId.value ? await sdk.backend.listNotes() : [];
};

const addNote = async () => {
  if (!sdk || !projectId.value || draft.value.trim() === "") return;

  await sdk.backend.addNote(draft.value.trim());
  draft.value = "";
  await loadNotes();
};

onMounted(async () => {
  if (!sdk) return;

  await loadNotes();

  const handler = sdk.projects.onCurrentProjectChange(async () => {
    await loadNotes();
  });
  stopListening = () => handler.stop();
});

onUnmounted(() => {
  stopListening?.();
});
</script>

<template>
  <div class="h-full flex flex-col p-4 gap-4">
    <h1 class="text-xl font-bold">Project Notes</h1>

    <p v-if="!projectId" class="text-gray-400">
      Select a project to view notes.
    </p>

    <template v-else>
      <p class="text-gray-400">Project ID: {{ projectId }}</p>

      <div class="flex gap-2">
        <InputText v-model="draft" class="flex-1" placeholder="Add a note" />
        <Button label="Save" @click="addNote" />
      </div>

      <ul class="flex flex-col gap-2">
        <li v-for="note in notes" :key="note.id">{{ note.body }}</li>
      </ul>
    </template>
  </div>
</template>
```
