# CoFolio — Trajectoire de maturation technique

**Programme :** AVENIR(s) — ESR  
**Version :** 0.3 — 25 novembre 2026  
**Statut :** proposition de travail à arbitrer  
**Maturité actuelle du service :** expérimentation

## 1. Objet et portée

Relier les exigences des cadrages projet et technique aux jalons d’ouverture de CoFolio, sans créer une feuille de route concurrente de GitHub Projects. La trajectoire porte sur le service, ses composants, ses intégrations et ses conditions d’exploitation. Elle ne constitue ni une attestation de conformité ni un engagement contractuel de FUN.

Les horizons E (expérimentation), C (consolidation), I (industrialisation) et G (généralisation) du catalogue se chevauchent. Une exigence future oriente la conception dès maintenant ; les obligations légales et les mesures de sécurité nécessaires s’appliquent dès les expérimentations. Les règles et leurs niveaux restent proposés, et leur mise en œuvre non évaluée.

## 2. Trajectoire de référence

Les référentiels nationaux nourrissent les exigences du projet selon leur pertinence pour l’ESR. Les prescriptions propres aux ENT et à l’enseignement scolaire ne sont pas transposées. L’opposabilité de chaque exigence est à qualifier ; les obligations déjà applicables ne sont pas différées par l’expérimentation. Aucun niveau de conformité n’est présumé. Identifier les critères pertinents dès E, documenter les écarts et les preuves, puis planifier leur traitement selon les risques et les jalons. Réévaluer sécurité, interopérabilité, accessibilité et écoconception avant chaque élargissement.

| Jalon institutionnel | Périmètre annoncé | Objectif technique proposé |
|---|---|---|
| Automne 2026 | Expérimentation Projet de vie restreinte | Maîtriser les risques du périmètre ouvert, recueillir les preuves initiales et mesurer les limites. |
| 2027, avant élargissement | Consolidation progressive du Projet de vie | Fiabiliser les parcours, imports, tests et déploiements ; mesurer la capacité. |
| Automne 2027 | Élargissement et introduction de l’APC | Vérifier la capacité, les intégrations et l’exploitation pour le nouveau périmètre. |
| 2028, avant généralisation | Préparation de l’ouverture à l’échelle des établissements | Valider les conditions de reprise, support, maintenance et pérennisation. |
| Automne 2028 | Perspective de généralisation | Vérifier les prérequis du périmètre cible et les engagements applicables. |

Les horizons intermédiaires sont des propositions, non des dates validées. Les jalons institutionnels proviennent du cadrage projet V0.3 ; les versions logicielles et dates précises doivent être rapprochées des milestones GitHub avant toute affectation. Aucun jalon n’est déclaré atteint.

## 3. Chantiers et résultats attendus

| Chantier | Expérimentation | Consolidation | Industrialisation / généralisation |
|---|---|---|---|
| Architecture et intégration | ADR, contrats, habilitations, isolation et imports | Cartographie actualisée, résilience des dépendances | Vérification des flux et de la capacité multi-établissements |
| Sécurité et RGPD | Risques, secrets, droits, conservation, audits adaptés | Remédiation, SBOM, réévaluation des risques | Vérification des risques du périmètre élargi et procédures pérennes |
| Qualité et CI/CD | PR, tests métier et intégration, séparation des environnements | E2E, couverture, builds et déploiements reproductibles | Contrôles stabilisés, promotion et reprise éprouvées |
| Exploitation FUN | Supervision, incidents, sauvegarde et restauration | Scénarios Locust rejouables et mesures représentatives | SLO, capacité, reprise et support à l’échelle |
| Accessibilité | Vérifications manuelles et automatisées, périmètre RGAA | Remédiation et non-régression | Vérification sur les parcours élargis |
| Écoconception | Sobriété fonctionnelle et maîtrise des données | Critères RGESN et mesures de référence | Suivi des ressources et amélioration continue |
| Pilotage et usages | Périmètre pilote, risques et retours terrain | Priorisation des écarts et dépendances | Préparation de la maintenance et de l’accompagnement |

## 4. Affectation des règles aux horizons

Extraction du catalogue V0.4 : les identifiants, niveaux, horizons et preuves sont conservés. Les tableaux servent d’index de planification, non de nouveau catalogue normatif. O = obligatoire après validation à l’horizon retenu ; R = recommandé ; F = facultatif. Les preuves ci-dessous sont attendues, non constatées.

### 4.1. Expérimentation — 47 règles

| ID | Niveau | Pilote pressenti | Preuve attendue |
|---|---|---|---|
| PROJ-001 | O | WP1/WP2 | Liens GitHub et milestones |
| PROJ-002 | O | WP1/WP2 | Issue et revue de préparation |
| PROJ-003 | O | WP1/WP2/WP3 | Planning et arbitrages tracés |
| PROJ-004 | O | WP1/WP2/WP3 | Résultats de recette et décision d'ouverture |
| PROJ-005 | O | WP10 et WP concernés | Registre de décisions |
| PROJ-006 | O | WP10 et WP concernés | Registre des risques |
| PROJ-007 | O | WP1/WP2 | Références versionnées |
| ARCH-001 | O | WP2 | ADR relu, RFC liée si pertinente |
| ARCH-002 | O | WP2 | Revue de conception et PR |
| ARCH-004 | O | WP2 | Documentation qualifiée |
| INT-001 | O | WP2 | OpenAPI, revue de compatibilité |
| INT-002 | O | WP2 | Matrice de flux et contrats |
| INT-003 | O | WP2 | Tests d'intégration et rapports d'import |
| INT-005 | O | WP2 | Diff de génération et CI |
| MS-001 | R | WP2 | Revue d'architecture |
| MS-002 | O | WP2 | Contrats et cartographie |
| MS-003 | O | WP2 | Contrats et tests de reprise |
| SEC-001 | O | WP2/WP3 | Analyse de menaces et risques |
| SEC-002 | O | WP2 | Rapports SAST/SCA et configuration CI |
| SEC-004 | O | WP2 | Tests positifs et négatifs d'accès |
| SEC-005 | O | WP2/WP3 | Revue de configuration expurgée et procédures |
| SEC-006 | O | WP2/WP3 | Revue des usages et flux IA |
| SEC-007 | O | WP2/WP3 | Registre des vulnérabilités |
| SEC-008 | O | WP2/WP3 | Plan de vérification et rapports |
| RGPD-001 | O | Acteurs conformité/WP1/WP2 | Registre et matrice de conservation |
| RGPD-002 | O | Acteurs conformité | Documentation validée |
| RGPD-003 | O | WP1/WP2 et conformité | Recette et documentation des traitements |
| RGPD-004 | O | WP2/WP3 et conformité | Jeux de données et autorisations |
| RGPD-005 | O | WP2/WP3 et conformité | Tests et procédures de conservation |
| QUAL-001 | O | WP2 | Historique PR et protections de branches |
| QUAL-002 | O | WP2 | Rapports de tests |
| QUAL-005 | O | WP2 | CI et revue PR |
| QUAL-006 | O | WP2 | Issues de dette et arbitrages |
| QUAL-007 | O | WP2 | Tests d'intégration |
| CICD-003 | O | WP2/WP3 | Revue des droits et configurations |
| CICD-004 | O | WP2/WP3 | Procédure et résultat de vérification |
| OPS-001 | O | WP2/WP3 | Fiche service et supervision |
| OPS-002 | O | WP2/WP3 | Procédures partagées |
| OPS-003 | O | WP2/WP3 | Revue des journaux et scénario de diagnostic |
| OPS-004 | O | WP2/WP3 | Procédure et exercice de restauration |
| ECO-001 | R | WP2 | Revue de conception et mesures |
| ECO-002 | O | WP2/WP3 | Politique et tests, liés à RGPD-001/005 |
| ECO-003 | R | WP1/WP2 | Revue produit et technique |
| EXP-001 | O | WP1/WP5/WP9 | Fiche expérimentation |
| EXP-002 | O | WP1/WP2/WP5 | Retours et issues |
| EXP-003 | O | WP1/WP2/WP3/WP5/WP9 | Dossier Go/No Go et risques résiduels |
| EXP-004 | O | WP5/WP10 et WP concernés | Reporting et protocole d'évaluation |

### 4.2. Consolidation — 11 règles

| ID | Niveau | Pilote pressenti | Preuve attendue |
|---|---|---|---|
| ARCH-003 | O | WP2 | Diagrammes, manifestes et lockfiles |
| INT-004 | R | WP2 | Revue d'interopérabilité |
| MS-004 | O | WP2/WP3 | Tests de résilience |
| SEC-003 | F | WP2/WP3 | Protocole approuvé et rapport si étude engagée |
| SEC-009 | R | WP2 | SBOM associée à la version |
| QUAL-003 | O | WP2 | Suites E2E et rapports |
| QUAL-004 | R | WP2 | Rapports et objectifs validés |
| CICD-001 | O | WP2/WP3 | Journaux CI/CD |
| CICD-002 | O | WP2 | Artefacts, manifestes et lockfiles |
| OPS-006 | O | WP2/WP3 | Protocole, mesures et limites |
| ECO-004 | R | WP1/WP2/WP3 | Grille de critères et mesures reproductibles |

### 4.3. Industrialisation — 2 règles

| ID | Niveau | Pilote pressenti | Preuve attendue |
|---|---|---|---|
| OPS-005 | O | WP2/WP3 | SLO et tableaux de bord |
| OPS-007 | O | WP2/WP3 | Rapport de capacité et décision |

### 4.4. Généralisation — 2 règles

| ID | Niveau | Pilote pressenti | Preuve attendue |
|---|---|---|---|
| PROJ-008 | R | WP2/WP10 | Dossier de pérennisation |
| EXP-005 | O | WP3/WP9 et WP concernés | Dossier de préparation |

## 5. Préparation des décisions d’ouverture (Go/No Go)

Pour chaque ouverture ou élargissement, établir une fiche de décision proportionnée aux risques, y compris pour un pilote. Les critères suivants sont proposés ; ils ne préjugent pas de l’autorité habilitée à décider.

| Domaine | Vérification attendue | Références |
|---|---|---|
| Périmètre et recette | Publics, fonctionnalités, critères d’acceptation, anomalies résiduelles et validation fonctionnelle identifiés | PROJ-002/004, EXP-001/003 |
| Sécurité et données | Risques et obligations applicables traités ; isolation, droits, conservation et vulnérabilités vérifiés | SEC-001/004/007/008, RGPD-001 à 005 |
| Qualité | Tests pertinents réussis ou écarts qualifiés ; parcours critiques vérifiés selon le risque | QUAL-001/002/003/007 |
| Déploiement | Version identifiable, configuration et procédure de reprise vérifiées | CICD-003/004 ; CICD-001/002 selon horizon |
| Exploitation | Supervision, incident, restauration et capacité adaptés au périmètre | OPS-001 à 007 selon horizon et risque |
| Accessibilité | Vérifications applicables et traitement des écarts | A11Y-001 à 004 |
| Accompagnement | Modalités de support, information, formation et retour d’expérience adaptées | EXP-002/003/005 |

Décisions proposées : Go ; Go sous conditions documentées (uniquement pour des écarts admissibles, avec mesures compensatoires, responsable et échéance) ; No Go avec actions de traitement et nouvelle revue. Une obligation légale non satisfaite ou une mesure de sécurité indispensable manquante ne peut être écartée par une dérogation interne. Les seuils bloquants et l’autorité de décision restent à valider. Distinguer validation fonctionnelle, validation technique et autorisation d’ouverture.

### Fiche de jalon — modèle

- Jalon, version/milestone GitHub, date cible et périmètre (établissements, populations, fonctionnalités, données).
- Règles applicables, état de mise en œuvre, liens vers preuves datées et résultats.
- Risques résiduels, anomalies, dépendances et mesures compensatoires.
- Avis métier, technique, exploitation et conformité selon le périmètre.
- Décision, autorité, conditions, responsables, échéances et date de réexamen.
- Modalités de surveillance après ouverture, reprise ou retour arrière, bilan et retours terrain.

## 6. Pilotage opérationnel et indicateurs

Inscrire les actions de maturation dans le backlog existant (Epic, US, Bug, dette technique), associer les identifiants de règles et les milestones, puis réexaminer les dépendances au PI Planning et lors des revues de préparation des ouvertures. Les interfaces WP1/WP2/WP3 et WP5/WP9 sont mobilisées selon le périmètre ; WP10 assure le suivi dans le cadre de ses missions. Aucun responsable individuel supplémentaire n’est attribué.

| Indicateur proposé | Mesure / preuve | Cible |
|---|---|---|
| Maturité des règles | Nombre de règles applicables vérifiées, partielles, non évaluées ; dénominateur explicite | À arbitrer par jalon |
| Qualité | Résultats TU/intégration/E2E, couverture par composant, anomalies critiques | Seuils à valider |
| Sécurité | Vulnérabilités par criticité, délais de traitement, risques résiduels | À valider selon risque |
| Performance | Latences p95, débit, erreurs, concurrence, CPU/mémoire sur scénarios reproductibles | À définir avec FUN |
| Exploitation | Disponibilité, incidents, tests de restauration, RPO/RTO mesurés | Engagements à confirmer |
| Accessibilité | Résultats de contrôles et corrections par périmètre | Exigences applicables et plan de remédiation |
| Sobriété | Transferts, requêtes, stockage et ressources par parcours | Référence à établir |

Ne pas agréger ces mesures en un score global de maturité qui masquerait un risque bloquant. Distinguer indicateurs techniques, usages et évaluation pédagogique.

## 7. Priorités de consolidation proposées

1. Établir le périmètre réellement ouvert et recenser les preuves disponibles pour les règles E.
2. Qualifier en priorité les écarts de sécurité, RGPD, accessibilité et exploitation affectant ce périmètre.
3. Rapprocher DoR/DoD, CI et catalogue ; identifier les contrôles actifs et ceux à renforcer.
4. Formaliser avec FUN les interfaces BUILD/RUN, la reprise et les scénarios de charge ; capitaliser sur Locust sans extrapoler les résultats historiques.
5. Planifier les travaux C et I dans les PI et milestones précédant les élargissements ; préparer les conditions G sans attendre 2028.

## 8. Informations manquantes et arbitrages

| Information | Conséquence de son absence |
|---|---|
| Feuille de route opérationnelle et milestones actualisés | Pas d’affectation ferme aux versions logicielles |
| Périmètres réellement ouverts et volumes par pilote | Pas de dimensionnement ni de bilan de maturité fiable |
| Preuves CI, DoR/DoD, audits et tests | Pas d’évaluation de l’application des règles |
| Engagements FUN, SLO, RPO/RTO, capacité | Pas de seuils contractuels ou objectifs chiffrés présumés |
| Documents RGPD, sécurité et accessibilité | Pas d’attestation de conformité |
| Autorité de décision, seuils et dérogations | Go/No Go uniquement proposé |
| Modèle économique et maintenance cible | Pérennisation à instruire |

## 9. Références et historique

- [Cadrage projet V0.3](Cadrage-CoFolio-01-cadrage-projet), sections 8 à 13.
- [Cadrage technique V0.5](Cadrage-CoFolio-02-cadrage-technique), sections 1 à 7.
- [Catalogue des règles V0.4](Cadrage-CoFolio-03-regles-et-controles), 62 règles.
- [Dev-doc](https://avenirs-esr.github.io/dev-doc/) et [GitHub](https://github.com/avenirs-esr), références opérationnelles à rapprocher des preuves effectives.

| Version | Date | Évolution |
|---|---|---|
| 0.1 | 25/11/2026 | Première trajectoire, affectation des règles, critères de préparation des ouvertures et suivi |

Aucun audit supplémentaire des dépôts ou de l’infrastructure n’a été réalisé pour cette version. Les propositions de jalons intermédiaires, de critères et d’indicateurs restent à valider.

**Note de révision V0.2 :** clarification du cadre IA propre au projet ; usages et flux soumis à arbitrage des instances compétentes. Aucun changement de niveau ou horizon des règles.


**Révision V0.3 :** intégration des cadres nationaux pertinents, harmonisation des références et préparation de la publication Wiki. Aucun changement des niveaux ou horizons des règles.
