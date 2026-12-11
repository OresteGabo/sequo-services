<script setup lang="ts">
import { computed, ref } from 'vue'
import SequoIcon from './components/SequoIcon.vue'
import AppScreens from './components/AppScreens.vue'
import RiderJourney from './components/RiderJourney.vue'
import HomePage from './components/HomePage.vue'
import ProductPreview from './components/ProductPreview.vue'
import MerchantDetails from './components/MerchantDetails.vue'
import { publicContact, whatsappUrl } from './content/site'
import AccessInfo from './components/AccessInfo.vue'
import LegalPage from './components/LegalPage.vue'
import PartnerApplicationForm from './components/PartnerApplicationForm.vue'
import CustomerWalkthrough from './components/CustomerWalkthrough.vue'
import { experience } from './content/experience'
import { accountDeletionContent, accountDeletionId } from './content/legal'
import { copy, paths, resolvePath, type Page, type ProductPage } from './content/pages'

const props = defineProps<{ initialPath?: string }>()
const route = resolvePath(props.initialPath ?? (typeof window !== 'undefined' ? window.location.pathname : '/'))
const locale = route.locale
const page = route.page
const text = copy[locale]
const accessText = experience[locale]
const menuOpen = ref(false)
const menuToggle = ref<HTMLButtonElement | null>(null)
const partnerMenu = ref<HTMLDetailsElement | null>(null)
const products: ProductPage[] = ['app', 'merchants', 'riders', 'hubPartners']
const partners: ProductPage[] = ['merchants', 'riders', 'hubPartners']
const product = page in text.products ? text.products[page as ProductPage] : null
const link = (id: Page) => paths[locale][id]
const previewCaption = locale === 'fr' ? 'Capture de l’application · Données de démonstration' : 'French-language app screenshot · Demonstration data'
const productPreviews = {
  app: { id: 'customer-markets', alt: locale === 'fr' ? 'Écran des commerces dans l’application client SEQUO' : 'Shop listings in the SEQUO customer app' },
  merchants: { id: 'vendor-dashboard', alt: locale === 'fr' ? 'Tableau de bord dans l’application commerçant SEQUO' : 'Dashboard in the SEQUO merchant app' },
  riders: { id: 'rider-missions', alt: locale === 'fr' ? 'Missions dans l’application livreur SEQUO' : 'Delivery missions in the SEQUO rider app' },
} satisfies Record<Exclude<ProductPage, 'hubPartners'>, { id: string; alt: string }>
const productPreview = page in productPreviews ? productPreviews[page as keyof typeof productPreviews] : undefined
const contactCopy = page === 'relays' ? {
  contactTitle: locale === 'fr' ? 'Une question' : 'A question',
  contactEmphasis: locale === 'fr' ? 'sur votre retrait ?' : 'about collection?',
  contactText: locale === 'fr' ? 'Un doute sur les possibilités de retrait ou les informations à préparer ? Consultez l’aide ou contactez l’équipe.' : 'Unsure about collection options or what to bring? Visit help or contact the team.',
  contactAction: text.common.contactAction,
} : text.common
const mail = (subject: string) => `mailto:${publicContact.email}?subject=${encodeURIComponent(subject)}`
function closeNavigation(event?: KeyboardEvent) {
  if (partnerMenu.value?.open) { partnerMenu.value.open = false; partnerMenu.value.querySelector('summary')?.focus() }
  if (menuOpen.value) { menuOpen.value = false; menuToggle.value?.focus() }
  event?.preventDefault()
}
const search = ref('')
const category = ref('')
const categories = [...new Set(text.help.faqs.map(faq => faq.category))]
const normalise = (value: string) => value.normalize('NFD').replace(/[\u0300-\u036f]/g, '').toLowerCase()
const filteredFaqs = computed(() => text.help.faqs.filter(faq => (!category.value || faq.category === category.value) && normalise(faq.q + ' ' + faq.a).includes(normalise(search.value.trim()))))
const name = ref('')
const topic = ref(text.contact.topics[0]!)
const message = ref('')
function prepareEmail() {
  const body = `${text.contact.draftGreeting}\n\n${message.value.trim()}\n\n${name.value.trim()}`
  window.location.href = `${mail(`${topic.value} — SEQUO`)}&body=${encodeURIComponent(body)}`
}
</script>

<template>
  <a class="skip-link" href="#contenu">{{ text.skip }}</a>
  <header id="top" class="site-header" @keydown.esc="closeNavigation">
    <div class="header-inner">
      <a class="brand" :href="link('home')" :aria-label="text.homeLabel"><img src="/brand/sequo-logo-light.svg" alt="SEQUO" width="1622" height="448" /></a>
      <nav id="navigation" :class="{ 'is-open': menuOpen }" :aria-label="text.mainNav">
        <a :href="link('app')" :aria-current="page === 'app' ? 'page' : undefined">{{ text.nav.app }}</a>
        <a :href="link('relays')" :aria-current="page === 'relays' ? 'page' : undefined">{{ text.nav.relays }}</a>
        <details ref="partnerMenu" class="partner-menu">
          <summary :class="{ active: partners.includes(page as ProductPage) }">{{ text.partners }}<SequoIcon name="arrow-down" /></summary>
          <div class="partner-links"><a v-for="id in partners" :key="id" :href="link(id)" :aria-current="page === id ? 'page' : undefined"><SequoIcon :name="text.products[id].icon" /><span>{{ text.nav[id] }}<small>{{ text.products[id].product }}</small></span><SequoIcon name="arrow" /></a></div>
        </details>
        <a :href="link('about')" :aria-current="page === 'about' ? 'page' : undefined">{{ text.nav.about }}</a>
        <a :href="link('help')" :aria-current="page === 'help' ? 'page' : undefined">{{ text.nav.help }}</a>
        <a class="button button-small" :href="link('contact')" :aria-current="page === 'contact' ? 'page' : undefined">{{ text.nav.contact }}<SequoIcon name="arrow" /></a>
      </nav>
      <div class="header-actions">
        <button ref="menuToggle" class="menu-toggle" type="button" :aria-label="menuOpen ? text.close : text.menu" :aria-expanded="menuOpen" aria-controls="navigation" @click="menuOpen = !menuOpen"><SequoIcon :name="menuOpen ? 'close' : 'menu'" /></button>
      </div>
    </div>
  </header>

  <main id="contenu" tabindex="-1">
    <section v-if="!route.found" class="wrap not-found"><p class="section-label">404</p><h1>{{ text.notFound.title }}</h1><p>{{ text.notFound.text }}</p><a class="button" :href="link('home')">{{ text.notFound.action }}<SequoIcon name="arrow" /></a></section>

    <HomePage v-else-if="page === 'home'" :locale="locale" />

    <AccessInfo v-else-if="page === 'access'" :locale="locale" />
    <LegalPage v-else-if="page === 'privacy' || page === 'terms'" :locale="locale" :kind="page" />

    <template v-else-if="page === 'relays'">
      <section class="product-hero wrap relay-customer-hero" aria-labelledby="relay-title">
        <div class="product-copy">
          <h1 id="relay-title">{{ text.relays.title }}</h1>
          <p class="hero-lead">{{ text.relays.lead }}</p>
          <div class="hero-actions">
            <a class="button" :href="link('app')">{{ text.relays.action }}</a>
            <a class="text-link" href="#retirer-colis">{{ text.relays.how }}</a>
          </div>
        </div>
        <ProductPreview
          src="/screens/customer-delivery.webp"
          :alt="locale === 'fr' ? 'Écran de choix de livraison et de retrait de SEQUO' : 'Delivery and collection selection in the SEQUO app'"
          :caption="previewCaption"
          priority
        />
      </section>
      <section id="points-disponibles" class="relay-empty wrap" aria-labelledby="relay-empty-title"><span class="outline-icon"><SequoIcon name="pin" /></span><p class="section-label">{{ accessText.relayStatus }}</p><h2 id="relay-empty-title">{{ accessText.relayTitle }}</h2><p>{{ accessText.relayText }}</p><a class="text-link" :href="link('contact')">{{ accessText.relayAction }}<SequoIcon name="arrow" /></a></section>
      <section class="section-space wrap"><div class="section-heading"><h2>{{ text.relays.intro }}</h2><p class="section-intro">{{ text.relays.detail }}</p></div><div class="feature-grid"><article v-for="item in text.relays.features" :key="item.title"><span class="outline-icon"><SequoIcon :name="item.icon" /></span><h3>{{ item.title }}</h3><p>{{ item.text }}</p></article></div></section>
      <section id="retirer-colis" class="journey-section section-space"><div class="wrap"><h2>{{ text.relays.how }}</h2><ol class="journey-grid"><li v-for="(step, i) in text.relays.steps" :key="step.title"><span class="step-number">0{{ i + 1 }}</span><h3>{{ step.title }}</h3><p>{{ step.text }}</p></li></ol></div></section>
      <section class="wrap question-section"><div><SequoIcon name="info" /><h2>{{ text.relays.question }}</h2><p>{{ text.relays.answer }}</p><a class="text-link" :href="link('help')">{{ text.common.viewHelp }}<SequoIcon name="arrow" /></a></div></section>
      <aside class="relay-partner-note wrap"><p>{{ text.relays.partnerPrompt }}</p><a class="text-link" :href="link('hubPartners')">{{ text.relays.partnerAction }}<SequoIcon name="arrow" /></a></aside>
    </template>

    <template v-else-if="product">
      <section class="product-hero wrap" aria-labelledby="product-title">
        <div class="product-copy">
          <h1 id="product-title">{{ product.title }}</h1>
          <p class="hero-lead">{{ product.lead }}</p>
          <div class="hero-actions">
            <a class="button" :href="page === 'app' ? link('access') : '#partner-application'">
              {{ page === 'app' ? accessText.accessLink : locale === 'fr' ? 'Déposer ma candidature' : 'Apply to partner' }}
            </a>
            <a class="text-link" :href="page === 'riders' ? '#parcours-livreur' : page === 'app' ? '#commander' : '#dans-application'">
              {{ page === 'riders' ? (locale === 'fr' ? 'Comprendre les missions' : 'How deliveries work') : text.common.inside }}
            </a>
          </div>
        </div>
        <ProductPreview
          v-if="productPreview"
          :src="`/screens/${productPreview.id}.webp`"
          :alt="productPreview.alt"
          :caption="previewCaption"
          priority
        />
        <AppScreens v-else :screens="product.screens" :locale="locale" compact />
      </section>
      <CustomerWalkthrough v-if="page === 'app'" :locale="locale" />
      <RiderJourney v-if="page === 'riders'" :locale="locale" :steps="product.steps" />
      <section class="section-space wrap"><div class="section-heading"><h2>{{ product.intro }}</h2><p class="section-intro">{{ product.detail }}</p></div><div class="feature-grid"><article v-for="item in product.features" :key="item.title"><span class="outline-icon"><SequoIcon :name="item.icon" /></span><h3>{{ item.title }}</h3><p>{{ item.text }}</p></article></div></section>
      <MerchantDetails v-if="page === 'merchants'" :locale="locale" />
      <section id="dans-application" class="screen-section section-space"><div class="wrap screen-layout"><div class="section-copy"><p class="section-label">{{ product.product }}</p><h2>{{ text.common.inside }}.</h2><ol class="vertical-steps"><li v-for="(step, i) in product.steps" :key="step.title"><span>0{{ i + 1 }}</span><div><h3>{{ step.title }}</h3><p>{{ step.text }}</p></div></li></ol></div><AppScreens :screens="product.screens" :locale="locale" /></div></section>
      <section class="wrap question-section"><div><SequoIcon name="info" /><h2>{{ product.question }}</h2><p>{{ product.answer }}</p><a class="text-link" :href="link('help')">{{ text.common.viewHelp }}<SequoIcon name="arrow" /></a></div></section>
      <PartnerApplicationForm v-if="page!=='app'" :kind="page==='merchants'?'VENDOR':page==='riders'?'RIDER':'HUB'" :locale="locale" />
      <section class="related-section wrap"><h2>{{ text.common.related }}</h2><div class="related-links"><a v-for="id in products.filter(id => id !== page)" :key="id" :href="link(id)"><SequoIcon :name="text.products[id].icon" /><span>{{ text.products[id].product }}</span><SequoIcon name="arrow" /></a></div></section>
    </template>

    <template v-else-if="page === 'about'">
      <section class="page-heading wrap">
        <h1>{{ text.about.title }}</h1>
        <p class="hero-lead">{{ text.about.lead }}</p>
      </section>
      <section class="about-story wrap">
        <div>
          <h2>{{ text.about.storyTitle }}</h2>
          <p v-for="paragraph in text.about.story" :key="paragraph">{{ paragraph }}</p>
          <a class="text-link" :href="link('app')">{{ text.home.action }}</a>
        </div>
        <ProductPreview src="/screens/customer-home.webp" :alt="locale === 'fr' ? 'Catalogue et produits de démonstration dans l’application SEQUO' : 'Catalogue and demonstration products in the SEQUO app'" :caption="previewCaption" />
      </section>
      <section class="section-space wrap"><div class="feature-grid"><article v-for="item in text.about.values" :key="item.title"><span class="outline-icon"><SequoIcon :name="item.icon" /></span><h2>{{ item.title }}</h2><p>{{ item.text }}</p></article></div></section>
      <section class="place-section"><div class="wrap"><span class="outline-icon"><SequoIcon name="pin" /></span><h2>{{ text.about.placeTitle }}</h2><p>{{ text.about.placeText }}</p><a class="text-link" :href="link('contact')">{{ contactCopy.contactAction }}<SequoIcon name="arrow" /></a></div></section>
    </template>

    <template v-else-if="page === 'help'">
      <section class="page-heading wrap help-heading"><h1>{{ text.help.title }}<br /><em>{{ text.help.emphasis }}</em></h1><p class="hero-lead">{{ text.help.lead }}</p><label class="help-search"><span class="sr-only">{{ text.help.search }}</span><SequoIcon name="search" /><input v-model="search" type="search" :placeholder="text.help.searchPlaceholder" autocomplete="off" /></label></section>
      <section class="help-layout wrap"><div class="help-categories" role="group" :aria-label="text.help.search"><button type="button" :aria-pressed="!category" @click="category = ''">{{ text.help.all }}</button><button v-for="item in categories" :key="item" type="button" :aria-pressed="category === item" @click="category = item">{{ item }}</button></div><div class="faq-list"><p v-if="!filteredFaqs.length" class="empty-search" role="status">{{ text.help.noResults }}<button type="button" class="text-link" @click="search = ''; category = ''">{{ text.help.reset }}</button></p><details v-for="faq in filteredFaqs" :id="faq.id" :key="faq.id"><summary>{{ faq.q }}<span aria-hidden="true">+</span></summary><p>{{ faq.a }}</p></details><a class="text-link help-contact" :href="link('contact')">{{ text.help.ask }}<SequoIcon name="arrow" /></a></div></section>
    </template>

    <template v-else-if="page === 'contact'">
      <section class="page-heading wrap"><h1>{{ text.contact.title }}<br /><em>{{ text.contact.emphasis }}</em></h1><p class="hero-lead">{{ text.contact.lead }}</p></section>
      <section class="contact-layout wrap"><aside><span class="outline-icon"><SequoIcon name="person" /></span><h2>{{ text.contact.emailLabel }}</h2><a class="email-address" :href="mail('Bonjour SEQUO')">{{ publicContact.email }}</a><div class="whatsapp-contact"><p class="section-label">WhatsApp</p><a class="text-link" :href="whatsappUrl" target="_blank" rel="noopener noreferrer">{{ publicContact.whatsappNumber }}<SequoIcon name="arrow" /></a><p class="channel-note">{{ accessText.whatsappNote }}</p></div><div class="contact-related"><a :href="link('merchants')">{{ text.nav.merchants }}<SequoIcon name="arrow" /></a><a :href="link('riders')">{{ text.nav.riders }}<SequoIcon name="arrow" /></a><a :href="link('relays')">{{ text.nav.relays }}<SequoIcon name="arrow" /></a><a :href="link('help')">{{ text.nav.help }}<SequoIcon name="arrow" /></a></div></aside><form class="contact-form" :action="mail(locale === 'fr' ? 'Bonjour SEQUO' : 'Hello SEQUO')" method="post" enctype="text/plain" @submit.prevent="prepareEmail"><label>{{ text.contact.name }}<input v-model="name" name="name" autocomplete="name" :placeholder="text.contact.namePlaceholder" maxlength="120" required /></label><label>{{ text.contact.topic }}<select v-model="topic" name="topic"><option v-for="item in text.contact.topics" :key="item">{{ item }}</option></select></label><label>{{ text.contact.message }}<textarea v-model="message" name="message" :placeholder="text.contact.messagePlaceholder" rows="6" minlength="10" maxlength="3000" required></textarea></label><button class="button" type="submit">{{ text.contact.action }}<SequoIcon name="arrow" /></button><p class="form-note">{{ text.contact.note }}</p><p class="channel-note">{{ accessText.contactPrivacy }} <a :href="link('privacy')">{{ accessText.privacyLink }}</a></p></form></section>
    </template>

    <section v-if="route.found && !['home', 'contact', 'access', 'privacy', 'terms'].includes(page)" class="contact-band wrap"><div><h2>{{ contactCopy.contactTitle }}<br /><em>{{ contactCopy.contactEmphasis }}</em></h2><p>{{ contactCopy.contactText }}</p><a class="button button-light" :href="link('contact')">{{ contactCopy.contactAction }}<SequoIcon name="arrow" /></a></div></section>
  </main>

  <footer class="site-footer wrap"><div class="footer-main"><div class="footer-brand"><a class="brand" :href="link('home')" :aria-label="text.homeLabel"><img src="/brand/sequo-logo-light.svg" alt="SEQUO" width="1622" height="448" /></a><p>{{ text.common.footerLine }}<br />{{ text.common.footerSub }}</p></div><nav :aria-label="text.footerNav"><a v-for="id in ['app', 'access', 'relays', 'riders', 'merchants', 'about', 'help', 'contact'] as Page[]" :key="id" :href="link(id)" :aria-current="page === id ? 'page' : undefined">{{ text.nav[id] }}</a></nav><a class="footer-mail" :href="mail('Bonjour SEQUO')">{{ publicContact.email }}<SequoIcon name="arrow" /></a></div><div class="footer-bottom"><p>© {{ new Date().getFullYear() }} SEQUO Services</p><nav class="footer-legal" :aria-label="locale === 'fr' ? 'Informations du site' : 'Website information'"><a :href="link('privacy')">{{ accessText.privacyLink }}</a><a :href="link('terms')">{{ accessText.termsLink }}</a><a :href="link('privacy') + '#' + accountDeletionId">{{ accountDeletionContent[locale].footerLink }}</a></nav><div class="footer-languages" role="group" :aria-label="text.language"><a :href="paths.fr[page]" lang="fr" hreflang="fr" :aria-current="locale === 'fr' ? 'true' : undefined">Français</a><a :href="paths.en[page]" lang="en" hreflang="en" :aria-current="locale === 'en' ? 'true' : undefined">English</a></div><a href="#top">{{ text.common.top }}<SequoIcon name="arrow-up" /></a></div></footer>
</template>
