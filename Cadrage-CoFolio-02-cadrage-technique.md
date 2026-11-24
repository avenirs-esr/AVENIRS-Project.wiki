# CoFolio — Cadre technique et principes d'ingénierie logicielle

**Programme :** AVENIR(s) — ESR  
**Version :** 0.5 — Cadrage de la phase expérimentale (25/11/2026)  
**Statut :** principes à confirmer ; les prescriptions ne sont pas présumées adoptées

## 1. Objet et portée

Définir les orientations d'architecture et les règles de conception, d'intégration, de développement, de vérification, de déploiement et d'exploitation de CoFolio. Le document concerne les équipes de réalisation et leurs interfaces avec les équipes métier, sécurité et hébergement.

### Référentiels nationaux

Les référentiels nationaux nourrissent les exigences du projet selon leur pertinence pour l’ESR. Les prescriptions propres aux ENT et à l’enseignement scolaire ne sont pas transposées. L’opposabilité de chaque exigence est à qualifier ; les obligations déjà applicables ne sont pas différées par l’expérimentation. Aucun niveau de conformité n’est présumé.

- [Doctrine technique du numérique pour l’éducation et référentiels associés](https://doctrine-technique-numerique.forge.apps.education.fr/) : cadre général de sécurité, interopérabilité et numérique responsable, comme bases de travail adaptées à l’ESR.
- [RGAA](https://accessibilite.numerique.gouv.fr/) : accessibilité numérique.
- [RGESN](https://ecoresponsable.numerique.gouv.fr/) : écoconception.
- [ANSSI](https://cyber.gouv.fr/) et [CNIL](https://www.cnil.fr/) : recommandations de sécurité et de protection des données.

### 1.1 Positionnement et trajectoire

CoFolio est actuellement un service en phase expérimentale. Le cadre accompagne la validation des usages et des choix techniques, la consolidation et l'industrialisation progressive de la solution en vue de sa généralisation. Il ne constitue ni un audit ni une attestation de maturité. Les obligations réglementaires et les mesures de sécurité nécessaires aux expérimentations s'appliquent sans attendre la généralisation.

| Horizon proposé | Objectif |
|---|---|
| Expérimentation (actuelle) | Éprouver les usages et choix techniques, maîtriser les risques et mesurer les limites |
| Consolidation | Stabiliser les composants et améliorer la qualité et la résilience |
| Industrialisation | Renforcer les automatismes, l'exploitation et la capacité |
| Généralisation | Pérenniser la qualité de service et la maintenabilité |

Ces horizons peuvent se chevaucher ; ils ne constituent pas un calendrier validé. Les règles proposées ci-dessous orientent les développements dès maintenant, avec une application progressive selon les risques et les jalons. Les études historiques ne sont pas assimilées à des composants déployés.

## 2. Axes de cadrage

### 2.1 Architecture logicielle

Enjeux : modularité, découplage, maintenabilité, performance et capacité d'évolution. Décrire les composants, domaines, dépendances et décisions d'architecture. Documenter les choix structurants par ADR.

**Socle documenté.** Le dossier d'architecture vise l'industrialisation et le passage à l'échelle du portfolio, avec des modules autonomes, un mode SaaS multi-établissements et une possibilité historique de fonctionnement hybride. Le Dev Handbook précise le découpage par domaine et l'architecture hexagonale côté backend. Le frontend repose sur deux applications Vue/TypeScript dans un monorepo PNPM, un package commun et le DSAV maintenu séparément.

**Règles proposées :** respecter les frontières fonctionnelles et les interfaces publiques des modules ; documenter les choix et leurs conséquences dans l'ADL ; soumettre les changements structurants à revue (RFC puis ADR selon le besoin). Versionner les diagrammes et maintenir la cartographie des composants et dépendances. Les versions de dépendances doivent être déterminées à partir des manifestes et lockfiles, non des exemples historiques.

**Complément documentaire.** Le dossier de 2024 distingue sept familles de modules (administration, sécurité, stockage, supervision, communication, interfaces et API Manager). Cette décomposition historique est une base de discussion, pas un inventaire actuel. Le [registre RFC](https://avenirs-esr.github.io/dev-doc/rfc/) fournit un espace de concertation ; distinguer une RFC en discussion d'une décision actée par ADR.

**Contrôles :** revue d'architecture, ADR, analyse des dépendances et des frontières de modules.

**Références :** [Dossier d'architecture](https://avenirs-esr.github.io/dev-doc/arch-soft-specif-index/), [ADL](https://avenirs-esr.github.io/dev-doc/adl/), [Dev Handbook](https://avenirs-esr.github.io/dev-doc/dev-handbook/).

### 2.2 Intégration et interopérabilité SI

Enjeux : standards ouverts, fédération d'identité, référentiels, API et imports. Définir contrats d'interface, règles de versionnement, contrôle des flux, gestion des erreurs, responsabilité des données et compatibilité multi-établissements.

**Socle documenté.** L'architecture prévoit des échanges avec les SI de scolarité (Pégase, Apogée), les services ESR, les référentiels de compétences et de formations et d'autres portfolios. Des rubriques sont consacrées au provisioning et à l'authentification. Le client frontend est généré par Orval à partir d'un contrat OpenAPI partagé.

**Règles proposées :** identifier la source de référence et le propriétaire de chaque donnée ; documenter les flux, formats, habilitations, erreurs et règles de rapprochement ; privilégier les standards ouverts et examiner le RGI. Maintenir la compatibilité des contrats et ne pas modifier manuellement le code généré. Tester les imports, leur rejouabilité et l'isolation entre établissements.

**Complément documentaire.** Le [catalogue de services](https://avenirs-esr.github.io/dev-doc/arch-soft-specif-back-office/) a fait l'objet d'un POC de routage APISIX ; valider sa pertinence actuelle et ses limites avant toute généralisation. Le [référentiel de formation](https://avenirs-esr.github.io/dev-doc/arch-ref-formation/) est une étude, non une intégration acquise. Confirmer le contrat CSV actuel, les identifiants pérennes et les modalités d'actualisation des affiliations. Voir également [architecture de provisioning](https://avenirs-esr.github.io/dev-doc/provisioning-architecture/) et [source LDAP](https://avenirs-esr.github.io/dev-doc/ldap-data-source/).

**Contrôles :** contrats OpenAPI, tests d'intégration, matrice de flux et rapports d'import.

**Références :** [Interopérabilité](https://avenirs-esr.github.io/dev-doc/interoperability/), [Provisioning](https://avenirs-esr.github.io/dev-doc/data-provisioning/), [Authentification](https://avenirs-esr.github.io/dev-doc/authentication/).

### 2.3 Architecture microservices

Enjeux : limites de services, cohésion métier, communications REST/événementielles, Kafka, résilience, observabilité distribuée, cohérence des données. Justifier tout nouveau service pour éviter la fragmentation excessive.

**Socle documenté.** La séparation client/serveur et la distribution par domaines sont des principes architecturaux ; le dossier initial limite notamment l'événementiel aux besoins de notification et de réactivité. L'API Manager constitue un point de maîtrise des API exposées.

**Règles proposées :** définir les responsabilités et contrats de chaque service, la propriété des données, les limites transactionnelles et les comportements en cas de panne. Pour les échanges asynchrones, spécifier idempotence, reprise, gestion des erreurs et compatibilité des événements. Éviter de généraliser l'événementiel sans besoin démontré.

**Contrôles :** cartographie des flux, tests de contrats et de résilience, ADR de création ou de modification d'un service.

**Référence :** [Vue d'ensemble architecture](https://avenirs-esr.github.io/dev-doc/arch-soft-specif-all/).

### 2.4 Cybersécurité — Security by Design

Enjeux : modélisation des menaces, moindre privilège, sécurité des API, gestion des secrets, contrôles SAST/DAST/SCA, traitement des vulnérabilités et pentests. Les pentests assistés par IA sont une piste à évaluer, sans remplacer les audits conventionnels. Les usages de l’IA, les flux autorisés et les mesures de protection des secrets et données d’usagers doivent être définis et validés par les instances compétentes du projet avant tout usage concerné.

**Socle documenté.** Les checklists couvrent notamment l'application web, la surface d'attaque, les mesures proactives, APISIX et la CI. La checklist CI envisage la détection de secrets, les risques ReDoS, les SBOM et l'analyse des dépendances et des sources. Leur mise en œuvre effective reste à vérifier.

**Règles proposées :** intégrer les contrôles d'autorisation côté serveur, la séparation des privilèges, la rotation des secrets, la gestion des vulnérabilités et des délais de remédiation. Définir les contrôles CI bloquants et les modalités de traitement des exceptions. Les pentests IA restent expérimentaux, sur périmètre explicitement autorisé, isolé et doté de données synthétiques.

**Complément documentaire.** Le [module Security](https://avenirs-esr.github.io/dev-doc/arch-soft-specif-security/) décrit une orientation OIDC/RBAC et des partages fins. Confirmer le modèle effectif d'identité et d'autorisation ; vérifier les accès aux ressources partagées et l'isolation entre établissements, y compris sur les API d'administration.

**Contrôles :** analyse de menaces, rapports SAST/SCA/DAST, SBOM, audit et suivi des corrections.

**Référence :** [Security & Privacy](https://avenirs-esr.github.io/dev-doc/security-by-design/) — documentation en construction, non assimilable à une attestation de conformité.

### 2.5 RGPD — Privacy by Design

Enjeux : finalités, minimisation, base légale, droits des personnes, durées de conservation, purge, traçabilité, rôles des acteurs, sous-traitance et AIPD lorsque requise. À valider avec les responsables conformité compétents.

**Règles proposées :** tenir une cartographie des traitements et flux de données ; préciser les responsabilités du consortium, des établissements et de l'hébergeur avec les DPO ; intégrer les mécanismes d'exercice des droits, d'effacement et de portabilité. Documenter les durées de conservation, y compris sauvegardes et journaux, et tester les purges. Utiliser des données synthétiques dans les environnements non productifs par défaut.

**Complément documentaire.** Le [dossier stockage](https://avenirs-esr.github.io/dev-doc/arch-soft-specif-storage/) soulève les questions de conservation, cache et restauration individuelle. Le [RFC versionnement et historisation](https://avenirs-esr.github.io/dev-doc/rfc-versionnement-historisation/) est une proposition à articuler avec la conservation, l'effacement et les versions figées ; son adoption reste à confirmer.

**Contrôles :** registre des traitements, analyse d'impact si nécessaire, tests d'habilitation et de suppression, validation DPO. Les responsabilités juridiques et durées restent à arbitrer.

### 2.6 Qualité de code et stratégie de tests

Enjeux : conventions, revues de Pull Requests, tests unitaires, tests d'intégration et E2E, couverture de code mesurée, qualité statique, gestion de la dette technique et critères de livraison. Les seuils de couverture doivent être définis et approuvés, non inventés.

**Socle documenté.** Le Dev Handbook décrit Google Java Format/Spotless, les conventions de nommage SQL, GitHub Flow, SemVer et Conventional Commits. Côté frontend : ESLint, vérification TypeScript, Vitest, Vue Test Utils, MSW, Playwright-BDD et outils de mesure de couverture. Des workflows distincts assurent des vérifications par application et des scénarios E2E CoFolio sur environnement simulé.

**Règles proposées :** rattacher les changements à une issue ; appliquer la revue de PR et la DoD ; couvrir les règles métier et les parcours critiques ; distinguer tests unitaires, intégration, E2E simulés et E2E sur environnement intégré. Suivre la dette technique et définir par composant des objectifs de couverture et les critères bloquants. Ne pas considérer une compilation frontend réussie comme une validation du typage.

**Contrôles :** PR, rapports de tests, lint, couverture et registre des anomalies. La couverture E2E du Backoffice reste à préciser.

**Référence :** [Dev Handbook](https://avenirs-esr.github.io/dev-doc/dev-handbook/). Les liens DoD FR/EN du handbook sont indisponibles lors de la consultation ; leur contenu n'a pas été vérifié.

### 2.7 Industrialisation et déploiement automatisé

Enjeux : CI/CD, GitHub Actions, builds reproductibles, contrôles de qualité et sécurité, artefacts traçables, gestion des environnements, déploiements Kubernetes, rollback et séparation des droits.

**Socle documenté.** Les environnements srv-dev, srv-qualif et srv-recette partagent une organisation de déploiement ; GitHub Actions utilise des runners auto-hébergés. Docker Compose fournit un environnement local de développement.

**Règles proposées :** identifier les artefacts par version, préserver la reproductibilité, maîtriser les configurations par environnement, protéger les secrets et les runners, formaliser les promotions et retours arrière. Distinguer la chaîne hors production documentée et la chaîne de production Kubernetes/FUN à consolider avec le WP3.

**Contrôles :** journaux CI/CD, inventaire des artefacts, preuve de déploiement et exercice de rollback.

### 2.8 Exploitabilité, observabilité et résilience

Enjeux : journaux, métriques, traces, alertes, sauvegardes, restauration, incidents, capacité, responsabilités BUILD/RUN et interfaces avec FUN. Préciser les objectifs de service et procédures de reprise.

**Socle documenté.** Le dossier d'architecture identifie un domaine de monitoring ; cela ne démontre pas la disponibilité de l'ensemble des métriques opérationnelles.

**Règles proposées :** établir avec FUN les responsabilités de supervision, SLO, alertes, capacité, sauvegardes et reprise (RPO/RTO). Prévoir corrélation des événements, confidentialité des journaux et procédures d'incident. Définir les scénarios de charge représentatifs de la montée en puissance multi-établissements.

**Capitalisation expérimentale.** Une [méthodologie Locust](https://avenirs-esr.github.io/dev-doc/load-tests/) est documentée depuis février 2025 pour le contrôle d'accès, avec jeux synthétiques et concurrence croissante. Les limites de l'environnement initial empêchent d'en déduire la capacité de production. Réutiliser la méthode, rendre les scénarios rejouables, établir des mesures de référence sur un environnement représentatif et étendre progressivement aux parcours métier. Le [dossier monitoring](https://avenirs-esr.github.io/dev-doc/arch-soft-specif-monitoring/) distingue supervision technique et statistiques d'usage ; clarifier leurs finalités et accès.

**Contrôles :** tableaux de bord, tests de charge et restauration, fiches de service et procédures validées WP2/WP3.

### 2.9 Accessibilité numérique

Enjeux : conformité RGAA/WCAG, conception accessible dès l'UX, contrôles automatisés et manuels, tests clavier/lecteur d'écran, non-régression et critères de recette.

**Socle documenté.** Les applications consomment le DSAV et possèdent des suites d'accessibilité Playwright/Axe. Des mécanismes de navigation accessibles sont décrits dans les layouts.

**Règles proposées :** privilégier les composants DSAV, vérifier les nouveaux composants et parcours dès la conception, compléter les outils automatiques par des vérifications humaines (clavier, technologies d'assistance, contrastes et restitution). Formaliser le périmètre des audits RGAA et suivre les corrections.

**Contrôles :** rapports Axe, vérifications manuelles, audit RGAA et recette. Les tests automatisés ne constituent pas à eux seuls une preuve de conformité globale.

### 2.10 Écoconception logicielle

Enjeux : sobriété fonctionnelle, limitation des traitements et transferts inutiles, efficacité des requêtes, maîtrise du stockage et des durées de conservation, juste dimensionnement des ressources, durée de vie et maintenabilité. Utiliser le RGESN comme cadre de référence à examiner ; distinguer indicateurs de performance et mesures environnementales.

**Socle documenté.** Le handbook recommande des projections DTO, la pagination et le chargement différé des données : ces pratiques contribuent à limiter les traitements inutiles.

**Règles proposées :** évaluer la nécessité des fonctionnalités, limiter les requêtes et volumes transférés, maîtriser les dépendances et la taille des ressources frontend, optimiser les traitements et stockages, éviter les renouvellements matériels induits. Examiner le RGESN, définir des critères applicables aux PR et mesurer les parcours représentatifs (volume transféré, requêtes, CPU, mémoire, stockage). Ces mesures techniques ne constituent pas directement une mesure d'empreinte environnementale.

**Contrôles :** revue d'écoconception, métriques reproductibles par parcours, suivi de stockage et plan d'amélioration. Aucun niveau de conformité RGESN n'est présumé.

## 3. Règles et niveaux d'application

Chaque axe se décline en règles identifiées (ARCH, INT, MS, SEC, RGPD, QUAL, CICD, OPS, A11Y, ECO). Chaque règle comporte quatre dimensions indépendantes :

- Niveau d'exigence : obligatoire, recommandé ou facultatif.
- Statut de validation : proposé, validé ou remplacé.
- État de mise en œuvre : non évalué, non engagé, partiel ou opérationnel.
- Horizon d'application : immédiat ou jalon de maturité à définir.

Le caractère expérimental qualifie une pratique ou une étude et ne constitue pas un niveau d'obligation. Une règle obligatoire validée pour un jalon futur n'est pas nécessairement déjà opérationnelle. Toute dérogation à une règle applicable doit être motivée et validée ; aucune dérogation interne ne dispense des obligations légales.

## 4. Preuves et contrôles

Associer à chaque règle une preuve : ADR, Pull Request, rapport CI, test, audit, fiche de risque, registre RGPD, résultat de recette ou procédure d'exploitation. Le détail des procédures est renvoyé aux guides opérationnels.

## 5. Gouvernance du cadre

Identifier le propriétaire du document, les contributeurs, le circuit d'approbation, la fréquence de révision et le processus de gestion des dérogations.


## 6. Statut des sources et points à consolider

La [documentation développeurs](https://avenirs-esr.github.io/dev-doc/) constitue le référentiel opérationnel associé. La présente version s'appuie sur les pages d'architecture, du handbook, du registre ADL, du provisioning, de l'authentification et de Security & Privacy consultées le 24 novembre 2026. Elle ne constitue pas un audit des dépôts, workflows ou plateformes.

- Actualiser les vues historiques d'architecture et confirmer les versions effectivement utilisées.
- Compléter les ADR manquants et rétablir les liens DoD.
- Inventorier les contrôles réellement actifs, les seuils bloquants et les preuves disponibles.
- Formaliser la sécurité, le RGPD, l'écoconception et les engagements d'exploitation avec les acteurs compétents.
- Valider les règles proposées avant de les déclarer obligatoires dans le catalogue associé.

## 7. Informations nécessaires et arbitrages

| Sujet | Information attendue | Interlocuteur proposé |
|---|---|---|
| Architecture | Cartographie actuelle des services, dépendances et versions ; choix historiques abandonnés ou retenus | WP2 |
| Expérimentation | Périmètre réellement ouvert, populations, données réelles, jalons et critères de passage à l'échelle | WP1/WP2/WP5/WP9 |
| Intégration | Flux d'identité et provisioning effectifs, contrats CSV/API, responsabilités des établissements | WP2 |
| Qualité | DoR/DoD en vigueur, protections de branches, seuils de couverture et contrôles CI bloquants | WP2 |
| Sécurité | Modèle d'habilitation effectif, dernières analyses et stratégie de remédiation/pentest | WP2/WP3/RSSI |
| RGPD | Responsabilités, registre, conservation, AIPD et modalités des droits | DPO et responsables de traitement |
| Exploitation | Architecture hébergée, frontière BUILD/RUN, supervision, sauvegardes, restauration, engagements FUN | WP2/WP3 |
| Performance | Volumétrie cible, scénarios et objectifs de temps de réponse par horizon | WP2/WP3 |
| Accessibilité | Derniers rapports, périmètre de recette et plan d'amélioration | WP1/WP2 |
| Écoconception | Critères RGESN retenus, mesures existantes, responsables | WP1/WP2/WP3 |
| Gouvernance | Autorité de validation du cadre et gestion des dérogations | WP10/WP2 |

Les interlocuteurs sont indicatifs et à confirmer. L'absence de preuve documentaire ne vaut pas absence de mise en œuvre.

## 8. Périmètre de la revue complémentaire

Revue ciblée des sous-pages du dossier d'architecture (sept modules), des index interopérabilité, provisioning, authentification, ADL et RFC, de l'étude sur les formations, de la méthodologie de charge, de l'environnement de développement et des rubriques sécurité. Certaines pages profondes n'ont été accessibles que partiellement ; ni les rapports Locust détaillés, ni les dépôts et configurations déployées n'ont fait l'objet d'une vérification exhaustive. Les rubriques légales, onboarding, études et comptes rendus restent à parcourir plus complètement. Les liens constituent des références de travail, pas des preuves d'application.

## 9. Historique des révisions

| Version | Date | Évolution |
|---|---|---|
| 0.1 | 24/11/2026 | Structure initiale |
| 0.2 | 24/11/2026 | Enrichissement à partir de dev-doc, distinction des pratiques documentées et règles proposées |
| 0.3 | 25/11/2026 | Positionnement expérimental, trajectoire progressive, revue complémentaire des sous-pages et informations à confirmer |

**Note de révision V0.4 :** clarification du cadre IA propre au projet ; usages et flux soumis à arbitrage des instances compétentes. Aucun changement de niveau ou horizon des règles.


**Révision V0.5 :** intégration des cadres nationaux pertinents, harmonisation des références et préparation de la publication Wiki. Aucun changement des niveaux ou horizons des règles.
