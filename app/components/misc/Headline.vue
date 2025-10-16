<template>
  <hr
    class="border-0 grow rounded-full"
    :style="{
      background: `linear-gradient(${
        side == 'left' ? 90 : 270
      }deg, rgba(1, 250, 253, 0) 14%, rgba(1, 250, 253, 1) 63%, rgba(194, 0, 248, 1) 100%)`,
    }"
  />
</template>

<script lang="ts" setup>
const { side = "left" } = defineProps<{
  side?: "left" | "right";
}>();
</script>

<style></style>
