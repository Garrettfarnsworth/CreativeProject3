<template>
  <main class="home">
    <h1>Travel Tracker</h1>
    <p class="tagline">Everywhere I've been, and when.</p>

    <form class="entry-form" @submit.prevent="addTrip">
      <input
        v-model.trim="place"
        placeholder="Place (e.g. Portland, OR)"
        required
        aria-label="Place"
      >
      <input v-model="date" type="date" required aria-label="Date visited">
      <input
        v-model.trim="note"
        placeholder="Note (optional)"
        aria-label="Note"
      >
      <button type="submit">Add trip</button>
    </form>

    <p v-if="trips.length === 0" class="empty">
      No trips yet — add your first one above.
    </p>

    <TransitionGroup v-else tag="ul" name="list" class="trips">
      <li v-for="trip in sortedTrips" :key="trip.id">
        <div class="trip-text">
          <strong>{{ trip.place }}</strong>
          <time :datetime="trip.date">{{ formatDate(trip.date) }}</time>
          <em v-if="trip.note">{{ trip.note }}</em>
        </div>
        <button class="remove" aria-label="Remove trip" @click="removeTrip(trip.id)">
          ✕
        </button>
      </li>
    </TransitionGroup>

    <p v-if="trips.length" class="count">
      {{ trips.length }} trip{{ trips.length === 1 ? '' : 's' }} logged
    </p>
  </main>
</template>

<script setup>
import { ref, computed, watch } from 'vue'

const STORAGE_KEY = 'travel-tracker-trips'

const place = ref('')
const date = ref('')
const note = ref('')
const trips = ref(load())

function load() {
  try {
    return JSON.parse(localStorage.getItem(STORAGE_KEY)) ?? []
  } catch {
    return []
  }
}

watch(trips, (value) => {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(value))
}, { deep: true })

const sortedTrips = computed(() =>
  [...trips.value].sort((a, b) => b.date.localeCompare(a.date))
)

function addTrip() {
  trips.value.push({
    id: crypto.randomUUID(),
    place: place.value,
    date: date.value,
    note: note.value
  })
  place.value = ''
  date.value = ''
  note.value = ''
}

function removeTrip(id) {
  trips.value = trips.value.filter((trip) => trip.id !== id)
}

function formatDate(iso) {
  return new Date(`${iso}T00:00:00`).toLocaleDateString(undefined, {
    year: 'numeric',
    month: 'long',
    day: 'numeric'
  })
}
</script>

<style scoped>
.tagline {
  color: #666;
}

.entry-form {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  justify-content: center;
  margin-bottom: 2rem;
}

.entry-form input {
  padding: 0.5rem 0.75rem;
  border: 1px solid #ccc;
  border-radius: 6px;
  font: inherit;
}

.entry-form button {
  padding: 0.5rem 1rem;
  border: none;
  border-radius: 6px;
  background: #42b983;
  color: white;
  font: inherit;
  font-weight: bold;
  cursor: pointer;
}

.entry-form button:hover {
  background: #369b6f;
}

.empty,
.count {
  color: #888;
}

.trips {
  list-style: none;
  padding: 0;
  margin: 0;
  text-align: left;
}

.trips li {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  padding: 0.75rem 1rem;
  margin-bottom: 0.5rem;
  background: white;
  border: 1px solid #eee;
  border-radius: 8px;
}

.trip-text {
  display: flex;
  flex-direction: column;
  gap: 0.15rem;
}

.trip-text time {
  color: #42b983;
  font-size: 0.9rem;
}

.trip-text em {
  color: #777;
  font-size: 0.9rem;
}

.remove {
  border: none;
  background: none;
  color: #bbb;
  font-size: 1rem;
  cursor: pointer;
}

.remove:hover {
  color: #e05555;
}

.list-enter-active,
.list-leave-active {
  transition: all 0.25s ease;
}

.list-enter-from,
.list-leave-to {
  opacity: 0;
  transform: translateY(-6px);
}
</style>
