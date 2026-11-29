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

interface ScoreData {
  result: number;
  falong: number;
  position: number;
}

const route = useRoute();
const id = route.params.id as string;
const isLoading = ref(false);
const raceData = ref<RaceDetail | null>(null);
const scores = ref<ScoreData[]>([]);
const sortKey = ref<keyof typeof sortOptions>('no');
const sortedHorses = computed(() => {
  const { getValue } = sortOptions[sortKey.value];
  return [...(raceData.value?.horses ?? [])].sort((first, second) =>
    compareAscending(getValue(first), getValue(second)) || compareAscending(first.no, second.no),
  );
});

const normalizeRank = (
  rank: number,
  count: number
): number => {
  const n = Math.max(count, 4);

  return Math.max(
    0,
    Math.min(100, ((n - rank) / (n - 1)) * 100)
  );
};

const aggregateScore = (
  scores: number[],
  decay = 0.8
): number => {
  if (!scores.length) return 0;

  const max = Math.max(...scores);

  const average =
    scores.reduce((sum, score) => sum + score, 0) /
    scores.length;

  const weights = scores.map((_, i) => decay ** i);

  const weightedAverage =
    scores.reduce(
      (sum, score, i) => sum + score * weights[i],
      0
    ) /
    weights.reduce((sum, weight) => sum + weight, 0);

  return Math.round(
    max * 0.25 +
    average * 0.25 +
    weightedAverage * 0.5
  );
};

const fetchHorseScore = async (
  id: string,
  retry: number = 3
): Promise<ScoreData> => {
  try {
    const { data } = await axios.get<HorseDataResponse>(
      `http://localhost:3000/horse/${id}`
    );

    const results = data.data.results.slice(0, 5);

    const scores: Record<keyof ScoreData, number[]> = {
      result: [],
      falong: [],
      position: [],
    };

    for (const { horses } of results) {
      const self = horses.find(h => h.id === id);

      if (!self) continue;

      const count = horses.length;
      const lastPosition = self.positions?.slice(-1)[0];

      if (Number.isFinite(self.rank) && self.rank > 0) {
        scores.result.push(
          normalizeRank(self.rank, count)
        );
      }

      const validHorses = horses.filter(
        h => Number.isFinite(h.last3Falong) &&
             h.last3Falong > 0
      );

      if (
        Number.isFinite(self.last3Falong) &&
        self.last3Falong > 0
      ) {
        const falongRank =
          validHorses.filter(
            h => h.last3Falong < self.last3Falong
          ).length + 1;

        scores.falong.push(
          normalizeRank(falongRank, validHorses.length)
        );
      }

      if (
        lastPosition !== undefined &&
        Number.isFinite(lastPosition) &&
        lastPosition > 0
      ) {
        scores.position.push(
          normalizeRank(lastPosition, count)
        );
      }
    }

    return {
      result: aggregateScore(scores.result),
      falong: aggregateScore(scores.falong),
      position: aggregateScore(scores.position),
    };
  } catch (e) {
    const retryable =
      axios.isAxiosError(e) &&
      (
        !e.response ||
        e.response.status === 429 ||
        e.response.status >= 500
      );

    if (retry > 0 && retryable) {
      await new Promise(resolve => setTimeout(resolve, 500));

      return fetchHorseScore(id, retry - 1);
    }

    console.error(e);

    return { result: 0, falong: 0, position: 0 };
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
      const s = await fetchHorseScore(horse.id);
      scores.value.push(s);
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
                <th scope="col">着順スコア</th>
                <th scope="col">上がりスコア</th>
                <th scope="col">位置取りスコア</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(horse, i) in sortedHorses" :key="horse.id || horse.no">
                <td>{{ horse.no > 0 ? horse.no : '—' }}</td>
                <th scope="row"><RouterLink :to="`/horse/${horse.id}`">{{ horse.name }}</RouterLink></th>
                <td>{{ horse.jockey || '—' }}</td>
                <td class="odds">{{ horse.odds > 0 ? horse.odds.toFixed(1) : '—' }}</td>
                <td>{{ scores[i]?.result ?? '計算中' }}</td>
                <td>{{ scores[i]?.falong ?? '計算中' }}</td>
                <td>{{ scores[i]?.position ?? '計算中' }}</td>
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
