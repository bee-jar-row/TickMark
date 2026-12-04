<script setup>
import { doneTasks, go } from '../store.js';
import { fmtDate } from '@shared/priority.js';
import UrgencyTag from './UrgencyTag.vue';
</script>

<template>
  <div>
    <div v-if="!doneTasks.length" class="empty">
      <div class="big">Nothing finished yet.</div>
      <p>Tasks you mark done land here. You can always reopen them.</p>
    </div>
    <ol v-else class="list">
      <li v-for="t in doneTasks" :key="t.id" class="card">
        <button class="open" :aria-label="`${t.title}, ${t.course}, done. Open`" @click="go('detail', t.id)"></button>
        <span class="body">
          <UrgencyTag level="done" />
          <h3>{{ t.title }}</h3>
          <p class="course">{{ t.course }} · was due {{ fmtDate(t.deadline) }} · {{ t.weight }}%</p>
        </span>
      </li>
    </ol>
  </div>
</template>

<style scoped>
.empty .big {
  font-weight: 800;
  font-size: 1.3em;
  color: var(--ink);
  margin: 10px 0 6px;
}

.list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.card {
  position: relative;
  display: flex;
  align-items: center;
  gap: 14px;
  background: var(--paper);
  border: 1.5px solid var(--line);
  border-radius: 16px;
  padding: 14px 16px;
  cursor: pointer;
  transition: background 0.15s ease, transform 0.15s ease;
}

.card:hover {
  background: var(--soft);
  transform: translateY(-1px);
}

.card .open {
  position: absolute;
  inset: 0;
  border: none;
  background: none;
  border-radius: 16px;
  cursor: pointer;
}

.card .open:focus-visible {
  outline-offset: -3px;
}

.card .body {
  flex: 1;
  min-width: 0;
}

.card h3 {
  margin: 4px 0 2px;
  font-size: 1.02em;
  font-weight: 700;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.card .course {
  color: var(--ink-2);
  font-size: 0.86em;
  margin: 0;
}
</style>
