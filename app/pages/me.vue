<script lang="ts" setup>
import { animate, motion, spring } from "motion-v";
import { useScroll } from "@vueuse/core";
import type { NavButton } from "~/types/misc";

const topHeightOffsetPercentage = ref(0.075);
const contentPercentage = computed(() => 1 - topHeightOffsetPercentage.value);
const { width, height } = useWindowSize();
const state = ref<"loading" | "clickable" | "loading-section">("loading");

const canInteract = ref(false);
const buttons = ref<NavButton[]>([
  {
    id: "projects",
    label: "Projects",
    link: "#projects",
  },
  {
    id: "skills",
    label: "Skills",
    link: "#skills",
  },
  {
    id: "about",
    label: "About",
    link: "#about",
  },
  {
    id: "contact",
    label: "Contact",
    link: "#about",
  },
]);

const container = useTemplateRef("container");
const yValues = buttons.value.map(() => useMotionValue(0));
const { y } = useScroll(container, {
  onScroll: () => {
    console.log("scrolligngg");
    buttons.value.forEach((_, i) => {
      yValues[i]?.set(
        (Math.max(height.value - y.value, 0) / height.value) *
          (i % 2 == 0 ? -75 : 75)
      );
    });
  },
});

// 🖱️ WHEEL SCROLL
const scrollY = ref(0);
const smoothY = ref(0);
const handleWheel = (event: WheelEvent) => {
  if (event.deltaY < 0) {
    setScrollY(scrollY.value - Math.abs(event.deltaY));
  } else if (event.deltaY > 0) {
    setScrollY(scrollY.value + Math.abs(event.deltaY));
  }
};

let lastTouchY: number | undefined | null = undefined;
const handleTouchMove = (event: TouchEvent) => {
  const touchY = event.touches[0]?.clientY;
  if (touchY && lastTouchY !== null && lastTouchY !== undefined) {
    const deltaY = touchY - lastTouchY;
    setScrollY(scrollY.value + deltaY);
  }

  lastTouchY = touchY;
};

const setScrollY = (deltaY: number) => {
  if (!canInteract.value) return;

  scrollY.value = Math.min(
    Math.max(deltaY, 0),
    height.value * contentPercentage.value * 4
  );

  animate(smoothY.value, scrollY.value, {
    duration: 0.2,
    ease: "circOut",
    onUpdate: (latest) => {
      smoothY.value = latest;

      buttons.value.forEach((_, i) => {
        yValues[i]?.set(
          Math.max(
            scrollHeightPercentage.value,
            topHeightOffsetPercentage.value
          ) * (i % 2 == 0 ? -100 : 100)
        );
      });
    },
  });
};

const onButtonAnimationComplete = (index: number) => {
  if (index !== buttons.value.length - 1) return;

  if (state.value === "loading") state.value = "clickable";
  canInteract.value = true;
};

const activeTab = ref<NavButton["id"]>();
const projectsRef = useTemplateRef("projects");
const skillsRef = useTemplateRef("skills");
const onButtonClick = (button: NavButton) => {
  state.value = "loading-section";

  activeTab.value = button.id;

  switch (button.link) {
    case "#projects":
      setScrollY(height.value * contentPercentage.value);
      projectsRef.value?.scrollIntoView({ behavior: "smooth" });
      break;
    case "#skills":
      setScrollY(height.value * contentPercentage.value * 2);
      skillsRef.value?.scrollIntoView({ behavior: "smooth" });
      break;
  }
};

const projectsAreVisible = useElementVisibility(projectsRef, {
  threshold: 0.6,
  rootMargin: "0px 0px 600px 0px",
});
const skillsAreVisible = useElementVisibility(skillsRef);

const visibleSection = computed(() => {
  if (projectsAreVisible.value) return "projects";
  else if (skillsAreVisible.value) return "skills";

  return null;
});

const scrollHeightPercentage = computed(() => {
  return Math.max(height.value - smoothY.value, 0) / height.value;
});
</script>
<template>
  <div
    ref="container"
    class="h-dvh overflow-hidden relative"
    @wheel="handleWheel"
    @touchmove="handleTouchMove"
  >
    <div
      class="bg-[url(/images/giphy-ezgif.com-crop.gif)] bg-no-repeat bg-cover absolute top-0 left-0 right-0 bottom-0 -z-10"
    >
      <motion.div
        class="w-full h-full"
        :initial="{
          background:
            'radial-gradient(circle,rgba(0, 0, 0, 0) 0%, rgba(0, 0, 0, 1) 10%)',
        }"
        :in-view="{
          background:
            'radial-gradient(circle,rgba(0, 0, 0, 0) 80%, rgba(0, 0, 0, 1) 100%)',
          transition: {
            duration: 0.75,
          },
        }"
      >
      </motion.div>
    </div>
    <div
      class="flex justify-center items-center gap-4 h-full z-20 relative"
      :style="{
        height: `${Math.max(
          scrollHeightPercentage * 100,
          topHeightOffsetPercentage * 100
        )}% !important`,
      }"
    >
      <motion.div
        v-for="(button, i) in buttons"
        class="flex group cursor-pointer relative h-full"
        @click="onButtonClick(button)"
      >
        <div
          class="bg-holy opacity-0 transition-opacity duration-500 absolute top-0 left-0 right-0 bottom-0"
          :class="{ 'group-hover:opacity-100': canInteract }"
        />
        <motion.span
          :style="{
            y: yValues[i],
            rotate:
              Math.max(scrollHeightPercentage, topHeightOffsetPercentage) *
              (i % 2 == 0 ? 20 : -20),
          }"
          :variants="{
            offscreen: {
              y: i % 2 == 0 ? -75 : 75,
              opacity: 0,
              transition: {
                duration: 1,
                times: [0, 1],
                delay: i * 0.5,
              },
            },
            onscreen: {
              y: i % 2 == 0 ? -100 : 100,
              opacity: 1,
              transition: {
                duration: 1,
                times: [0, 1],
                delay: 0.5 + i * 0.5,
              },
            },
          }"
          initial="offscreen"
          while-in-view="onscreen"
          class="inline-block my-auto sticky top-0 z-40"
          @animation-complete="onButtonAnimationComplete(i)"
        >
          <UButton
            variant="link"
            :ui="{ base: 'px-16 py-3' }"
            class="glitch-border active:scale-105"
            :class="{
              'group-hover:animate-wiggle ': canInteract,
              'glitch-hover ': visibleSection == button.id,
            }"
          >
            {{ button.label }}
          </UButton>
        </motion.span>
      </motion.div>
    </div>
    <div
      ref="scroll-container"
      class="w-dvw h-0 z-20"
      :class="{
        'overflow-y-auto':
          scrollHeightPercentage <= topHeightOffsetPercentage || activeTab,
      }"
      :style="{
        height: `${Math.min(
          (1 - scrollHeightPercentage) * 100,
          contentPercentage * 100
        )}% !important`,
      }"
    >
      <div
        ref="projects"
        class="w-full shrink-0 pt-8"
        :style="{ height: `${contentPercentage * 100}vh` }"
      >
        <SectionProjects class="max-w-7xl mx-auto" />
      </div>
      <div
        ref="skills"
        class="w-full shrink-0 pt-8"
        :style="{ height: `${contentPercentage * 100}vh` }"
      >
        <SectionSkills class="max-w-7xl mx-auto" />
      </div>
    </div>
  </div>
</template>

<style></style>
