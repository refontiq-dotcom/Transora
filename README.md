# TRANSORA

<p align="center">
  <strong>La plateforme de gestion opérationnelle des entreprises de transport interurbain.</strong><br />
  Entreprises · Réseau de gares · Voyages · Réservations · Billetterie · Guichet · Embarquement · Courrier
</p>

<p align="center">
  <a href="https://transora.refontiq.com/">Site du projet</a> ·
  <a href="https://github.com/refontiq-dotcom/Transora">Dépôt GitHub</a> ·
  <a href="https://portfolio.refontiq.com">Portfolio Refontiq</a>
</p>

<p align="center">
  <a href="https://github.com/refontiq-dotcom/Transora/actions/workflows/ci.yml"><img src="https://github.com/refontiq-dotcom/Transora/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <img src="https://img.shields.io/badge/Node.js-20-339933?logo=nodedotjs&logoColor=white" alt="Node.js 20" />
  <img src="https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white" alt="Express 4" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" alt="TypeScript 5" />
  <img src="https://img.shields.io/badge/PostgreSQL-15-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL 15" />
</p>

---

## Présentation

**TRANSORA est une plateforme SaaS conçue pour organiser et centraliser les opérations des entreprises de transport interurbain et de leurs gares.**

Le projet rassemble dans un même système les données des entreprises, le réseau de transport, les départs, les réservations, les sièges, la billetterie, les ventes au guichet, les opérations de caisse, l'embarquement, la flotte, le personnel, les incidents, les finances et le transport de colis.

TRANSORA ne se limite donc pas à un formulaire de réservation. Son objectif technique est de fournir un socle opérationnel commun aux différents métiers d'une compagnie, avec des règles cohérentes et des accès adaptés aux responsabilités de chacun.

> **En une phrase :** TRANSORA relie la planification des voyages, la vente des billets et l'exploitation quotidienne d'une entreprise de transport.

## Le problème auquel TRANSORA répond

Une entreprise de transport doit coordonner plusieurs équipes et maintenir des informations cohérentes entre ses gares, ses véhicules et ses canaux de vente.

Lorsque les opérations sont dispersées entre des cahiers, des fichiers ou des applications indépendantes, plusieurs difficultés apparaissent :

- les disponibilités des sièges peuvent diverger entre les ventes en ligne et les ventes au guichet ;
- les équipes manquent d'une vue commune sur les départs, les véhicules et les affectations ;
- la vérification des billets et le suivi de l'embarquement deviennent difficiles à tracer ;
- les encaissements, les clôtures de caisse et les remboursements sont plus complexes à contrôler ;
- les informations relatives aux incidents, au personnel et aux colis sont dispersées ;
- la direction dispose de données fragmentées pour suivre l'activité.

TRANSORA vise à réunir ces opérations autour d'une même source de données et de règles métier partagées.

## À qui s'adresse la plateforme ?

Le système distingue plusieurs profils opérationnels. Les droits sont attribués selon les responsabilités et contrôlés côté serveur.

| Profil métier | Responsabilités principales |
|---|---|
| Administrateur de compagnie | Paramétrer l'entreprise, les utilisateurs et les opérations autorisées |
| Responsable d'exploitation | Organiser le réseau, les départs et les affectations |
| Responsable de gare | Coordonner les opérations de sa gare |
| Agent de guichet | Enregistrer les ventes et émettre les billets |
| Caissier | Gérer les sessions de caisse et les encaissements |
| Responsable financier | Consulter et suivre les opérations financières |
| Contrôleur / agent d'embarquement | Vérifier les billets et enregistrer l'embarquement |
| Chauffeur | Accéder aux informations des voyages et colis affectés |
| Responsable courrier / agent courrier | Enregistrer, affecter et suivre les colis |
| Personnel d'exploitation | Consulter et traiter les opérations autorisées par son rôle |

Les profils et autorisations exacts dépendent des règles définies dans les modules. La présence d'un profil dans la conception ne signifie pas que chaque écran ou parcours associé est déjà disponible.

## Fonctionnalités et domaines métier

Les fonctionnalités ci-dessous sont décrites à partir des modules raccordés à l'application Express et de leurs routes. Les capacités encore simulées ou non intégrées sont identifiées séparément dans la section [État réel du projet](#état-réel-du-projet).

### 1. Gestion multi-entreprises et des accès

TRANSORA est conçu pour accueillir plusieurs entreprises de transport dans une même plateforme.

Le socle comprend notamment :

- la gestion de l'espace entreprise (tenant) ;
- l'inscription et la connexion des utilisateurs ;
- l'authentification par jetons JWT ;
- la gestion des rôles et des autorisations ;
- la gestion des sessions utilisateur ;
- le renouvellement et la révocation des sessions ;
- la déconnexion d'une session ou de toutes les sessions ;
- la séparation des opérations selon l'entreprise authentifiée.

L'isolation des entreprises est un principe transversal : les opérations métier utilisent le contexte du tenant authentifié plutôt que de faire confiance à une entreprise librement déclarée par le client.

### 2. Réseau de transport : villes, gares et lignes

Le module Réseau structure les éléments géographiques et opérationnels nécessaires à la planification des voyages.

Il permet notamment de gérer :

- les villes desservies par une entreprise ;
- les gares rattachées à ces villes ;
- les lignes de transport ;
- les arrêts associés aux lignes ;
- l'ordre des arrêts sur un itinéraire ;
- la consultation des lignes et de leurs détails.

Cette structure permet de représenter un voyage composé de plusieurs arrêts successifs, plutôt qu'un simple couple origine-destination.

### 3. Voyages et départs

Le module Voyages gère les départs et les informations opérationnelles qui leur sont associées.

Le code prévoit des opérations de création, de consultation et de modification autour des départs, de leurs horaires, de leurs lignes et des informations nécessaires aux réservations et à l'exploitation.

Les informations de voyage servent de référence commune aux parcours de réservation, de vente au guichet et d'embarquement.

### 4. Réservation et occupation des sièges par segment

La gestion des sièges par segment est l'un des choix métier importants de TRANSORA.

Sur une ligne telle que **Abidjan → Bouaké → Katiola → Korhogo**, un siège peut être utilisé par des voyageurs différents sur des portions distinctes du parcours, à condition que leurs segments ne se chevauchent pas.

Cette approche permet de mieux exploiter la capacité d'un véhicule sur l'ensemble de son itinéraire.

Le socle de réservation comprend :

- la consultation de la disponibilité des sièges ;
- l'attribution d'un siège ;
- la sélection des arrêts de départ et d'arrivée ;
- la résolution du segment correspondant à la réservation ;
- la vérification de la cohérence entre les arrêts sélectionnés et la ligne ;
- la prévention des conflits de réservation ;
- un mécanisme de réservation temporaire dans le parcours concerné.

La logique de résolution des segments est centralisée dans le code métier et s'appuie sur les données de la ligne et de ses arrêts.

### 5. Réservation publique et billetterie

Une partie du parcours de réservation est accessible sans authentification du personnel, à travers les routes publiques dédiées.

Les routes publiques présentes permettent notamment :

- de consulter les départs publiés par une entreprise à l'aide de son code public ;
- de consulter les places disponibles pour un départ ;
- de soumettre une réservation ;
- de consulter un billet à partir de son jeton d'accès.

Le projet utilise des bibliothèques dédiées à la génération de QR codes et de codes-barres. Les informations du billet peuvent ainsi être exploitées dans le parcours de contrôle.

Les réservations publiques sont soumises à une limitation de débit distincte des routes internes.

### 6. Vente au guichet et sessions de caisse

TRANSORA prend en compte les ventes physiques réalisées dans les gares.

Le module Guichet comprend des opérations pour :

- ouvrir une session de caisse avec un montant initial ;
- consulter la session en cours ;
- consulter une session donnée ;
- enregistrer une vente de billet ;
- clôturer une session de caisse.

Cette séparation entre la vente et la session de caisse permet de rattacher les opérations à une période de responsabilité et de faciliter leur suivi.

### 7. Paiements et paramètres de paiement

Le module Paiements centralise les opérations de consultation et d'enregistrement des paiements liés aux activités de l'entreprise.

Le dépôt contient également un module de configuration des paramètres de paiement et des types de prestataires envisagés, ainsi qu'une machine à états qui encadre les transitions possibles d'une tentative de paiement.

**Limite actuelle :** la présence de types et d'interfaces d'adaptation pour Orange Money, MTN MoMo, Moov Money, Wave, carte ou virement ne signifie pas que les connexions marchandes correspondantes sont opérationnelles. Aucun adaptateur fournisseur réel n'est livré dans le périmètre actuellement vérifié. Il ne faut donc pas présenter le paiement Mobile Money automatisé comme une intégration terminée.

### 8. Remboursements

Le module Remboursements organise le traitement des demandes selon des rôles autorisés.

Les routes présentes couvrent :

- la consultation des demandes ;
- la création d'une demande de remboursement ;
- le rejet d'une demande avec une note ;
- l'approbation d'une demande par un responsable habilité.

Les opérations de remboursement doivent rester traçables et respecter les règles métier et les statuts associés. L'approbation d'une demande ne doit pas être confondue avec l'exécution automatique d'un remboursement par un prestataire de paiement externe.

### 9. Embarquement et contrôle des billets

Le domaine Embarquement sépare la recherche d'un billet de l'enregistrement effectif de la présence du voyageur.

Les routes raccordées couvrent notamment :

- la recherche d'un billet à contrôler ;
- la validation de l'embarquement ;
- la consultation de statistiques de contrôle ;
- des opérations liées aux arrêts et aux voyageurs qui descendent ;
- des politiques d'embarquement.

Les actions sont protégées par des rôles dédiés. Cette séparation est importante : retrouver un billet ne doit pas, à lui seul, modifier son état opérationnel.

### 10. Gestion de la flotte

Le module Flotte permet de gérer les informations des véhicules utilisées par l'entreprise.

Les opérations exposées comprennent la création, la consultation, la modification et la suppression de données de flotte, ainsi que des consultations associées aux besoins opérationnels.

### 11. Gestion du personnel

Le module Personnel centralise les informations des membres du personnel et les opérations de gestion associées.

Le code expose notamment des opérations de création, de consultation, de modification, d'affectation ou de gestion de comptes et de rôles selon les parcours concernés.

Les droits restent différenciés : les responsabilités d'un chauffeur, d'un agent de guichet et d'un responsable financier ne sont pas interchangeables.

### 12. Incidents

Le module Incidents permet d'enregistrer et de consulter les signalements opérationnels, puis de mettre à jour leur suivi.

Il constitue un point de centralisation pour les événements qui peuvent affecter l'exploitation, les véhicules ou les opérations de transport.

### 13. Courrier et transport de colis

TRANSORA comprend un domaine métier consacré à l'enregistrement et au suivi des colis transportés par les entreprises.

Le module raccordé couvre notamment :

- la configuration des tarifs de courrier ;
- l'enregistrement des colis ;
- la génération d'un code de suivi ;
- la consultation des colis ;
- l'affectation à un départ et à un chauffeur ;
- l'enregistrement du paiement ;
- la prise en charge par le chauffeur ;
- le passage en transit ;
- la confirmation de l'arrivée ;
- l'enregistrement de la remise au destinataire ;
- la consultation d'un reçu selon les autorisations.

Un parcours public séparé permet de consulter l'état d'un colis à partir de son code de suivi. La réponse publique est limitée aux informations de suivi nécessaires et n'expose pas les coordonnées personnelles des personnes concernées.

### 14. Finance et recherche globale

Le module Finance expose des opérations d'enregistrement et de consultation de données financières, ainsi que des vues de synthèse disponibles dans le code.

La Recherche globale permet à un utilisateur authentifié de retrouver plusieurs catégories d'informations métier, notamment les passagers et réservations, les paiements, les départs, les véhicules et les opérations financières, dans le périmètre autorisé.

### 15. Tableau de bord et notifications

Le module Dashboard fournit une route de consultation des données nécessaires au tableau de bord de l'entreprise.

Le module Notifications comprend des opérations de création, de consultation et de mise à jour des notifications.

Le contenu et le niveau de détail des indicateurs dépendent des données et des agrégations effectivement disponibles dans les modules raccordés.

### 16. Audit et traçabilité

Le module Audit expose des opérations d'enregistrement et de consultation d'événements.

Il contribue à conserver une trace des opérations importantes et à faciliter l'analyse des actions réalisées dans le système.

## Parcours opérationnels couverts

Les domaines métier s'articulent autour de plusieurs parcours.

### Préparer l'exploitation

1. Configurer l'entreprise et ses accès.
2. Définir les villes, les gares et les lignes.
3. Organiser les arrêts d'une ligne.
4. Gérer les véhicules et les membres du personnel.
5. Créer et organiser les départs.

### Vendre un billet

1. Consulter les départs disponibles.
2. Vérifier les places et les segments demandés.
3. Sélectionner le voyageur et le siège.
4. Enregistrer la réservation ou la vente au guichet.
5. Enregistrer les informations de paiement prévues par le parcours.
6. Accéder aux informations du billet et à ses éléments de contrôle.

### Contrôler l'embarquement

1. Rechercher le billet.
2. Vérifier les informations et les règles applicables.
3. Enregistrer la validation de l'embarquement.
4. Consulter les informations de suivi et les statistiques disponibles.

### Transporter un colis

1. Enregistrer le colis et ses informations de destination.
2. Déterminer le tarif applicable.
3. Enregistrer le paiement.
4. Affecter le colis à un départ et à un chauffeur.
5. Suivre sa prise en charge et son transit.
6. Confirmer son arrivée et sa remise.

## Architecture technique

TRANSORA est construit autour d'une API REST modulaire en TypeScript. L'application Express monte explicitement les routes métier et applique des traitements transversaux d'authentification, de sécurité, de journalisation et de limitation de débit.

| Couche | Technologies et responsabilités |
|---|---|
| Langage | TypeScript |
| Environnement | Node.js 20 ou supérieur |
| Serveur HTTP / API | Express 4 |
| Base de données | PostgreSQL |
| Connexion et migrations | pg, scripts SQL versionnés, configuration compatible Supabase |
| Authentification | JWT, jsonwebtoken, bcryptjs et gestion des sessions |
| Validation | express-validator |
| Sécurité HTTP | Helmet et CORS configuré |
| Limitation de débit | Stockage mémoire local ou Redis REST partagé |
| Journalisation | Pino et Pino HTTP |
| Billetterie | qrcode et bwip-js |
| Tests | Vitest |
| Qualité du code | TypeScript et ESLint |
| Déploiement | Configuration Vercel présente dans le dépôt |

### Principes d'architecture

- **Multi-tenant :** les opérations sont rattachées au contexte de l'entreprise authentifiée.
- **API-first :** les routes métier constituent le point d'accès des différents parcours.
- **Règles métier partagées :** les réservations, les sièges et les opérations de vente doivent préserver une source de vérité commune.
- **Contrôle côté serveur :** les autorisations ne reposent pas uniquement sur l'interface.
- **Transactions :** les opérations qui modifient plusieurs éléments liés doivent préserver la cohérence des données.
- **Traçabilité :** les événements importants peuvent être consignés dans le module d'audit.
- **Validation des entrées :** les routes utilisent des contrôles de format et de cohérence.

### Organisation du code

~~~text
.
├── api/                    # Points d'entrée destinés au déploiement serverless
├── public/                 # Ressources statiques servies par Express
├── src/
│   ├── app.ts              # Configuration Express et montage des routes
│   ├── index.ts            # Démarrage du serveur
│   ├── db/                 # Connexion PostgreSQL et exécution des migrations
│   ├── lib/                # Fonctions et règles métier partagées
│   ├── middleware/         # Authentification, sécurité, erreurs et rate limiting
│   └── modules/            # Domaines métier de l'application
├── migrations/             # Migrations SQL versionnées
├── test/                   # Tests automatisés
├── docs/                   # Documentation produit, architecture et exploitation
├── openapi.yaml            # Description OpenAPI partielle
├── package.json            # Dépendances et scripts
├── tsconfig.json           # Configuration TypeScript
└── vercel.json             # Configuration de déploiement
~~~

Les modules métier sont organisés par domaine : authentification, tenant, réseau, voyages, tarification, sièges, paiements, tableau de bord, flotte, personnel, incidents, notifications, finance, remboursements, audit, recherche, guichet, embarquement et courrier.

## Sécurité et protection des données

La sécurité est intégrée aux différentes couches de l'application.

Les mécanismes présents dans le dépôt comprennent notamment :

- authentification JWT avec vérification de l'émetteur, de l'audience et de la durée de validité ;
- sessions utilisateur et révocation ;
- mots de passe traités avec bcrypt ;
- contrôle des rôles sur les routes sensibles ;
- contexte tenant utilisé dans les opérations métier ;
- validation des paramètres et des données reçues ;
- en-têtes de sécurité configurés avec Helmet ;
- CORS limité aux origines autorisées configurées ;
- limitation de débit sur l'authentification et les routes publiques ;
- journalisation HTTP avec Pino ;
- migrations SQL et contraintes de base de données.

### Limitation de débit et environnement multi-instance

Le projet accepte un stockage Redis REST partagé pour synchroniser les compteurs de limitation entre plusieurs instances. Si Redis n'est pas configuré, le stockage mémoire local est utilisé. Pour un déploiement multi-instance, le stockage partagé doit être configuré afin d'éviter des compteurs indépendants par instance.

Les secrets, mots de passe, certificats et jetons doivent rester dans les variables d'environnement et ne doivent jamais être ajoutés au dépôt.

## API et documentation

L'API est versionnée sous le préfixe /api/v1 pour les opérations authentifiées. Les parcours publics utilisent le préfixe /api/public.

Quelques groupes de routes principaux :

| Préfixe | Domaine |
|---|---|
| /api/v1/auth | Inscription, connexion et sessions |
| /api/v1/tenant | Espace entreprise |
| /api/v1/reseau | Villes, gares et lignes |
| /api/v1/voyages | Départs et voyages |
| /api/v1/tarifs | Tarification |
| /api/v1/sièges | Disponibilité et attribution des sièges |
| /api/v1/paiements | Paiements et paramètres |
| /api/v1/guichet | Sessions de caisse et ventes |
| /api/v1/embarquement | Contrôle et opérations d'embarquement |
| /api/v1/courrier | Gestion des colis |
| /api/v1/finance | Opérations financières |
| /api/v1/remboursements | Demandes et décisions de remboursement |
| /api/public | Réservation et consultation publique des billets |
| /api/public/courrier | Suivi public des colis |

Le fichier [openapi.yaml](openapi.yaml) fournit une première description de l'API, mais **il n'est pas encore exhaustif** et ne documente pas toutes les routes réellement montées par l'application.

Le contrôle de santé est exposé sur /health. La route /metrics est protégée par un jeton dédié et n'est exposée que si une configuration valide est fournie.

## Base de données et migrations

Le projet utilise PostgreSQL et conserve les évolutions du schéma dans le dossier migrations/.

Le mécanisme de migration :

- identifie les fichiers SQL versionnés ;
- conserve les versions déjà appliquées dans schema_migrations ;
- utilise une transaction pour appliquer chaque migration ;
- utilise un verrou consultatif PostgreSQL pour éviter des exécutions concurrentes du processus de migration.

La présence d'un fichier de migration dans le dépôt indique qu'il fait partie de l'historique du schéma du projet. Elle ne prouve pas, à elle seule, que cette migration a été appliquée sur un environnement distant ou en production.

## Démarrer le projet en local

### Prérequis

- Node.js 20 ou supérieur ;
- npm ;
- une base PostgreSQL accessible ;
- les paramètres de connexion à la base ;
- un secret JWT d'au moins 32 caractères.

### Installation

~~~bash
git clone https://github.com/refontiq-dotcom/Transora.git
cd Transora
npm ci
~~~

Créer un fichier local à partir du modèle d'environnement :

~~~bash
cp .env.example .env
~~~

Renseigner les paramètres nécessaires dans .env. Ne jamais publier ce fichier ni y placer des secrets dans un commit.

### Variables d'environnement principales

| Variable | Utilité |
|---|---|
| PORT | Port HTTP du serveur (3000 par défaut) |
| NODE_ENV | Environnement d'exécution |
| SUPABASE_DB_HOST | Hôte PostgreSQL Supabase |
| SUPABASE_DB_USER | Utilisateur PostgreSQL |
| SUPABASE_DB_NAME | Nom de la base |
| SUPABASE_DB_PASSWORD | Mot de passe PostgreSQL |
| SUPABASE_DB_CA_CERT_PATH | Chemin du certificat CA si requis |
| DATABASE_URL | Alternative de connexion PostgreSQL |
| JWT_SECRET | Secret de signature JWT (32 caractères minimum) |
| JWT_ISSUER | Émetteur des jetons |
| JWT_AUDIENCE | Audience des jetons |
| CORS_ORIGINS | Liste des origines autorisées, séparées par des virgules |
| REDIS_REST_URL | URL Redis REST partagé, facultative |
| REDIS_REST_TOKEN | Jeton Redis REST, facultatif |
| METRICS_TOKEN | Jeton optionnel de protection de la route de métriques |

Le fichier [.env.example](.env.example) contient le modèle de configuration et les commentaires associés. Les paramètres de connexion doivent être adaptés à l'environnement utilisé.

### Commandes disponibles

| Commande | Description |
|---|---|
| npm run dev | Démarrer l'application en développement |
| npm run build | Compiler le projet TypeScript |
| npm start | Démarrer l'application compilée |
| npm test | Exécuter les tests Vitest |
| npm run test:watch | Exécuter les tests en mode surveillance |
| npm run lint | Exécuter ESLint |
| npm run db:migrate | Compiler puis appliquer les migrations SQL |

Après démarrage, le serveur écoute sur le port configuré (3000 par défaut). Le point de contrôle de santé est disponible sur :

http://localhost:3000/health

## Tests et qualité

Le dépôt utilise Vitest pour les tests automatisés, TypeScript pour la vérification des types et ESLint pour les règles de qualité du code.

Les tests présents couvrent plusieurs fondations techniques et domaines métier, notamment :

- authentification et sessions ;
- JWT ;
- connexion et configuration de base de données ;
- réservation par segment ;
- statuts et transitions de paiement ;
- politiques d'embarquement ;
- remboursements ;
- limitation de débit ;
- sécurité et stockage de secrets ;
- intégration et comportement de l'application.

Les commandes de vérification sont :

~~~bash
npm run build
npm test
npm run lint
~~~

La réussite d'une compilation ne remplace pas les tests métier, et la présence d'un test ne garantit pas à elle seule que tous les scénarios de production sont couverts.

## Documentation du projet

Les documents complémentaires disponibles dans le dépôt expliquent les exigences, l'architecture et les règles de développement.

- [Cahier des charges](docs/CAHIER-DES-CHARGES.md)
- [Référence produit](docs/PRODUCT.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Roadmap](docs/ROADMAP.md)
- [Rôles métier et service courrier](docs/roles-and-courier.md)
- [Réservation par segment](docs/RESERVATION-PAR-SEGMENT.md)
- [Sécurité JWT](docs/JWT-SECURITY.md)
- [Limitation de débit](docs/RATE-LIMITING.md)
- [Instructions destinées aux agents](AGENTS.md)

## État réel du projet

Cette section distingue les fonctionnalités raccordées à l'application des domaines dont le code reste une base de démonstration ou un travail préparatoire.

### Modules raccordés à l'application

Les domaines suivants sont importés et montés dans src/app.ts :

- authentification et gestion du tenant ;
- réseau, voyages, tarification et sièges ;
- paiements et paramètres de paiement ;
- tableau de bord, flotte, personnel et incidents ;
- notifications, finance, remboursements, audit et recherche ;
- guichet, embarquement et courrier ;
- réservation publique et suivi public des colis.

Leur présence dans l'application ne signifie pas que chaque cas métier possible est achevé. Le niveau de couverture doit être évalué module par module à partir des routes, services, migrations et tests.

### Modules non raccordés ou encore simulés

Plusieurs répertoires contiennent des éléments de travail qui ne sont pas montés dans src/app.ts et ne doivent pas être présentés comme des fonctionnalités opérationnelles :

| Domaine | État constaté dans le code vérifié |
|---|---|
| Intégration Trouvetou | Squelette avec TODO et réponses de démonstration |
| Intelligence artificielle | Génération d'alertes de démonstration, sans moteur IA connecté |
| Recherche d'itinéraires et correspondances | Réponse statique de démonstration, sans moteur réel de calcul |
| Mode hors ligne | Structure de cache simulée, sans synchronisation complète |
| Portail entreprise | Réponses de démonstration, sans parcours métier persistant complet |

### Évolutions à distinguer des fonctions livrées

Les correspondances multi-opérateurs, la synchronisation complète avec Trouvetou, les intégrations de paiement réelles, le mode hors ligne synchronisé et les fonctions d'assistance par IA constituent des évolutions à construire ou à finaliser. Elles ne doivent pas être confondues avec les routes et modules déjà raccordés.

## Principes de développement

Le projet suit des principes destinés à préserver la cohérence du système :

1. Auditer le code existant avant toute modification.
2. Préserver les fonctionnalités métier déjà présentes.
3. Ne pas reconstruire un module sans nécessité démontrée.
4. Procéder par changements limités et vérifiables.
5. Distinguer les données réelles, les estimations, les déclarations et les données indisponibles.
6. Ne pas présenter une maquette ou une réponse statique comme une intégration réelle.
7. Ajouter ou adapter les tests pour les règles métier modifiées.
8. Vérifier les migrations et les conséquences sur les données.
9. Protéger particulièrement les sièges, les billets, les paiements, les remboursements et l'isolation des entreprises.
10. Faire relire le diff avant toute fusion.

Les décisions structurantes et les modifications touchant aux données ou aux opérations sensibles doivent être examinées avec attention.

## Contact et liens

- **Projet :** [transora.refontiq.com](https://transora.refontiq.com/)
- **Dépôt GitHub :** [refontiq-dotcom/Transora](https://github.com/refontiq-dotcom/Transora)
- **Portfolio :** [portfolio.refontiq.com](https://portfolio.refontiq.com)

---

## Licence

TRANSORA est un logiciel propriétaire. Le code source est publié sur GitHub à des fins de présentation, de consultation et d’évaluation du projet. Cette visibilité ne constitue pas une autorisation de réutiliser le logiciel.

Sauf autorisation écrite préalable du titulaire des droits, toute copie, reproduction, modification, redistribution, publication, mise à disposition ou exploitation commerciale de tout ou partie du code de TRANSORA est interdite.

Le projet est distribué **sans licence open source**. Les composants, bibliothèques et ressources de tiers restent soumis à leurs propres licences et conditions. Les marques, logos, noms commerciaux et éléments graphiques ne sont pas concédés par le présent dépôt.

Consultez le fichier [LICENSE](LICENSE) à la racine du dépôt pour connaître les conditions applicables.
