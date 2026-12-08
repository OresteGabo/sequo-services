<script setup lang="ts">
import HomeDetails from './HomeDetails.vue'
import { experience } from '../content/experience'
import { copy, paths, type Locale } from '../content/pages'

const props = defineProps<{ locale: Locale }>()
const home = copy[props.locale].home
const links = paths[props.locale]
const availability = experience[props.locale]
const photoSource = 'https://commons.wikimedia.org/wiki/File:Commerce_de_l%C3%A9gumes_au_march%C3%A9_d%27agbal%C3%A9p%C3%A9do_01.jpg'
const photoLicense = 'https://creativecommons.org/licenses/by-sa/4.0/'
</script>

<template>
  <section class="home-lead" aria-labelledby="hero-title">
    <div class="wrap home-lead-layout">
      <div class="home-lead-copy">
        <h1 id="hero-title">{{ home.title }}</h1>
        <p class="home-lead-description">{{ home.lead }}</p>
        <div class="home-lead-actions">
          <a class="button" :href="links.app">{{ home.action }}</a>
          <a class="home-partner-action" href="#devenir-partenaire">{{ home.partnerAction }}</a>
        </div>
        <p class="home-launch">
          <span>{{ availability.status }}.</span>
          <a :href="links.access">{{ availability.accessLink }}</a>
        </p>
      </div>
      <figure class="home-market">
        <img
          src="/images/agbalepedo-market.webp"
          srcset="/images/agbalepedo-market-780.webp 780w, /images/agbalepedo-market.webp 1560w"
          sizes="(max-width: 700px) calc(100vw - 40px), (max-width: 1260px) 52vw, 660px"
          :alt="home.photoAlt"
          width="1560"
          height="878"
          fetchpriority="high"
        />
        <figcaption>
          <span>{{ home.photoLocation }}</span>
          <span><a :href="photoSource">Graciellucky</a> · <a :href="photoLicense">CC BY-SA 4.0</a> · {{ home.photoCrop }}</span>
        </figcaption>
      </figure>
    </div>
  </section>
  <HomeDetails :locale="locale" />
</template>

<style scoped>
.home-lead {
  background: #f5eedf;
  border-bottom: 1px solid #e4d8c4;
}
.home-lead-layout {
  display: grid;
  grid-template-columns: minmax(0, .76fr) minmax(0, 1fr);
  align-items: center;
  gap: clamp(2rem, 4.1vw, 4rem);
  padding-block: clamp(2.5rem, 4.4vw, 4.5rem) clamp(2rem, 4vw, 4rem);
}
.home-lead h1 {
  max-width: 10ch;
  color: var(--green-dark);
  font-family: var(--display-font);
  font-size: clamp(3.75rem, 6.7vw, 6.25rem);
  font-weight: 480;
  line-height: .96;
  letter-spacing: -.05em;
  text-wrap: balance;
}
.home-lead-description {
  max-width: 27rem;
  margin-top: 1.15rem;
  color: #384b3e;
  font-size: clamp(1rem, 1.4vw, 1.2rem);
  line-height: 1.55;
}
.home-lead-actions {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: .55rem 1.35rem;
  margin-top: 1.55rem;
}
.home-lead-actions .button {
  min-height: 3.125rem;
  padding-inline: 1.3rem;
  color: #fffaf0;
  font-size: .9rem;
}
.home-partner-action {
  display: inline-flex;
  align-items: center;
  min-height: 44px;
  color: var(--green-dark);
  font-size: .9rem;
  font-weight: 650;
  text-decoration: underline;
  text-decoration-color: #839986;
  text-underline-offset: .33em;
}
.home-partner-action:hover { text-decoration-color: currentColor; }
.home-launch {
  display: flex;
  flex-wrap: wrap;
  gap: .1rem .5rem;
  margin-top: 1.05rem;
  color: #536151;
  font-size: .8rem;
}
.home-launch a,
.home-market a {
  text-decoration: underline;
  text-decoration-color: #8d9787;
  text-underline-offset: .22em;
}
.home-market { min-width: 0; }
.home-market img {
  width: 100%;
  height: auto;
  aspect-ratio: 1.48;
  object-fit: cover;
  object-position: 64% center;
  background: #cfbfa5;
}
.home-market figcaption {
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: .15rem 1rem;
  margin-top: .65rem;
  color: #536151;
  font-size: .75rem;
  line-height: 1.5;
}
.home-market figcaption > span:first-child { color: #364b3d; }
@media (max-width: 900px) {
  .home-lead-layout { gap: 1.7rem; }
  .home-lead h1 { font-size: clamp(3.3rem, 7.5vw, 4.4rem); }
  .home-market img { aspect-ratio: 1.22; }
}
@media (max-width: 700px) {
  .home-lead-layout { grid-template-columns: minmax(0, 1fr); gap: 1.55rem; padding-block: 2rem 1.35rem; }
  .home-lead h1 { max-width: 13ch; font-size: clamp(3.25rem, 12.7vw, 4.5rem); }
  .home-lead-description { margin-top: .75rem; }
  .home-lead-actions { gap: .3rem .9rem; margin-top: 1.15rem; }
  .home-lead-actions .button { min-height: 2.8rem; padding-inline: .8rem; font-size: .84rem; }
  .home-partner-action { font-size: .84rem; }
  .home-launch { margin-top: .8rem; }
  .home-market img { aspect-ratio: 1.51; }
}
</style>
