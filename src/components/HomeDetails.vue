<script setup lang="ts">
import { experience } from '../content/experience'
import { paths, type Locale } from '../content/pages'

const props = defineProps<{ locale: Locale }>()
const links = paths[props.locale]
const availability = experience[props.locale]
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
    <div class="wrap">
      <div class="section-heading">
        <h2 id="home-partners-title">{{ home.partnerTitle }}</h2>
        <p>{{ home.partnerIntro }}</p>
      </div>
      <ul class="partner-directory" role="list">
        <li v-for="page in partnerPages" :key="page">
          <a :href="links[page]">
            <h3>{{ home.partners[page].title }}</h3>
            <p>{{ home.partners[page].description }}</p>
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

  <section class="home-handover wrap" aria-labelledby="home-handover-title">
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
    <aside class="home-access">
      <p>{{ availability.status }}</p>
      <a class="detail-link" :href="links.access">{{ availability.accessLink }}</a>
    </aside>
  </section>
</template>

<style scoped>
.home-partners,
.home-journey,
.home-handover {
  color: #17362a;
  padding-block: clamp(52px, 7vw, 98px);
}

.home-partners {
  background: #faf9f4;
}

.home-partners .section-heading {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(0, .8fr);
  align-items: end;
  gap: 20px 46px;
  margin-bottom: 30px;
}

.home-partners h2,
.home-journey h2,
.home-handover h2 {
  font-size: clamp(2rem, 3.8vw, 3.25rem);
  font-weight: 650;
  letter-spacing: -.045em;
  line-height: 1.08;
}

.section-heading p,
.partner-directory p,
.journey-list p,
.handover-grid p {
  max-width: 46ch;
  color: #455e51;
  font-size: 15px;
  line-height: 1.6;
}

.partner-directory {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  border-block: 1px solid #bac8bc;
  list-style: none;
}

.partner-directory li + li {
  border-inline-start: 1px solid #bac8bc;
}

.partner-directory a {
  display: flex;
  min-height: 100%;
  flex-direction: column;
  align-items: flex-start;
  padding: clamp(20px, 3vw, 35px);
}

.partner-directory a:hover {
  background: #f0f3ea;
}

.partner-directory h3,
.journey-list h3,
.handover-grid h3 {
  font-size: clamp(1.16rem, 2vw, 1.52rem);
  font-weight: 650;
  letter-spacing: -.025em;
}

.partner-directory p {
  margin-block: 9px 22px;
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

.action-text {
  margin-top: auto;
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
  background: #edf2e8;
}

.journey-layout {
  display: grid;
  grid-template-areas: 'capture copy';
  grid-template-columns: minmax(0, .82fr) minmax(0, 1fr);
  gap: clamp(36px, 7vw, 100px);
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
  display: grid;
  justify-items: center;
  gap: 16px;
  min-width: 0;
  padding: clamp(16px, 3vw, 36px);
  border: 1px solid #bac8bc;
  background: #faf9f4;
}

.journey-capture img {
  width: min(100%, 236px);
  height: auto;
  border: 1px solid #d5ded2;
  border-radius: 6px;
}

.journey-capture figcaption {
  color: #455e51;
  font-size: .75rem;
  text-align: center;
}

.handover-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  column-gap: clamp(24px, 6vw, 85px);
  margin-top: 28px;
  border-block: 1px solid #bac8bc;
}

.handover-grid > div {
  padding-block: 23px;
}

.handover-grid p {
  margin-top: 9px;
}

.handover-grid .detail-link {
  margin-top: 3px;
}

.home-access {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0 20px;
  padding: 8px 0 8px 17px;
  margin-top: 24px;
  border-inline-start: 3px solid #b77c31;
}

.home-access p {
  color: #455e51;
  font-size: 14px;
}

@media (max-width: 700px) {
  .home-partners .section-heading,
  .partner-directory,
  .handover-grid {
    grid-template-columns: minmax(0, 1fr);
  }

  .partner-directory li + li,
  .handover-grid > div + div {
    border-top: 1px solid #bac8bc;
    border-inline-start: none;
  }

  .partner-directory a {
    padding-inline: 3px;
  }

  .journey-layout {
    grid-template-areas: 'copy' 'capture';
    grid-template-columns: minmax(0, 1fr);
  }

  .journey-capture {
    width: min(100%, 360px);
    justify-self: center;
  }
}
</style>
