<template>
  <q-page class="book-page">
    <div class="book-header column items-center q-px-md">
      <h1 class="section-title book-title">
        <span v-if="$q.screen.gt.xs">建北特約商店特約本</span>
        <span v-else>特約本</span>
      </h1>
      <p class="info text-center q-mb-md">點擊任一頁即可放大瀏覽，左右滑動翻頁。</p>
      <q-btn
        unelevated
        rounded
        no-caps
        color="brown-6"
        icon="download"
        label="下載 PDF"
        :href="pdfUrl"
        target="_blank"
        rel="noopener"
      />
    </div>

    <div class="book-grid q-pa-md">
      <button
        v-for="(src, index) in pages"
        :key="src"
        type="button"
        class="book-thumb"
        :aria-label="`放大第 ${index + 1} 頁`"
        @click="open(index)"
      >
        <q-img :src="src" :ratio="pageRatio" :alt="`特約本第 ${index + 1} 頁`" loading="lazy" />
        <span class="book-thumb-number">{{ index + 1 }}</span>
      </button>
    </div>

    <q-dialog v-model="viewerOpen" maximized transition-show="fade" transition-hide="fade">
      <div
        class="book-viewer"
        @pointerdown="onPointerDown"
        @pointermove="onPointerMove"
        @pointerup="onPointerUp"
        @pointercancel="onPointerCancel"
        @touchmove="onTouchMove"
      >
        <q-carousel
          v-model="current"
          animated
          infinite
          :transition-prev="transitionPrev"
          :transition-next="transitionNext"
          class="book-carousel"
        >
          <q-carousel-slide
            v-for="(src, index) in pages"
            :key="src"
            :name="index"
            class="book-slide"
          >
            <img
              :src="src"
              :alt="`特約本第 ${index + 1} 頁`"
              class="book-slide-img"
              :class="{ 'is-dragging': dragging }"
              :style="index === current ? { transform: `translateX(${dragOffset}px)` } : undefined"
              draggable="false"
            />
          </q-carousel-slide>
        </q-carousel>

        <q-btn
          round
          flat
          icon="chevron_left"
          size="lg"
          class="book-nav book-nav--prev"
          aria-label="上一頁"
          @click="prev"
        />
        <q-btn
          round
          flat
          icon="chevron_right"
          size="lg"
          class="book-nav book-nav--next"
          aria-label="下一頁"
          @click="next"
        />

        <div class="book-viewer-bar">
          <span>{{ current + 1 }} / {{ pages.length }}</span>
        </div>
        <q-btn
          v-close-popup
          round
          flat
          icon="close"
          size="md"
          class="book-viewer-close"
          aria-label="關閉"
        />
      </div>
    </q-dialog>
  </q-page>
</template>

<script setup lang="ts">
import { onBeforeUnmount, ref, watch } from 'vue';

const PAGE_COUNT = 24;
const pages = Array.from(
  { length: PAGE_COUNT },
  (_, i) => `/book-pages/page-${String(i + 1).padStart(2, '0')}.webp`,
);
// Page size of the source PDF: 1085.25 x 1536 pt.
const pageRatio = 1085.25 / 1536;
const pdfUrl = 'https://drive.google.com/file/d/1RMlQAkWiI-Z_H8U2BTk-16MYjWb3NI5V/view';

const viewerOpen = ref(false);
const current = ref(0);
const transitionPrev = ref('slide-right');
const transitionNext = ref('slide-left');

function go(step: 1 | -1) {
  // Keep the slide direction matching the gesture, also when wrapping around.
  transitionPrev.value = step === 1 ? 'slide-left' : 'slide-right';
  transitionNext.value = step === 1 ? 'slide-left' : 'slide-right';
  current.value = (current.value + step + PAGE_COUNT) % PAGE_COUNT;
}

function next() {
  go(1);
}

function prev() {
  go(-1);
}

// Swipe handling. Quasar's built-in `swipeable` only reacts to fast flicks and
// did not fire inside the maximized dialog, so gestures are tracked here.
// iOS Safari may still cancel the pointer when it starts a native gesture, so
// the last known position decides the swipe on cancel as well.
const SWIPE_DISTANCE = 40; // px
const SWIPE_VELOCITY = 0.35; // px per ms, for short quick flicks

const dragOffset = ref(0);
const dragging = ref(false);
let startX = 0;
let startY = 0;
let startTime = 0;
let lastX = 0;
let pointerId: number | null = null;
let axis: 'x' | 'y' | null = null;

function resetDrag() {
  pointerId = null;
  axis = null;
  dragging.value = false;
  dragOffset.value = 0;
}

function onPointerDown(evt: PointerEvent) {
  if (pointerId !== null || evt.button !== 0) return;
  if ((evt.target as HTMLElement).closest('button')) return;
  pointerId = evt.pointerId;
  startX = evt.clientX;
  startY = evt.clientY;
  startTime = Date.now();
  lastX = evt.clientX;
  axis = null;
}

function onPointerMove(evt: PointerEvent) {
  if (evt.pointerId !== pointerId) return;
  lastX = evt.clientX;
  const dx = evt.clientX - startX;
  const dy = evt.clientY - startY;
  if (axis === null && Math.max(Math.abs(dx), Math.abs(dy)) > 8) {
    axis = Math.abs(dx) > Math.abs(dy) ? 'x' : 'y';
    if (axis === 'x') {
      dragging.value = true;
      (evt.currentTarget as HTMLElement).setPointerCapture?.(evt.pointerId);
    }
  }
  if (axis === 'x') dragOffset.value = dx;
}

function finishSwipe(endX: number) {
  const dx = endX - startX;
  const elapsed = Math.max(Date.now() - startTime, 1);
  const isSwipe =
    axis === 'x' &&
    (Math.abs(dx) > SWIPE_DISTANCE || (Math.abs(dx) > 20 && Math.abs(dx) / elapsed > SWIPE_VELOCITY));
  resetDrag();
  if (isSwipe) go(dx < 0 ? 1 : -1);
}

function onPointerUp(evt: PointerEvent) {
  if (evt.pointerId === pointerId) finishSwipe(evt.clientX);
}

function onPointerCancel(evt: PointerEvent) {
  if (evt.pointerId === pointerId) finishSwipe(lastX);
}

function onTouchMove(evt: TouchEvent) {
  // Keep the browser from turning a horizontal drag into its own gesture.
  if (axis === 'x' && evt.cancelable) evt.preventDefault();
}

function onKeydown(evt: KeyboardEvent) {
  if (evt.key === 'ArrowRight') next();
  else if (evt.key === 'ArrowLeft') prev();
}

watch(viewerOpen, (isOpen) => {
  resetDrag();
  if (isOpen) window.addEventListener('keydown', onKeydown);
  else window.removeEventListener('keydown', onKeydown);
});

onBeforeUnmount(() => window.removeEventListener('keydown', onKeydown));

function open(index: number) {
  current.value = index;
  viewerOpen.value = true;
}
</script>

<style scoped>
@import '../css/pages.scss';

.book-page {
  overflow: visible;
}

.book-header,
.book-grid {
  position: relative;
  z-index: 1;
}

.book-header {
  padding-top: 40px;
}

.book-title {
  margin-bottom: 0.25rem;
}

.book-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 12px;
  max-width: 1200px;
  margin: 0 auto;
}

@media (min-width: 600px) {
  .book-grid {
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 16px;
  }
}

@media (min-width: 1024px) {
  .book-grid {
    grid-template-columns: repeat(4, minmax(0, 1fr));
  }
}

.book-thumb {
  position: relative;
  padding: 0;
  border: 1px solid var(--color-border);
  border-radius: 10px;
  overflow: hidden;
  background: var(--color-surface);
  box-shadow: 0 6px 18px var(--color-shadow);
  cursor: zoom-in;
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease;
}

.book-thumb:hover,
.book-thumb:focus-visible {
  transform: translateY(-3px);
  box-shadow: 0 12px 28px var(--color-shadow-strong);
}

.book-thumb-number {
  position: absolute;
  right: 8px;
  bottom: 8px;
  min-width: 26px;
  padding: 2px 8px;
  border-radius: 999px;
  background: rgba(0, 0, 0, 0.55);
  color: #fff;
  font-size: 0.75rem;
  line-height: 1.5;
}

.book-viewer {
  position: relative;
  width: 100vw;
  /* dvh: the visible height, without the area behind mobile browser bars. */
  height: 100vh;
  height: 100dvh;
  /* Quasar makes dialog content a scroll container; nothing scrolls here. */
  overflow: hidden;
  background: rgba(15, 12, 10, 0.95);
}

.book-carousel {
  width: 100%;
  height: 100%;
  background: transparent;
}

.book-slide {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: calc(48px + env(safe-area-inset-top)) 8px calc(56px + env(safe-area-inset-bottom));
}

/* Hand every gesture to the swipe handler on every element, since the
   carousel slides are scroll containers and would otherwise claim the pan.
   `none` rather than `pan-y pinch-zoom`: iOS Safari rejects `pinch-zoom` and
   would drop the whole declaration (the site disables zooming anyway). */
.book-viewer,
.book-viewer :deep(*) {
  touch-action: none;
}

.book-viewer {
  user-select: none;
}

.book-slide-img {
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;
  border-radius: 6px;
  user-select: none;
  -webkit-user-drag: none;
  transition: transform 0.2s ease;
}

.book-slide-img.is-dragging {
  transition: none;
}

.book-nav,
.book-viewer-close {
  position: absolute;
  z-index: 2;
  color: #fff;
  background: transparent;
  filter: drop-shadow(0 1px 3px rgba(0, 0, 0, 0.8));
  transition: opacity 0.2s ease;
}

.book-nav:hover,
.book-viewer-close:hover {
  opacity: 0.8;
}

.book-nav :deep(.q-icon) {
  font-size: 2.6rem;
}

.book-nav :deep(.q-focus-helper),
.book-viewer-close :deep(.q-focus-helper) {
  display: none;
}

.book-nav {
  top: 50%;
  transform: translateY(-50%);
}

.book-nav--prev {
  left: -4px;
}

.book-nav--next {
  right: -4px;
}

@media (min-width: 600px) {
  .book-nav--prev {
    left: 24px;
  }

  .book-nav--next {
    right: 24px;
  }
}

.book-viewer-bar {
  position: absolute;
  left: 50%;
  bottom: calc(12px + env(safe-area-inset-bottom));
  transform: translateX(-50%);
  padding: 4px 14px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.15);
  color: #fff;
  font-size: 0.85rem;
}

.book-viewer-close {
  top: calc(12px + env(safe-area-inset-top));
  right: 12px;
}
</style>
