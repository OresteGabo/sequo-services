<script setup lang="ts">
import { paths, type Locale } from '../content/pages'

const props = defineProps<{ locale: Locale }>()
const links = paths[props.locale]
const partnerPages = ['merchants', 'riders', 'hubPartners'] as const
const home = {
  fr: {
    partnerTitle: 'Rejoindre SEQUO',
    partnerIntro: 'Découvrez le rôle qui correspond à votre activité et présentez votre candidature.',
    partners: {
      merchants: {
        title: 'Commerçants',
        description: 'Présentez vos produits, préparez les commandes et signalez les colis prêts.',
        action: 'Présenter ma boutique',
      },
      riders: {
        title: 'Livreurs',
        description: 'Consultez vos missions et confirmez la prise en charge puis la remise des colis.',
        action: 'Devenir livreur partenaire',
      },
      hubPartners: {
        title: 'Points relais',
        description: 'Recevez les colis, suivez leur arrivée et organisez leur remise aux clients.',
        action: 'Proposer un point relais',
      },
    },
    journeyTitle: 'Vos achats, étape par étape',
    journey: [
      { title: 'Choisir ses produits', text: 'Parcourez les rayons, les fiches produits et les options proposées par les commerces.' },
      { title: 'Vérifier son panier', text: 'Relisez les quantités, les frais et les destinations proposées avant de valider.' },
      { title: 'Suivre sa commande', text: 'Consultez son statut, de la préparation par le commerce à la remise du colis.' },
    ],
    journeyLink: 'Voir le parcours dans l’application',
    captureAlt: 'Écran du panier SEQUO avec un article de test et les choix de réception',
    captureCaption: 'Capture de l’application · Données de démonstration',
    handoverTitle: 'Livraison et retrait',
    deliveryTitle: 'À domicile',
    deliveryText: 'Renseignez votre adresse pour consulter les frais et les modes de livraison proposés pour votre panier.',
    relayTitle: 'En point relais',
    relayText: 'Le retrait sera proposé aux commandes éligibles à l’ouverture des points relais.',
    relayLink: 'Comprendre le retrait en relais',
  },
  en: {
    partnerTitle: 'Partner with SEQUO',
    partnerIntro: 'Find the right role for your business and learn how to apply.',
    partners: {
      merchants: {
        title: 'Merchants',
        description: 'Showcase your products, prepare orders and let SEQUO know when parcels are ready.',
        action: 'Introduce my shop',
      },
      riders: {
        title: 'Riders',
        description: 'Check your assigned deliveries and confirm each collection and handover.',
        action: 'Become a delivery partner',
      },
      hubPartners: {
        title: 'Relay points',
        description: 'Receive parcels, track arrivals and hand them over to customers.',
        action: 'Propose a relay point',
      },
    },
    journeyTitle: 'Shopping, step by step',
    journey: [
      { title: 'Choose your products', text: 'Browse categories, product details and options offered by local shops.' },
      { title: 'Review your basket', text: 'Check quantities, fees and available destinations before you confirm.' },
      { title: 'Track your order', text: 'Check its status from preparation by the shop through to handover.' },
    ],
    journeyLink: 'Explore the app walkthrough',
    captureAlt: 'SEQUO basket screen showing a test item and its delivery options',
    captureCaption: 'App screenshot · Demonstration data',
    handoverTitle: 'Delivery and collection',
    deliveryTitle: 'Home delivery',
    deliveryText: 'Enter your address to see the delivery options and fees available for your basket.',
    relayTitle: 'Relay pickup',
    relayText: 'Once relay points open, collection will be offered for eligible orders.',
    relayLink: 'How relay pickup works',
  },
}[props.locale]
</script>

<template>
  <section id="devenir-partenaire" class="home-partners" aria-labelledby="home-partners-title">
    <div class="wrap partner-layout">
      <div class="partner-heading">
        <h2 id="home-partners-title">{{ home.partnerTitle }}</h2>
        <p>{{ home.partnerIntro }}</p>
      </div>
      <ul class="partner-directory" role="list">
        <li v-for="page in partnerPages" :key="page">
          <a :href="links[page]">
            <div>
              <h3>{{ home.partners[page].title }}</h3>
              <p>{{ home.partners[page].description }}</p>
            </div>
            <span class="action-text">{{ home.partners[page].action }}</span>
          </a>
        </li>
      </ul>
    </div>
  </section>

  <section id="parcours-client" class="home-journey" aria-labelledby="home-journey-title">
    <div class="wrap journey-layout">
      <div class="journey-copy">
        <h2 id="home-journey-title">{{ home.journeyTitle }}</h2>
        <ol class="journey-list" role="list">
          <li v-for="step in home.journey" :key="step.title">
            <h3>{{ step.title }}</h3>
            <p>{{ step.text }}</p>
          </li>
        </ol>
        <a class="detail-link" :href="`${links.app}#commander`">{{ home.journeyLink }}</a>
      </div>
      <figure class="journey-capture">
        <img
          src="/screens/customer-basket.webp"
          :alt="home.captureAlt"
          width="1080"
          height="2400"
          loading="lazy"
          decoding="async"
        />
        <figcaption>{{ home.captureCaption }}</figcaption>
      </figure>
    </div>
  </section>

  <section class="home-handover" aria-labelledby="home-handover-title">
    <div class="wrap handover-layout">
      <h2 id="home-handover-title">{{ home.handoverTitle }}</h2>
      <div class="handover-grid">
        <div>
          <h3>{{ home.deliveryTitle }}</h3>
          <p>{{ home.deliveryText }}</p>
        </div>
        <div>
          <h3>{{ home.relayTitle }}</h3>
          <p>{{ home.relayText }}</p>
          <a class="detail-link" :href="links.relays">{{ home.relayLink }}</a>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.home-partners,
.home-journey,
.home-handover {
  color: #17362a;
  padding-block: clamp(52px, 6.1vw, 88px);
}

.home-partners {
  background: var(--paper);
}

.partner-layout,
.handover-layout {
  display: grid;
  grid-template-columns: minmax(0, .76fr) minmax(0, 1fr);
  align-items: start;
  gap: clamp(24px, 4.1vw, 64px);
}

.home-partners h2,
.home-journey h2,
.home-handover h2 {
  font-family: var(--display-font);
  font-size: clamp(2.5rem, 4.25vw, 4rem);
  font-weight: 480;
  letter-spacing: -.04em;
  line-height: 1;
  text-wrap: initial;
}

.partner-heading p,
.partner-directory p,
.journey-list p,
.handover-grid p {
  max-width: 46ch;
  color: #455e51;
  font-size: 15px;
  line-height: 1.6;
}

.partner-heading p {
  max-width: 32ch;
  margin-top: 12px;
}

.partner-directory {
  border-block: 1px solid #bac8bc;
  list-style: none;
}

.partner-directory li + li {
  border-top: 1px solid #bac8bc;
}

.partner-directory a {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto;
  align-items: center;
  gap: 10px clamp(15px, 3vw, 40px);
  padding: 18px 4px;
}

.partner-directory a:hover {
  background: #f0f3ea;
}

.partner-directory h3,
.journey-list h3,
.handover-grid h3 {
  font-size: clamp(1.12rem, 1.8vw, 1.42rem);
  font-weight: 640;
  letter-spacing: -.018em;
}

.partner-directory p {
  margin-top: 4px;
}

.action-text,
.detail-link {
  color: #0a6040;
  font-size: 14px;
  font-weight: 650;
  text-decoration: underline;
  text-decoration-thickness: 1px;
  text-underline-offset: .24em;
}

.detail-link {
  display: inline-flex;
  min-height: 44px;
  align-items: center;
}

.partner-directory a:hover .action-text,
.detail-link:hover {
  text-decoration-thickness: 2px;
}

.home-journey {
  background: #e9eee2;
}

.journey-layout {
  display: grid;
  grid-template-areas: 'capture copy';
  grid-template-columns: minmax(0, .76fr) minmax(0, 1fr);
  gap: clamp(30px, 4.1vw, 64px);
  align-items: center;
}

.journey-copy {
  grid-area: copy;
}

.journey-list {
  border-top: 1px solid #bac8bc;
  list-style: none;
  margin-block: 25px 12px;
}

.journey-list li {
  border-bottom: 1px solid #bac8bc;
  padding-block: 16px;
}

.journey-list p {
  margin-top: 6px;
}

.journey-capture {
  grid-area: capture;
  width: min(100%, 340px);
  justify-self: center;
}

.journey-capture img {
  width: 100%;
  height: auto;
  aspect-ratio: 1080 / 1320;
  object-fit: cover;
  object-position: center 44%;
  border: 1px solid #bbc9b8;
}

.journey-capture figcaption {
  margin-top: 9px;
  color: #455e51;
  font-size: .75rem;
}

.home-handover {
  color: #fffcf2;
  background: #15392c;
}

.handover-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  column-gap: clamp(20px, 4vw, 56px);
  border-top: 1px solid #739282;
}

.handover-grid > div {
  padding-top: 18px;
}

.handover-grid p {
  margin-top: 9px;
  color: #dae8db;
}

.handover-grid .detail-link {
  margin-top: 3px;
  color: #fffcf2;
}

.home-handover a:focus-visible {
  outline-color: #fffcf2;
}

@media (max-width: 700px) {
  .partner-layout,
  .handover-layout,
  .handover-grid {
    grid-template-columns: minmax(0, 1fr);
  }

  .handover-grid > div + div {
    margin-top: 16px;
    border-top: 1px solid #739282;
  }

  .partner-directory a {
    grid-template-columns: minmax(0, 1fr);
    padding-inline: 3px;
  }

  .journey-layout {
    grid-template-areas: 'copy' 'capture';
    grid-template-columns: minmax(0, 1fr);
  }

  .journey-capture {
    justify-self: start;
  }
}
</style>
