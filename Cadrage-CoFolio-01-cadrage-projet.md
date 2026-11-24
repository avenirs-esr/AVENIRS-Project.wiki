# CoFolio — Cadre de projet

**Programme :** AVENIR(s) — volet enseignement supérieur et recherche (ESR)  
**Version :** 0.3 — 25 novembre 2026  
**Statut :** proposition de cadrage à discuter et valider  
**Maturité du service :** expérimentation

| Version | Date | Objet |
|---|---|---|
| 0.1 | 24/11/2026 | Structure initiale |
| 0.2 | 25/11/2026 | Gouvernance, WP, organisation opérationnelle et trajectoire expérimentale |

## 1. Objet et portée

Définir un cadre partagé pour le pilotage, les responsabilités, les modalités de collaboration et la validation des travaux CoFolio. Ce document ne remplace ni les conventions du consortium ni le suivi opérationnel dans GitHub. Il complète le cadrage technique et constitue une base pour formaliser les règles de fonctionnement communes.

Les éléments institutionnels et les descriptions officielles des WP sont distingués des modalités opérationnelles proposées. Ces dernières ne constituent pas des décisions déjà adoptées.

## 2. Contexte et finalités

AVENIR(s), programme national France 2030, comporte deux volets : scolaire (SCO) et enseignement supérieur et recherche (ESR). CoFolio est une solution de e-portfolio open source du volet ESR, destinée à accompagner le projet de vie, la valorisation des compétences et la continuité des parcours, notamment dans la perspective -3/+3.

Le volet ESR comprend également des travaux de modélisation des formations et référentiels de compétences, de recherche et d'accompagnement pédagogique. Le périmètre de CoFolio ne se confond donc pas avec celui du volet ESR.

CoFolio est actuellement en phase d'expérimentation. La construction du produit, la validation des usages et la préparation de son industrialisation progressent conjointement. Les exigences de sécurité et les obligations réglementaires applicables restent à respecter dès les expérimentations.

## 3. Périmètre

Le projet couvre la conception, le développement, l'intégration, l'hébergement et l'expérimentation de CoFolio, ainsi que la préparation de son déploiement et de sa pérennisation. Les trajectoires fonctionnelles principales concernent le projet de vie et l'approche par compétences (APC).

Les fonctionnalités livrées, planifiées et exploratoires doivent être distinguées dans la feuille de route et le backlog. Les travaux connexes du programme ne sont intégrés au périmètre CoFolio que lorsqu'une dépendance ou un besoin produit est identifié.

## 4. Gouvernance du programme et du volet ESR

Les dix Work Packages (WP) constituent un cadre commun aux volets SCO et ESR. Chaque volet dispose de sa propre direction de projet et décline ce cadre selon son périmètre. Cette structuration ne présume ni d'une hiérarchie entre WP ni d'une responsabilité individuelle systématique par WP.

Le volet ESR est piloté par l'Université Savoie Mont Blanc. La gouvernance publiée distingue le pilotage politique, la direction ESR, la direction adjointe et les coordinations numérique, recherche et pédagogie, et -3/+3 et projet de vie. Elle identifie également un comité de direction ESR et un conseil scientifique ESR.

La gouvernance opérationnelle de CoFolio s'inscrit dans cette organisation. La composition nominative est maintenue sur le [site institutionnel](https://avenirs-esr.fr/gouvernance-du-volet-esr/) ; elle n'est pas dupliquée ici afin de limiter les divergences documentaires.

## 5. Organisation en Work Packages

### 5.1. Descriptions officielles

Les descriptions suivantes reprennent les éléments communiqués pour le programme, avec normalisation typographique uniquement.

| WP | Intitulé | Description |
|---|---|---|
| WP1 | Spécifications fonctionnelles | Expressions des besoins et spécifications fonctionnelles et techniques de chacun des projets : PF AVENIR(S) – Outil de conscientisation et de développement des compétences du 21ème siècle – Portfolios SCO et SUP. |
| WP2 | Développement des PF | Architecture technique ; développement des briques techniques et intégration pour chacun des projets. |
| WP3 | Hébergement | Validation et mise en œuvre de stratégies d’hébergement en propre ou mutualisée intégrant les paliers de montée en charge pour une exploitation cible industrielle. |
| WP4 | Innovation | Réalisation d’outils de « profiling » et de prédiction connectés pour les portfolios pour aider à la construction du parcours personnalisé. |
| WP5 | Expérimentations / Test / Évaluation | Conception, préparation, exécution et évaluation des expérimentations terrain à mener avec les partenaires. |
| WP6 | Modulation et adaptation | Adaptation des développements aux spécificités des territoires avec les partenaires et utilisateurs concernés. |
| WP7 | Production des contenus plurimédia | Production de nouvelles ressources (documentaires, éditoriales, pédagogiques, audiovisuelles), adaptation et déclinaison des contenus existants. |
| WP8 | Recherche | Définition des problématiques puis des protocoles de recherche (y compris en pédagogie) et identification des acteurs à mobiliser. |
| WP9 | Accompagnement du déploiement (formation & communication) | Accompagnement auprès des publics cibles pour la compréhension et l’appropriation des réalisations et de leurs usages et intégration dans la pédagogie. Valorisation des travaux auprès des partenaires institutionnels et économiques (restitution des travaux) ; cadrage des besoins en formation. |
| WP10 | Pilotage programme | Pilotage administratif, financier et juridique du programme en lien étroit avec les acteurs concernés (accord de consortium). Coordination et formalisation du suivi. |

### 5.2. Interfaces opérationnelles proposées pour CoFolio

| Interface | Objet de coordination |
|---|---|
| WP1 / WP2 | Besoins, faisabilité, spécifications fonctionnelles et techniques, conception, estimation et validation. |
| WP2 / WP3 | Architecture applicative et infrastructure, sécurité, déploiement, exploitation et montée en charge. |
| WP1 / WP5 | Scénarios d'expérimentation, qualification des besoins et retours utilisateurs. |
| WP2 / WP5 | Qualification des anomalies et évolutions techniques. |
| WP1 / WP6 | Besoins spécifiques, généricité et adaptations. |
| WP4 / WP1 / WP2 | Évaluation des innovations et conditions éventuelles d'intégration. |
| WP7 / WP1 | Prise en compte des ressources et contenus. |
| WP8 / WP5 | Articulation des protocoles de recherche et des expérimentations. |
| WP3 / WP5 / WP9 | Préparation des ouvertures, accompagnement et élargissement des expérimentations. |
| WP10 / ensemble des WP | Suivi des engagements, ressources, risques et arbitrages. |

Ces interfaces constituent des objets de coordination, non une matrice d'attribution des responsabilités. Elles ne présument pas du niveau de mobilisation de chaque WP dans CoFolio.

## 6. Gouvernance produit et technique

### 6.1. Produit et spécifications (WP1)

Le Business Owner porte la vision métier. Le Product Owner organise la qualification des besoins, les Epics et User Stories, les critères d'acceptation et la validation fonctionnelle. Les contributions pédagogiques et UX/UI alimentent la conception. Les spécifications techniques relevant du WP1 sont élaborées en articulation avec le WP2, sans préjuger de la répartition détaillée des responsabilités.

### 6.2. Architecture, développement et intégration (WP2)

La coordination technique organise les travaux de développement et d'intégration, la cohérence architecturale, la qualité logicielle et les dépendances techniques. Les décisions structurantes sont à documenter conformément au cadrage technique. Les impacts sur le produit, les ressources ou l'hébergement nécessitent une concertation avec les acteurs concernés.

### 6.3. Hébergement (WP3)

La stratégie d'hébergement s'appuie sur FUN et les infrastructures mutualisées de l'ESR. Les interfaces entre réalisation applicative et exploitation doivent couvrir les prérequis de déploiement, les incidents, la sécurité, la supervision et la montée en charge. Les engagements précis relèvent des documents contractuels et techniques applicables.

### 6.4. Arbitrages — modalités proposées

Documenter les décisions significatives, leur justification, leurs impacts et les acteurs consultés. Les arbitrages dépassant le périmètre opérationnel ou les ressources disponibles sont soumis à la gouvernance compétente. Les autorités de validation ne sont pas présumées par le présent document.

## 7. Organisation des équipes et méthode de travail

L'organisation s'appuie sur une équipe interétablissements et une démarche Agile Scrum : planification des sprints, synchronisation, revue et rétrospective. Le PI Planning permet d'articuler les objectifs de moyen terme avec la capacité de réalisation.

GitHub et GitHub Projects servent au suivi opérationnel des Epics, User Stories, Bugs et dettes techniques. La documentation technique est maintenue dans dev-doc. Les Definition of Ready et Definition of Done encadrent la préparation et l'achèvement des travaux ; leurs versions applicables doivent être référencées.

Il est proposé de maintenir une traçabilité entre objectifs, besoins, travaux, décisions, critères d'acceptation et versions livrées, sans multiplier les outils de suivi concurrents.

## 8. Cycle de conception, réalisation et validation

Chaîne de référence proposée, à adapter aux itérations Agile :

1. Expression et qualification du besoin, y compris les retours d'expérimentation.
2. Analyse de faisabilité et des impacts fonctionnels, techniques et d'exploitation.
3. Priorisation et planification en fonction de la capacité disponible.
4. Conception et préparation des critères d'acceptation.
5. Réalisation, revue de code, tests et intégration.
6. Recette fonctionnelle et vérification des prérequis techniques.
7. Préparation du déploiement et décision d'ouverture sur le périmètre concerné.
8. Suivi des usages, incidents et retours d'expérience.

La validation fonctionnelle, la validation technique et l'autorisation d'ouverture constituent des actes distincts. Les acteurs habilités à prononcer ces validations restent à préciser. Une livraison logicielle ne vaut pas automatiquement autorisation d'élargir une expérimentation.

## 9. Gestion des versions et trajectoire

La feuille de route opérationnelle et les milestones GitHub constituent les références à rapprocher pour le suivi des versions. Les jalons institutionnels ne doivent pas être assimilés automatiquement à la numérotation des versions logicielles.

| Horizon annoncé | Orientation |
|---|---|
| Automne 2026 | Expérimentation du projet de vie sur un périmètre restreint. |
| Automne 2027 | Élargissement et introduction de l'APC. |
| Automne 2028 | Perspective de généralisation à l'échelle des établissements. |

Ces horizons constituent une trajectoire, non une attestation de livraison ni un engagement nouveau. Le cadrage technique accompagne progressivement la consolidation, l'industrialisation et la généralisation du service.

## 10. Expérimentations et déploiement

Les Terrains d'avenir(s), notamment TA-PDV et TA-APC, contribuent à la coconstruction, à la qualification des usages et aux retours d'expérience. La participation aux expérimentations ne doit pas être confondue avec une obligation d'adopter CoFolio.

Pour chaque élargissement, il est proposé de documenter le périmètre, les publics, les objectifs d'évaluation, les prérequis fonctionnels et techniques, les modalités d'accompagnement et les risques résiduels. Les critères de décision Go/No Go sont à définir selon la maturité du service, sans attendre la généralisation pour traiter les risques de sécurité ou les obligations réglementaires.

## 11. Pilotage, reporting et risques

Le pilotage doit permettre de rapprocher les objectifs, les réalisations, les ressources disponibles, les dépendances et les risques. Le suivi opérationnel dans GitHub alimente le reporting projet et les besoins de suivi du programme.

Il est proposé de suivre les risques liés aux ressources humaines, au financement, aux dépendances entre WP, à la sécurité, à la conformité, à l'exploitation et à la pérennisation. Chaque risque significatif doit disposer d'un responsable identifié lors de sa qualification et d'un plan de traitement adapté.

Les indicateurs d'activité de développement ne se substituent pas aux indicateurs d'usage ni à l'évaluation pédagogique des expérimentations.

## 12. Pérennisation et ouverture

La trajectoire cible prévoit de préparer une gouvernance pérenne autour d'ESUP-CoFolio, ainsi que les conditions de maintenance, d'exploitation, de contribution open source et de financement au-delà du programme. Cette gouvernance cible ne doit pas être présentée comme déjà opérationnelle.

## 13. Points ouverts

Les points suivants sont conservés pour consolidation ultérieure, sans conditionner l'utilisation de cette version de travail :

- Modalités précises d'arbitrage et de validation des livraisons.
- Interfaces contractuelles et opérationnelles WP2/WP3.
- Références à jour des DoR et DoD et de la feuille de route opérationnelle.
- Critères de passage à l'échelle et indicateurs d'évaluation.
- Modalités de gouvernance et modèle économique cibles.

Aucune attribution nominative supplémentaire par WP n'est nécessaire à ce stade.

## 14. Références documentaires

Les référentiels nationaux nourrissent les exigences du projet selon leur pertinence pour l’ESR. Les prescriptions propres aux ENT et à l’enseignement scolaire ne sont pas transposées. L’opposabilité de chaque exigence est à qualifier ; les obligations déjà applicables ne sont pas différées par l’expérimentation. Aucun niveau de conformité n’est présumé.

- [Doctrine technique du numérique pour l’éducation et référentiels associés](https://doctrine-technique-numerique.forge.apps.education.fr/) : cadre général de sécurité, interopérabilité et numérique responsable, comme bases de travail adaptées à l’ESR.
- [RGAA](https://accessibilite.numerique.gouv.fr/) : accessibilité numérique.
- [RGESN](https://ecoresponsable.numerique.gouv.fr/) : écoconception.
- [ANSSI](https://cyber.gouv.fr/) et [CNIL](https://www.cnil.fr/) : recommandations de sécurité et de protection des données.


- [Site institutionnel AVENIR(s) ESR](https://avenirs-esr.fr/)
- [Gouvernance du volet ESR](https://avenirs-esr.fr/gouvernance-du-volet-esr/)
- [Terrains d'avenir(s)](https://avenirs-esr.fr/terrains-davenirs/)
- [Site CoFolio](https://avenirs-esr.fr/cofolio/)
- [Documentation technique](https://avenirs-esr.github.io/dev-doc/)
- [Organisation GitHub](https://github.com/avenirs-esr)
- Descriptions officielles des dix WP communiquées dans les échanges de cadrage.
- [Cadrage technique](Cadrage-CoFolio-02-cadrage-technique)
- [Catalogue des règles et contrôles](Cadrage-CoFolio-03-regles-et-controles)

Les références internes utilisent les noms cibles de l'arborescence documentaire ; les versions de travail peuvent porter un suffixe de version.


**Révision V0.3 :** intégration des cadres nationaux pertinents, harmonisation des références et préparation de la publication Wiki. Aucun changement des niveaux ou horizons des règles.
