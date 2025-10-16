<template>
  <div class="flex flex-col overflow-hidden group">
    <div class="max-h-64 overflow-hidden relative">
      <img
        :src="project.image"
        class="h-full w-full aspect-video object-fill group-hover:scale-150 transition-all duration-500 origin-top"
      />
      <div
        class="absolute top-0 left-0 bottom-0 right-0 opacity-0 group-hover:opacity-100 bg-black/30 flex justify-center items-center gap-2 transition-all"
      >
        <UButton
          variant="solid"
          icon="lucide:external-link"
          label="Live"
          color="secondary"
          :to="project.site"
          external
          target="_blank"
          class="active:scale-105 cursor-pointer"
        ></UButton>
        <UButton
          variant="solid"
          color="error"
          icon="lucide:github"
          label="Github"
          :to="project.github"
          external
          target="_blank"
          class="active:scale-105 cursor-pointer"
        ></UButton>
      </div>
    </div>

    <div class="flex flex-col gap-2 p-4 relative">
      <h3
        class="text-xl font-semibold uppercase group-hover:text-primary transition-colors duration-500"
      >
        {{ project.title }}
      </h3>
      <p class="line-clamp-2 text-sm mb-auto">{{ project.intro }}</p>
      <div class="flex gap-2 flex-wrap">
        <UBadge v-for="tag in project.tags">{{ tag }}</UBadge>
      </div>
    </div>
  </div>
</template>

<script lang="ts" setup>
import type { Project } from "../section/Projects.vue";

defineProps<{
  project: Project;
}>();
</script>

<style></style>
