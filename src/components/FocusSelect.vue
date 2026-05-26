<script setup lang="ts">
import { ref, computed, nextTick } from "vue";

// hardcoded options
const options = [
  "Choose a Fruit",
  "Apple",
  "Banana",
  "Blueberry",
  "Boysenberry",
  "Cherry",
  "Cranberry",
  "Durian",
  "Eggplant",
  "Fig",
  "Grape",
  "Guava",
  "Huckleberry",
];

// state
const open = ref(false);
const activeIndex = ref(0);
const selectedIndex = ref(0);
const searchString = ref("");
let searchTimeout: number | null = null;

// refs
const comboRef = ref<HTMLElement | null>(null);
const listboxRef = ref<HTMLElement | null>(null);

const selectedValue = computed(() => options[selectedIndex.value]);

// helpers
function filterOptions(filter: string) {
  return options.filter((option) =>
    option.toLowerCase().startsWith(filter.toLowerCase()),
  );
}

function getIndexByLetter(filter: string, startIndex = 0) {
  const ordered = [
    ...options.slice(startIndex),
    ...options.slice(0, startIndex),
  ];

  const match = filterOptions(filter).find((opt) => ordered.includes(opt));

  if (match) return options.indexOf(match);

  const allSame = filter.split("").every((l) => l === filter[0]);
  if (allSame) {
    const matches = filterOptions(filter[0]);
    return options.indexOf(matches[0]);
  }

  return -1;
}

// keyboard
function onKeydown(e: KeyboardEvent) {
  const max = options.length - 1;

  if (e.key.length === 1 && e.key !== " ") {
    handleTypeahead(e.key);
    return;
  }

  switch (e.key) {
    case "ArrowDown":
      e.preventDefault();
      open.value = true;
      activeIndex.value = Math.min(max, activeIndex.value + 1);
      scrollIntoView();
      break;

    case "ArrowUp":
      e.preventDefault();
      open.value = true;
      activeIndex.value = Math.max(0, activeIndex.value - 1);
      scrollIntoView();
      break;

    case "Home":
      e.preventDefault();
      open.value = true;
      activeIndex.value = 0;
      scrollIntoView();
      break;

    case "End":
      e.preventDefault();
      open.value = true;
      activeIndex.value = max;
      scrollIntoView();
      break;

    case "Enter":
    case " ":
      e.preventDefault();
      selectOption(activeIndex.value);
      break;

    case "Escape":
      e.preventDefault();
      open.value = false;
      if (comboRef.value) {
        comboRef.value.focus();
      }
      break;
  }
}

// typeahead
function handleTypeahead(char: string) {
  open.value = true;

  if (searchTimeout) clearTimeout(searchTimeout);

  searchString.value += char.toLowerCase();

  searchTimeout = window.setTimeout(() => {
    searchString.value = "";
  }, 500);

  const index = getIndexByLetter(searchString.value, activeIndex.value + 1);

  if (index >= 0) {
    activeIndex.value = index;
    scrollIntoView();
  }
}

// select
function selectOption(index: number) {
  selectedIndex.value = index;
  activeIndex.value = index;
  open.value = false;

  if (comboRef.value) {
    comboRef.value.focus();
  }
}

// click
function onOptionClick(index: number) {
  selectOption(index);
}

// scroll into view and move focus to the active option
function scrollIntoView() {
  nextTick(() => {
    const el = document.getElementById(
      `option-${activeIndex.value}`,
    ) as HTMLElement | null;
    const parent = listboxRef.value;

    if (!el || !parent) return;

    const { offsetTop, offsetHeight } = el;
    const { scrollTop, clientHeight } = parent;

    if (offsetTop < scrollTop) {
      parent.scrollTop = offsetTop;
    } else if (offsetTop + offsetHeight > scrollTop + clientHeight) {
      parent.scrollTop = offsetTop - clientHeight + offsetHeight;
    }

    el.focus();
  });
}

// blur handling
function onFocusOut(e: FocusEvent) {
  const next = e.relatedTarget as Node | null;
  const root = e.currentTarget as HTMLElement | null;

  if (next && root?.contains(next)) return;

  open.value = false;
}

function toggleOpen() {
  const wasOpen = open.value;
  open.value = !open.value;

  if (!wasOpen && open.value) {
    scrollIntoView();
  }
}
</script>

<template>
  <div class="combobox" @focusout="onFocusOut" @keydown="onKeydown">
    <label id="combo-label">Choose a fruit</label>

    <div
      ref="comboRef"
      role="combobox"
      tabindex="0"
      aria-labelledby="combo-label"
      aria-haspopup="listbox"
      :aria-expanded="open"
      @click="toggleOpen"
      class="combo-input"
    >
      {{ selectedValue }}
    </div>

    <div
      v-show="open"
      ref="listboxRef"
      role="listbox"
      id="listbox"
      class="listbox"
    >
      <div
        v-for="(option, i) in options"
        :key="i"
        :id="`option-${i}`"
        role="option"
        :aria-selected="i === selectedIndex"
        :tabindex="i === activeIndex ? 0 : -1"
        :class="['option', { 'option-current': i === activeIndex }]"
        @click.stop="onOptionClick(i)"
      >
        {{ option }}
      </div>
    </div>
  </div>
</template>

<style scoped>
.combobox {
  position: relative;
  width: 250px;
}

.combo-input {
  border: 1px solid #ccc;
  padding: 8px;
  cursor: pointer;
  background: white;
}

.listbox {
  border: 1px solid #ccc;
  max-height: 200px;
  overflow: auto;
  background: white;
}

.option {
  padding: 8px;
}

.option-current {
  background: #eee;
}
</style>
