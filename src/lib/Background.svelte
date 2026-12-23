<script lang="ts">
  import type { Snippet } from 'svelte';

  // Infinite dark canvas that is panned by dragging (mouse or finger)
  // and zoomed with the mouse wheel, a pinch gesture, or the +/- buttons.
  // Anything passed as children lives in world space and moves/scales with the view.
  let { children }: { children?: Snippet } = $props();

  const MIN_SCALE = 0.25;
  const MAX_SCALE = 4;
  const GRID_SIZE = 32;
  const WHEEL_SENSITIVITY = 0.0015;
  const BUTTON_FACTOR = 1.25;

  // View transform: screen = offset + world * scale (offset in pixels).
  let offsetX = $state(0);
  let offsetY = $state(0);
  let scale = $state(1);

  let canvas: HTMLElement | undefined = $state();
  let dragging = $state(false);

  // Active pointers, used for panning (1 pointer) and pinch-zoom (2 pointers).
  const pointers = new Map<number, { x: number; y: number }>();
  let pinchDistance = 0;
  let pinchMid = { x: 0, y: 0 };

  function toLocal(clientX: number, clientY: number) {
    const rect = canvas!.getBoundingClientRect();
    return { x: clientX - rect.left, y: clientY - rect.top };
  }

  // Zoom by `factor`, keeping the world point under the local point (px, py) fixed.
  function zoomAt(px: number, py: number, factor: number) {
    const next = Math.min(MAX_SCALE, Math.max(MIN_SCALE, scale * factor));
    const ratio = next / scale;
    offsetX = px - (px - offsetX) * ratio;
    offsetY = py - (py - offsetY) * ratio;
    scale = next;
  }

  function zoomFromCenter(factor: number) {
    const rect = canvas!.getBoundingClientRect();
    zoomAt(rect.width / 2, rect.height / 2, factor);
  }

  // Wheel listener must be non-passive so the page does not scroll/zoom behind it.
  $effect(() => {
    const el = canvas;
    if (!el) return;
    function onWheel(event: WheelEvent) {
      event.preventDefault();
      const p = toLocal(event.clientX, event.clientY);
      const lines = event.deltaMode === 1 ? 16 : 1;
      zoomAt(p.x, p.y, Math.exp(-event.deltaY * lines * WHEEL_SENSITIVITY));
    }
    el.addEventListener('wheel', onWheel, { passive: false });
    return () => el.removeEventListener('wheel', onWheel);
  });

  function onPointerDown(event: PointerEvent) {
    if (event.pointerType === 'mouse' && event.button !== 0) return;
    pointers.set(event.pointerId, { x: event.clientX, y: event.clientY });
    (event.currentTarget as HTMLElement).setPointerCapture(event.pointerId);
    dragging = true;

    if (pointers.size === 2) {
      const [a, b] = [...pointers.values()];
      pinchDistance = Math.hypot(a.x - b.x, a.y - b.y);
      pinchMid = toLocal((a.x + b.x) / 2, (a.y + b.y) / 2);
    }
  }

  function onPointerMove(event: PointerEvent) {
    const prev = pointers.get(event.pointerId);
    if (!prev) return;
    pointers.set(event.pointerId, { x: event.clientX, y: event.clientY });

    if (pointers.size === 1) {
      offsetX += event.clientX - prev.x;
      offsetY += event.clientY - prev.y;
    } else if (pointers.size === 2) {
      const [a, b] = [...pointers.values()];
      const distance = Math.hypot(a.x - b.x, a.y - b.y);
      const mid = toLocal((a.x + b.x) / 2, (a.y + b.y) / 2);
      if (pinchDistance > 0 && distance > 0) {
        zoomAt(pinchMid.x, pinchMid.y, distance / pinchDistance);
        offsetX += mid.x - pinchMid.x;
        offsetY += mid.y - pinchMid.y;
      }
      pinchDistance = distance;
      pinchMid = mid;
    }
  }

  function onPointerEnd(event: PointerEvent) {
    if (!pointers.has(event.pointerId)) return;
    pointers.delete(event.pointerId);
    dragging = pointers.size > 0;
  }
</script>

<main
  bind:this={canvas}
  class={['canvas', dragging && 'dragging']}
  style:background-position="{offsetX}px {offsetY}px"
  style:background-size="{GRID_SIZE * scale}px {GRID_SIZE * scale}px"
  onpointerdown={onPointerDown}
  onpointermove={onPointerMove}
  onpointerup={onPointerEnd}
  onpointercancel={onPointerEnd}
  onlostpointercapture={onPointerEnd}
>
  <div
    class="world"
    style:transform="translate({offsetX}px, {offsetY}px) scale({scale})"
  >
    {@render children?.()}
    <span class="origin" aria-hidden="true"></span>
  </div>

  <div class="zoom-controls" role="group" aria-label="Zoom">
    <button
      type="button"
      onpointerdown={(e) => e.stopPropagation()}
      onclick={() => zoomFromCenter(BUTTON_FACTOR)}
      aria-label="Zoom in"
    >+</button>
    <span class="level" aria-live="polite">{Math.round(scale * 100)}%</span>
    <button
      type="button"
      onpointerdown={(e) => e.stopPropagation()}
      onclick={() => zoomFromCenter(1 / BUTTON_FACTOR)}
      aria-label="Zoom out"
    >&minus;</button>
  </div>
</main>

<style>
  .canvas {
    position: relative;
    flex: 1 1 auto;
    min-height: 0;
    overflow: hidden;
    cursor: grab;
    touch-action: none;
    user-select: none;
    -webkit-user-select: none;
    background-color: #07070b;
    background-image: radial-gradient(circle, rgba(255, 255, 255, 0.14) 1px, transparent 1.5px);
  }

  .canvas.dragging {
    cursor: grabbing;
  }

  .world {
    position: absolute;
    top: 0;
    left: 0;
    width: 0;
    height: 0;
    transform-origin: 0 0;
    will-change: transform;
  }

  .origin {
    position: absolute;
    top: -4px;
    left: -4px;
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: #4f7cff;
    box-shadow: 0 0 12px rgba(79, 124, 255, 0.7);
  }

  .zoom-controls {
    position: absolute;
    right: clamp(0.5rem, 2vw, 1rem);
    bottom: clamp(0.5rem, 2vh, 1rem);
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.35rem;
    padding: 0.35rem;
    border: 1px solid #1c1c28;
    border-radius: 0.6rem;
    background: rgba(13, 13, 20, 0.85);
    cursor: default;
  }

  .zoom-controls button {
    width: 2.2rem;
    height: 2.2rem;
    border: 1px solid #2a2a3a;
    border-radius: 0.4rem;
    background: #14141e;
    color: #e6e6ef;
    font: inherit;
    font-size: 1.2rem;
    line-height: 1;
    cursor: pointer;
  }

  .zoom-controls button:hover {
    background: #1d1d2a;
  }

  .zoom-controls .level {
    font-size: 0.75rem;
    color: #8a8aa0;
    min-width: 2.2rem;
    text-align: center;
  }
</style>
