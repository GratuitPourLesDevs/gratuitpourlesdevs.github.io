---
nom: Koyeb
accroche: Plateforme serverless pour déployer applications et bases PostgreSQL avec une petite instance gratuite.
type: PaaS
categorie: paas
formule: 'Starter : 1 service Web Free de 512 Mo RAM / 0,1 vCPU / 2 Go SSD et 1 base PostgreSQL gratuite'
inclus:
- 1 service Web gratuit
- 512 Mo de RAM pour le service Free
- 0,1 vCPU
- 2 Go de SSD
- 1 base PostgreSQL gratuite
- 1 Go de stockage PostgreSQL
- Domaines personnalisés et TLS
conditions:
- Une carte bancaire valide est demandée pour vérifier le compte
restrictions:
- Le service Free se met à zéro après environ 1 h d’inactivité
- Régions Free limitées
- L’instance gratuite n’est pas destinée à la production
- La base PostgreSQL gratuite dispose d’un temps actif limité
alertes: []
usages:
- Applications web
- Serverless
- PostgreSQL
- Déploiement cloud
url: https://www.koyeb.com/
source: https://www.koyeb.com/pricing
couleur: '#121212'
initiales: KY
carteRequise: true
depassementFacture: false
permanent: true
statut: "active"
vedette: false
ordre: 874
verifieLe: 2026-12-21
verificationAutomatiqueLe: 2026-12-28
verificationNote: "Vérification automatique incomplète (HTTP 403) ; statut éditorial conservé."
verificationEtat: "inconclusive"
verificationCode: "controle_bloque"
verificationEchecsConsecutifs: 1
---

Koyeb est pratique pour mettre en ligne une petite API ou application serveur sans payer une instance complète pendant la phase de développement. Le service Free fournit assez de mémoire et de disque pour un prototype réel, avec en plus une petite base PostgreSQL et le support des domaines personnalisés. Il est donc plus polyvalent qu’un hébergement statique pur. En revanche, l’instance se met en veille après inactivité, les régions sont limitées et Koyeb positionne explicitement ce palier pour le test et le hobby plutôt que pour une production critique.
