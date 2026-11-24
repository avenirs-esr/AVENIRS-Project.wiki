# AVENIR(s) ESR / CoFolio — Feuille de route du cadrage

**Version :** 0.4 — 25 novembre 2026  
**Statut :** proposition de travail, non validée.

## 1. Objet

Piloter la consolidation, la validation et la mise en œuvre du cadrage projet et technique de CoFolio, actuellement en expérimentation. Ce document suit les actions de cadrage ; il ne remplace ni le calendrier opérationnel ni la trajectoire de maturation technique. Les obligations légales et contractuelles applicables restent indépendantes des horizons de maturation.

## 2. Documents et dépendances

| Document | Version de travail | Fonction et suite |
|---|---|---|
| [01-cadrage-projet](Cadrage-CoFolio-01-cadrage-projet) | 0.3 | Gouvernance, WP, responsabilités et validation ; arbitrer les interfaces |
| [02-cadrage-technique](Cadrage-CoFolio-02-cadrage-technique) | 0.5 | Architecture et exigences ; vérifier les pratiques et interfaces FUN |
| [03-regles-et-controles](Cadrage-CoFolio-03-regles-et-controles) | 0.4 | 62 règles proposées, preuves et contrôles ; valider les exigences |
| [04-trajectoire-maturation-technique](Cadrage-CoFolio-04-trajectoire-maturation-technique) | 0.3 | Horizons E/C/I/G et décisions d'ouverture ; vérifier les prérequis |
| [05-feuille-de-route-cadrage-avenirs](Cadrage-CoFolio-05-feuille-de-route-cadrage-avenirs) | 0.4 | Suivi des actions et arbitrages |

Le cadrage projet et le cadrage technique alimentent le catalogue ; celui-ci alimente la trajectoire. La feuille de route suit les décisions et les informations manquantes sans dupliquer les règles. Les chemins sont des noms cibles, non une affirmation de publication.

## 3. Chantiers de consolidation

| Chantier | Acteurs à associer (proposition) | Résultat attendu | Dépendance |
|---|---|---|---|
| C1 — Gouvernance et validation | Direction ESR, WP1/2/3/10 | Circuit de décision, dérogations, responsabilités | Cadrage projet |
| C2 — Architecture et exploitation | WP2, WP3/FUN | DAT, flux, responsabilités BUILD/RUN/MCO/MCS, reprise | Cadrage technique |
| C3 — Contrôles et qualité | WP2, WP1 selon besoin | Inventaire CI, DoR/DoD, preuves, seuils arbitrés | Catalogue |
| C4 — Sécurité et conformité | Acteurs sécurité, DPO, WP concernés | Risques, audits, RGPD, accessibilité, écoconception | C2, C3 selon sujet |
| C5 — Ouvertures expérimentales | WP1/2/3/5/9/10 selon compétence | Critères d'ouverture, support, capacité, retours et décision tracée | C1–C4 selon risque |
| C6 — Pérennisation | Direction ESR, partenaires | Gouvernance future, maintenance, modèle économique | Arbitrages institutionnels |

La trajectoire technique V0.3 porte les horizons E/C/I/G. Ne pas créer une seconde planification de versions ici ; référencer le calendrier opérationnel validé. Les actions C1–C5 peuvent avancer en parallèle ; les obligations applicables ne peuvent être différées par ce séquencement.

Le chantier C4 inclut la qualification des exigences nationales pertinentes (sécurité, interopérabilité, RGAA, RGESN), leur rattachement aux règles existantes et la planification des écarts. Les référentiels nationaux nourrissent les exigences du projet selon leur pertinence pour l’ESR. Les prescriptions propres aux ENT et à l’enseignement scolaire ne sont pas transposées. L’opposabilité de chaque exigence est à qualifier ; les obligations déjà applicables ne sont pas différées par l’expérimentation. Aucun niveau de conformité n’est présumé.

## 4. Arbitrages et informations manquantes

| Sujet | Décision ou preuve attendue |
|---|---|
| Gouvernance | Autorité d'approbation, circuit de dérogation et escalade |
| FUN | Responsabilités effectives, DAT, objectifs de service et preuves d'exploitation |
| Qualité | Contrôles automatisés, DoR/DoD, seuils retenus |
| Sécurité et IA | Stratégie d'audit, usages IA autorisés par les instances compétentes, protection des secrets et données |
| RGPD | Responsabilités, registre, AIPD si requise, conservation |
| Accessibilité et écoconception | Périmètre, audits, critères et mesures de référence |
| Expérimentations | Critères Go/No Go, capacité, support et retours terrain |
| Pérennisation | Gouvernance, maintenance et modèle économique |

## 5. Suivi et validation

Pour chaque chantier : identifier un pilote, les contributeurs, les livrables attendus, les dépendances, l'état et la décision attendue. Les pilotes et échéances restent à arbitrer ; aucune action n'est déclarée achevée sans preuve.

- Relecture technique et métier, avis sécurité, RGPD et exploitation selon compétence.
- Arbitrage par les instances du projet et traçabilité des décisions.
- Mise à jour des documents sources et du backlog ; conserver une source unique par règle.
- Revue lors des jalons de planification et d'ouverture, selon la cadence à confirmer.

## 6. Historique et limites

V0.3 : recentrage exclusif sur AVENIR(s) ESR / CoFolio. Aucun audit ni validation institutionnelle n'est déduit de ce document.


**Révision V0.4 :** intégration des cadres nationaux pertinents, harmonisation des références et préparation de la publication Wiki. Aucun changement des niveaux ou horizons des règles.
