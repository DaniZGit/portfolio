<template>
  <div>
    <div class="flex justify-center gap-16 items-center mb-16">
      <MiscHeadline class="h-0.5" />
      <h2
        class="text-6xl font-semibold text-center"
        :class="{
          'glitch-hover animate-[wiggle-interval_4s_ease-in-out_infinite]':
            titleAnimationComplete,
        }"
      >
        <motion.span
          v-for="(char, index) in titleText.split('')"
          :initial="{
            opacity: 0,
          }"
          :in-view="{
            opacity: 1,
            transition: {
              times: [0, 1],
              delay: index * 0.075,
            },
          }"
          :in-view-options="{
            once: false,
          }"
          @animation-complete="onTitleAnimationComplete(index)"
        >
          {{ char }}
        </motion.span>
      </h2>
      <MiscHeadline side="right" class="h-0.5" />
    </div>
    <div class="grid grid-cols-2 gap-8">
      <motion.div
        :initial="{
          opacity: 0,
        }"
        :in-view="{
          opacity: 1,
          transition: {
            duration: 0.5,
            delay: 1,
          },
        }"
        :style="{
          borderWidth: '4px',
          borderRadius: '15px',
          borderImage:
            'linear-gradient(90deg, rgba(1,250,253,1) 63%, rgba(194,0,248,1) 100%) 1',
        }"
        class="p-4 relative"
      >
        <motion.h4
          :initial="{
            opacity: 0,
          }"
          :in-view="{
            opacity: 1,
            transition: {
              duration: 0.5,
              delay: 1.75,
            },
          }"
          class="text-5xl text-primary/60 absolute top-0 left-0 right-0 bottom-0 rotate-30 flex justify-center items-center"
        >
          Frontend
        </motion.h4>
        <motion.div
          v-for="(skill, i) in frontendSkills"
          :initial="{
            opacity: 0,
          }"
          :in-view="{
            opacity: 1,
            transition: {
              duration: 0.5,
              delay: 1.25 + i * 0.4,
            },
          }"
          class="flex items-center gap-2 group"
          :class="{
            'pt-2': i < frontendSkills.length,
          }"
        >
          <span
            class="text-2xl group-hover:font-semibold transition-all mr-auto"
            >{{ skill.title }}</span
          >
          <span
            class="h-3 w-1/5 transition-all flex rounded-full border border-primary/40 overflow-hidden rotate-180"
          >
            <motion.span
              :initial="{
                width: 0,
              }"
              :in-view="{
                width: `${skill.level * 100}%`,
                transition: {
                  duration: 0.5,
                  delay: 1.25 + i * 0.4,
                },
              }"
              class="bg-primary"
            />
          </span>
          <span class="text-lg">{{ skill.level * 100 }}%</span>
        </motion.div>
      </motion.div>
      <motion.div
        :initial="{
          opacity: 0,
        }"
        :in-view="{
          opacity: 1,
          transition: {
            duration: 0.5,
            delay: 1,
          },
        }"
        :in-view-options="{
          once: false,
        }"
        :style="{
          borderWidth: '4px',
          borderRadius: '15px',
          borderImage:
            'linear-gradient(270deg, rgba(1,250,253,1) 63%, rgba(194,0,248,1) 100%) 1',
        }"
        class="p-4 flex flex-col relative"
      >
        <motion.h4
          :initial="{
            opacity: 0,
          }"
          :in-view="{
            opacity: 1,
            transition: {
              duration: 0.5,
              delay: 1.75,
            },
          }"
          class="text-5xl text-primary/60 absolute top-0 left-0 right-0 bottom-0 -rotate-30 flex justify-center items-center"
        >
          Backend
        </motion.h4>
        <motion.div
          v-for="(skill, i) in backendSkills"
          :initial="{
            opacity: 0,
          }"
          :in-view="{
            opacity: 1,
            transition: {
              duration: 0.5,
              delay: 1.25 + i * 0.4,
            },
          }"
          class="flex items-center gap-2 group flex-row-reverse"
          :class="{
            'pt-2': i < backendSkills.length,
          }"
        >
          <span
            class="text-2xl group-hover:font-semibold transition-all ml-auto"
            >{{ skill.title }}</span
          >
          <span
            class="h-3 w-1/5 transition-all flex rounded-full border border-primary/40 overflow-hidden"
          >
            <motion.span
              :initial="{
                width: 0,
              }"
              :in-view="{
                width: `${skill.level * 100}%`,
                transition: {
                  duration: 0.5,
                  delay: 1.25 + i * 0.4,
                },
              }"
              class="bg-primary w-0"
            />
          </span>
          <span class="text-lg">{{ skill.level * 100 }}%</span>
        </motion.div>
      </motion.div>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { motion } from "motion-v";

const titleText = ref("My.Skills");
const titleAnimationComplete = ref(false);
const onTitleAnimationComplete = (index: number) => {
  if (index != titleText.value.length - 1) return;

  titleAnimationComplete.value = true;
};

export type Skill = {
  id: number;
  title: string;
  level: number;
};

const frontendSkills: Skill[] = [
  {
    id: 0,
    title: "Typescript",
    level: 0.8,
  },
  {
    id: 1,
    title: "Vue",
    level: 0.8,
  },
  {
    id: 2,
    title: "Nuxt",
    level: 0.7,
  },
  {
    id: 3,
    title: "TailwindCSS",
    level: 0.8,
  },
];

const backendSkills: Skill[] = [
  {
    id: 0,
    title: "Php",
    level: 0.8,
  },
  {
    id: 1,
    title: "Silverstripe",
    level: 0.75,
  },
  {
    id: 2,
    title: "Laravel",
    level: 0.25,
  },
  {
    id: 3,
    title: "Golang",
    level: 0.25,
  },
];
</script>

<style></style>
