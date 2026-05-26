<script setup lang="ts">
import { computed, ref } from "vue";
import FormValidationSimple from "./components/FormValidationSimple.vue";
import PresentationSlider from "./components/PresentationSlider.vue";
import FormValidationErrorMessage from "./components/FormValidationErrorMessage.vue";
import FormGlobalValidation from "./components/FormGlobalValidation.vue";
import FormValidationSimpleHelpers from "./components/FormValidationSimpleHelpers.vue";
import "highlight.js/styles/github-dark.css";

type Slide = {
  id: string;
  eyebrow: string;
  title?: string;
  subtitle?: string;
};

const slides: Slide[] = [
  {
    id: "simple-rules",
    eyebrow: "",
    title: "Validering i designsystemet",
    subtitle: "",
  },
  {
    id: "validation-model",
    eyebrow: "Validering i designsystemet",
    subtitle: "Valideringsmodell",
  },

  {
    id: "error-message",
    eyebrow: "Validering i designsystemet",
    subtitle: "Prosjekter som allerede har sitt eget valideringssystem",
  },
  {
    id: "validate-global",
    eyebrow: "Validering i designsystemet",
    subtitle: "Funksjonsbasert validering - global valideringsmetode",
  },
  {
    id: "simple-validation",
    eyebrow: "Validering i designsystemet",
    title: "",
    subtitle: "Funksjonsbasert validering - regler",
  },
  {
    id: "simple-validation-helper-rules",
    eyebrow: "Validering i designsystemet",
    title: "",
    subtitle: "Funksjonsbasert validering - mulige hjelpelinjer",
  },
];

const currentSlideIndex = ref(0);

const activeSlide = computed(() => slides[currentSlideIndex.value]);

const goToPreviousSlide = () => {
  currentSlideIndex.value =
    currentSlideIndex.value === 0
      ? slides.length - 1
      : currentSlideIndex.value - 1;
};

const goToNextSlide = () => {
  currentSlideIndex.value =
    currentSlideIndex.value === slides.length - 1
      ? 0
      : currentSlideIndex.value + 1;
};
</script>

<template>
  <div class="layout">
    <PresentationSlider
      :slides="slides"
      :currentSlideIndex="currentSlideIndex"
      @previous="goToPreviousSlide"
      @next="goToNextSlide"
    />

    <FormValidationSimple v-if="activeSlide.id === 'simple-validation'" />
    <FormValidationErrorMessage
      v-else-if="activeSlide.id === 'error-message'"
    />
    <FormGlobalValidation v-else-if="activeSlide.id === 'validate-global'" />
    <FormValidationSimpleHelpers
      v-else-if="activeSlide.id === 'simple-validation-helper-rules'"
    />
  </div>
</template>

<style scoped>
.layout {
  display: flex;
  margin: 0 auto;
  flex-direction: column;
  width: 90%;
  gap: 2rem;
}
</style>
