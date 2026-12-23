<script lang="ts">
  import type { Snippet } from 'svelte';

  // Infinite dark canvas that is panned by dragging with the mouse or a finger.
  // Anything passed as children lives in world space and moves with the pan.
  let { children }: { children?: Snippet } = $props();

  // Pan offset of the infinite canvas, in pixels.
  let offsetX = $state(0);
  let offsetY = $state(0);
  let dragging = $state(false);

  let pointerId: number | null = null;
  let lastX = 0;
  let lastY = 0;

  function onPointerDown(event: PointerEvent) {
    if (event.pointerType === 'mouse' && event.button !== 0) return;
    dragging = true;
    pointerId = event.pointerId;
    lastX = event.clientX;
    lastY = event.clientY;
    (event.currentTarget as HTMLElement).setPointerCapture(event.pointerId);
  }

  function onPointerMove(event: PointerEvent) {
    if (!dragging || event.pointerId !== pointerId) return;
    offsetX += event.clientX - lastX;
    offsetY += event.clientY - lastY;
    lastX = event.clientX;
    lastY = event.clientY;
  }

  function onPointerEnd(event: PointerEvent) {
    if (event.pointerId !== pointerId) return;
    dragging = false;
    pointerId = null;
  }
</script>

<main
  class={['canvas', dragging && 'dragging']}
  style:background-position="{offsetX}px {offsetY}px"
  onpointerdown={onPointerDown}
  onpointermove={onPointerMove}
  onpointerup={onPointerEnd}
  onpointercancel={onPointerEnd}
  onlostpointercapture={onPointerEnd}
>
  <div class="world" style:transform="translate({offsetX}px, {offsetY}px)">
    {@render children?.()}
    <span class="origin" aria-hidden="true"></span>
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
    background-size: 32px 32px;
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
</style>
