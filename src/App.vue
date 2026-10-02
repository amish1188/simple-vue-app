<script setup lang="ts">
import { onMounted, ref, watch } from "vue";
import "nve-designsystem/components/nve-switch/nve-switch.component.js";
import "nve-designsystem/components/nve-checkbox/nve-checkbox.component.js";
import "nve-designsystem/components/nve-input/nve-input.component.js";
import "nve-designsystem/components/nve-toggletip/nve-toggletip.component.js";
import "nve-designsystem/components/nve-combobox/nve-combobox.component.js";
import type NveCombobox from "nve-designsystem/components/nve-combobox/nve-combobox.component.js";
import type NveSelectChangeDetail from "nve-designsystem/components/nve-combobox/nve-combobox.component.js";
import "nve-designsystem/components/nve-input/nve-input.component.js";
import type { Option } from "nve-designsystem/components/nve-combobox/nve-combobox.component.js";
import PopoverAnchor from "./components/PopoverAnchor.vue";

type NveComboboxElement = HTMLElement & {
  selectedValues: string[];
};
const result = ref<NveSelectChangeDetail>({ value: "down", action: "select" });

const comboboxRef = ref<NveComboboxElement | null>(null);
const options = ref<Option[]>([
  {
    label: "Option 1",
    value: "option-1",
  },
  {
    label: "Option 2",
    value: "option-2",
  },
  {
    label: "Option 3",
    value: "option-3",
  },
  {
    label: "Option 4",
    value: "option-4",
  },
  {
    label: "Option 5",
    value: "option-5",
  },
  {
    label: "Option 6",
    value: "option-6",
  },
  {
    label: "Option 7",
    value: "option-7",
  },
  {
    label: "Option 8",
    value: "option-8",
  },
  {
    label: "Option 9",
    value: "option-9",
  },
]);
const selectedValues = ref<string[]>([
  "option-1",
  "option-2",
  "option-3",
  "option-4",
  "option-5",
  "option-6",
  "option-7",
  "option-8",
  "option-9",
]);

const handleChange = (event: Event) => {
  const combobox = event.currentTarget as NveCombobox;

  selectedValues.value = [...combobox.selectedValues];

  options.value = options.value.map((option) =>
    option.value === "option-3"
      ? {
          ...option,
          disabled: selectedValues.value.includes("option-2"),
        }
      : option,
  );
};

const handleInput = (event: Event) => {
  console.log("Input event:", event);
};
</script>

<template>
  <label for="inp">
    <div>this is label</div>
  </label>
  <p id="link">some random text for testing</p>
  <input aria-describedby="link" id="inp" />

  <nve-combobox
    :selectedValues="selectedValues"
    multiple
    size="large"
    editable
    :options="options"
    @change="handleChange"
  ></nve-combobox>
  <nve-input @input="handleInput"></nve-input>
  <div class="container">
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <PopoverAnchor />
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
    <div>test2</div>
  </div>
</template>

<style scoped>
.layout {
  position: fixed;
  top: 0;
  left: 0;
  z-index: 2;
  width: 100vw;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.container {
  display: flex;
  flex-direction: row;
}

.popover-anchor {
  anchor-name: --nve-tooltip-anchor;
}

.popover-content {
  position: fixed;
  overflow: visible;
  width: fit-content;
  max-width: 30ch;
  margin: 0;
  padding: 0.75rem 1rem;
  border: 1px solid #d0d7de;
  border-radius: 0.5rem;
  background: white;
  color: #111827;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.12);

  position-anchor: --nve-tooltip-anchor;
  position-area: bottom;
  position-try-fallbacks: flip-block, flip-inline;
}

.popover-content:popover-open {
  display: block;
}
</style>
