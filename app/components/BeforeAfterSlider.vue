<script setup>
const props = defineProps({
  beforeImage: {
    type: String,
    required: true
  },
  afterImage: {
    type: String,
    required: true
  },
  beforeLabel: {
    type: String,
    default: 'Before'
  },
  afterLabel: {
    type: String,
    default: 'After'
  },
  title: {
    type: String,
    default: 'Transformation'
  }
})

const position = ref(50)
const isFocused = ref(false)
</script>

<template>
  <div class="ba-slider" :class="{ 'is-focused': isFocused }">
    <!-- After image (base layer) -->
    <img
      :src="afterImage"
      :alt="`${title} — ${afterLabel}`"
      class="ba-slider-img ba-slider-img--after"
      draggable="false"
      loading="lazy"
    />

    <!-- Before image (clipped top layer) -->
    <img
      :src="beforeImage"
      :alt="`${title} — ${beforeLabel}`"
      class="ba-slider-img ba-slider-img--before"
      :style="{ clipPath: `inset(0 ${100 - position}% 0 0)` }"
      draggable="false"
      loading="lazy"
    />

    <!-- Floating Before / After pills -->
    <span
      class="ba-pill ba-pill--before"
      :style="{ opacity: position > 12 ? 1 : 0 }"
      aria-hidden="true"
    >
      {{ beforeLabel }}
    </span>
    <span
      class="ba-pill ba-pill--after"
      :style="{ opacity: position < 88 ? 1 : 0 }"
      aria-hidden="true"
    >
      {{ afterLabel }}
    </span>

    <!-- Divider line & circular handle -->
    <div class="ba-divider" :style="{ left: `${position}%` }" aria-hidden="true">
      <div class="ba-handle">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
          <polyline points="9 6 3 12 9 18"></polyline>
          <polyline points="15 6 21 12 15 18"></polyline>
        </svg>
      </div>
    </div>

    <!-- Native accessible range input overlay -->
    <input
      v-model.number="position"
      type="range"
      min="0"
      max="100"
      step="0.5"
      class="ba-range-input"
      :aria-label="`${title}: ${beforeLabel} / ${afterLabel}`"
      :aria-valuetext="`${Math.round(position)}% ${beforeLabel}, ${Math.round(100 - position)}% ${afterLabel}`"
      @pointerdown.stop
      @touchstart.stop
      @focus="isFocused = true"
      @blur="isFocused = false"
    />
  </div>
</template>
