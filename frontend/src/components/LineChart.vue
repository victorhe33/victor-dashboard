<script setup>
import { computed } from 'vue'

// series: [{ name, values: number[], dashed? }]
const props = defineProps({ labels: Array, series: Array })

const W = 600, H = 180, P = 24
const max = computed(() => Math.max(1, ...props.series.flatMap((s) => s.values)))
const x = (i) => P + (i * (W - 2 * P)) / Math.max(1, props.labels.length - 1)
const y = (v) => H - P - (v / max.value) * (H - 2 * P)
const points = (vals) => vals.map((v, i) => `${x(i)},${y(v)}`).join(' ')
</script>

<template>
  <svg :viewBox="`0 0 ${W} ${H}`" class="chart">
    <line :x1="P" :x2="W - P" :y1="H - P" :y2="H - P" class="axis" />
    <text :x="2" :y="y(max) + 4" class="tick">{{ +max.toFixed(1) }}</text>
    <text v-for="(l, i) in labels" :key="l" :x="x(i)" :y="H - 6" class="tick" text-anchor="middle">{{ l }}</text>
    <g v-for="s in series" :key="s.name" :class="['line', { dashed: s.dashed }]">
      <polyline :points="points(s.values)" fill="none" />
      <circle v-for="(v, i) in s.values" :key="i" :cx="x(i)" :cy="y(v)" r="3">
        <title>{{ s.name }} {{ labels[i] }}: {{ v }}</title>
      </circle>
    </g>
  </svg>
  <p class="legend">
    <span v-for="s in series" :key="s.name" :class="['line', { dashed: s.dashed }]">
      <svg width="18" height="6"><line x1="0" x2="18" y1="3" y2="3" /></svg>{{ s.name }}
    </span>
  </p>
</template>
