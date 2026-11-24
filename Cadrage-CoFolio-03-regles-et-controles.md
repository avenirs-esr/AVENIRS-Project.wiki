# CoFolio — Catalogue des règles et contrôles

**Programme :** AVENIR(s) — ESR  
**Version :** 0.4 — 25 novembre 2026  
**Statut :** proposition à arbitrer  
**Maturité du service :** expérimentation

## 1. Objet et portée

Décliner les cadrages projet V0.3 et technique V0.5 en exigences vérifiables. Le catalogue accompagne la maturation de CoFolio ; il ne constitue ni un audit ni une attestation de conformité. Il complète dev-doc, les DoR/DoD et le suivi GitHub sans dupliquer leurs procédures.

Les dix familles techniques de la V0.1 sont conservées ; deux familles complémentaires couvrent la conduite du projet (PROJ) et les expérimentations (EXP). Les identifiants existants sont maintenus.

## 2. Lecture et application

- Niveau proposé : O = obligatoire après validation et à l'horizon retenu ; R = recommandé ; F = facultatif.
- Horizon proposé : E = expérimentation actuelle ; C = consolidation ; I = industrialisation ; G = généralisation. Ces horizons se chevauchent et ne constituent pas des dates contractuelles. Une règle E s'applique au périmètre concerné dès validation ; les obligations légales et mesures de sécurité nécessaires s'appliquent indépendamment de cette validation.
- Statut de validation : toutes les règles ci-dessous sont proposées. État de mise en œuvre : non évalué pour toutes, faute de vérification des preuves. Une pratique documentée ne prouve pas son application effective.
- Pilote pressenti : WP ou interface de WP à consulter, non attribution formelle de responsabilité. L'autorité de validation et le responsable effectif restent à confirmer.
- Preuve : élément attendu pour vérifier la règle ; aucun contrôle automatisé n'est présumé actif.

Les règles futures orientent la conception dès maintenant. Les risques constatés peuvent justifier d'avancer leur horizon. Les règles conditionnelles s'appliquent lorsque le composant, flux ou usage concerné existe.

### Références par famille

Les référentiels nationaux nourrissent les exigences du projet selon leur pertinence pour l’ESR. Les prescriptions propres aux ENT et à l’enseignement scolaire ne sont pas transposées. L’opposabilité de chaque exigence est à qualifier ; les obligations déjà applicables ne sont pas différées par l’expérimentation. Aucun niveau de conformité n’est présumé.

| Famille | Base de travail |
|---|---|
| SEC, OPS | Cadre général de sécurité, ANSSI |
| INT, ARCH | Référentiel d’interopérabilité |
| A11Y | RGAA, numérique responsable |
| ECO | RGESN, numérique responsable |
| RGPD | RGPD, CNIL |

- [Doctrine technique du numérique pour l’éducation et référentiels associés](https://doctrine-technique-numerique.forge.apps.education.fr/) : cadre général de sécurité, interopérabilité et numérique responsable, comme bases de travail adaptées à l’ESR.
- [RGAA](https://accessibilite.numerique.gouv.fr/) : accessibilité numérique.
- [RGESN](https://ecoresponsable.numerique.gouv.fr/) : écoconception.
- [ANSSI](https://cyber.gouv.fr/) et [CNIL](https://www.cnil.fr/) : recommandations de sécurité et de protection des données.

## 3. Règles d'organisation et de conduite du projet

| ID | Exigence proposée | Niveau | Horizon | Pilote pressenti | Preuve / contrôle |
|---|---|---|---|---|---|
| PROJ-001 | Rattacher les travaux aux objectifs et issues du backlog (Epic, US, Bug, dette technique). | O | E | WP1/WP2 | Liens GitHub et milestones |
| PROJ-002 | Définir les critères d'acceptation et vérifier la préparation des travaux selon la DoR applicable. | O | E | WP1/WP2 | Issue et revue de préparation |
| PROJ-003 | Examiner faisabilité, dépendances et capacité avant engagement d'une livraison. | O | E | WP1/WP2/WP3 | Planning et arbitrages tracés |
| PROJ-004 | Distinguer validation fonctionnelle, validation technique et autorisation d'ouverture. | O | E | WP1/WP2/WP3 | Résultats de recette et décision d'ouverture |
| PROJ-005 | Tracer les arbitrages significatifs et leurs impacts sur périmètre, ressources et calendrier. | O | E | WP10 et WP concernés | Registre de décisions |
| PROJ-006 | Identifier un responsable et un traitement pour chaque risque significatif. | O | E | WP10 et WP concernés | Registre des risques |
| PROJ-007 | Référencer les versions applicables des DoR/DoD et maintenir leur cohérence avec le catalogue. | O | E | WP1/WP2 | Références versionnées |
| PROJ-008 | Préparer les conditions de maintenance, contribution open source et pérennisation. | R | G | WP2/WP10 | Dossier de pérennisation |

## 4. Règles techniques

### 4.1 Architecture logicielle (ARCH)

| ID | Exigence proposée | Niveau | Horizon | Pilote | Preuve / contrôle |
|---|---|---|---|---|---|
| ARCH-001 | Documenter toute décision structurante par ADR ; recourir à une RFC si concertation nécessaire. | O | E | WP2 | ADR relu, RFC liée si pertinente |
| ARCH-002 | Respecter les frontières des domaines et interfaces publiques ; justifier les écarts. | O | E | WP2 | Revue de conception et PR |
| ARCH-003 | Maintenir la cartographie des composants, dépendances et versions effectives. | O | C | WP2 | Diagrammes, manifestes et lockfiles |
| ARCH-004 | Distinguer études, POC, décisions actées et composants déployés. | O | E | WP2 | Documentation qualifiée |

### 4.2 Intégration et interopérabilité (INT)

| ID | Exigence proposée | Niveau | Horizon | Pilote | Preuve / contrôle |
|---|---|---|---|---|---|
| INT-001 | Documenter les contrats des API exposées et leur politique de versionnement. | O | E | WP2 | OpenAPI, revue de compatibilité |
| INT-002 | Identifier sources de référence, formats, habilitations et erreurs des flux. | O | E | WP2 | Matrice de flux et contrats |
| INT-003 | Tester les imports, rapprochements, rejouabilité et isolation entre établissements. | O | E | WP2 | Tests d'intégration et rapports d'import |
| INT-004 | Privilégier les standards ouverts ; examiner le RGI et justifier les écarts. | R | C | WP2 | Revue d'interopérabilité |
| INT-005 | Régénérer les clients générés à partir du contrat plutôt que les modifier manuellement. | O | E | WP2 | Diff de génération et CI |

### 4.3 Architecture distribuée (MS)

| ID | Exigence proposée | Niveau | Horizon | Pilote | Preuve / contrôle |
|---|---|---|---|---|---|
| MS-001 | Justifier la création d'un microservice par son périmètre et ses contraintes. | R | E | WP2 | Revue d'architecture |
| MS-002 | Définir responsabilités, propriété des données et limites transactionnelles des services. | O | E | WP2 | Contrats et cartographie |
| MS-003 | Pour les échanges asynchrones, spécifier idempotence, reprise, erreurs et compatibilité des événements. | O | E | WP2 | Contrats et tests de reprise |
| MS-004 | Vérifier les comportements en cas d'indisponibilité des dépendances. | O | C | WP2/WP3 | Tests de résilience |

### 4.4 Sécurité (SEC)

| ID | Exigence proposée | Niveau | Horizon | Pilote | Preuve / contrôle |
|---|---|---|---|---|---|
| SEC-001 | Examiner les menaces dès la conception et avant ouverture de nouveaux flux sensibles. | O | E | WP2/WP3 | Analyse de menaces et risques |
| SEC-002 | Analyser code et dépendances dans la CI ; définir les seuils bloquants et le traitement des alertes. | O | E | WP2 | Rapports SAST/SCA et configuration CI |
| SEC-003 | Évaluer les pentests assistés par IA uniquement dans un cadre autorisé, isolé, avec données synthétiques. | F | C | WP2/WP3 | Protocole approuvé et rapport si étude engagée |
| SEC-004 | Contrôler les autorisations côté serveur, le moindre privilège et l'isolation entre établissements. | O | E | WP2 | Tests positifs et négatifs d'accès |
| SEC-005 | Protéger les secrets, limiter leurs accès et prévoir leur rotation. | O | E | WP2/WP3 | Revue de configuration expurgée et procédures |
| SEC-006 | Définir et faire valider les usages IA et les flux autorisés par les instances compétentes du projet ; protéger les secrets et données d’usagers conformément aux exigences applicables. | O | E | WP2/WP3 | Revue des usages et flux IA |
| SEC-007 | Qualifier les vulnérabilités et suivre leur remédiation selon le risque. | O | E | WP2/WP3 | Registre des vulnérabilités |
| SEC-008 | Prévoir audits, DAST et pentests conventionnels selon les risques et le périmètre ouvert. | O | E | WP2/WP3 | Plan de vérification et rapports |
| SEC-009 | Produire une nomenclature des composants logiciels (SBOM) pour les artefacts concernés. | R | C | WP2 | SBOM associée à la version |

SEC-003 est une étude facultative ; les restrictions de sécurité qui l'encadrent ne sont pas facultatives. Elle ne remplace pas les audits conventionnels.

### 4.5 Protection des données (RGPD)

| ID | Exigence proposée | Niveau | Horizon | Pilote pressenti | Preuve / contrôle |
|---|---|---|---|---|---|
| RGPD-001 | Définir finalités et durées de conservation par catégorie de données. | O | E | Acteurs conformité/WP1/WP2 | Registre et matrice de conservation |
| RGPD-002 | Identifier bases légales, responsabilités, sous-traitance et nécessité d'une AIPD avec les acteurs compétents. | O | E | Acteurs conformité | Documentation validée |
| RGPD-003 | Minimiser les données et prévoir les mécanismes d'exercice des droits applicables. | O | E | WP1/WP2 et conformité | Recette et documentation des traitements |
| RGPD-004 | Utiliser des données synthétiques par défaut hors production ; encadrer toute exception autorisée. | O | E | WP2/WP3 et conformité | Jeux de données et autorisations |
| RGPD-005 | Vérifier l'effacement et les durées applicables aux journaux et sauvegardes. | O | E | WP2/WP3 et conformité | Tests et procédures de conservation |

### 4.6 Qualité logicielle et tests (QUAL)

| ID | Exigence proposée | Niveau | Horizon | Pilote | Preuve / contrôle |
|---|---|---|---|---|---|
| QUAL-001 | Soumettre toute modification applicative à une PR et une revue. | O | E | WP2 | Historique PR et protections de branches |
| QUAL-002 | Couvrir les nouvelles règles métier par des tests unitaires adaptés. | O | E | WP2 | Rapports de tests |
| QUAL-003 | Couvrir les parcours critiques par des tests E2E ; distinguer simulation et environnement intégré. | O | C | WP2 | Suites E2E et rapports |
| QUAL-004 | Mesurer la couverture de code et arbitrer les objectifs par composant. | R | C | WP2 | Rapports et objectifs validés |
| QUAL-005 | Appliquer conventions de développement, lint, typage et DoD ; ne pas assimiler compilation frontend et contrôle de types. | O | E | WP2 | CI et revue PR |
| QUAL-006 | Identifier et prioriser la dette technique dans le backlog. | O | E | WP2 | Issues de dette et arbitrages |
| QUAL-007 | Tester les interfaces et interactions entre composants concernés par une modification. | O | E | WP2 | Tests d'intégration |

### 4.7 Industrialisation (CICD)

| ID | Exigence proposée | Niveau | Horizon | Pilote | Preuve / contrôle |
|---|---|---|---|---|---|
| CICD-001 | Automatiser et tracer builds et déploiements ; distinguer hors production et production FUN. | O | C | WP2/WP3 | Journaux CI/CD |
| CICD-002 | Identifier les artefacts par version et assurer la reproductibilité des builds. | O | C | WP2 | Artefacts, manifestes et lockfiles |
| CICD-003 | Séparer configurations, droits et secrets par environnement ; sécuriser les runners. | O | E | WP2/WP3 | Revue des droits et configurations |
| CICD-004 | Formaliser promotion, vérification après déploiement et retour arrière ou reprise adaptée. | O | E | WP2/WP3 | Procédure et résultat de vérification |

### 4.8 Exploitabilité et résilience (OPS)

| ID | Exigence proposée | Niveau | Horizon | Pilote | Preuve / contrôle |
|---|---|---|---|---|---|
| OPS-001 | Identifier un responsable et les éléments de supervision de chaque service ouvert. | O | E | WP2/WP3 | Fiche service et supervision |
| OPS-002 | Définir les interfaces BUILD/RUN, alertes et procédures d'incident avec FUN. | O | E | WP2/WP3 | Procédures partagées |
| OPS-003 | Maîtriser la confidentialité des journaux et permettre la corrélation des événements. | O | E | WP2/WP3 | Revue des journaux et scénario de diagnostic |
| OPS-004 | Définir sauvegardes, restauration et objectifs RPO/RTO adaptés au périmètre. | O | E | WP2/WP3 | Procédure et exercice de restauration |
| OPS-005 | Définir les objectifs de service et les indicateurs associés avec FUN. | O | I | WP2/WP3 | SLO et tableaux de bord |
| OPS-006 | Rejouer les scénarios de charge Locust et étendre aux parcours métier sur environnement représentatif. | O | C | WP2/WP3 | Protocole, mesures et limites |
| OPS-007 | Vérifier la capacité et les conditions de reprise avant élargissement significatif. | O | I | WP2/WP3 | Rapport de capacité et décision |

### 4.9 Accessibilité (A11Y)

| ID | Exigence proposée | Niveau | Horizon | Pilote | Preuve / contrôle |
|---|---|---|---|---|---|
| A11Y-001 | Vérifier l'accessibilité des parcours concernés avant validation, au regard des exigences applicables. | O | E | WP1/WP2 | Recette et rapports |
| A11Y-002 | Privilégier DSAV et vérifier les nouveaux composants et parcours. | R | E | WP1/WP2 | Revue UX et PR |
| A11Y-003 | Compléter Playwright/Axe par des contrôles manuels clavier, contrastes et technologies d'assistance. | O | E | WP1/WP2 | Rapports automatiques et manuels |
| A11Y-004 | Formaliser le périmètre d'audit RGAA et suivre les corrections. | O | E | WP1/WP2 | Audit et backlog de remédiation |

### 4.10 Écoconception (ECO)

| ID | Exigence proposée | Niveau | Horizon | Pilote | Preuve / contrôle |
|---|---|---|---|---|---|
| ECO-001 | Limiter traitements, échanges et stockages superflus, notamment par pagination et projections adaptées. | R | E | WP2 | Revue de conception et mesures |
| ECO-002 | Documenter et tester les politiques de purge et de conservation. | O | E | WP2/WP3 | Politique et tests, liés à RGPD-001/005 |
| ECO-003 | Examiner la nécessité des fonctionnalités et la sobriété des ressources frontend. | R | E | WP1/WP2 | Revue produit et technique |
| ECO-004 | Examiner le RGESN et mesurer les parcours représentatifs (transferts, requêtes, CPU, mémoire, stockage). | R | C | WP1/WP2/WP3 | Grille de critères et mesures reproductibles |

Les mesures techniques ne constituent pas directement une mesure d'empreinte environnementale.

## 5. Expérimentations et ouverture du service (EXP)

| ID | Exigence proposée | Niveau | Horizon | Pilote pressenti | Preuve / contrôle |
|---|---|---|---|---|---|
| EXP-001 | Documenter le périmètre, les publics, objectifs et risques de chaque expérimentation. | O | E | WP1/WP5/WP9 | Fiche expérimentation |
| EXP-002 | Qualifier les retours terrain et les rattacher au backlog si une évolution est retenue. | O | E | WP1/WP2/WP5 | Retours et issues |
| EXP-003 | Vérifier les prérequis métier, techniques, réglementaires et d'accompagnement avant ouverture ou élargissement. | O | E | WP1/WP2/WP3/WP5/WP9 | Dossier Go/No Go et risques résiduels |
| EXP-004 | Distinguer indicateurs de développement, d'usage et d'évaluation pédagogique. | O | E | WP5/WP10 et WP concernés | Reporting et protocole d'évaluation |
| EXP-005 | Préparer les modalités de support, formation et exploitation pour la généralisation. | O | G | WP3/WP9 et WP concernés | Dossier de préparation |

## 6. Mise en œuvre et contrôles

Intégrer les contrôles au processus existant plutôt que créer une recette documentaire parallèle : préparation des issues (DoR), revue de conception/ADR, PR et CI, DoD, recette fonctionnelle, préparation de l'ouverture et suivi des expérimentations. Réutiliser une même preuve pour plusieurs règles lorsqu'elle couvre effectivement leurs exigences.

Une règle validée et applicable peut être vérifiée manuellement ou automatiquement. Le caractère bloquant du contrôle doit être décidé explicitement selon le risque ; il ne découle pas automatiquement de la présence d'un outil CI. Pour une règle non satisfaite, qualifier le risque, la mesure compensatoire éventuelle, le responsable et l'échéance. Ne pas autoriser une ouverture en méconnaissance des obligations légales ou des mesures de sécurité indispensables.

### Fiche de suivi individuelle (modèle)

- Identifiant et intitulé ; justification ; périmètre et référence au cadrage.
- Niveau et statut de validation ; date et autorité de validation.
- Horizon et échéance effective ; responsable d'application.
- État de mise en œuvre : non évalué / non engagé / partiel / opérationnel ; non applicable si justification validée.
- Preuve attendue et lien vers la preuve constatée ; date, périmètre et résultat de vérification.
- Modalité de contrôle : manuel / automatisé / mixte ; fréquence ou événement déclencheur ; caractère bloquant validé.
- Écart, risque, action de traitement et issue associée.
- Dérogation éventuelle : motif, périmètre, durée, mesures compensatoires, autorité et réexamen.

### Gouvernance proposée

Les WP concernés instruisent les règles et leurs impacts ; l'autorité compétente les valide (à identifier). Réexaminer le catalogue lors des changements structurants et des jalons de planification ou d'ouverture. Toute modification de niveau ou d'horizon est tracée. Aucune dérogation interne ne dispense d'une obligation légale.

## 7. Points à arbitrer en priorité

| Sujet | Décision ou preuve attendue |
|---|---|
| Gouvernance | Autorité d'approbation, responsables effectifs et dérogations |
| Qualité | DoR/DoD en vigueur, seuils de couverture, contrôles bloquants et protections de branches |
| Sécurité | Inventaire des contrôles actifs, stratégie d'audit, critères de remédiation |
| RGPD | Responsabilités, registre, AIPD si requise, durées et modalités des droits |
| Exploitation | Engagements FUN, frontières BUILD/RUN, RPO/RTO, SLO et capacité |
| Accessibilité | Périmètre des audits, rapports et plan de correction |
| Écoconception | Critères RGESN retenus et mesures de référence |
| Expérimentations | Critères Go/No Go, périmètres réellement ouverts et jalons de maturité |

Aucun seuil chiffré ni engagement contractuel n'est introduit sans source ou arbitrage. Les horizons et niveaux du catalogue sont des propositions ; leur traduction en jalons relève de la future trajectoire de maturation technique.

## 8. Références et historique

- Cadrage projet V0.3, notamment sections 5 à 12.
- Cadrage technique V0.5, notamment sections 2 à 7.
- Catalogue initial V0.1 : identifiants conservés ; SEC-003 passe du niveau « expérimental » à une étude facultative encadrée.
- [Dev-doc](https://avenirs-esr.github.io/dev-doc/) : référence opérationnelle via les cadrages ; les dépôts, workflows et preuves n'ont pas été audités pour cette révision.
- [GitHub AVENIR(s) ESR](https://github.com/avenirs-esr) : suivi opérationnel.

| Version | Date | Évolution |
|---|---|---|
| 0.1 | 24/11/2026 | Catalogue initial |
| 0.2 | 25/11/2026 | Déclinaison des deux cadrages, règles projet et expérimentation, horizons et suivi des preuves |

**Note de révision V0.3 :** clarification du cadre IA propre au projet ; usages et flux soumis à arbitrage des instances compétentes. Aucun changement de niveau ou horizon des règles.


**Révision V0.4 :** intégration des cadres nationaux pertinents, harmonisation des références et préparation de la publication Wiki. Aucun changement des niveaux ou horizons des règles.
