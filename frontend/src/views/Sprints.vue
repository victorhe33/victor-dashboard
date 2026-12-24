<script setup>
import { computed, onMounted, ref } from 'vue'
import LineChart from '../components/LineChart.vue'

const sprints = ref([])
const error = ref(null)

onMounted(async () => {
  try {
    const res = await fetch('/api/sprints')
    if (!res.ok) throw new Error(`/api/sprints: ${res.status}`)
    sprints.value = await res.json()
  } catch (e) {
    error.value = e.message
  }
})

const rate = (s) => (s.days ? +(s.points / s.days).toFixed(2) : 0)
const labels = computed(() => sprints.value.map((s) => `S${s.sprint}${s.in_progress ? '*' : ''}`))
</script>

<template>
  <p v-if="error" class="error">{{ error }}</p>

  <template v-if="sprints.length">
    <h2>Points per sprint</h2>
    <LineChart
      :labels="labels"
      :series="[
        { name: 'Me', values: sprints.map((s) => s.points) },
        { name: 'Team avg', values: sprints.map((s) => s.team_avg), dashed: true },
      ]"
    />

    <h2>Points per day worked</h2>
    <LineChart
      :labels="labels"
      :series="[
        { name: 'Me', values: sprints.map(rate) },
        { name: 'Team', values: sprints.map((s) => s.team_rate), dashed: true },
      ]"
    />

    <table>
      <thead>
        <tr><th>Sprint</th><th>Name</th><th>Start</th><th>Days</th><th>Points</th><th>Pts/day</th><th>Team avg</th><th>Team pts/day</th></tr>
      </thead>
      <tbody>
        <tr v-for="(s, i) in sprints" :key="s.sprint">
          <td>{{ labels[i] }}</td><td>{{ s.name }}</td><td>{{ s.start }}</td><td>{{ s.days }}</td><td>{{ s.points }}</td>
          <td>{{ rate(s) }}</td><td>{{ s.team_avg }}</td><td>{{ s.team_rate }}</td>
        </tr>
      </tbody>
    </table>
    <p class="note">* in progress (days and points so far)</p>
  </template>
</template>
