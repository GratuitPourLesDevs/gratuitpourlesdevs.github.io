---
nom: 1984 FreeDNS
accroche: Hébergement DNS gratuit en Islande avec Anycast, DNSSEC, API, DNS dynamique et zones sans limite annoncée.
type: Service managé
categorie: dns
formule: 'FreeDNS : zones et enregistrements gratuits sans limite annoncée'
inclus:
- Zones DNS sans limite annoncée
- Enregistrements sans limite annoncée par domaine
- Anycast DNS
- DNSSEC automatique
- API
- Dynamic DNS
- DNS secondaire et transferts AXFR
- Historique de zone et restauration
conditions:
- Création d’un compte 1984 Hosting
restrictions:
- Service gratuit fourni sans garantie contractuelle de qualité ou de disponibilité
- Support commercial prioritaire proposé séparément via FreeDNS+
alertes: []
usages: [DNS, API, Haute disponibilité, Automatisation]
url: https://www.1984.is/product/freedns/
documentation: https://1984.hosting/knowledge-base/freedns/
source: https://1984.hosting/product/freedns/
couleur: '#111111'
initiales: '84'
carteRequise: false
depassementFacture: false
permanent: true
statut: "active"
vedette: false
ordre: 892
verifieLe: 2026-11-16
verificationAutomatiqueLe: 2026-11-30
verificationNote: "Site officiel momentanément indisponible (HTTP 404) ; statut éditorial conservé jusqu’à confirmation."
verificationEtat: "controle_requis"
verificationCode: "site_indisponible"
verificationEchecsConsecutifs: 1
---

1984 FreeDNS est particulièrement intéressant pour déléguer le DNS autoritatif d’un domaine à un service indépendant sans acheter d’hébergement chez le même fournisseur. L’offre va nettement plus loin qu’un DNS minimal : Anycast, DNSSEC automatique, API, Dynamic DNS et fonctionnement en DNS secondaire sont disponibles gratuitement. L’absence de plafond annoncé sur les zones et les enregistrements la rend confortable pour des projets personnels ou plusieurs petits services. En revanche, FreeDNS reste un service gratuit sans garantie contractuelle : un domaine réellement critique peut nécessiter une stratégie de redondance ou un support commercial.
