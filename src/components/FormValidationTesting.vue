<script setup lang="ts">
import "nve-designsystem/components/nve-input/nve-input.component.js";
import "nve-designsystem/components/nve-button/nve-button.component.js";
import {
  validateForm,
  rules,
} from "nve-designsystem/validation/validateForm.js";
import { ref } from "vue";

const inputValue = ref("");

const handleSubmit = (e: SubmitEvent) => {
  const result = validateForm(e);
  if (!result.isValid) {
    result.firstInvalidField?.focus();
  }
};
</script>

<template>
  <form @submit.prevent="handleSubmit">
    <nve-input
      v-model="inputValue"
      :validationRules="[
        (value: string) => rules.required(value) || 'Feltet er påkrevd',
      ]"
    ></nve-input>
    <nve-button type="submit">Submit</nve-button>
  </form>
</template>

<style scoped></style>
