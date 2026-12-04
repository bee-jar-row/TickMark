<script setup>
import { computed } from 'vue';
import UrgencyTag from './UrgencyTag.vue';
import { state, byId, openSheet, setDone, undo, deleteTask } from '../store.js';
import { level, reason, startBy, hoursLeft, effort, fmtHours, fmtDate } from '@shared/priority.js';

const t = computed(() => byId(state.view.id));
const urgent = computed(() => t.value && ['now', 'today'].includes(level(t.value, state.now)));

const R = 16;
const C = 2 * Math.PI * R;
const progress = computed(() => Math.min(100, Math.max(0, Number(t.value?.progress) || 0)));
const ringOffset = computed(() => C * (1 - progress.value / 100));
</script>

<template>
  <div v-if="t">
    <section class="d-head" :class="{ urgent, 'on-crimson': urgent }">
      <div class="head-top">
        <div>
          <UrgencyTag :level="level(t, state.now)" />
          <h2>{{ t.title }}</h2>
          <p class="course">{{ t.course }}</p>
        </div>
        <svg class="ring" width="58" height="58" viewBox="0 0 40 40" role="img" :aria-label="`${progress}% done`">
          <circle class="ring-track" cx="20" cy="20" :r="R" fill="none" stroke-width="4" />
          <circle
            class="ring-val"
            cx="20"
            cy="20"
            :r="R"
            fill="none"
            stroke-width="4"
            stroke-linecap="round"
            :stroke-dasharray="C"
            :stroke-dashoffset="ringOffset"
            transform="rotate(-90 20 20)"
          />
          <text x="20" y="23.5" text-anchor="middle">{{ progress }}%</text>
        </svg>
      </div>
      <p class="why">{{ reason(t, state.now) }}</p>
    </section>

    <div class="stats">
      <div class="stat">
        <div class="k">Deadline</div>
        <div class="v">{{ fmtDate(t.deadline) }}</div>
        <button class="edit" aria-label="Edit deadline" @click="openSheet('deadline', t.id)">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M4 20h4L19 9l-4-4L4 16v4z" />
          </svg>
        </button>
      </div>
      <div class="stat">
        <div class="k">Start by</div>
        <div class="v">{{ fmtDate(startBy(t)) }}</div>
        <div class="n">the ring time</div>
      </div>
      <div class="stat">
        <div class="k">Work left</div>
        <div class="v">{{ fmtHours(hoursLeft(t)) }} of {{ effort(t) }} h</div>
        <div class="n">{{ t.hours != null ? 'set by you' : `estimate from “${t.difficulty}”` }}</div>
        <button class="edit" aria-label="Edit effort estimate" @click="openSheet('estimate', t.id)">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M4 20h4L19 9l-4-4L4 16v4z" />
          </svg>
        </button>
      </div>
      <div class="stat">
        <div class="k">Grade</div>
        <div class="v">{{ t.weight }}%</div>
        <div class="n">of final grade</div>
      </div>
    </div>

    <div class="row">
      <button class="btn" :disabled="t.done" @click="openSheet('progress', t.id)">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <circle cx="12" cy="12" r="9" />
          <path d="M12 3a9 9 0 010 18z" fill="currentColor" />
        </svg>
        Already started
      </button>
      <button class="btn" :disabled="t.done" @click="openSheet('deadline', t.id)">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <circle cx="12" cy="12" r="9" />
          <path d="M12 7v5l3 2" />
        </svg>
        Deadline extended
      </button>
      <button class="btn" :class="t.done ? 'ghost' : 'primary'" @click="setDone(t.id, !t.done)">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <circle cx="12" cy="12" r="9" />
          <path d="M8 12.5l2.8 2.8L16.5 9.5" />
        </svg>
        {{ t.done ? 'Not done yet' : 'Done' }}
      </button>
      <button class="btn" :disabled="!state.history.length" @click="undo">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <path d="M9 14L4 9l5-5" />
          <path d="M4 9h11a5 5 0 010 10h-3" />
        </svg>
        Undo
      </button>
    </div>
    <div class="row">
      <button class="btn ghost" @click="openSheet('edit', t.id)">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <path d="M4 20h4L19 9l-4-4L4 16v4z" />
        </svg>
        Edit details
      </button>
      <button class="btn warn" @click="deleteTask(t.id)">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <path d="M4 7h16M10 11v6M14 11v6M6 7l1 13h10l1-13M9 7V4h6v3" />
        </svg>
        Delete
      </button>
    </div>
  </div>
  <div v-else class="empty">
    <div class="big">Task not found.</div>
    <button class="btn" @click="$emit('back')">Back to list</button>
  </div>
</template>

<style scoped>
.d-head {
  background: var(--paper);
  border: 1.5px solid var(--line);
  border-radius: 20px;
  padding: 18px 16px 16px;
}

.head-top {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 12px;
}

.d-head h2 {
  font-weight: 800;
  font-size: 1.45em;
  letter-spacing: -0.02em;
  margin: 8px 0 2px;
  line-height: 1.15;
}

.d-head .course {
  margin: 0;
  color: var(--ink-2);
}

.d-head .why {
  margin: 14px 0 0;
  padding-top: 12px;
  border-top: 1px solid #e2e4e8;
  font-size: 0.9em;
  color: var(--ink-2);
  font-style: normal;
}

.d-head.urgent {
  background: linear-gradient(145deg, var(--now) 0%, #8b0000 100%);
  border-color: transparent;
  color: #fff;
}

.d-head.urgent .course,
.d-head.urgent .why {
  color: rgba(255, 255, 255, 0.88);
}

.d-head.urgent .why {
  border-top-color: rgba(255, 255, 255, 0.25);
}

.d-head.urgent :deep(.tag) {
  background: rgba(255, 255, 255, 0.95);
  color: var(--now);
  border-color: transparent;
}

.ring {
  flex: none;
}

.ring-track {
  stroke: #e2e4e8;
}

.ring-val {
  stroke: var(--ink);
  transition: stroke-dashoffset 0.4s ease;
}

.ring text {
  font-size: 10px;
  font-weight: 700;
  fill: var(--ink);
}

.on-crimson .ring-track {
  stroke: rgba(255, 255, 255, 0.25);
}

.on-crimson .ring-val {
  stroke: #fff;
}

.on-crimson .ring text {
  fill: #fff;
}

.stats {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  margin: 12px 0;
}

.stat {
  background: var(--paper);
  border: 1.5px solid var(--line);
  border-radius: 14px;
  padding: 12px;
  position: relative;
  min-height: 82px;
}

.stat .k {
  font-size: 0.7em;
  font-weight: 700;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--ink-2);
}

.stat .v {
  font-weight: 700;
  margin-top: 6px;
  font-size: 0.98em;
  line-height: 1.25;
}

.stat .n {
  font-size: 0.78em;
  color: var(--ink-2);
  margin-top: 3px;
}

.stat .edit {
  position: absolute;
  top: 6px;
  right: 6px;
  width: 32px;
  height: 32px;
  border-radius: 50%;
  border: none;
  background: var(--soft);
  color: var(--ink);
  cursor: pointer;
  display: grid;
  place-items: center;
}

.stat .edit svg {
  width: 15px;
  height: 15px;
}

.row {
  margin-top: 10px;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 7px;
  border-radius: 12px;
  font-weight: 600;
  font-size: 0.92em;
}

.btn svg {
  width: 17px;
  height: 17px;
  flex: none;
}

.btn.ghost {
  background: transparent;
  color: var(--ink);
  border-color: var(--line);
}

.empty .big {
  font-weight: 800;
  font-size: 1.3em;
  color: var(--ink);
  margin: 10px 0 12px;
}
</style>
