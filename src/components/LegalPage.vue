<script setup lang="ts">
import type { Locale } from '../content/pages'
import { accountDeletionContent, accountDeletionId, legalContent } from '../content/legal'
import { publicContact } from '../content/site'

const props = defineProps<{ locale: Locale; kind: 'privacy' | 'terms' }>()
const text = legalContent[props.locale][props.kind]
const deletion = props.kind === 'privacy' ? accountDeletionContent[props.locale] : undefined
const deletionMail = deletion
  ? 'mailto:' + publicContact.email + '?subject=' + encodeURIComponent(deletion.subject) + '&body=' + encodeURIComponent(deletion.body)
  : undefined
</script>

<template>
  <section class="page-heading wrap legal-heading">
    <p class="section-label">SEQUO</p>
    <h1>{{ text.title }}</h1>
    <p class="hero-lead">{{ text.lead }}</p>
    <p class="legal-updated">{{ text.updated }}</p>
  </section>
  <section v-if="deletion" :id="accountDeletionId" class="account-deletion wrap" aria-labelledby="account-deletion-title">
    <h2 id="account-deletion-title">{{ deletion.title }}</h2>
    <p>{{ deletion.intro }}</p>
    <a class="button" :href="deletionMail">{{ deletion.action }}</a>
    <p>{{ deletion.instructions.replace('{email}', publicContact.email) }}</p>
    <p>{{ deletion.identity }}</p>
    <p>{{ deletion.retention }}</p>
  </section>
  <div class="legal-layout wrap">
    <nav class="legal-toc" :aria-label="locale === 'fr' ? 'Dans cette page' : 'On this page'">
      <a v-if="deletion" :href="'#' + accountDeletionId">{{ deletion.footerLink }}</a>
      <a v-for="section in text.sections" :key="section.id" :href="'#' + section.id">{{ section.title }}</a>
    </nav>
    <div class="legal-body">
      <section v-for="section in text.sections" :id="section.id" :key="section.id">
        <h2>{{ section.title }}</h2>
        <p v-for="paragraph in section.paragraphs" :key="paragraph">{{ paragraph }}</p>
        <ul v-if="section.links">
          <li v-for="link in section.links" :key="link.href">
            <a :href="link.href" target="_blank" rel="noopener noreferrer">{{ link.label }} ↗</a>
          </li>
        </ul>
      </section>
    </div>
  </div>
</template>

<style scoped>
.account-deletion {
  margin-bottom: clamp(36px, 5vw, 64px);
  padding: clamp(18px, 4vw, 36px);
  border: 1px solid var(--line);
  border-inline-start: 4px solid var(--green);
  background: var(--mint);
}
.account-deletion h2 {
  font-size: clamp(24px, 3vw, 34px);
}
.account-deletion p {
  max-width: 68ch;
  margin-top: 12px;
  color: var(--ink);
  overflow-wrap: anywhere;
}
.account-deletion .button {
  margin-top: 16px;
}
</style>
