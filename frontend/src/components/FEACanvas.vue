<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount, watch, nextTick } from 'vue';
import { useFEAStore } from '../store/fea';

const store = useFEAStore();
const canvas = ref<HTMLCanvasElement>();

let offsetX = 50;
let offsetY = 50;
let scale = 1;
let isDragging = false;
let lastMouse = { x: 0, y: 0 };
let animFrameId: number | null = null;
let pulseTime = 0;

function worldToScreen(x: number, y: number): [number, number] {
  return [x * scale + offsetX, y * scale + offsetY];
}

function screenToWorld(sx: number, sy: number): [number, number] {
  return [(sx - offsetX) / scale, (sy - offsetY) / scale];
}

function draw() {
  const ctx = canvas.value?.getContext('2d');
  if (!ctx) return;

  const W = canvas.value!.width;
  const H = canvas.value!.height;

  ctx.clearRect(0, 0, W, H);
  ctx.fillStyle = '#0f172a';
  ctx.fillRect(0, 0, W, H);

  const { nodes, elements, loads } = store.model;
  if (nodes.length === 0) {
    ctx.fillStyle = '#94a3b8';
    ctx.font = '14px sans-serif';
    ctx.textAlign = 'center';
    ctx.fillText('选择一个预设模型开始分析', W / 2, H / 2);
    return;
  }

  let minX = Infinity, maxX = -Infinity, minY = Infinity, maxY = -Infinity;
  for (const n of nodes) {
    minX = Math.min(minX, n.x);
    maxX = Math.max(maxX, n.x);
    minY = Math.min(minY, n.y);
    maxY = Math.max(maxY, n.y);
  }
  const worldW = maxX - minX || 1;
  const worldH = maxY - minY || 1;
  const margin = 60;
  const fitScale = Math.min((W - margin * 2) / worldW, (H - margin * 2) / worldH);

  const drawScale = fitScale * scale;
  const drawOffsetX = margin - minX * drawScale + (W - margin * 2 - worldW * drawScale) / 2;
  const drawOffsetY = margin - minY * drawScale + (H - margin * 2 - worldH * drawScale) / 2;

  function toScreen(x: number, y: number): [number, number] {
    return [x * drawScale + drawOffsetX, y * drawScale + drawOffsetY];
  }

  const hasSelection = store.selectedElement !== null;
  const pulse = 0.5 + 0.5 * Math.sin(pulseTime * 4);

  const selectedNodeIds = new Set<number>();
  if (hasSelection) {
    const sel = elements.find(e => e.id === store.selectedElement);
    if (sel) {
      selectedNodeIds.add(sel.nodeIds[0]);
      selectedNodeIds.add(sel.nodeIds[1]);
    }
  }

  for (const el of elements) {
    const n1 = nodes.find((n) => n.id === el.nodeIds[0]);
    const n2 = nodes.find((n) => n.id === el.nodeIds[1]);
    if (!n1 || !n2) continue;

    const [x1, y1] = toScreen(n1.x, n1.y);
    const [x2, y2] = toScreen(n2.x, n2.y);
    const color = store.elementColors.get(el.id) || '#6b7280';
    const isSelected = store.selectedElement === el.id;

    if (!isSelected && hasSelection) {
      ctx.globalAlpha = 0.35;
    } else {
      ctx.globalAlpha = 1;
    }

    ctx.beginPath();
    ctx.moveTo(x1, y1);
    ctx.lineTo(x2, y2);
    ctx.strokeStyle = color;
    ctx.lineWidth = isSelected ? 7 : 2.5;
    ctx.stroke();

    if (isSelected) {
      ctx.save();
      ctx.shadowColor = '#ffffff';
      ctx.shadowBlur = 12 + pulse * 10;
      ctx.strokeStyle = 'rgba(255,255,255,0.9)';
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.moveTo(x1, y1);
      ctx.lineTo(x2, y2);
      ctx.stroke();
      ctx.restore();

      ctx.save();
      ctx.shadowColor = color;
      ctx.shadowBlur = 20 + pulse * 15;
      ctx.strokeStyle = color;
      ctx.lineWidth = 3;
      ctx.setLineDash([6, 4]);
      ctx.beginPath();
      ctx.moveTo(x1, y1);
      ctx.lineTo(x2, y2);
      ctx.stroke();
      ctx.restore();
      ctx.setLineDash([]);

      const mx = (x1 + x2) / 2;
      const my = (y1 + y2) / 2;
      const dx = x2 - x1;
      const dy = y2 - y1;
      const len = Math.sqrt(dx * dx + dy * dy) || 1;
      const nx = -dy / len;
      const ny = dx / len;
      const labelX = mx + nx * 18;
      const labelY = my + ny * 18;

      const labelText = `#${el.id}`;
      ctx.font = 'bold 12px monospace';
      const metrics = ctx.measureText(labelText);
      const labelW = metrics.width + 12;
      const labelH = 20;

      ctx.save();
      ctx.shadowColor = 'rgba(168,85,247,0.6)';
      ctx.shadowBlur = 8;
      ctx.fillStyle = 'rgba(168,85,247,0.95)';
      ctx.beginPath();
      const rx = labelX - labelW / 2;
      const ry = labelY - labelH / 2;
      const r = 6;
      ctx.moveTo(rx + r, ry);
      ctx.lineTo(rx + labelW - r, ry);
      ctx.quadraticCurveTo(rx + labelW, ry, rx + labelW, ry + r);
      ctx.lineTo(rx + labelW, ry + labelH - r);
      ctx.quadraticCurveTo(rx + labelW, ry + labelH, rx + labelW - r, ry + labelH);
      ctx.lineTo(rx + r, ry + labelH);
      ctx.quadraticCurveTo(rx, ry + labelH, rx, ry + labelH - r);
      ctx.lineTo(rx, ry + r);
      ctx.quadraticCurveTo(rx, ry, rx + r, ry);
      ctx.closePath();
      ctx.fill();
      ctx.restore();

      ctx.strokeStyle = 'rgba(255,255,255,0.5)';
      ctx.lineWidth = 1;
      ctx.beginPath();
      ctx.strokeRect(rx, ry, labelW, labelH);

      ctx.fillStyle = '#ffffff';
      ctx.font = 'bold 11px monospace';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.fillText(labelText, labelX, labelY);
      ctx.textBaseline = 'alphabetic';
    }
    ctx.globalAlpha = 1;
  }

  if (store.showDeformed && store.result) {
    ctx.setLineDash([5, 3]);
    for (const el of elements) {
      const n1 = nodes.find((n) => n.id === el.nodeIds[0]);
      const n2 = nodes.find((n) => n.id === el.nodeIds[1]);
      if (!n1 || !n2) continue;

      const s = store.deformationScale;
      const [x1, y1] = toScreen(n1.x + n1.displacementX * s, n1.y + n1.displacementY * s);
      const [x2, y2] = toScreen(n2.x + n2.displacementX * s, n2.y + n2.displacementY * s);

      const isSelected = store.selectedElement === el.id;
      if (!isSelected && hasSelection) ctx.globalAlpha = 0.25;

      ctx.beginPath();
      ctx.moveTo(x1, y1);
      ctx.lineTo(x2, y2);
      ctx.strokeStyle = isSelected ? 'rgba(251,191,36,0.9)' : 'rgba(251,191,36,0.5)';
      ctx.lineWidth = isSelected ? 2.5 : 1.5;
      ctx.stroke();
      ctx.globalAlpha = 1;
    }
    ctx.setLineDash([]);
  }

  for (const node of nodes) {
    const [x, y] = toScreen(node.x, node.y);
    const isNodeSelected = selectedNodeIds.has(node.id);

    if (node.fixed) {
      const triSize = isNodeSelected ? 11 : 8;
      const hatchOffset = isNodeSelected ? 3 : 0;

      ctx.beginPath();
      ctx.moveTo(x, y - triSize);
      ctx.lineTo(x - triSize * 0.75, y + triSize * 0.5);
      ctx.lineTo(x + triSize * 0.75, y + triSize * 0.5);
      ctx.closePath();

      if (isNodeSelected) {
        ctx.save();
        ctx.shadowColor = '#f97316';
        ctx.shadowBlur = 15 + pulse * 10;
        ctx.fillStyle = '#f97316';
        ctx.fill();
        ctx.restore();
        ctx.strokeStyle = '#ffffff';
        ctx.lineWidth = 2;
        ctx.stroke();
      } else {
        if (hasSelection) ctx.globalAlpha = 0.5;
        ctx.fillStyle = '#f97316';
        ctx.fill();
        ctx.strokeStyle = '#ea580c';
        ctx.lineWidth = 1.5;
        ctx.stroke();
        ctx.globalAlpha = 1;
      }

      ctx.strokeStyle = '#f97316';
      ctx.lineWidth = 1;
      if (hasSelection && !isNodeSelected) ctx.globalAlpha = 0.5;
      for (let i = -triSize; i <= triSize; i += 4) {
        ctx.beginPath();
        ctx.moveTo(x + i, y + triSize * 0.5 + 1 + hatchOffset);
        ctx.lineTo(x + i - 3, y + triSize * 0.5 + 8 + hatchOffset);
        ctx.stroke();
      }
      ctx.globalAlpha = 1;
    } else {
      const nodeR = isNodeSelected ? 7 : 4;

      if (isNodeSelected) {
        ctx.save();
        ctx.shadowColor = '#22d3ee';
        ctx.shadowBlur = 18 + pulse * 12;
        ctx.beginPath();
        ctx.arc(x, y, nodeR + 2, 0, Math.PI * 2);
        ctx.fillStyle = 'rgba(34,211,238,0.3)';
        ctx.fill();
        ctx.restore();

        ctx.beginPath();
        ctx.arc(x, y, nodeR, 0, Math.PI * 2);
        ctx.fillStyle = '#22d3ee';
        ctx.fill();
        ctx.strokeStyle = '#ffffff';
        ctx.lineWidth = 2;
        ctx.stroke();

        ctx.font = 'bold 10px monospace';
        const idText = `N${node.id}`;
        const idW = ctx.measureText(idText).width;
        ctx.fillStyle = 'rgba(15,23,42,0.9)';
        ctx.fillRect(x - idW / 2 - 3, y - nodeR - 18, idW + 6, 14);
        ctx.strokeStyle = '#22d3ee';
        ctx.lineWidth = 1;
        ctx.strokeRect(x - idW / 2 - 3, y - nodeR - 18, idW + 6, 14);
        ctx.fillStyle = '#22d3ee';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillText(idText, x, y - nodeR - 11);
        ctx.textBaseline = 'alphabetic';
      } else {
        if (hasSelection) ctx.globalAlpha = 0.5;
        ctx.beginPath();
        ctx.arc(x, y, nodeR, 0, Math.PI * 2);
        ctx.fillStyle = '#e2e8f0';
        ctx.fill();
        ctx.strokeStyle = '#64748b';
        ctx.lineWidth = 1;
        ctx.stroke();
        ctx.globalAlpha = 1;
      }
    }
  }

  for (const load of loads) {
    const node = nodes.find((n) => n.id === load.nodeId);
    if (!node) continue;
    const [x, y] = toScreen(node.x, node.y);

    const mag = Math.sqrt(load.fx ** 2 + load.fy ** 2);
    if (mag === 0) continue;

    const isLoadSelected = selectedNodeIds.has(load.nodeId);

    const arrowLen = isLoadSelected ? 38 : 30;
    const dx = (load.fx / mag) * arrowLen;
    const dy = (load.fy / mag) * arrowLen;

    if (!isLoadSelected && hasSelection) ctx.globalAlpha = 0.4;

    ctx.beginPath();
    ctx.moveTo(x - dx, y - dy);
    ctx.lineTo(x, y);
    ctx.strokeStyle = isLoadSelected ? '#ef4444' : '#ef4444';
    ctx.lineWidth = isLoadSelected ? 3.5 : 2.5;
    if (isLoadSelected) {
      ctx.save();
      ctx.shadowColor = '#ef4444';
      ctx.shadowBlur = 10;
      ctx.stroke();
      ctx.restore();
    } else {
      ctx.stroke();
    }

    const headLen = isLoadSelected ? 10 : 8;
    const angle = Math.atan2(dy, dx);
    ctx.beginPath();
    ctx.moveTo(x, y);
    ctx.lineTo(x - headLen * Math.cos(angle - 0.4), y - headLen * Math.sin(angle - 0.4));
    ctx.moveTo(x, y);
    ctx.lineTo(x - headLen * Math.cos(angle + 0.4), y - headLen * Math.sin(angle + 0.4));
    ctx.strokeStyle = isLoadSelected ? '#ef4444' : '#ef4444';
    ctx.lineWidth = isLoadSelected ? 2.5 : 2;
    ctx.stroke();

    ctx.fillStyle = isLoadSelected ? '#fca5a5' : '#fca5a5';
    ctx.font = isLoadSelected ? 'bold 11px sans-serif' : '10px sans-serif';
    ctx.textAlign = 'center';
    ctx.fillText(`${(mag / 1000).toFixed(1)}kN`, x - dx / 2, y - dy / 2 - 8);
    ctx.globalAlpha = 1;
  }

  const legendX = W - 40;
  const legendY = 30;
  const legendH = H - 60;
  const legendW = 15;

  const gradient = ctx.createLinearGradient(0, legendY, 0, legendY + legendH);
  gradient.addColorStop(0, 'rgb(255,0,0)');
  gradient.addColorStop(0.25, 'rgb(255,255,0)');
  gradient.addColorStop(0.5, 'rgb(0,255,0)');
  gradient.addColorStop(0.75, 'rgb(0,255,255)');
  gradient.addColorStop(1, 'rgb(0,0,128)');

  ctx.fillStyle = gradient;
  ctx.fillRect(legendX, legendY, legendW, legendH);
  ctx.strokeStyle = '#475569';
  ctx.lineWidth = 1;
  ctx.strokeRect(legendX, legendY, legendW, legendH);

  ctx.fillStyle = '#94a3b8';
  ctx.font = '10px sans-serif';
  ctx.textAlign = 'left';

  let maxVal = 0, minVal = 0;
  if (store.result) {
    switch (store.heatmapMode) {
      case 'stress':
        maxVal = Math.max(...store.result.stresses.map(Math.abs));
        break;
      case 'strain':
        maxVal = Math.max(...store.result.strains.map(Math.abs));
        break;
      case 'force':
        maxVal = Math.max(...elements.map((e) => Math.abs(e.force)));
        break;
    }
  }

  const unit = store.heatmapMode === 'stress' ? 'MPa' :
    store.heatmapMode === 'strain' ? '%' : 'kN';

  ctx.textAlign = 'right';
  ctx.fillText(`${maxVal.toExponential(1)} ${unit}`, legendX - 4, legendY + 8);
  ctx.fillText('0', legendX - 4, legendY + legendH);

  ctx.save();
  ctx.translate(legendX + legendW + 10, legendY + legendH / 2);
  ctx.rotate(-Math.PI / 2);
  ctx.textAlign = 'center';
  ctx.fillStyle = '#64748b';
  ctx.font = '11px sans-serif';
  ctx.fillText(store.heatmapMode.toUpperCase(), 0, 0);
  ctx.restore();
}

function animate() {
  pulseTime += 0.025;
  draw();
  animFrameId = requestAnimationFrame(animate);
}

function handleMouseDown(e: MouseEvent) {
  isDragging = true;
  lastMouse = { x: e.clientX, y: e.clientY };
}

function handleMouseMove(e: MouseEvent) {
  if (!isDragging) return;
  offsetX += e.clientX - lastMouse.x;
  offsetY += e.clientY - lastMouse.y;
  lastMouse = { x: e.clientX, y: e.clientY };
  draw();
}

function handleMouseUp() {
  isDragging = false;
}

function handleWheel(e: WheelEvent) {
  e.preventDefault();
  const factor = e.deltaY > 0 ? 0.9 : 1.1;
  scale *= factor;
  scale = Math.max(0.1, Math.min(10, scale));
  draw();
}

function handleClick(e: MouseEvent) {
  const rect = canvas.value!.getBoundingClientRect();
  const cssX = e.clientX - rect.left;
  const cssY = e.clientY - rect.top;
  const mx = cssX * (canvas.value!.width / rect.width);
  const my = cssY * (canvas.value!.height / rect.height);

  const { nodes, elements } = store.model;
  let minX = Infinity, maxX = -Infinity, minY = Infinity, maxY = -Infinity;
  for (const n of nodes) {
    minX = Math.min(minX, n.x);
    maxX = Math.max(maxX, n.x);
    minY = Math.min(minY, n.y);
    maxY = Math.max(maxY, n.y);
  }
  const worldW = maxX - minX || 1;
  const worldH = maxY - minY || 1;
  const W = canvas.value!.width;
  const H = canvas.value!.height;
  const margin = 60;
  const fitScale = Math.min((W - margin * 2) / worldW, (H - margin * 2) / worldH);
  const drawScale = fitScale * scale;
  const drawOffsetX = margin - minX * drawScale + (W - margin * 2 - worldW * drawScale) / 2;
  const drawOffsetY = margin - minY * drawScale + (H - margin * 2 - worldH * drawScale) / 2;

  let bestDist = 15;
  let bestId: number | null = null;

  for (const el of elements) {
    const n1 = nodes.find((n) => n.id === el.nodeIds[0]);
    const n2 = nodes.find((n) => n.id === el.nodeIds[1]);
    if (!n1 || !n2) continue;

    const x1 = n1.x * drawScale + drawOffsetX;
    const y1 = n1.y * drawScale + drawOffsetY;
    const x2 = n2.x * drawScale + drawOffsetX;
    const y2 = n2.y * drawScale + drawOffsetY;

    const dx = x2 - x1;
    const dy = y2 - y1;
    const len2 = dx * dx + dy * dy;
    if (len2 === 0) continue;
    let t = ((mx - x1) * dx + (my - y1) * dy) / len2;
    t = Math.max(0, Math.min(1, t));
    const px = x1 + t * dx;
    const py = y1 + t * dy;
    const dist = Math.sqrt((mx - px) ** 2 + (my - py) ** 2);

    if (dist < bestDist) {
      bestDist = dist;
      bestId = el.id;
    }
  }

  store.selectElement(bestId);
  draw();
}

onMounted(() => {
  nextTick(() => {
    draw();
    animFrameId = requestAnimationFrame(animate);
  });
});

onBeforeUnmount(() => {
  if (animFrameId !== null) {
    cancelAnimationFrame(animFrameId);
  }
});

watch(
  () => [
    store.model,
    store.result,
    store.showDeformed,
    store.deformationScale,
    store.selectedElement,
    store.heatmapMode,
    store.elementColors,
  ],
  () => nextTick(draw),
  { deep: true }
);
</script>

<template>
  <canvas
    ref="canvas"
    width="800"
    height="500"
    class="w-full rounded-lg border border-slate-700 cursor-crosshair"
    @mousedown="handleMouseDown"
    @mousemove="handleMouseMove"
    @mouseup="handleMouseUp"
    @mouseleave="handleMouseUp"
    @wheel="handleWheel"
    @click="handleClick"
  />
</template>
