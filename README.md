# TRANSORA

**L’infrastructure numérique pour piloter les entreprises de transport interurbain, leurs gares et leurs opérations.**

<p align="center">
  <strong>Planifier · Vendre · Encaisser · Embarquer · Transporter · Contrôler · Analyser</strong>
</p>

<p align="center">
  <a href="https://transora.refontiq.com/">Site du projet</a> ·
  <a href="https://github.com/refontiq-dotcom/Transora">Dépôt GitHub</a> ·
  <a href="https://portfolio.refontiq.com">Portfolio Refontiq</a>
</p>

---

## Présentation

TRANSORA est une plateforme SaaS conçue pour centraliser la gestion quotidienne des entreprises de transport interurbain et de leurs gares.

Elle réunit dans un même système les activités commerciales, les réservations, la billetterie, les opérations de guichet, l'embarquement, le suivi des véhicules et du personnel, les opérations financières, la gestion du courrier et le contrôle des activités.

L'objectif est de remplacer la dispersion des informations et les outils isolés par un système opérationnel cohérent : chaque acteur travaille dans son espace, avec les informations et les autorisations correspondant à sa fonction.

**TRANSORA va au-delà d'une simple application de réservation : il constitue le socle numérique de l'exploitation d'une entreprise de transport.**

## Le problème auquel TRANSORA répond

Une entreprise de transport doit coordonner de nombreuses activités : horaires, véhicules, chauffeurs, sièges, ventes, encaissements, billets, contrôles, incidents et suivi des recettes.

Lorsque ces opérations sont gérées séparément, l'entreprise s'expose notamment à :

- des réservations en double ou des informations contradictoires ;
- un manque de visibilité sur les ventes réalisées au guichet et en ligne ;
- des difficultés à contrôler les billets et les encaissements ;
- une coordination compliquée entre les équipes de gare et les équipes de transport ;
- une traçabilité insuffisante des annulations, remboursements et opérations sensibles ;
- une difficulté à mesurer précisément l'activité et la performance.

TRANSORA vise à réunir ces opérations autour d'une même source de vérité.

## À qui s'adresse la plateforme ?

TRANSORA est conçu pour plusieurs catégories d'utilisateurs.

| Utilisateur | Utilisation principale |
|---|---|
| Direction / administrateur de compagnie | Piloter l'entreprise, les accès, les paramètres et les indicateurs |
| Responsable d'exploitation | Organiser les lignes, les horaires et les départs |
| Responsable de gare | Coordonner les opérations de la gare |
| Agent de guichet | Rechercher un départ, réserver une place et émettre un billet |
| Caissier | Encaisser, suivre les sessions de caisse et effectuer les clôtures |
| Responsable financier | Suivre les opérations financières et les rapprochements |
| Contrôleur / agent d'embarquement | Vérifier les billets et suivre l'embarquement |
| Chauffeur | Consulter les voyages qui lui sont affectés et signaler les incidents |
| Responsable logistique | Suivre les véhicules et les incidents techniques |
| Mécanicien | Consulter les informations de flotte et suivre les incidents techniques |
| Responsable courrier / agent courrier | Enregistrer, affecter et suivre les colis |
| Administrateur de la plateforme | Administrer l'infrastructure TRANSORA |

Les rôles sont séparés afin que chaque membre du personnel accède uniquement aux données et aux actions nécessaires à son travail. Les contrôles d'autorisation sont effectués côté serveur.

## Fonctionnalités et domaines métier

Les éléments ci-dessous décrivent les domaines présents dans l'application actuelle et les capacités documentées dans le projet. Leur niveau de couverture peut varier selon les modules.

### 1. Gestion multi-entreprises

TRANSORA repose sur une architecture multi-tenant : plusieurs entreprises peuvent utiliser la même plateforme tout en conservant l'isolation de leurs données.

Le système prévoit notamment :

- la gestion des entreprises et de leurs espaces ;
- la gestion des utilisateurs et du personnel ;
- des rôles et permissions adaptés aux responsabilités ;
- la séparation des opérations et des données entre entreprises ;
- des paramètres propres à chaque compagnie.

L'isolation ne repose pas uniquement sur l'interface : les accès sont contrôlés par l'API et la couche de données.

### 2. Réseau de transport : villes, gares et lignes

Le réseau d'une compagnie peut être structuré autour de villes, de gares et de lignes comportant des arrêts ordonnés.

Cette organisation constitue la base des départs et des réservations. Elle permet de représenter des itinéraires comportant plusieurs étapes, et pas seulement une origine et une destination.

### 3. Départs et voyages

Le système organise les départs et les informations opérationnelles associées :

- ligne et itinéraire ;
- horaires et arrêts ;
- véhicule et capacité ;
- affectations opérationnelles ;
- état du départ ;
- informations utiles à la réservation et à l'embarquement.

Les transitions de statut doivent respecter les règles métier prévues par l'application.

### 4. Réservation et gestion des sièges par segment

L'un des principes importants de TRANSORA est la gestion des places par tronçon de trajet.

**Exemple :** un car effectue le parcours Abidjan → Bouaké → Katiola → Korhogo.

Un siège occupé entre Abidjan et Bouaké peut, sous réserve de disponibilité sur les tronçons concernés, être vendu à un autre voyageur entre Bouaké et Korhogo.

Cette logique permet de mieux exploiter la capacité d'un véhicule sur l'ensemble de son itinéraire, au lieu de considérer systématiquement le trajet comme un bloc unique.

Le projet comprend également un mécanisme de réservation temporaire : une place peut être retenue pendant le parcours de réservation et de paiement, puis confirmée ou libérée selon les règles applicables.

### 5. Billetterie et contrôle par QR code

Le parcours de réservation aboutit à un billet associé à un départ et à un paiement confirmé.

Les billets peuvent être affichés et imprimés avec :

- un QR code ;
- un code-barres Code 128 ;
- un identifiant de billet permettant de retrouver les informations correspondantes.

Le contrôle vérifie notamment l'appartenance au tenant, le paiement, les annulations et les informations du départ.

Le scan de recherche est une opération de lecture : il ne confirme pas à lui seul l'embarquement. Cette distinction permet de séparer la vérification d'un billet de l'enregistrement opérationnel de la présence du voyageur.

La caméra du navigateur peut être utilisée lorsque les conditions techniques sont réunies (HTTPS ou localhost et permission accordée). Un lecteur USB/Bluetooth ou la saisie manuelle peuvent servir de solutions alternatives.

### 6. Vente au guichet et gestion de caisse

TRANSORA prend en compte la réalité des ventes physiques en gare.

Le parcours du guichetier permet de rechercher un trajet, sélectionner un départ, attribuer un siège, renseigner le passager, enregistrer la vente et émettre le billet selon les règles de paiement.

Les opérations de caisse sont séparées des responsabilités de vente :

- ouverture et suivi des sessions de caisse ;
- enregistrement des encaissements ;
- journal des opérations ;
- clôture et rapprochement ;
- traçabilité des opérations financières.

Les ventes physiques et les réservations issues des canaux numériques doivent utiliser le même moteur métier afin d'éviter des inventaires de sièges contradictoires.

### 7. Paiements, paramètres et remboursements

Le système distingue le prix du transport, les frais propres à la compagnie et les frais de service TRANSORA.

Les compagnies peuvent définir leurs tarifs et leurs règles commerciales. Les montants applicables sont conservés au moment de la création de la réservation ou du billet.

Le projet comprend une base de gestion des paiements et un circuit de remboursement encadré :

- prise en compte de la politique applicable à la réservation ;
- demande de remboursement ;
- décision par une personne habilitée ;
- suivi du statut ;
- traçabilité de la décision et du règlement ;
- prise en compte des remboursements en espèces dans les opérations de caisse.

**Limite actuelle à connaître :** aucun prestataire de paiement mobile ou bancaire n'est connecté dans la version décrite par le dépôt. Les règlements par carte et Mobile Money sont donc confirmés manuellement dans l'application. Les remboursements en ligne restent dépendants de l'intégration et de la confirmation d'un prestataire.

### 8. Gestion du courrier et suivi des colis

TRANSORA comporte également un domaine métier consacré au transport de colis.

Le parcours documenté couvre notamment :

1. la configuration des tarifs entre gares ;
2. l'enregistrement de l'expéditeur et du destinataire ;
3. la génération d'un code de suivi ;
4. l'encaissement et l'enregistrement du paiement ;
5. l'affectation du colis à un départ et à un chauffeur ;
6. la confirmation de la prise en charge et du transit ;
7. la réception à la gare d'arrivée ;
8. l'enregistrement de la remise au destinataire.

Le suivi public par code permet de consulter l'état du colis sans exposer les coordonnées personnelles des personnes concernées.

### 9. Personnel, flotte et incidents

L'application comprend des domaines dédiés à la gestion du personnel, des véhicules et des incidents.

Ils structurent les informations nécessaires à l'exploitation : comptes et rôles du personnel, affectations, véhicules, disponibilité et signalements d'incidents.

Les responsabilités sont séparées : par exemple, un chauffeur consulte les voyages et colis qui lui sont affectés, tandis que les opérations financières restent réservées aux rôles habilités.

### 10. Recherche globale, tableau de bord et audit

L'API comporte une recherche globale authentifiée couvrant notamment les passagers et réservations, les paiements, les départs, les véhicules et les opérations financières du tenant connecté.

Le tableau de bord et les domaines de reporting ont vocation à donner à la direction une vision synthétique de l'activité : voyageurs, billets, revenus, départs, occupation, retards, annulations et incidents.

Les opérations sensibles doivent être traçables : création, paiement, émission, contrôle, annulation, remboursement et changements administratifs importants.

## Une plateforme ouverte à plusieurs canaux de vente

TRANSORA est conçu selon une approche API-first : les différents canaux utilisent le même moteur métier.

Les canaux prévus comprennent :

- les guichets physiques ;
- le portail public d'une compagnie ;
- le site ou l'application d'un partenaire ;
- les intégrations par API ;
- **TrouveTout**, qui peut utiliser TRANSORA comme moteur de recherche, de réservation et de billetterie.

TrouveTout est un canal de distribution possible, pas une dépendance obligatoire. Une entreprise doit pouvoir exploiter TRANSORA et vendre ses billets sans dépendre de TrouveTout.

## Correspondances et voyages multi-étapes : vision produit

La vision produit prévoit de faciliter les déplacements entre des villes qui ne sont pas nécessairement reliées par un trajet direct.

TRANSORA doit pouvoir identifier des itinéraires composés de plusieurs segments et aider à orienter le voyageur vers les étapes pertinentes.

Une correspondance ne doit jamais être proposée sur la seule proximité de deux horaires. Le moteur doit tenir compte des horaires, des gares, du temps minimal de transfert, de la disponibilité et des règles des opérateurs.

Le projet distingue les correspondances garanties, qui reposent sur un accord formel entre opérateurs, et les correspondances simplement suggérées.

**Cette capacité fait partie de la vision et de la roadmap ; elle ne doit pas être interprétée comme une fonctionnalité intégralement disponible dans la version actuelle.**

## Modèle économique de lancement

Le modèle commercial retenu pour le lancement est volontairement simple :

- **0 FCFA d'abonnement mensuel obligatoire** pour les entreprises ;
- **100 FCFA de frais de service TRANSORA par voyageur / billet traité** ;
- ces frais sont payés par le voyageur et ne diminuent pas le prix du transport fixé par la compagnie ;
- le principe s'applique aux billets traités par les différents canaux, y compris le guichet physique.

Les tarifs du transport restent définis par chaque entreprise. Les frais de service TRANSORA sont distincts de ces tarifs.

## Architecture et technologies

Le dépôt actuel repose notamment sur :

| Domaine | Technologies / choix présents |
|---|---|
| Langage | TypeScript |
| Environnement | Node.js 20 ou supérieur |
| API | Express |
| Base de données | PostgreSQL, avec connexion et migrations prévues pour l'environnement Supabase |
| Authentification | JWT et gestion des sessions |
| Sécurité HTTP | Helmet, CORS configuré et limitation de débit |
| Journalisation | Pino et Pino HTTP |
| Validation | express-validator |
| Billetterie | QR Code et codes-barres via les bibliothèques dédiées |
| Tests | Vitest |
| Qualité du code | TypeScript et ESLint |
| Déploiement | Configuration compatible avec Vercel présente dans le dépôt |

### Principes d'architecture

- **Multi-tenant strict :** les données d'une entreprise ne doivent pas être accessibles à une autre.
- **API-first :** les canaux de vente partagent les mêmes règles métier.
- **Source de vérité unique :** les sièges, réservations, billets et états opérationnels ne doivent pas diverger entre les canaux.
- **Sécurité côté serveur :** les rôles et permissions ne sont jamais confiés à la seule interface.
- **Traçabilité :** les opérations critiques sont journalisées.
- **Idempotence :** les opérations sensibles doivent être protégées contre les répétitions involontaires.
- **Résilience :** les intégrations et les scénarios de connectivité limitée doivent être traités explicitement.
- **IA assistive :** l'IA peut aider à détecter des anomalies et à formuler des recommandations, mais ne décide pas seule des opérations critiques financières, de sécurité ou de transport.

## Sécurité et protection des données

La sécurité est une exigence transversale du projet.

Les mécanismes et principes présents dans le dépôt comprennent notamment :

- authentification par jeton et gestion du cycle de vie des sessions ;
- contrôle des rôles et permissions côté serveur ;
- séparation des données par entreprise ;
- protection des routes sensibles ;
- limitation des tentatives sur certains parcours d'authentification et de réservation publique ;
- configuration des en-têtes de sécurité HTTP ;
- journalisation des opérations critiques ;
- migrations SQL versionnées et règles de sécurité au niveau de la base de données.

Les secrets et identifiants d'environnement doivent rester hors du dépôt. Le fichier `.env.example` sert de modèle et ne doit contenir aucune valeur secrète réelle.

## Structure du dépôt

| Chemin | Rôle |
|---|---|
| `src/app.ts` | Configuration de l'application Express et montage des routes |
| `src/modules/` | Modules métier : authentification, entreprises, réseau, voyages, sièges, paiements, guichet, embarquement, courrier, finance, etc. |
| `src/middleware/` | Authentification, sécurité et traitements transversaux |
| `src/db/` | Accès et opérations liées à la base de données |
| `migrations/` | Migrations SQL versionnées |
| `public/` | Ressources de l'interface publique |
| `test/` | Tests automatisés |
| `docs/` | Cahier des charges, produit, architecture, roadmap et directives |
| `openapi.yaml` | Contrat de description de l'API, à faire évoluer avec les endpoints |
| `AGENTS.md` | Instructions de travail destinées aux agents de développement |

## Démarrer le projet en local

### Prérequis

- Node.js 20 ou supérieur ;
- npm ;
- une base PostgreSQL accessible ;
- les variables d'environnement nécessaires à la connexion et à l'authentification.

### Installation

```bash
git clone https://github.com/refontiq-dotcom/Transora.git
cd Transora
npm ci
```

Créer ensuite le fichier d'environnement local à partir du modèle :

```bash
cp .env.example .env
```

Renseigner les valeurs nécessaires dans `.env`. Ne jamais publier ce fichier, un mot de passe, un jeton ou un certificat de connexion.

### Commandes disponibles

| Commande | Description |
|---|---|
| `npm run dev` | Démarrer l'application en développement |
| `npm run build` | Compiler le projet TypeScript |
| `npm start` | Démarrer l'application compilée |
| `npm test` | Exécuter les tests automatisés |
| `npm run test:watch` | Exécuter les tests en mode surveillance |
| `npm run lint` | Lancer ESLint |
| `npm run db:migrate` | Compiler puis appliquer les migrations de base de données |

Après le démarrage, l'application est accessible localement à l'adresse :

`http://localhost:3000`

Le contrôle de santé de l'API est disponible sur `/health`.

## Documentation du projet

Les documents suivants décrivent les exigences et les règles de conception :

- [Cahier des charges maître](docs/CAHIER-DES-CHARGES.md)
- [Référence produit](docs/PRODUCT.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Roadmap](docs/ROADMAP.md)
- [Rôles métier et service courrier](docs/roles-and-courier.md)
- [Réservation par segment](docs/RESERVATION-PAR-SEGMENT.md)
- [Directives pour l'agent IA](docs/DIRECTIVES-AGENT-IA.md)
- [Bootstrap de l'agent](docs/AGENT-BOOTSTRAP.md)
- [Registre des décisions](docs/DECISIONS.md)
- [Continuité du projet](docs/CONTINUITE.md)
- [Définition of Done](docs/DEFINITION-DONE.md)
- [Sécurité JWT](docs/JWT-SECURITY.md)
- [Limitation de débit](docs/RATE-LIMITING.md)

## Roadmap

Le développement est organisé progressivement afin de préserver la cohérence du système.

| Domaine | Orientation |
|---|---|
| Socle SaaS | Entreprises, utilisateurs, rôles, réseau et gares |
| Moteur de transport | Départs, itinéraires, segments et inventaire des sièges |
| Commerce et billetterie | Réservations, paiements, billets et remboursements |
| Opérations de gare | Guichet, caisse, embarquement et contrôle |
| Distribution | API publique, portails de compagnie et intégrations |
| Correspondances | Itinéraires multi-opérateurs, transferts et suivi |
| Exploitation | Flotte, maintenance, personnel, incidents et notifications |
| Pilotage | Finance, analytique et indicateurs |
| Résilience | Connectivité limitée, synchronisation et reprise |
| Assistance intelligente | Détection d'anomalies et recommandations assistées par IA |

La progression détaillée et l'état des travaux sont suivis dans [docs/ROADMAP.md](docs/ROADMAP.md). La présence d'un domaine dans cette roadmap ne signifie pas que toutes ses fonctions sont déjà livrées.

## Méthode de développement et qualité

Le dépôt suit une règle importante : **auditer avant de modifier**.

Tout agent ou contributeur doit :

1. lire le README et les documents de référence ;
2. comprendre l'architecture et le code déjà présents ;
3. vérifier l'état réel des fonctionnalités et des tests ;
4. proposer une intervention limitée et justifiée ;
5. préserver les comportements métier existants ;
6. ajouter ou adapter les tests nécessaires ;
7. relire le diff et documenter les changements.

Les fonctionnalités touchant aux paiements, aux billets, aux sièges, aux permissions ou à l'isolation des entreprises exigent une attention particulière. Une modification ne doit pas être déclarée terminée sur la seule base d'une vérification visuelle.

Les décisions structurantes restent soumises à validation humaine. Les directives détaillées figurent dans [AGENTS.md](AGENTS.md) et dans [docs/DIRECTIVES-AGENT-IA.md](docs/DIRECTIVES-AGENT-IA.md).

## État et transparence

TRANSORA est un projet en évolution. Ce README présente son positionnement, les domaines métier, les éléments techniques identifiés dans le dépôt et les orientations de développement.

Il ne constitue pas une certification de disponibilité en production de chaque module. Pour connaître le niveau réel d'une fonctionnalité, il faut consulter son implémentation, ses tests, les migrations applicables et la roadmap.

## Contact et liens

- **Projet :** [transora.refontiq.com](https://transora.refontiq.com/)
- **Code source :** [github.com/refontiq-dotcom/Transora](https://github.com/refontiq-dotcom/Transora)
- **Portfolio :** [portfolio.refontiq.com](https://portfolio.refontiq.com)
