<script lang="ts" setup>
import { computed, ref, onMounted } from 'vue';
import { useRoute } from 'vue-router';
import axios from 'axios';
import { type HorseDataResponse, type RaceDetailResponse } from 'common/network/Scrape';
import type { RaceDetail } from 'common/entity/RaceData';
import { convertGroundName } from '@/util/ground';

import LoadingSpinner from '../components/LoadingSpinner.vue';

type Horse = RaceDetail['horses'][number];

const sortOptions = {
  no: {
    label: '馬番',
    getValue: (horse: Horse) => horse.no,
  },
  odds: {
    label: '単勝オッズ',
    getValue: (horse: Horse) => horse.odds,
  },
};

function compareAscending(first: number, second: number): number {
  const firstValue = Number.isFinite(first) && first > 0 ? first : Infinity;
  const secondValue = Number.isFinite(second) && second > 0 ? second : Infinity;
  if (firstValue === secondValue) { return 0; }
  return firstValue < secondValue ? -1 : 1;
}

const route = useRoute();
const id = route.params.id as string;
const isLoading = ref(false);
const raceData = ref<RaceDetail | null>(null);
const scores = ref<number[]>([]);
const sortKey = ref<keyof typeof sortOptions>('no');
const sortedHorses = computed(() => {
  const { getValue } = sortOptions[sortKey.value];
  return [...(raceData.value?.horses ?? [])].sort((first, second) =>
    compareAscending(getValue(first), getValue(second)) || compareAscending(first.no, second.no),
  );
});

const fetchHorseData = async (id: string, retry: number = 3) => {
  try {
    const response = await axios.get<HorseDataResponse>(`http://localhost:3000/horse/${id}`);
    const results = response.data.data.results.reverse();
    const score = results.map((x, i) => {
      if (i >= 3) { return 0; }

      const horses = x.horses;
      horses.sort((x, y) => x.last3Falong > y.last3Falong ? 1 : -1);
      const self = horses.find(x => x.id === id)!;
      const lastPosition = self.positions.slice(-1)[0];
      const falongRank = horses.findIndex(x => x.id === id) + 1;
      const result = horses.sort((x, y) => x.rank > y.rank ? 1 : -1).findIndex(x => x.id === id) + 1;
      const calc = (x: number, y: number) => {
        const n = Math.max(horses.length, 4);
        y = Math.max(y, 4);
        return ((n - x) / (n - 1)) * y;
      };
      const resultScore = calc(result, 30);
      const falongScore = calc(falongRank, 20);
      const positionScore = calc(lastPosition, 10);
      const s = resultScore + falongScore + positionScore;
      return s;
    });
    return Math.floor(score.reduce((p, c) => Math.max(p, c), 0) / score.length);
  } catch (e) {
    if (retry > 0) {
      return fetchHorseData(id, retry - 1);
    } else {
      console.error(e);
      return -1;
    }
  }
};

onMounted(async () => {
  try {
    isLoading.value = true;
    const response = await axios.get<RaceDetailResponse>(`http://localhost:3000/race/${id}`);
    raceData.value = response.data.detail;
    scores.value.splice(0);
    for (let i = 0; i < raceData.value.horses.length; i++) {
      const horse = raceData.value.horses[i];
      scores.value.push(await fetchHorseData(horse.id));
    }
  } catch (e) {
    console.error(e);
    alert('エラー');
  } finally {
    isLoading.value = false;
  }
});
</script>

<template>
  <div class="raceView">
    <LoadingSpinner :loading="isLoading" />
    <template v-if="raceData">
      <h1>{{ raceData.name }}</h1>
      <dl class="raceCourse">
        <div>
          <dt>開催場</dt>
          <dd>{{ raceData.course.place }}</dd>
        </div>
        <div>
          <dt>馬場</dt>
          <dd>{{ convertGroundName(raceData.course.ground) }}</dd>
        </div>
        <div>
          <dt>距離</dt>
          <dd>{{ raceData.course.distance }} m</dd>
        </div>
      </dl>
      <h2 id="raceEntries">出馬表</h2>
      <p v-if="!raceData.horses.length">出走馬情報はありません。</p>
      <template v-else>
        <div class="entrySort">
          <label for="entrySortKey">並び順</label>
          <select id="entrySortKey" v-model="sortKey">
            <option v-for="(option, key) in sortOptions" :key="key" :value="key">
              {{ option.label }}
            </option>
          </select>
        </div>
        <div class="tableWrap">
          <table class="entryTable" aria-labelledby="raceEntries">
            <thead>
              <tr>
                <th scope="col">馬番</th>
                <th scope="col">馬名</th>
                <th scope="col">騎手</th>
                <th scope="col" class="odds">単勝オッズ</th>
                <th scope="col">スコア</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(horse, i) in sortedHorses" :key="horse.id || horse.no">
                <td>{{ horse.no > 0 ? horse.no : '—' }}</td>
                <th scope="row"><RouterLink :to="`/horse/${horse.id}`">{{ horse.name }}</RouterLink></th>
                <td>{{ horse.jockey || '—' }}</td>
                <td class="odds">{{ horse.odds > 0 ? horse.odds.toFixed(1) : '—' }}</td>
                <td>{{ scores[i] ?? '計算中' }}</td>
              </tr>
            </tbody>
          </table>
        </div>
      </template>
    </template>
  </div>
</template>

<style lang="sass" scoped>
.raceView
  max-width: 52rem
  margin-inline: auto
  padding: 1rem

.raceCourse
  display: flex
  flex-wrap: wrap
  gap: 0.75rem 1.5rem
  margin-bottom: 1.5rem

  dt
    font-weight: 700

  dd
    margin-inline-start: 0

.entrySort
  display: flex
  align-items: center
  gap: 0.5rem
  margin-bottom: 0.75rem

.tableWrap
  overflow-x: auto

.entryTable
  width: 100%
  border-collapse: collapse
  text-align: left
  white-space: nowrap

  th,
  td
    padding: 0.5rem
    border-bottom: 1px solid #ccc

.odds
  text-align: right
  font-variant-numeric: tabular-nums
</style>
