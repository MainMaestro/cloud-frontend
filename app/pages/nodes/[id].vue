<script setup lang="ts">
import type { Node } from "@/models";
import { TOKEN } from "@/consts";

const route = useRoute();
const id = computed(() => String(route.params.id));

// Fetch node details
const { data, error } = await useFetch<{ node: Node }>(
  () => `/api/clients/${id.value}`,
  {
    server: false,
    headers: {
      Authorization: `Bearer ${TOKEN}`,
    },
  }
);
if (error.value) {
  console.error(error.value);
}

// Fetch timezone for the node (POST with body)
const { data: commandData, error: tzError } = await useFetch<{ data: { timezone: string } }>(
  "/api/cmd/v1/timezone/get",
  {
    method: "POST",
    body: { nodeId: id.value },
    server: false,
    headers: {
      Authorization: `Bearer ${TOKEN}`,
    },
  }
);
if (tzError?.value) {
  console.error(tzError.value);
}
</script>
<template>
  <div>
    <h1>{{ data?.node.name }}</h1>
    <div>{{ data?.node.id }}</div>

    <div>{{ commandData?.data?.timezone }}</div>
  </div>
</template>