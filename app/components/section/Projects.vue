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
            once: true,
          }"
          @animation-complete="onTitleAnimationComplete(index)"
        >
          {{ char }}
        </motion.span>
      </h2>
      <MiscHeadline side="right" class="h-0.5" />
    </div>
    <div class="grid grid-cols-3 gap-8">
      <motion.div
        v-for="(project, index) in projects"
        :key="project.id"
        :initial="{ opacity: 0, scale: 0 }"
        :in-view="{
          opacity: 1,
          scale: 1,
          transition: {
            times: [0, 1],
            delay: 1 + index * 0.3,
          },
        }"
        :in-view-options="{
          once: true,
        }"
      >
        <ItemProject
          :project="project"
          class="border border-primary rounded-lg hover:ring ring-primary transition-all w-full h-full"
        />
      </motion.div>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { motion } from "motion-v";

const titleText = ref("My.Projects");
const titleAnimationComplete = ref(false);
const onTitleAnimationComplete = (index: number) => {
  if (index != titleText.value.length - 1) return;

  titleAnimationComplete.value = true;
};

export type Project = {
  id: number;
  title: string;
  intro: string;
  tags: string[];
  image?: string;
  site?: string;
  github?: string;
};

const projects: Project[] = [
  {
    id: 0,
    title: "qrumble.click",
    intro:
      "A competitive reaction game where users can join quick games or create custom rooms, competing in 5 rounds to test their reaction times",
    image: "/images/projects/qrumble.png",
    site: "https://quick-tap-stage.vercel.app/",
    github: "https://github.com/DaniZGit/quick-tap",
    tags: [
      "Typescript",
      "Vue",
      "Nuxt",
      "TailwindCSS",
      "Golang",
      "Pocketbase",
      "API",
      "Websockets",
    ],
  },
  {
    id: 1,
    title: "recipes.com",
    intro:
      "A recipe discovery platform where users can explore categorized dishes, from breakfast to dessert, and view trending recipes with detailed instructions. It also features a pantry builder tool that helps users find recipes based on ingredients they already have.",
    image: "/images/projects/recipes.png",
    site: "https://recipes-lemon-five.vercel.app/",
    github: "https://github.com/DaniZGit/recipes",
    tags: ["Typescript", "Vue", "Nuxt", "TailwindCSS"],
  },
  {
    id: 2,
    title: "stick.it",
    intro:
      "An album-collecting web app where users can gather albums and stickers by opening packs, adding stickers of different rarities to their collection, or auctioning high-rarity stickers for more tokens",
    image: "/images/projects/stick.it.png",
    site: "https://stick-it-teal.vercel.app",
    github: "https://github.com/DaniZGit/stick.it",
    tags: [
      "Typescript",
      "Vue",
      "Nuxt",
      "TailwindCSS",
      "Golang",
      "Echo",
      "API",
      "Websockets",
    ],
  },
];
</script>

<style></style>
