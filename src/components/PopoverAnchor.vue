<script setup lang="ts">
import { onMounted, onUnmounted, ref } from "vue";

type Placement = "top" | "bottom" | "left" | "right";

const props = withDefaults(
  defineProps<{
    placement?: Placement;
    gap?: number;
  }>(),
  {
    placement: "left",
    gap: 8,
  },
);

const anchor = ref<HTMLElement | null>(null);
const popover = ref<HTMLElement | null>(null);

const fallbackMap: Record<Placement, Placement> = {
  top: "bottom",
  bottom: "top",
  left: "right",
  right: "left",
};

let resizeObserver: ResizeObserver | undefined;
let frame: number | undefined;

function getAvailableSpace(rect: DOMRect): Record<Placement, number> {
  return {
    top: rect.top,
    bottom: window.innerHeight - rect.bottom,
    left: rect.left,
    right: window.innerWidth - rect.right,
  };
}

function getRequiredSpace(rect: DOMRect): Record<Placement, number> {
  return {
    top: rect.height + props.gap,
    bottom: rect.height + props.gap,
    left: rect.width + props.gap,
    right: rect.width + props.gap,
  };
}

function updatePlacement() {
  if (!anchor.value || !popover.value) return;

  const anchorRect = anchor.value.getBoundingClientRect();
  const popoverRect = popover.value.getBoundingClientRect();

  const available = getAvailableSpace(anchorRect);
  const required = getRequiredSpace(popoverRect);

  const preferred = props.placement;
  const fallback = fallbackMap[preferred];

  let placement = preferred;

  if (available[preferred] < required[preferred]) {
    placement = fallback;
  }

  popover.value.style.setProperty("--placement", placement);
}

function scheduleUpdate() {
  if (frame) cancelAnimationFrame(frame);

  frame = requestAnimationFrame(updatePlacement);
}

function handleToggle(event: ToggleEvent) {
  if (event.newState === "open") {
    scheduleUpdate();
  }
}

onMounted(() => {
  popover.value?.addEventListener("toggle", handleToggle);

  window.addEventListener("scroll", scheduleUpdate, true);

  window.addEventListener("resize", scheduleUpdate);

  resizeObserver = new ResizeObserver(scheduleUpdate);

  if (anchor.value) {
    resizeObserver.observe(anchor.value);
  }

  if (popover.value) {
    resizeObserver.observe(popover.value);
  }
});

onUnmounted(() => {
  popover.value?.removeEventListener("toggle", handleToggle);

  window.removeEventListener("scroll", scheduleUpdate, true);

  window.removeEventListener("resize", scheduleUpdate);

  resizeObserver?.disconnect();

  if (frame) {
    cancelAnimationFrame(frame);
  }
});
</script>

<template>
  <button ref="anchor" popovertarget="pop" class="anchor">Open popover</button>

  <div ref="popover" id="pop" class="popover" popover>test</div>
</template>

<style scoped>
.anchor {
  anchor-name: --my-anchor;
}

.popover {
  position: absolute;
  position-anchor: --my-anchor;

  position-area: var(--placement, top);

  min-width: max-content;
}
</style>
