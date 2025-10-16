<template>
  <div class="fixed top-0 left-0 right-0 bottom-0">
    <ClientOnly>
      <motion.svg width="100%" height="100%" initial="hidden" animate="visible">
        <motion.line
          v-for="i in Math.floor(width / cellSize)"
          :x1="i * cellSize"
          :x2="i * cellSize"
          y1="100%"
          :y2="height"
          stroke="white"
          :variants="drawVerticals"
          :custom="0"
          :style="{
            strokeWidth: 0.75,
            strokeLinecap: 'round',
            fill: 'transparent',
            stroke: '#01fafd',
          }"
          :animate="verticalAnimation()"
        />

        <motion.line
          v-for="i in Math.floor(height / cellSize)"
          x1="100%"
          :x2="width"
          :y1="i * cellSize"
          :y2="i * cellSize"
          stroke="white"
          :variants="drawHorizontals"
          :custom="0"
          :style="{
            strokeWidth: 1,
            strokeLinecap: 'round',
            fill: 'transparent',
            stroke: '#c200f8',
          }"
          :animate="horizontalAnimation()"
        />

        <!-- <template v-if="state == 'clicked'">
          <motion.rect
            v-for="(cell, i) in cells"
            :key="cell.index"
            :x="cell.x"
            :y="cell.y"
            :width="cell.w"
            :height="cell.h"
            :variants="{
              hidden: { opacity: 0, scale: 0.5 },
              visible: { opacity: 1, scale: 1 },
            }"
            :initial="'hidden'"
            :animate="'visible'"
            :transition="{
              delay: i * 0.01,
              duration: 0.1,
              ease: 'easeOut',
            }"
            :fill="(cell.c + cell.r) % 2 === 0 ? '#0fd2ff' : '#f60099'"
          />
        </template> -->
      </motion.svg>
    </ClientOnly>
  </div>
</template>

<script lang="ts" setup>
import { motion, type VariantType } from "motion-v";

const { state } = defineProps<{
  state: "idle" | "hovering" | "clicked";
}>();
const { height, width } = useWindowSize();

const drawVerticals = {
  hidden: { pathLength: 0, opacity: 1 },
  visible: (i) => {
    const delay = i;
    return {
      pathLength: 1,
      opacity: 1,
      transition: {
        pathLength: { delay, type: "spring", duration: 2, bounce: 0 },
        opacity: { delay, duration: 0.01 },
      },
    };
  },
};

const drawHorizontals = {
  hidden: { pathLength: 0, opacity: 1 },
  visible: (i) => {
    const delay = i;
    return {
      pathLength: 1,
      opacity: 1,
      transition: {
        pathLength: { delay, type: "spring", duration: 2, bounce: 0 },
        opacity: { delay, duration: 0.01 },
      },
    };
  },
};

const verticalAnimation = () => {
  if (state == "hovering") {
    return {
      y1: "100%",
      y2: Math.floor(Math.random() * (height.value - 0 + 1)) + 0,
    };
  } else if (state == "clicked") {
    return {
      opacity: 0,
    };
  }

  return {
    y1: "100%",
    y2: height.value,
  };
};

const horizontalAnimation = () => {
  if (state == "hovering") {
    return {
      x1: "100%",
      x2: Math.floor(Math.random() * (width.value - 0 + 1)) + 0,
    };
  } else if (state == "clicked") {
    return {
      opacity: 0,
    };
  }

  return {
    x1: "100%",
    x2: width.value,
  };
};

const cellSize = 30;
const cells = computed(() => {
  const rectSize = cellSize * 4;
  const arr = [];
  const rows = Math.ceil(height.value / rectSize);
  const cols = Math.ceil(width.value / rectSize);
  for (let r = 0; r < rows; r++) {
    for (let c = 0; c < cols; c++) {
      const x = c * rectSize;
      const y = r * rectSize;
      // clamp rect width/height at the right/bottom edges (for partial cells)
      const w = Math.min(rectSize, width.value - x);
      const h = Math.min(rectSize, height.value - y);
      arr.push({ r, c, x, y, w, h, index: r * cols + c });
    }
  }

  // shuffle array
  let currentIndex = arr.length;
  while (currentIndex != 0) {
    // Pick a remaining element...
    let randomIndex = Math.floor(Math.random() * currentIndex);
    currentIndex--;

    // And swap it with the current element.
    [arr[currentIndex], arr[randomIndex]] = [
      arr[randomIndex],
      arr[currentIndex],
    ];
  }

  return arr;
});
</script>

<style></style>
