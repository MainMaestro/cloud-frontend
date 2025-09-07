<script setup lang="ts">
import type { Node } from "@/models";
import { TOKEN } from "@/consts";

const { data: connected, error } = await useFetch<{ nodes: Node[] }>("/api/clients/", {
  server: false,
  headers: {
    Authorization: TOKEN,
  },
});

if (error.value) {
  console.error(error.value);
}
</script>

<template>
  <h1 class="text-sm">Zarinit routers</h1>
  <div class="flex">
    <NodeCard v-for="node in connected?.nodes" :key="node.id" :node="node" />
    <div v-if="!connected?.nodes?.length">No routers found</div>
  </div>
</template>
