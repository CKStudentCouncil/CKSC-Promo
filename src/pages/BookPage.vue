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
      <div class="book-viewer">
        <q-carousel
          v-model="current"
          animated
          swipeable
          infinite
          arrows
          transition-prev="slide-right"
          transition-next="slide-left"
          control-color="white"
          class="book-carousel"
        >
          <q-carousel-slide
            v-for="(src, index) in pages"
            :key="src"
            :name="index"
            class="book-slide"
          >
            <img :src="src" :alt="`特約本第 ${index + 1} 頁`" class="book-slide-img" />
          </q-carousel-slide>
        </q-carousel>

        <div class="book-viewer-bar">
          <span>{{ current + 1 }} / {{ pages.length }}</span>
        </div>
        <q-btn
          v-close-popup
          round
          flat
          icon="close"
          color="white"
          class="book-viewer-close"
          aria-label="關閉"
        />
      </div>
    </q-dialog>
  </q-page>
</template>

<script setup lang="ts">
import { ref } from 'vue';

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
  height: 100vh;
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
  padding: 48px 8px;
}

.book-slide-img {
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;
  border-radius: 6px;
  user-select: none;
  -webkit-user-drag: none;
}

.book-viewer-bar {
  position: absolute;
  left: 50%;
  bottom: 12px;
  transform: translateX(-50%);
  padding: 4px 14px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.15);
  color: #fff;
  font-size: 0.85rem;
}

.book-viewer-close {
  position: absolute;
  top: 8px;
  right: 8px;
  z-index: 2;
}
</style>
