<script setup lang="ts">
import { computed } from 'vue';
import { useFEAStore } from '../store/fea';

const store = useFEAStore();

const selectedEl = computed(() => {
  if (store.selectedElement === null) return null;
  return store.model.elements.find((e) => e.id === store.selectedElement) || null;
});

const node1 = computed(() => {
  if (!selectedEl.value) return null;
  return store.model.nodes.find((n) => n.id === selectedEl.value!.nodeIds[0]) || null;
});

const node2 = computed(() => {
  if (!selectedEl.value) return null;
  return store.model.nodes.find((n) => n.id === selectedEl.value!.nodeIds[1]) || null;
});

const length = computed(() => {
  if (!node1.value || !node2.value) return 0;
  const dx = node2.value.x - node1.value.x;
  const dy = node2.value.y - node1.value.y;
  return Math.sqrt(dx * dx + dy * dy);
});

const angle = computed(() => {
  if (!node1.value || !node2.value) return 0;
  const dx = node2.value.x - node1.value.x;
  const dy = node2.value.y - node1.value.y;
  return (Math.atan2(dy, dx) * 180) / Math.PI;
});

const color = computed(() => {
  if (store.selectedElement === null) return '#6b7280';
  return store.elementColors.get(store.selectedElement) || '#6b7280';
});

const stressRank = computed(() => {
  if (!store.result || !selectedEl.value) return null;
  const sorted = [...store.result.stresses].map((s, i) => ({ val: Math.abs(s), idx: i }))
    .sort((a, b) => b.val - a.val);
  const elIdx = store.model.elements.findIndex(e => e.id === selectedEl.value!.id);
  const rank = sorted.findIndex(s => s.idx === elIdx) + 1;
  return { rank, total: store.model.elements.length };
});

const strainRank = computed(() => {
  if (!store.result || !selectedEl.value) return null;
  const sorted = [...store.result.strains].map((s, i) => ({ val: Math.abs(s), idx: i }))
    .sort((a, b) => b.val - a.val);
  const elIdx = store.model.elements.findIndex(e => e.id === selectedEl.value!.id);
  const rank = sorted.findIndex(s => s.idx === elIdx) + 1;
  return { rank, total: store.model.elements.length };
});

const forceRank = computed(() => {
  if (!selectedEl.value) return null;
  const sorted = [...store.model.elements].map((e, i) => ({ val: Math.abs(e.force), idx: i }))
    .sort((a, b) => b.val - a.val);
  const elIdx = store.model.elements.findIndex(e => e.id === selectedEl.value!.id);
  const rank = sorted.findIndex(s => s.idx === elIdx) + 1;
  return { rank, total: store.model.elements.length };
});

const stressPercent = computed(() => {
  if (!stressRank.value) return 0;
  return Math.round((stressRank.value.rank / stressRank.value.total) * 100);
});

function clearSelection() {
  store.selectElement(null);
}
</script>

<template>
  <div class="bg-slate-800 rounded-lg p-4 border border-slate-700">
    <div class="flex items-center justify-between border-b border-slate-700 pb-2 mb-3">
      <h3 class="text-sm font-bold text-slate-200 flex items-center gap-2">
        <span class="inline-block w-2 h-2 rounded-full" :class="selectedEl ? 'bg-purple-400 animate-pulse' : 'bg-slate-600'" />
        单元详情
      </h3>
      <button
        v-if="selectedEl"
        @click="clearSelection"
        class="text-[10px] px-2 py-1 rounded bg-slate-700 hover:bg-slate-600 text-slate-400 hover:text-slate-200 transition-colors"
      >
        取消选中
      </button>
    </div>

    <div v-if="!selectedEl" class="text-xs text-slate-500 text-center py-8 flex flex-col items-center gap-2">
      <svg class="w-8 h-8 text-slate-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M15 15l-2 5L9 9l11 4-5 2zm0 0l5 5M7.188 2.239l.777 2.897M5.136 7.965l-2.898-.777M13.95 4.05l-2.122 2.122m-5.657 5.656l-2.12 2.122" />
      </svg>
      <div>点击一个单元查看详情</div>
      <div class="text-[10px] text-slate-600">提示：滚轮缩放 · 拖拽平移</div>
    </div>

    <div v-else class="space-y-3 text-xs">
      <div class="bg-gradient-to-r from-purple-900/40 to-slate-900/60 rounded-lg p-3 border border-purple-500/30">
        <div class="flex items-center gap-3">
          <div class="relative">
            <div
              class="w-10 h-10 rounded-lg shadow-lg flex items-center justify-center border-2"
              :style="{ backgroundColor: color, borderColor: color, boxShadow: `0 0 20px ${color}60` }"
            >
              <span class="text-white font-black text-sm drop-shadow-lg">#</span>
            </div>
          </div>
          <div class="flex-1">
            <div class="text-[10px] text-purple-300 uppercase tracking-wide">当前选中单元</div>
            <div class="text-xl font-black text-white font-mono">{{ selectedEl.id }}</div>
          </div>
          <div
            v-if="stressRank"
            class="text-right px-2 py-1 rounded"
            :class="stressRank.rank <= 3 ? 'bg-red-500/20 border border-red-500/40' : stressRank.rank <= Math.ceil(stressRank.total / 3) ? 'bg-amber-500/20 border border-amber-500/40' : 'bg-slate-700/50 border border-slate-600/40'"
          >
            <div class="text-[9px] text-slate-400">应力排名</div>
            <div class="text-sm font-bold" :class="stressRank.rank <= 3 ? 'text-red-400' : stressRank.rank <= Math.ceil(stressRank.total / 3) ? 'text-amber-400' : 'text-slate-300'">
              {{ stressRank.rank }}<span class="text-[10px] text-slate-500">/{{ stressRank.total }}</span>
            </div>
          </div>
        </div>
      </div>

      <div class="grid grid-cols-2 gap-2">
        <div class="bg-slate-900 rounded p-2 border border-slate-700/50">
          <div class="text-slate-400 text-[10px] mb-1">连接节点</div>
          <div class="flex items-center gap-1">
            <span class="inline-flex items-center justify-center w-5 h-5 rounded bg-cyan-500/20 text-cyan-300 text-[10px] font-bold border border-cyan-500/40">N</span>
            <span class="text-sm font-mono text-cyan-300 font-bold">{{ selectedEl.nodeIds[0] }}</span>
            <span class="text-slate-500">→</span>
            <span class="inline-flex items-center justify-center w-5 h-5 rounded bg-cyan-500/20 text-cyan-300 text-[10px] font-bold border border-cyan-500/40">N</span>
            <span class="text-sm font-mono text-cyan-300 font-bold">{{ selectedEl.nodeIds[1] }}</span>
          </div>
        </div>
        <div class="bg-slate-900 rounded p-2 border border-slate-700/50">
          <div class="text-slate-400 text-[10px] mb-1">长度 / 角度</div>
          <div class="text-sm font-mono text-slate-200 font-bold">
            <span class="text-emerald-400">{{ length.toFixed(3) }}</span><span class="text-[10px] text-slate-500">m</span>
            <span class="text-slate-500 mx-1">/</span>
            <span class="text-sky-400">{{ angle.toFixed(1) }}</span><span class="text-[10px] text-slate-500">°</span>
          </div>
        </div>
        <div class="bg-slate-900 rounded p-2 border border-slate-700/50">
          <div class="text-slate-400 text-[10px] mb-1">截面积</div>
          <div class="text-sm font-mono text-slate-200 font-bold">
            {{ (selectedEl.area * 1e6).toFixed(0) }}<span class="text-[10px] text-slate-500 ml-0.5">mm²</span>
          </div>
        </div>
        <div class="bg-slate-900 rounded p-2 border border-slate-700/50">
          <div class="text-slate-400 text-[10px] mb-1">弹性模量</div>
          <div class="text-sm font-mono text-slate-200 font-bold">
            {{ (selectedEl.youngsModulus / 1e9).toFixed(0) }}<span class="text-[10px] text-slate-500 ml-0.5">GPa</span>
          </div>
        </div>
      </div>

      <div class="bg-slate-900/60 rounded-lg p-3 border border-cyan-500/20">
        <div class="text-cyan-400 text-[10px] uppercase tracking-wide mb-2 font-bold flex items-center gap-1">
          <svg class="w-3 h-3" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" /><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" /></svg>
          节点坐标 & 位移
        </div>
        <div class="space-y-2">
          <div class="bg-slate-800/70 rounded p-2 border border-slate-700/50">
            <div class="flex items-center justify-between mb-1">
              <span class="inline-flex items-center gap-1">
                <span class="w-4 h-4 rounded bg-cyan-500/30 text-cyan-300 text-[9px] font-bold flex items-center justify-center border border-cyan-500/40">N</span>
                <span class="text-cyan-300 font-bold">节点 {{ selectedEl.nodeIds[0] }}</span>
                <span v-if="node1?.fixed" class="text-[9px] px-1 rounded bg-orange-500/30 text-orange-300 border border-orange-500/40">固定</span>
              </span>
            </div>
            <div class="grid grid-cols-2 gap-x-3 gap-y-0.5 text-[11px] font-mono pl-5">
              <span class="text-slate-400">X:</span><span class="text-slate-200 text-right">{{ node1?.x.toFixed(4) }} m</span>
              <span class="text-slate-400">Y:</span><span class="text-slate-200 text-right">{{ node1?.y.toFixed(4) }} m</span>
              <span class="text-slate-400">ΔX:</span><span class="text-emerald-400 text-right">{{ node1 ? (node1.displacementX * 1000).toFixed(3) : '-' }} mm</span>
              <span class="text-slate-400">ΔY:</span><span class="text-emerald-400 text-right">{{ node1 ? (node1.displacementY * 1000).toFixed(3) : '-' }} mm</span>
            </div>
          </div>
          <div class="bg-slate-800/70 rounded p-2 border border-slate-700/50">
            <div class="flex items-center justify-between mb-1">
              <span class="inline-flex items-center gap-1">
                <span class="w-4 h-4 rounded bg-cyan-500/30 text-cyan-300 text-[9px] font-bold flex items-center justify-center border border-cyan-500/40">N</span>
                <span class="text-cyan-300 font-bold">节点 {{ selectedEl.nodeIds[1] }}</span>
                <span v-if="node2?.fixed" class="text-[9px] px-1 rounded bg-orange-500/30 text-orange-300 border border-orange-500/40">固定</span>
              </span>
            </div>
            <div class="grid grid-cols-2 gap-x-3 gap-y-0.5 text-[11px] font-mono pl-5">
              <span class="text-slate-400">X:</span><span class="text-slate-200 text-right">{{ node2?.x.toFixed(4) }} m</span>
              <span class="text-slate-400">Y:</span><span class="text-slate-200 text-right">{{ node2?.y.toFixed(4) }} m</span>
              <span class="text-slate-400">ΔX:</span><span class="text-emerald-400 text-right">{{ node2 ? (node2.displacementX * 1000).toFixed(3) : '-' }} mm</span>
              <span class="text-slate-400">ΔY:</span><span class="text-emerald-400 text-right">{{ node2 ? (node2.displacementY * 1000).toFixed(3) : '-' }} mm</span>
            </div>
          </div>
        </div>
      </div>

      <div class="border-t border-slate-700 pt-2">
        <div class="text-slate-400 text-[10px] uppercase tracking-wide mb-2 font-bold flex items-center gap-1">
          <svg class="w-3 h-3" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z" /></svg>
          计算结果
        </div>
        <div class="grid grid-cols-3 gap-2">
          <div class="bg-slate-900 rounded-lg p-2 border relative overflow-hidden" :class="stressRank && stressRank.rank <= 3 ? 'border-red-500/50' : 'border-slate-700/50'">
            <div v-if="stressRank && stressRank.rank <= 3" class="absolute top-0 right-0 px-1 text-[8px] font-bold bg-red-500 text-white rounded-bl">
              TOP{{ stressRank.rank }}
            </div>
            <div class="flex items-center justify-between mb-1">
              <div class="text-slate-500 text-[10px] font-bold">应力</div>
              <div v-if="stressRank" class="text-[9px] text-slate-500">
                #{{ stressRank.rank }}
              </div>
            </div>
            <div class="text-base font-black" :style="{ color }">
              {{ (selectedEl.stress / 1e6).toFixed(2) }}
              <span class="text-[10px] text-slate-500 font-normal">MPa</span>
            </div>
          </div>
          <div class="bg-slate-900 rounded-lg p-2 border relative overflow-hidden" :class="strainRank && strainRank.rank <= 3 ? 'border-sky-500/50' : 'border-slate-700/50'">
            <div v-if="strainRank && strainRank.rank <= 3" class="absolute top-0 right-0 px-1 text-[8px] font-bold bg-sky-500 text-white rounded-bl">
              TOP{{ strainRank.rank }}
            </div>
            <div class="flex items-center justify-between mb-1">
              <div class="text-slate-500 text-[10px] font-bold">应变</div>
              <div v-if="strainRank" class="text-[9px] text-slate-500">
                #{{ strainRank.rank }}
              </div>
            </div>
            <div class="text-base font-black text-sky-400">
              {{ (selectedEl.strain * 100).toFixed(4) }}
              <span class="text-[10px] text-slate-500 font-normal">%</span>
            </div>
          </div>
          <div class="bg-slate-900 rounded-lg p-2 border relative overflow-hidden" :class="forceRank && forceRank.rank <= 3 ? 'border-amber-500/50' : 'border-slate-700/50'">
            <div v-if="forceRank && forceRank.rank <= 3" class="absolute top-0 right-0 px-1 text-[8px] font-bold bg-amber-500 text-white rounded-bl">
              TOP{{ forceRank.rank }}
            </div>
            <div class="flex items-center justify-between mb-1">
              <div class="text-slate-500 text-[10px] font-bold">轴力</div>
              <div v-if="forceRank" class="text-[9px] text-slate-500">
                #{{ forceRank.rank }}
              </div>
            </div>
            <div class="text-base font-black text-amber-400">
              {{ (selectedEl.force / 1000).toFixed(2) }}
              <span class="text-[10px] text-slate-500 font-normal">kN</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
