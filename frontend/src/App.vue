<script setup lang="ts">
import { computed, onMounted } from 'vue';
import FEACanvas from './components/FEACanvas.vue';
import ElementInfo from './components/ElementInfo.vue';
import MeshControls from './components/MeshControls.vue';
import { useFEAStore } from './store/fea';

const store = useFEAStore();

const selectedEl = computed(() => {
  if (store.selectedElement === null) return null;
  return store.model.elements.find((e) => e.id === store.selectedElement) || null;
});

const selectedColor = computed(() => {
  if (store.selectedElement === null) return '#6b7280';
  return store.elementColors.get(store.selectedElement) || '#6b7280';
});

onMounted(() => {
  store.loadPreset('cantilever');
});
</script>

<template>
  <div class="min-h-screen bg-slate-950 text-slate-100 flex flex-col">
    <header class="bg-slate-900 border-b border-slate-800 px-6 py-3 flex items-center justify-between">
      <h1 class="text-lg font-bold text-purple-400">
        🔬 有限元应力热力图可视化
      </h1>
      <div class="text-xs text-slate-500">
        节点: <span class="text-slate-300 font-medium">{{ store.model.nodes.length }}</span> |
        单元: <span class="text-slate-300 font-medium">{{ store.model.elements.length }}</span>
      </div>
    </header>

    <div class="flex flex-1 overflow-hidden">
      <div class="flex-1 p-3" style="width: 75%">
        <FEACanvas />
      </div>

      <div class="w-[25%] min-w-[260px] bg-slate-900 border-l border-slate-800 p-3 flex flex-col gap-3 overflow-y-auto">
        <MeshControls />
        <ElementInfo />
      </div>
    </div>

    <footer class="bg-slate-900 border-t border-slate-800 px-6 py-2 flex items-center gap-5 text-xs text-slate-400">
      <span>
        最大应力:
        <span class="text-red-400 font-bold">
          {{ store.result ? (store.maxStress / 1e6).toFixed(2) + ' MPa' : '—' }}
        </span>
      </span>
      <span>
        最大位移:
        <span class="text-amber-400 font-bold">
          {{ store.result ? (store.maxDisplacement * 1000).toFixed(3) + ' mm' : '—' }}
        </span>
      </span>
      <span class="h-3 w-px bg-slate-700" />
      <span>
        节点数: <span class="text-slate-200 font-medium">{{ store.model.nodes.length }}</span>
      </span>
      <span>
        单元数: <span class="text-slate-200 font-medium">{{ store.model.elements.length }}</span>
      </span>

      <span v-if="selectedEl" class="h-3 w-px bg-slate-700" />
      <div v-if="selectedEl" class="flex items-center gap-4">
        <span class="flex items-center gap-1.5">
          <span
            class="inline-block w-2.5 h-2.5 rounded-sm ring-2 ring-white/30"
            :style="{ backgroundColor: selectedColor }"
          />
          <span class="text-slate-400">选中单元:</span>
          <span class="text-purple-300 font-bold font-mono text-sm">#{{ selectedEl.id }}</span>
        </span>
        <span class="flex items-center gap-1.5">
          <span class="text-slate-400">节点:</span>
          <span class="text-cyan-300 font-mono font-medium">
            N{{ selectedEl.nodeIds[0] }} ↔ N{{ selectedEl.nodeIds[1] }}
          </span>
        </span>
        <span class="flex items-center gap-1.5">
          <span class="text-slate-400">应力:</span>
          <span class="font-bold" :style="{ color: selectedColor }">
            {{ (selectedEl.stress / 1e6).toFixed(2) }}
            <span class="text-[10px] text-slate-500">MPa</span>
          </span>
        </span>
        <span class="flex items-center gap-1.5">
          <span class="text-slate-400">轴力:</span>
          <span class="text-amber-400 font-bold">
            {{ (selectedEl.force / 1000).toFixed(2) }}
            <span class="text-[10px] text-slate-500">kN</span>
          </span>
        </span>
      </div>

      <span class="ml-auto text-slate-600 flex items-center gap-2">
        <span class="inline-block w-1.5 h-1.5 rounded-full" :class="selectedEl ? 'bg-purple-400 animate-pulse' : 'bg-slate-600'" />
        热力图: {{ store.heatmapMode }}
      </span>
    </footer>
  </div>
</template>
