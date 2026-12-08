<script setup lang="ts">
import HomeDetails from './HomeDetails.vue'
import { experience } from '../content/experience'
import { copy, paths, type Locale } from '../content/pages'

const props = defineProps<{ locale: Locale }>()
const home = copy[props.locale].home
const links = paths[props.locale]
const availability = experience[props.locale]
</script>

<template>
  <section class="home-lead wrap" aria-labelledby="hero-title">
    <div class="home-lead-copy">
      <h1 id="hero-title">{{ home.title }}</h1>
      <p class="home-lead-description">{{ home.lead }}</p>
      <div class="home-lead-actions">
        <a class="button" :href="links.app">{{ home.action }}</a>
        <a class="button home-partner-action" href="#devenir-partenaire">{{ home.partnerAction }}</a>
      </div>
      <p class="home-launch">
        <span>{{ availability.status }}.</span>
        <a :href="links.access">{{ availability.accessLink }}</a>
      </p>
    </div>
    <figure class="home-product">
      <div class="home-product-stage">
        <img
          src="/screens/customer-home.webp"
          :alt="home.captureAlt"
          width="1080"
          height="2400"
          fetchpriority="high"
        />
      </div>
      <figcaption>{{ home.captureCaption }}</figcaption>
    </figure>
  </section>
  <HomeDetails :locale="locale" />
</template>

<style scoped>
.home-lead {
  display: grid;
  grid-template-columns: minmax(0, 1.16fr) minmax(0, 0.84fr);
  align-items: center;
  gap: clamp(2rem, 5vw, 5rem);
  padding-block: clamp(2.5rem, 5vw, 4.5rem) 2.75rem;
}
.home-lead h1 {
  max-width: 13ch;
  margin: 0;
  color: var(--ink);
  font-size: clamp(3rem, 5.2vw, 4.6rem);
  font-weight: 670;
  line-height: 1.04;
  letter-spacing: -0.052em;
  text-wrap: balance;
}
.home-lead-description {
  max-width: 35rem;
  margin-top: 1.4rem;
  color: var(--muted);
  font-size: clamp(1.05rem, 1.5vw, 1.25rem);
  line-height: 1.65;
}
.home-lead-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  margin-top: 1.6rem;
}
.home-lead-actions .button {
  min-height: 3rem;
  padding-inline: 1.15rem;
  font-size: 0.95rem;
}
.home-lead-actions .home-partner-action {
  border: 1px solid var(--green);
  background: transparent;
  color: var(--green-dark);
}
.home-partner-action:hover { background: var(--mint); }
.home-launch {
  display: flex;
  flex-wrap: wrap;
  gap: 0.15rem 0.55rem;
  margin-top: 1.4rem;
  color: var(--muted);
  font-size: 0.9rem;
}
.home-launch a { color: var(--green-dark); text-underline-offset: 0.2em; text-decoration: underline; }
.home-product { min-width: 0; margin: 0; }
.home-product-stage {
  display: grid;
  place-items: center;
  min-height: 0;
  padding: clamp(1.25rem, 3vw, 2rem);
  background: #15392c;
}
.home-product img {
  width: clamp(10rem, 18.5vw, 15rem);
  height: auto;
  max-width: 100%;
  border: 1px solid #e8eee1;
  border-radius: 0.3rem;
}
.home-product figcaption {
  margin-top: 0.6rem;
  color: var(--muted);
  font-size: 0.875rem;
  line-height: 1.5;
}
@media (max-width: 850px) {
  .home-lead { gap: clamp(1.5rem, 4vw, 2.5rem); }
  .home-lead h1 { font-size: clamp(2.7rem, 6vw, 3.6rem); }
}
@media (max-width: 660px) {
  .home-lead { grid-template-columns: minmax(0, 1fr); gap: 1.7rem; padding-block: 1.85rem 2rem; }
  .home-lead h1 { max-width: 16ch; font-size: clamp(2.25rem, 9.5vw, 3.5rem); text-wrap: initial; }
  .home-lead-description { margin-top: 0.9rem; }
  .home-lead-actions { margin-top: 1.2rem; }
  .home-lead-actions .button { min-height: 2.8rem; padding-inline: 0.9rem; font-size: 0.875rem; }
  .home-launch { margin-top: 1rem; }
  .home-product img { width: clamp(9.25rem, 45vw, 13rem); }
}
</style>
