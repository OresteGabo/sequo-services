<script setup lang="ts">
withDefaults(defineProps<{
  src: string
  alt: string
  caption: string
  width?: number
  height?: number
  priority?: boolean
}>(), {
  width: 1080,
  height: 2400,
  priority: false,
})
</script>

<template>
  <figure class="product-preview">
    <div class="preview-frame">
      <img
        :src="src"
        :alt="alt"
        :width="width"
        :height="height"
        :loading="priority ? 'eager' : 'lazy'"
        :fetchpriority="priority ? 'high' : undefined"
        decoding="async"
      />
    </div>
    <figcaption>{{ caption }}</figcaption>
  </figure>
</template>

<style scoped>
.product-preview {
  width: min(100%, 36rem);
  min-width: 0;
  margin-inline: auto;
  border: 1px solid #9cad9f;
  background: #faf9f4;
}

.preview-frame {
  display: grid;
  place-items: center;
  padding: clamp(16px, 3.2vw, 40px);
  background: #193e30;
}

.preview-frame img {
  width: auto;
  height: auto;
  max-height: clamp(275px, 38vw, 430px);
  border: 1px solid #0e2d22;
  border-radius: 6px;
}

.product-preview figcaption {
  padding: 12px clamp(14px, 3.2vw, 28px);
  color: #455e51;
  font-size: .75rem;
  line-height: 1.5;
}
</style>
