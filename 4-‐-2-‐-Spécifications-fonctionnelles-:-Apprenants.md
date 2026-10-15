# # Profil : Apprenant **[A faire valider par le métier]**

[Profil Enseignant](https://github.com/avenirs-esr/AVENIRS-Project/wiki/4-%E2%80%90-2-%E2%80%90-Sp%C3%A9cifications-fonctionnelles-:-Profil-enseignant)

[Glossaire](https://github.com/avenirs-esr/AVENIRS-Project/wiki/Glossaire.md)

## ****Macro-fonctionnalités (EPIC)****

•	****Gestion du profil****	https://github.com/avenirs-esr/AVENIRS-Project/issues/3 
				
Gestion du profil et des éléments relatifs à la personnalisation et l'individualité d'un utilisateur.


•	[⇩](#gestion-des-compétences) ****Gestion des compétences****	https://github.com/avenirs-esr/AVENIRS-Project/issues/4	

Gestion des "compétences APC" et c'est-à-dire celles qui sont visées par la formation de l'utilisateur et qu'il DOIT suivre et réussir ainsi que des compétences "déclarées" par l'utilisateur.

	
•	[⇩](#gestion-des-traces) ****Gestion des traces****	https://github.com/avenirs-esr/AVENIRS-Project/issues/5 

Gestion des traces individuelles ou réalisées en groupe de l'utilisateur. Une trace est un document visant à illustrer d'un niveau d'une compétence, elle est normalement mobilisée dans une justification réflexive (en APC ou dans le projet de vie).

				
•	[⇩](#gestion-des-activités) ****Gestion des Activités ****	https://github.com/avenirs-esr/AVENIRS-Project/issues/6 

Gestion des activités incluant les activités de mises en situation (AMS) dans la partie APC et les activités du projet de vie.
Concernant les Activités de Mise en Situation, il s'agit de Situation d'Apprentissage et d'Evaluation (SAé), Situation d'Apprentissage Professionnelle (SAP) etc. Elles sont réalisées dans le cadre de la formation.
Concernant les activités du Projet de Vie, il s'agit d'activité poussées par les services supports à l'étudiant (enseignants PPP, SUIO,... ). Elles sont poussées aux apprenants et ne sont pas forcément obligatoires.

•	[⇩](#gestion-des-formations) ****Gestion des formations****	https://github.com/avenirs-esr/AVENIRS-Project/issues/574

Gestion des formations auxquelles l'apprenant a été et est actuellement inscrit qu'elles soient en APC ou déclarées. 

•	[⇩](#gestion-des-expériences) ****Gestion des expériences****	https://github.com/avenirs-esr/AVENIRS-Project/issues/584

Gestion des expériences professionnelles et/ou personnelles de l'apprenant.

•	[⇩](#construire-son-projet-de-vie) ****Construire son projet de vie****	https://github.com/avenirs-esr/AVENIRS-Project/issues/38

Ensemble des fonctionnalités du permettant l'introspection, la prise de recul concernant son "projet de vie" : mon parcours, me connaitre, mes futurs possibles, mes trajectoires.
					
•	****Gestion des pages libres****	https://github.com/avenirs-esr/AVENIRS-Project/issues/7

Les pages libres sont des zones de rédaction, consultation, cocréation de réflexions plus ou moins abouties	

•	****Edition et partage de synthèses****	https://github.com/avenirs-esr/AVENIRS-Project/issues/9
 	
Ensemble de fonctionnalités permettant l'édition de synthèse (CV, rapports, extract etc.)	


## ****Description des fonctionnalités (Users Stories)****

### Gestion des compétences 

Dans la méthodologie de l'APC l'apprenant a des compétences "visées par ma formation actuelle" et des compétences dites complémentaires. Les premières font l'objet d'une évaluation et d'un suivi par les enseignants, il doit les développer et réussir à atteindre un niveau satisfaisant. 
Les compétences complémentaires, qui sont laissées à la discrétion de l'étudiant, sont quant à elles gérées dans l'entrée menu "Construire mon projet de vie" et sont également rattachées cette EPIC. 

**Compétences APC**

Les compétences APC sont gérées dans l'entrée du menu "Réussir ma formation" puis dans le sous menu "mes compétences".
 
Origine de la donnée : alimentation automatique depuis le SI Scolarité ou alimentation manuelle par un autre profil établissement (ex: Enseignant, Ingénieur pédagogique etc.) 

RG : Seules les compétences rattachées aux formations travaillées en APC pour lesquelles l'apprenant a une inscription pédagogique active sont présentes dans ce sous-menu ET disposant d'une période en cours ou terminées sont visibles dans COFOLIO

RG : Les compétences rattachées aux formations travaillées en APC pour lesquelles l'apprenant a une inscription pédagogique inactive/terminée sont présentes dans le sous-menu "toutes mes compétences" dans l'onglet "mes compétences vérifiées"

RG : Un apprenant peut avoir plusieurs inscriptions pédagogiques actives et suivre plusieurs formations auquel cas pour chaque formation il aura une liste des compétences travaillées. 

RG : Dans le cas où les formations sont des établissements différents de l'ESR COFOLIO consolide les informations de façon transparente.

Eléments caractéristiques d'une compétence APC : 

Les attributs d'une compétence : 
- un rattachement à une formation (provenance SI Scolarité)
- un titre | Taille du champs : 80 caractères espaces inclus 
- des critères d'évaluation | Nombre minimum : 1| Nombre maximum : 10 | Taille du champs : 140 caractères espaces inclus
- des familles de situations à rencontrer  | Nombre minimum : 1| Nombre maximum : 10 | Taille du champs : 140 caractères espaces inclus
- des niveaux de compétence | Nombre minimum : 1| Nombre maximum : 5| Taille du champs : 140 caractères espaces inclus

 
Les attributs d'un niveau de compétence sont : 
- Une période (date et heure de début et date et heure de fin)
- Une cardinalité : un niveau de compétence est exclusif et relatif (les niveaux sont définis de façon numérique de 1 à 5)
- Un ensemble d'activité de mise en situation (le nombre d'activités liées à un niveau de compétence n'est pas limité)
- Des apprentissages principaux travaillés dans le niveau (le nombre d'apprentissages principaux liés à un niveau de compétence n'est pas limité)
- un statut : un statut est exclusif et évolutif. La liste des statuts possibles : 
 - en cours d'acquisition : statut par défaut d'une compétence affichée dans l'IHM
 - Soumis pour évaluation  : statut déclenché de 3 façons 1 - par l'utilisateur apprenant qui soumet avant la date d'évaluation ses productions 2- par l'enseignant manuellement 3- automatiquement sur la base d'une fin de période atteinte.
 - non validé : statut déclenché manuellement par un utilisateur enseignant autorisé
 - validé: statut déclenché manuellement par un utilisateur enseignant autorisé
- une évaluation apposée par l'équipe pédagogique (les formats d'évaluation sont définis par les enseignants) : une évaluation quantitative (sur 10, 20, ou 100, l'échelle est personnalisable par les enseignants) accompagnée d'un commentaire d'appréciation ou qualitative ("insuffisant", "à améliorer", "satisfaisant", "très satisfaisant", "excellent)
- une auto-évaluation apposée par l'utilisateur apprenant: son format correspond au même format choisi par l'enseignant
- une ou plusieurs évaluation(s) apposée(s) par des utilisateurs tiers interne(s) à l'établissement(pairs apprenants) ou externe(s) (maitre d'apprentissage) : son format correspond au même format choisi par l'enseignant
- des enseignements associés et traités dans d'autres SI
- des traces | Nombre minimum : 0| Nombre maximum : 30| 
- une ou plusieurs analyses réflexives | Nombre minimum : 0| Nombre maximum : 30| 

Par abus de langage souvent il peut être fait mention d'une compétence au lieu du niveau de compétence. Les deux objets existants dans COFOLIO la vigilance est de mise. 

**Compétences déclarées**

Les compétences déclarées sont gérées dans l'entrée du menu "Construire mon projet de vie" puis dans le sous menu "toutes mes compétences" dans l'onglet "mes compétences et badges déclarés" 

Origine de la donnée : import via les référentiels COFOLIO et/ou établissement disponibles

Liste des référentiels COFOLIO : 
- ROME 4.0 (via API)
- Compétences psycho-sociales (à valider avec le GT COFOLIO Projet de vie) (intégration à venir) 
- Compétences à s'orienter (Collège) (intégration à venir) 
- Compétences à s'orienter (Lycée) (intégration à venir) 
- Compétences du XXIe Siècle (intégration à venir) 
https://www.onisep.fr/avenir-s/accompagner-les-eleves/ressources/encourager-vos-eleves-a-decouvrir-les-competences-a-s-orienter-et-du-xxi-siecle

RG : Pour chaque compétence ajoutée l'apprenant peut s'autopositionner via une échelle personnalisable par les établissements. COFOLIO propose une échelle par défaut.

Les attributs d'une compétence varient d'un référentiel à l'autre. 

Attributs affichés d'une compétences ROME 4.0  : 
- L'enjeu 
- L'objectif
- La macro-compétence de rattachement 
- Le titre de la compétence
- L'appartenance au ROME 4.0 (badge présent) 

**Tableau récapitulatif des fonctionnalités fines relatives à la gestion des niveaux de compétences APC et des compétences déclarées** 

<!-- US_TABLE_START_4 -->
#### Tableau de fonctionnalités de l'épic : **[[EPIC][MVP] Gestion des compétences de la formation](https://github.com/avenirs-esr/AVENIRS-Project/issues/4)**

*Légende :* ✅ Terminé · 🏁 En Recette · ⏳ En cours/Review · 📝 À faire · ❌ Won’t do

| Profil | US | Sprint | État | Mise à jour |
|---|---|:--:|:--:|---|
| Apprenant | [Ajouter une trace depuis la page évaluation d'un niveau de compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/513) | — | 📝 |  |
| Apprenant | [Associer une activité de "Construire mon projet de vie" depuis le détail d'une compétence déclarée](https://github.com/avenirs-esr/AVENIRS-Project/issues/1078) | Sprint 11 | ✅ |  |
| Apprenant | [Consulter l’appréciation finale hors Cofolio depuis la page évaluation d’un niveau de compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/529) | — | 📝 |  |
| Apprenant | [Consulter la composition du jury d'évaluation depuis la page évaluation d'un niveau de compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/515) | — | 📝 |  |
| Apprenant | [Consulter la grille d’évaluation depuis la page évaluation d’un niveau de compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/531) | — | 📝 |  |
| Apprenant | [Consulter la liste exhaustive des compétences visées par mes formations actuelles](https://github.com/avenirs-esr/AVENIRS-Project/issues/11) | Sprint 2 | 🏁 |  |
| Apprenant | [Consulter la page d'un niveau de compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/481) | — | 📝 |  |
| Apprenant | [Consulter la page évaluation d'une compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/508) | — | 📝 |  |
| Apprenant | [Consulter la page progression d’une compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/532) | — | 📝 |  |
| Apprenant | [Consulter le commentaire du jury depuis la page évaluation d’un niveau de compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/525) | — | 📝 |  |
| Apprenant | [Consulter le détail d'une compétence visées par une formation passée](https://github.com/avenirs-esr/AVENIRS-Project/issues/387) | — | 📝 |  |
| Apprenant | [Consulter le nombre d'activités de mise en situation rencontrées depuis l'encart "Ma progression dans les niveaux"](https://github.com/avenirs-esr/AVENIRS-Project/issues/468) | — | 📝 |  |
| Apprenant | [Consulter le nombre d'AMS associées à un niveau de compétence depuis la liste exhaustive des compétences visées par mes formations actuelles ou passées](https://github.com/avenirs-esr/AVENIRS-Project/issues/398) | — | 📝 |  |
| Apprenant | [Consulter le nombre de familles de situations rencontrées depuis l'encart "Ma progression dans les niveaux"](https://github.com/avenirs-esr/AVENIRS-Project/issues/469) | — | 📝 |  |
| Apprenant | [Consulter le nombre de traces associées à un niveau de compétence depuis la liste exhaustive des compétences visées par mes formations actuelles ou passées](https://github.com/avenirs-esr/AVENIRS-Project/issues/397) | — | 📝 |  |
| Apprenant | [Consulter le nombre de traces déposées depuis l'encart "Ma progression dans les niveaux"](https://github.com/avenirs-esr/AVENIRS-Project/issues/475) | — | 📝 |  |
| Apprenant | [Consulter le nombre total de niveaux de compétence depuis la liste exhaustive des compétences visées par mes formations actuelles ou passées](https://github.com/avenirs-esr/AVENIRS-Project/issues/399) | — | 📝 |  |
| Apprenant | [Consulter le statut d'un niveau de compétence depuis la page niveau d'une compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/464) | — | 📝 |  |
| Apprenant | [Consulter le statut d'un niveau de compétence terminé depuis la liste exhaustive des compétences visées par mes formations actuelles ou passées](https://github.com/avenirs-esr/AVENIRS-Project/issues/396) | — | 📝 |  |
| Apprenant | [Consulter le statut d'une AMS depuis une page niveau de compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/496) | — | 📝 |  |
| Apprenant | [Consulter le statut de l'évaluation d'un niveau de compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/509) | — | 📝 |  |
| Apprenant | [Consulter les AMS depuis la page d'un niveau de compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/495) | — | 📝 |  |
| Apprenant | [Consulter les associations d'une AMS depuis la page d'un niveau de compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/498) | — | 📝 |  |
| Apprenant | [Consulter les attendus depuis une page compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/462) | — | 📝 |  |
| Apprenant | [Consulter les autres échéances d'une AMS depuis la page d'un niveau de compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/501) | — | 📝 |  |
| Apprenant | [Consulter les commentaires laissés par les membres du jury dans Cofolio depuis la page évaluation d’un niveau de compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/528) | — | 📝 |  |
| Apprenant | [Consulter les commentaires laissés par les membres du jury hors Cofolio depuis la page évaluation d’un niveau de compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/530) | — | 📝 |  |
| Apprenant | [Consulter les dates clés de mon évaluation finale depuis la page d'un niveau de compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/499) | — | 📝 |  |
| Apprenant | [Consulter les dates clés des évaluations d'AMS depuis la page d'un niveau de compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/500) | — | 📝 |  |
| Apprenant | [Consulter les documents déposés par le jury depuis la page évaluation d’un niveau de compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/526) | — | 📝 |  |
| Apprenant | [Consulter les éléments associés d'une compétence déclarée](https://github.com/avenirs-esr/AVENIRS-Project/issues/1076) | Sprint 11 | 🏁 |  |
| Apprenant | [Consulter les enseignements associés depuis une page niveau de compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/502) | — | 📝 |  |
| Apprenant | [Consulter les rendus depuis l'encart "Ma progression dans les niveaux"](https://github.com/avenirs-esr/AVENIRS-Project/issues/466) | — | 📝 |  |
| Apprenant | [Consulter les traces déposées depuis une page niveau de compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/503) | — | 📝 |  |
| Apprenant | [Consulter ma progression dans les niveaux d'une compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/465) | — | 📝 |  |
| Apprenant | [Consulter ma sélection de traces pertinentes depuis la page évaluation d'un niveau de compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/511) | — | 📝 |  |
| Apprenant | [Consulter mes apprentissages principaux depuis l'encart "Ma progression dans les niveaux"](https://github.com/avenirs-esr/AVENIRS-Project/issues/467) | — | 📝 |  |
| Apprenant | [Consulter mes apprentissages principaux depuis la page niveau d'une compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/483) | — | 📝 |  |
| Apprenant | [Consulter mes résultats depuis la page évaluation d’un niveau de compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/527) | — | 📝 |  |
| Apprenant | [Démontrer mon niveau de compétence via l'analyse réflexive](https://github.com/avenirs-esr/AVENIRS-Project/issues/514) | — | 📝 |  |
| Apprenant | [Filtrer mes compétences](https://github.com/avenirs-esr/AVENIRS-Project/issues/155) | Sprint 3 | ✅ |  |
| Apprenant | [Gérer les associations d'une compétence déclarée](https://github.com/avenirs-esr/AVENIRS-Project/issues/703) | Sprint 6 | ✅ |  |
| Apprenant | [M'auto-évaluer dans un niveau de compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/316) | — | 📝 |  |
| Apprenant | [Rechercher une compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/157) | — | 📝 |  |
| Apprenant | [Supprimer une compétence déclarée](https://github.com/avenirs-esr/AVENIRS-Project/issues/17) | Sprint 8 | ✅ |  |
| Apprenant | [Widget "Les compétences visées par ma formation"](https://github.com/avenirs-esr/AVENIRS-Project/issues/71) | Sprint 2 | 🏁 |  |
<!-- US_TABLE_END_4 -->


### Gestion des Activités

Activités de Mise en situation (AMS):
Dans la méthodologie de l'APC l'apprenant développe ses compétences "visées par ma formation actuelle" à travers des Mises en situation, ou AMS (terme générique). Ces mises en situation sont prévues dans l'offre de formation. Elles peuvent être réalisées et encadrées par des enseignants (comme les Situation d'Apprentissage et d'évaluation, SAé - par exemple) ou par un enseignant et un professionnel externe à l'établissement (comme une Situation d'Apprentissage Professionnel, SAP - aussi plus communément appelée "stage en milieu professionnel"). 
Les AMS sont travaillées seul ou en groupe. Le groupe peut être déterminé par l'enseignant ou autoformé par les apprenants. 
Dans le cas où les AMS sont travaillées en groupe il est important que chaque apprenant ait les moyens de valoriser sa contribution personnelle au travail collectif. Le dépôt des preuves et l'évaluation étant individuels.
Les AMS sont gérées dans l'entrée "Réussir ma formation". 

Origine de la donnée : alimentation automatique depuis le SI Scolarité ou alimentation manuelle par un autre profil établissement (ex: Enseignant, Ingénieur pédagogique etc.) 

RG : Seules les AMS rattachées aux niveaux de compétences des formations travaillées en APC pour lesquelles l'apprenant a une inscription pédagogique active sont présentes dans ce sous-menu.

RG : Un apprenant peut avoir plusieurs inscriptions pédagogiques actives et suivre plusieurs formations auquel cas pour chaque formation il aura une liste des AMS travaillées. 

RG : Dans le cas où les AMS sont rattachées à des établissements différents de l'ESR, COFOLIO consolide les informations de façon transparente.

Eléments caractéristiques d'une AMS en APC : 

Les attributs d'une AMS : 
- un titre | Taille du champs : 80 caractères espaces inclus
- un descriptif | Taille du champs : 400 caractères espaces inclus
- des éléments associés : pièce jointe de format variable | Nombre minimum : 0| Nombre maximum : 30
- des critères d'évaluation | Nombre minimum : 1| Nombre maximum : 10 | Taille du champs : 140 caractères espaces inclus
- un ou plusieurs familles de situations rencontrées  | Nombre minimum : 1| Nombre maximum : 10 | Taille du champs : 140 caractères espaces inclus
- un ou plusieurs niveaux de compétence liés | Nombre minimum : 1| Nombre maximum : 5| Taille du champs : 140 caractères espaces inclus
- Une période (date et heure de début et date et heure de fin); la date et l'heure de fin constituent la "date butoir" 
- Un ensemble d'activités : il s'agit d'un découpage de l'AMS. La fonctionnalité est décrite plus bas. | Nombre minimum : 0| Nombre maximum : 10 
- Des apprentissages principaux travaillés dans l'AMS : il s'agit de tout ou partie des apprentissages principaux rattachés aux compétences liées à l'AMS. 
- un statut : un statut est exclusif et évolutif. La liste des statuts possibles : 
 - non initiée : statut par défaut d'une AMS présente sur l'IHM
 - en cours :   statut déclenché de 2 façons. 1- automatiquement, car la période est en cours (i.e. la date de début est passée) 2 - Si l'apprenant renseigne des éléments dans l'AMS.
 - soumise : statut déclenché de 3 façons: 1 - par l'utilisateur apprenant qui soumet avant la date d'évaluation ses productions 2- par l'enseignant manuellement 3- automatiquement sur la base d'une fin de période atteinte.
 - terminée : statut déclenché de 2 façons : 1 - automatiquement car la période est finie (i.e. la date de fin est passée) 2 - Si tous les résultats pour tous les niveaux de compétences sont publiés par les enseignants. 
- des traces | Nombre minimum : 0| Nombre maximum : 30| 
- une ou plusieurs analyses réflexives | Nombre minimum : 0| Nombre maximum : 30| 

**[- une évaluation apposée par l'équipe pédagogique (les formats d'évaluation sont définis par les enseignants) : une évaluation quantitative (sur 10, 20, ou 100, l'échelle est personnalisable par les enseignants) accompagnée d'un commentaire d'appréciation ou qualitative ("insuffisant", "à améliorer", "satisfaisant", "très satisfaisant", "excellent)
- une auto-évaluation apposée par l'utilisateur apprenant: son format correspond au même format choisi par l'enseignant
- une ou plusieurs évaluation(s) apposée(s) par des utilisateurs tiers interne(s) à l'établissement(pairs apprenants) ou externe(s) (maitre d'apprentissage) : son format correspond au même format choisi par l'enseignant] A discuter TSO : je pense qu'il faut enlever ceci et partir du principe qu'il s'agit "d'un accès contextualisée" pour apposer UNE évaluation liée à un niveau de compétence, et du coup il manque une partie dans les pages compétences "les résultats dans les AMS" je pense]**

Une AMS n'est pas évaluée en tant que telle. Les enseignants évaluent les niveaux de compétence à travers de ces dernières. 

Précisions sur le fonctionnement des "activités" à l'intérieur de l'"activité de mise en situation" 
Pour chaque AMS, les activités peuvent être prévues pour être réalisées de façon séquentielle par l'enseignant (i.e. il faut avoir terminé la première activité pour accéder à la seconde) ou pas. 

Les attributs d'une activité (au sein d'une AMS) : 
- Un titre long  | Taille du champs : 80 caractères espaces inclus
- Un titre court  | Taille du champs : 40 caractères espaces inclus
- une consigne | Taille du champs : 400 caractères espaces inclus
- une cardinalité (optionnel) 
- des pièces jointes ajoutées par l'enseignant  | Nombre minimum : 0| Nombre maximum : 10
- un ou plusieurs niveaux de compétence lié(s) : il s'agit de tout ou partie des niveaux de compétence rattachés à l'AMS. | Nombre minimum : 1| Nombre maximum : le nombre de niveaux de compétence travaillé dans l'AMS.
- un ou plusieurs apprentissages principaux par niveau de compétence concernés par l'activité en particulier : il s'agit de tout ou partie des apprentissages principaux liés aux niveaux de compétence rattachés à l'AMS | Nombre minimum : 1| Nombre maximum : le nombre d'apprentissage principaux d'un niveaux de compétence travaillé dans l'AMS.
- des traces déposées par l'apprenant dans le cadre de l'activité en question | Nombre minimum : 0| Nombre maximum : 10
- des commentaires enseignant | Taille du champs : 400 caractères espaces inclus

Activités du Projet de vie:

_A rédiger_

**Tableau récapitulatif des fonctionnalités fines relatives à la gestion des Activités de Mises en Situations (AMS)** 

<!-- US_TABLE_START_6 -->
#### Tableau de fonctionnalités de l'épic : **[[EPIC][MVP] Gestion des Activités](https://github.com/avenirs-esr/AVENIRS-Project/issues/6)**

*Légende :* ✅ Terminé · 🏁 En Recette · ⏳ En cours/Review · 📝 À faire · ❌ Won’t do

| Profil | US | Sprint | État | Mise à jour |
|---|---|:--:|:--:|---|
| Apprenant | [[Evol#960] : Afficher un texte enrichi pour la description d'une activité](https://github.com/avenirs-esr/AVENIRS-Project/issues/1431) | Sprint 11 | ✅ |  |
| Apprenant | [Ajouter une activité à ma bibliothèque d’activités dans "Construire mon projet de vie"](https://github.com/avenirs-esr/AVENIRS-Project/issues/1018) | — | 📝 |  |
| Apprenant | [Ajouter une période de réalisation personnelle lors de l'inscription à une activité dans Construire mon projet de vie](https://github.com/avenirs-esr/AVENIRS-Project/issues/1036) | Sprint 10 | ✅ |  |
| Apprenant | [Associer une compétence déclarée depuis le détail de son activité](https://github.com/avenirs-esr/AVENIRS-Project/issues/1100) | Sprint 11 | 📝 |  |
| Apprenant | [Associer une trace à mon activité de "Construire mon projet de vie" depuis le détail de l'activité](https://github.com/avenirs-esr/AVENIRS-Project/issues/1099) | Sprint 10 | ✅ |  |
| Apprenant | [Consulter la liste exhaustive de "Ma bibliothèque d'activité"](https://github.com/avenirs-esr/AVENIRS-Project/issues/1066) | Sprint 9 | ✅ |  |
| Apprenant | [Consulter la liste exhaustive de "Toutes les activités disponibles" dans "Construire mon projet de vie"](https://github.com/avenirs-esr/AVENIRS-Project/issues/959) | Sprint 9 | ✅ |  |
| Apprenant | [Consulter la liste exhaustive des AMS liées à ma ou mes formation(s) actuelle(s)](https://github.com/avenirs-esr/AVENIRS-Project/issues/200) | Sprint 2 | 🏁 |  |
| Apprenant | [Consulter la page de présentation d'une activité](https://github.com/avenirs-esr/AVENIRS-Project/issues/1027) | Sprint 9 | ✅ |  |
| Apprenant | [Consulter le détail d'une activité ](https://github.com/avenirs-esr/AVENIRS-Project/issues/960) | Sprint 9 | ✅ |  |
| Apprenant | [Consulter le détail d'une AMS](https://github.com/avenirs-esr/AVENIRS-Project/issues/41) | — | 📝 |  |
| Apprenant | [Consulter le détail d'une sous activité dans "Mes activités" de "Construire mon projet de vie"](https://github.com/avenirs-esr/AVENIRS-Project/issues/961) | Sprint 18 | 📝 |  |
| Apprenant | [Consulter le détail du suivi d’activité par compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/204) | — | 📝 |  |
| Apprenant | [Consulter le niveau de compétence associé à une AMS ](https://github.com/avenirs-esr/AVENIRS-Project/issues/22) | — | 📝 |  |
| Apprenant | [Consulter le nombre de traces associées possible dans une activité de "Construire mon projet de vie"](https://github.com/avenirs-esr/AVENIRS-Project/issues/1607) | Sprint 14 | ✅ |  |
| Apprenant | [Consulter les compétences visées dans le cadre d'une AMS](https://github.com/avenirs-esr/AVENIRS-Project/issues/357) | — | 📝 |  |
| Apprenant | [Consulter les éléments associés à une activité dans "Construire mon projet de vie"](https://github.com/avenirs-esr/AVENIRS-Project/issues/975) | Sprint 10 | ✅ |  |
| Apprenant | [Consulter mes prochains rendus depuis le planning de mes AMS](https://github.com/avenirs-esr/AVENIRS-Project/issues/197) | — | 📝 |  |
| Apprenant | [Consulter toutes les activités disponibles dans "Construire mon projet de vie"](https://github.com/avenirs-esr/AVENIRS-Project/issues/964) | — | 📝 |  |
| Apprenant | [Démontrer ma compétence via la justification des résultats et de la démarche dans une AMS](https://github.com/avenirs-esr/AVENIRS-Project/issues/27) | — | 📝 |  |
| Apprenant | [Déposer une trace dans une activité de "Construire mon projet de vie"](https://github.com/avenirs-esr/AVENIRS-Project/issues/1095) | — | 📝 |  |
| Apprenant | [Filtrer mes AMS](https://github.com/avenirs-esr/AVENIRS-Project/issues/158) | — | 📝 |  |
| Apprenant | [Gérer une sous activité dans "Construire mon projet de vie"](https://github.com/avenirs-esr/AVENIRS-Project/issues/974) | Sprint 19 | 📝 |  |
| Apprenant | [M'inscrire à une activité dans "Construire mon projet de vie"](https://github.com/avenirs-esr/AVENIRS-Project/issues/979) | Sprint 9 | ✅ |  |
| Apprenant | [Marquer une sous-activité comme terminée](https://github.com/avenirs-esr/AVENIRS-Project/issues/1022) | — | 📝 |  |
| Apprenant | [Modifier les dates de début et fin d'une activité de "Construire mon projet de vie"](https://github.com/avenirs-esr/AVENIRS-Project/issues/978) | Sprint 10 | ✅ |  |
| Apprenant | [Modifier une activité publiée (avec inscrits)](https://github.com/avenirs-esr/AVENIRS-Project/issues/1846) | Sprint 14 | 🏁 |  |
| Apprenant | [Modifier une sous activité de "Mes activités" dans "Construire mon projet de vie"](https://github.com/avenirs-esr/AVENIRS-Project/issues/977) | Sprint 19 | 📝 |  |
| Apprenant | [Naviguer à l'intérieur de mon activité via le menu latéral](https://github.com/avenirs-esr/AVENIRS-Project/issues/972) | — | 📝 |  |
| Apprenant | [Naviguer d'une activité à une autre depuis la page de présentation d'une activité dans "Construire mon projet de vie"](https://github.com/avenirs-esr/AVENIRS-Project/issues/1039) | — | 📝 |  |
| Apprenant | [Naviguer dans "Toutes les activités disponibles"  via le menu latéral des présentations d'activités dans "Construire mon projet de vie"](https://github.com/avenirs-esr/AVENIRS-Project/issues/980) | Sprint 9 | ✅ |  |
| Apprenant | [Naviguer sur la page "Mes activités" dans "Construire mon Projet de vie"](https://github.com/avenirs-esr/AVENIRS-Project/issues/958) | Sprint 9 | ✅ |  |
| Apprenant | [Notifier les apprenants inscrits qu’une activité a été modifiée](https://github.com/avenirs-esr/AVENIRS-Project/issues/1847) | Sprint 14 | 🏁 |  |
| Apprenant | [Renseigner ma prise de recul de mon activité dans "Construire mon projet de vie"](https://github.com/avenirs-esr/AVENIRS-Project/issues/981) | Sprint 10 | ✅ |  |
| Apprenant | [Se désinscrire d'une activité dans "Construire mon projet de vie"](https://github.com/avenirs-esr/AVENIRS-Project/issues/973) | Sprint 9 | 📝 |  |
| Apprenant | [Supprimer une ou plusieurs association(s) depuis le détail d'une activité de "Construire mon projet de vie"](https://github.com/avenirs-esr/AVENIRS-Project/issues/1101) | Sprint 10 | 📝 |  |
| Apprenant | [Télécharger le contenu de son AMS](https://github.com/avenirs-esr/AVENIRS-Project/issues/361) | — | 📝 |  |
| Apprenant | [Télécharger mon activité dans "Construire mon projet de vie"](https://github.com/avenirs-esr/AVENIRS-Project/issues/963) | — | 📝 |  |
| Apprenant | [Terminer une activité dans "Construire mon projet de vie'](https://github.com/avenirs-esr/AVENIRS-Project/issues/1062) | Sprint 10 | 📝 |  |
| Apprenant | [Trier mes AMS](https://github.com/avenirs-esr/AVENIRS-Project/issues/159) | — | 📝 |  |
| Apprenant | [Widget "Consulter mes dernières AMS" accéder à toutes mes AMS](https://github.com/avenirs-esr/AVENIRS-Project/issues/174) | — | 📝 |  |
| Apprenant | [Widget "Consulter mes dernières AMS"](https://github.com/avenirs-esr/AVENIRS-Project/issues/162) | — | 📝 |  |
<!-- US_TABLE_END_6 -->


### Gestion des traces

Dans la méthodologie de l'APC la notion de trace est fondamentale. Produite dans le cadre d'une activité de mise en situation ou lors d'une expérience professionnelle, personnelle (gérées dans l'entrée "construire mon projet de vie") ; il s'agit de tout document qui peut attester du développement d’une compétence. Mobilisée pour l'évaluation d'un niveau de compétence (directement ou indirectement - à travers une justification réflexive-) une trace devient une preuve. 
Une trace n'a pas de valeur en tant que telle. Sa valeur est créée par son association à un niveau de compétence au travers d'une AMS, d'une justification réflexive, d'une compétence déclarée (projet de vie) ou d'une expérience professionnelle ou personnelle (projet de vie).
Les traces sont gérées dans l'entrée "Mes outils".

Origine de la donnée : alimentation manuelle par un profil apprenant

RG : Tout document servant de trace doit pouvoir être accueilli sur COFOLIO en stockage direct ou indirect (ex : lien de redirection) 

RG : L'apprenant ne peut enregistrer, avec association à un objet de l'APC (compétences APC, mise en situation), que des traces pour lesquelles il déclare qu'elles sont "authentiques et personnelles. (TSO : règle de gestion à vérifier car dans la mesure où un badge, une recommandation ou toute autre document peut être utilisé comme trace alors il faut peut être enlever le blocage d'enregistrement si la production n'est pas authentique et personnelle) 

RG : Toutes traces non associées est automatiquement supprimée au bout de 3 mois (délai modifiable).

RG : l'apprenant ne peut supprimer une trace qui est associée à une AMS  dont le statut est "soumise" ou "terminée" 

RG : l'apprenant ne peut supprimer une trace qui est associée à un niveau de compétence dont le statut est "soumise pour évaluation", "validée" ou "non validé" 

Eléments caractéristiques d'une trace : 
- un titre| Taille du champs : 80 caractères espaces inclus
- une version : identifiant technique non visible de l'utilisateur
- un format **[Est-ce qu'on prévoit de pouvoir de faire une recherche par type de format?]
- une note personnelle (visible uniquement de l'apprenant)| Taille du champs : 200 caractères espaces inclus
- des déclarations : d'authenticité, de possession (individuelle ou en groupe), d'utilisation de l'intelligence artificielle | Champs : toggle ON/OFF
- un élément ajouté par l'apprenant constitutif de la trace| Nombre minimum : 1 |Formats possible **[A compléter par équipe tech]**
- des associations à des éléments APC (niveaux de compétence, AMS) **[à voir avec métier / Polytech : EST-CE QU'ON DOIT POUVOIR ASSOCIER à UN APPRENTISSAGE PCPAL?]**
- des associations à des éléments du projet de vie (compétences complémentaires, expériences personnelles) 
- des tags (optionnel) 
- un statut: 
  - Non associé
  - Associé à un élément du projet de vie 
  - Associé à un élément APC 

A noter : La trace est un élément central de l'évaluation. Il peut demander des feedbacks à son enseignant, ses pairs. Il peut être amené à modifier sa trace alors même qu'elle est mobilisée dans une AMS ou une justification réflexive dont le statut est "soumis pour évaluation" ou "terminée" car il souhaite la mobiliser ailleurs. Il y a donc un système de gestion des versions qui est mis en place. 

Gestion des versions de la trace : 
Toutes les traces associées à un élément soumis pour évaluation ou pour lequel l'évaluation est terminée ne peuvent être modifiées. Lors du passage de la trace à l'un de ces états le système génère une copie figé de la trace. La trace initiale reste modifiable. Evitant ainsi des problématiques de fraude, ou de mauvais usage des traces. **[A REFLECHIR A COMMENT ON MATERIALISE CA EN TERME D'UI DANS LA BIBLIOTHEQUE]**

**Tableau récapitulatif des fonctionnalités fines relatives à la gestion des niveaux de compétences APC** 


<!-- US_TABLE_START_5 -->
#### Tableau de fonctionnalités de l'épic : **[[EPIC][MVP] Gestion des traces et des documents](https://github.com/avenirs-esr/AVENIRS-Project/issues/5)**

*Légende :* ✅ Terminé · 🏁 En Recette · ⏳ En cours/Review · 📝 À faire · ❌ Won’t do

| Profil | US | Sprint | État | Mise à jour |
|---|---|:--:|:--:|---|
| Apprenant | [[EVOL#15] : Modifier une trace (de type fichier ou lien)](https://github.com/avenirs-esr/AVENIRS-Project/issues/1181) | Sprint 13 | ✅ |  |
| Apprenant | [[EVOL#212] Consulter les éléments associés dans le détail d'une trace](https://github.com/avenirs-esr/AVENIRS-Project/issues/1155) | Sprint 10 | ✅ |  |
| Apprenant | [Ajouter une trace de type lien](https://github.com/avenirs-esr/AVENIRS-Project/issues/1080) | Sprint 11 | ✅ |  |
| Apprenant | [Ajouter une trace depuis la page activité d’une AMS](https://github.com/avenirs-esr/AVENIRS-Project/issues/196) | — | 📝 |  |
| Apprenant | [Ajouter une trace depuis une page niveau de compétence](https://github.com/avenirs-esr/AVENIRS-Project/issues/195) | — | 📝 |  |
| Apprenant | [Ajouter une trace](https://github.com/avenirs-esr/AVENIRS-Project/issues/13) | Sprint 3 | 🏁 |  |
| Apprenant | [Associer un élément à une trace lors de son ajout](https://github.com/avenirs-esr/AVENIRS-Project/issues/1156) | Sprint 11 | 🏁 |  |
| Apprenant | [Associer une activité de "Construire mon projet de vie" à ma trace depuis le détail d'une trace](https://github.com/avenirs-esr/AVENIRS-Project/issues/1081) | Sprint 10 | ✅ |  |
| Apprenant | [Associer une compétence déclarée à une trace depuis le détail d'une trace](https://github.com/avenirs-esr/AVENIRS-Project/issues/1154) | Sprint 11 | 🏁 |  |
| Apprenant | [Associer une trace à un niveau de compétence depuis la bibliothèque de traces](https://github.com/avenirs-esr/AVENIRS-Project/issues/212) | Sprint 5 | ✅ |  |
| Apprenant | [Associer une trace à une AMS depuis la bibliothèque de traces associées](https://github.com/avenirs-esr/AVENIRS-Project/issues/211) | — | 📝 |  |
| Apprenant | [Associer une trace à une AMS depuis la bibliothèque des traces non associées](https://github.com/avenirs-esr/AVENIRS-Project/issues/311) | — | 📝 |  |
| Apprenant | [Associer une trace à une expérience déclarée depuis le détail d'une trace](https://github.com/avenirs-esr/AVENIRS-Project/issues/1082) | Sprint 11 | 🏁 |  |
| Apprenant | [Choisir le nombre d’AMS affichées par page](https://github.com/avenirs-esr/AVENIRS-Project/issues/198) | Sprint 2 | 🏁 |  |
| Apprenant | [Choisir le nombre de traces non associées affichées par page](https://github.com/avenirs-esr/AVENIRS-Project/issues/222) | Sprint 2 | ✅ |  |
| Apprenant | [Consulter la liste exhaustive de mes traces associées](https://github.com/avenirs-esr/AVENIRS-Project/issues/223) | Sprint 5 | ✅ |  |
| Apprenant | [Consulter la liste exhaustive de mes traces non associées](https://github.com/avenirs-esr/AVENIRS-Project/issues/224) | Sprint 2 | ✅ |  |
| Apprenant | [Consulter le détail de la trace](https://github.com/avenirs-esr/AVENIRS-Project/issues/40) | Sprint 5 | ✅ |  |
| Apprenant | [Consulter le tag "projet de vie" dans le détail d'une trace](https://github.com/avenirs-esr/AVENIRS-Project/issues/231) | — | 📝 |  |
| Apprenant | [Consulter une trace de type lien](https://github.com/avenirs-esr/AVENIRS-Project/issues/1429) | Sprint 11 | ✅ |  |
| Apprenant | [Déclarer l'authenticité de ma trace](https://github.com/avenirs-esr/AVENIRS-Project/issues/405) | Sprint 3 | ✅ |  |
| Apprenant | [Déclarer l'usage de l'IA](https://github.com/avenirs-esr/AVENIRS-Project/issues/407) | Sprint 3 | ✅ |  |
| Apprenant | [Déclarer une production de groupe](https://github.com/avenirs-esr/AVENIRS-Project/issues/406) | Sprint 3 | ✅ |  |
| Apprenant | [Modifier une trace](https://github.com/avenirs-esr/AVENIRS-Project/issues/15) | Sprint 5 | ✅ |  |
| Apprenant | [Rechercher une trace](https://github.com/avenirs-esr/AVENIRS-Project/issues/151) | Sprint 5 | ✅ |  |
| Apprenant | [Rédiger un commentaire de trace dans une zone de texte dédiée](https://github.com/avenirs-esr/AVENIRS-Project/issues/404) | Sprint 3 | ✅ |  |
| Apprenant | [Supprimer une trace associée sur action utilisateur](https://github.com/avenirs-esr/AVENIRS-Project/issues/266) | Sprint 13 | ✅ |  |
| Apprenant | [Supprimer une trace non associée sur action utilisateur](https://github.com/avenirs-esr/AVENIRS-Project/issues/19) | Sprint 3 | ✅ |  |
| Apprenant | [Supprimer une/des association(s) d'activité(s) depuis le détail d'une trace](https://github.com/avenirs-esr/AVENIRS-Project/issues/1178) | Sprint 10 | ✅ |  |
| Apprenant | [Supprimer une/des associations de compétence(s) déclarée(s) depuis le détail d'une trace](https://github.com/avenirs-esr/AVENIRS-Project/issues/1083) | Sprint 10 | ✅ |  |
| Apprenant | [Télécharger un document joint](https://github.com/avenirs-esr/AVENIRS-Project/issues/749) | — | 📝 |  |
| Apprenant | [Télécharger une trace](https://github.com/avenirs-esr/AVENIRS-Project/issues/865) | Sprint 11 | ✅ |  |
| Apprenant | [Trier mes traces associées](https://github.com/avenirs-esr/AVENIRS-Project/issues/150) | — | 📝 |  |
| Apprenant | [Trier mes traces non associées](https://github.com/avenirs-esr/AVENIRS-Project/issues/300) | — | 📝 |  |
| Apprenant | [Widget "Consulter mes dernières traces"](https://github.com/avenirs-esr/AVENIRS-Project/issues/125) | Sprint 1 | ✅ |  |
<!-- US_TABLE_END_5 -->

### Gestion des formations 

Pour construire son projet de vie l'apprenant aura besoin de prendre du recul sur les formations réalisées durant son parcours. Il s'agit des formations auxquelles l'utilisateur a été inscrit ou est encore inscrit. COFOLIO peut accueillir deux types de formations. Des formations "vérifiées" et des formations "déclarées" ; les premières devront être "importées" via un autre SI tandis que les secondes sont renseignées manuellement par l'utilisateur. A noter qu'il sera possible qu'une formation "déclarée" devienne "vérifiée" si l'organisme/établissement qui la propose est reconnus par l'ESR et réalise les travaux nécessaires pour se connecter à COFOLIO (ou à un intermédiaire comme Mon Compte Formation auquel COFOLIO sera connecté), l'utilisateur devra alors aller dans la section "formations vérifiées" et l'importer.

**Formations vérifiées** 

Origine de la donnée : importer depuis un ou plusieurs SI externe

RG : Il n'est pas possible d'ajouter d'éléments manuellement dans cette section (à voir avec le GT COFOLIO si une zone de commentaire / note personnelle doit tout de même être ajoutée + possibilité de mettre une PJ pour mettre un diplôme ?) 

Attributs d'une formation vérifiée
- un titre | Taille du champs : 80 caractères espaces inclus
- des niveaux (facultatif) | Nombre minimum : 1| Nombre maximum : 5
- des niveaux de compétence (facultatif) | Nombre minimum : 1| Nombre maximum : 5
- une période (date et heure de début et date et heure de fin ou A VERIFIER EN FONCTION DE CE QU'IL EST POSSIBLE D'AVOIR)
- un statut : un statut est exclusif et évolutif (CAS METIER/TECHNIQUE A ETUDIER : j'ajoute une formation encadrée par un organisme de formation reconnu, la période est en cours et/ou le statut est "en cours" quelle mécanique met on en place avec le SI maitre pour que le statut soit mis à jour) 
- une évaluation (facultatif) 

RG : Il est possible pour l'apprenant d'associer des objets COFOLIO à une formation vérifiée (niveaux de compétences APC, compétences déclarées, AMS, expériences, traces, pages libres) 

**Formations déclarées** 

Origine de la donnée : Renseigner manuellement par l'utilisateur apprenant

RG : Tous les champs sont à renseigner manuellement par l'utilisateur. 

Attributs d'une formation déclarée
- un titre | Taille du champs : 80 caractères espaces inclus
- des niveaux (facultatif) | Nombre minimum : 1| Nombre maximum : 5
- des niveaux de compétence (facultatif) | Nombre minimum : 1| Nombre maximum : 5
- une période (date et heure de début et date et heure de fin ou A VERIFIER EN FONCTION DE CE QU'IL EST POSSIBLE D'AVOIR)
- un statut (champ texte libre) | Taille du champs :  30 caractères espaces inclus
- une évaluation (facultatif) 

RG : Il n'est pas possible d'enregistrer une formation déclarée : 
- sans titre
- sans période 
- sans statut

RG : Il est possible pour l'apprenant d'associer des objets COFOLIO à une formation déclarée (niveaux de compétences APC, compétences déclarées, AMS, expériences, traces, pages libres) 

#### Tableau de fonctionnalités de l'épic : **[Gestion des formations](https://github.com/avenirs-esr/AVENIRS-Project/issues/574)**

### Gestion des expériences 

Pour construire son projet de vie l'apprenant aura besoin de prendre du recul sur les expériences rencontrées durant son parcours. COFOLIO peut accueillir deux types d'expériences. Des expériences "vérifiées" et des expériences "déclarées" ; les premières devront être "importées" via un autre SI tandis que les secondes sont renseignées manuellement par l'utilisateur. A noter qu'il sera possible qu'une expérience "déclarée" devienne "vérifiée" si l'organisme qui la propose est reconnus par une instance officielle et réalise les travaux nécessaires pour se connecter à COFOLIO (ou à un intermédiaire comme Mon Compte Formation auquel COFOLIO sera connecté), l'utilisateur devra alors aller dans la section "expériences vérifiées" et l'importer.

**Expériences vérifiées** 

Origine de la donnée : importer depuis un ou plusieurs SI externe 

RG : Il n'est pas possible d'ajouter d'éléments manuellement dans cette section (à voir avec le GT COFOLIO si une zone de commentaire / note personnelle doit tout de même être ajoutée + possibilité de mettre une PJ ?) 

Attributs d'une expérience vérifiée
- un titre | Taille du champs : 80 caractères espaces inclus
- une période (date et heure de début et date et heure de fin ou A VERIFIER EN FONCTION DE CE QU'IL EST POSSIBLE D'AVOIR)
- un statut : calculé automatiquement en fonction de la période renseignée liste des statuts possibles "en cours" ; "terminée" (à vérifier avec le métier) 
- un descriptif (optionnel) - A VOIR AUTRE INFO A RECEVOIR
- une référence à contacter (nom, prénom, adresse mail)  (optionnel)  - A VOIR AUTRE INFO A RECEVOIR

RG : Il est possible pour l'apprenant d'associer des objets COFOLIO à une formation vérifiée (niveaux de compétences APC, compétences déclarées, AMS, expériences, traces, pages libres) 

**Expériences déclarées** 

Origine de la donnée : Renseigner manuellement par l'utilisateur apprenant

RG : Tous les champs sont à renseigner manuellement par l'utilisateur. 

Attributs d'une expérience déclarée
- un titre | Taille du champs : 80 caractères espaces inclus
- un statut : calculé automatiquement en fonction de la période renseignée liste des statuts possibles "en cours" ; "terminée" (à vérifier avec le métier) 
- un descriptif (optionnel) - A VOIR AUTRE INFO A RECEVOIR
- une référence à contacter (nom, prénom, adresse mail)  (optionnel)  - A VOIR AUTRE INFO A RECEVOIR

RG : Il n'est pas possible d'enregistrer une expérience déclarée : 
- sans titre
- sans période 

RG : Il est possible pour l'apprenant d'associer des objets COFOLIO à une formation vérifiée (niveaux de compétences APC, compétences déclarées, AMS, expériences, traces, pages libres) 

#### Tableau de fonctionnalités de l'épic : **[Gestion des formations](https://github.com/avenirs-esr/AVENIRS-Project/issues/574)**

### Construire son projet de vie

Ensemble des fonctionnalités du permettant l'introspection, la prise de recul concernant son "projet de vie" : mon parcours, me connaitre, mes futurs possibles, mes trajectoires, mes activités. A quelques exceptions près ce sont des fonctionnalités qui mettent à disposition des champs texte de taille limité à la libre complétion par l'utilisateur apprenant. 

#### Mon parcours

Cette fonctionnalité propose un résumé rapide du parcours de l'apprenant. En récapitulant les 3 dernières formations et les 3 dernières expériences. 

RG : "les dernières formations" sont rangées comme suit : en haut de la liste toutes celles qui sont au statut "en cours" ; classées par ordre alphabétique sur la base du "titre de la formation". Puis celles dont le statut est "terminée" et la "date de fin" est le plus récente. 

RG : "les dernières expériences" sont rangées comme suit : en haut de la liste toutes celles qui sont au statut "en cours" ; classées par ordre alphabétique sur la base du "titre de l'expérience". Puis celles dont le statut est "terminée" et la "date de fin" est le plus récente. 

Une frise chronologique est générée par le système. (A AFFINER EN FONCTION DE LA SOLUTION TECHNIQUE) 

#### Me connaître

Cette fonctionnalité propose un ensemble de rubrique sélectionnables par l'utilisateur afin de mieux se connaître. 
La liste des rubriques est évolutive. 

Origine de la donnée : Renseigner manuellement par l'utilisateur apprenant

RG : La liste des rubriques est proposée par ordre alphabétique au clic sur "ajouter une catégorie". La liste à date est composée des rubriques ci-après : 

Mes points forts 
Mes axes d'amélioration 
Mes valeurs 
Mes centres d'intérêts
Quelles villes m'attirent 

PROPOSITION A VALIDER AU GT Projet de vie ; + autres proposition AMOA mc2i ci-dessous : 

Mes apprentissages et déclics 
Ce que j'apporte à un groupe
A voir si on propose sinon une catégorie "Autre" à personnaliser

RG : A l'écran "me connaitre" de l'utilisateur les rubriques choisies sont classées par ordre d'ajout/modification. 

Attributs des objets "Me connaître" 
- un titre | Taille du champs : 80 caractères espaces inclus
- un descriptif | Taille du champs : 200 caractères espaces inclus
- des associations potentiels aux objets COFOLIO (niveaux de compétences APC, compétences déclarées, AMS, expériences, traces, pages libres, activités) 

#### Mes futurs possibles

Cette fonctionnalité permet à l'utilisateur de recenser les éléments qui pourraient faire partie de son futur. Il peut alors créer des "fiches [Objet]"
La liste des objets est évolutive.

RG : La liste des fiches possibles est proposée par ordre alphabétique au clic sur "ajouter une fiche". La liste à date est composée des rubriques ci-après : 
Fiche Expérience
Fiche Formation 
Fiche Métier
Fiche Mobilité géographique

PROPOSITION A VALIDER AU GT Projet de vie 

Attributs d'une fiche "Expérience"  
- un titre | Taille du champs : 80 caractères espaces inclus
- une organisation | Champ texte ; Taille du champs : 40 caractères espaces inclus
- un espace pour mettre une URL 
- un descriptif | Taille du champs : 400 caractères espaces inclus
- des associations potentiels aux objets COFOLIO (niveaux de compétences APC, compétences déclarées, AMS, expériences, traces, pages libres, activités)

RG : Il n'est pas possible d'enregistrer une fiche expérience: 
- sans titre

Attributs d'une fiche "Formation"  
- un titre | Taille du champs : 80 caractères espaces inclus
- une organisation | Champ texte ; Taille du champs : 40 caractères espaces inclus
- un espace pour mettre une URL 
- un descriptif | Taille du champs : 400 caractères espaces inclus
- des associations potentiels aux objets COFOLIO (niveaux de compétences APC, compétences déclarées, AMS, expériences, traces, pages libres, activités)

RG : Il n'est pas possible d'enregistrer une fiche formation : 
- sans titre

Attributs d'une fiche "Métier"  
- un titre | Taille du champs : 80 caractères espaces inclus
- une organisation | Champ texte ; Taille du champs : 40 caractères espaces inclus
- un espace pour mettre une URL 
- un descriptif | Taille du champs : 400 caractères espaces inclus
- des associations potentiels aux objets COFOLIO (niveaux de compétences APC, compétences déclarées, AMS, expériences, traces, pages libres, activités)

RG : Il n'est pas possible d'enregistrer une fiche métier : 
- sans titre

Attributs d'une fiche "Mobilité géographique"  
- un titre | Taille du champs : 80 caractères espaces inclus
- un descriptif | Taille du champs : 400 caractères espaces inclus
- des associations potentiels aux objets COFOLIO (niveaux de compétences APC, compétences déclarées, AMS, expériences, traces, pages libres, activités)

RG : Il n'est pas possible d'enregistrer une fiche Mobilité géographique : 
- sans titre

#### Mes trajectoires

Cette fonctionnalité permet à l'utilisateur apprenant de créer des trajectoires en agençant les fiches objets créées via la rubrique "mes futurs possibles" 

A REDIGER EN FONCTION DE LA SOLUTION TECHNIQUE RETENUE 


#### Mes activités

Cette fonctionnalité permet à l'utilisateur apprenant de s'inscrire ou de créer des activités qui l'aideront à construire son projet de vie. 

Origine de la donnée :à renseigner manuellement par un utilisateur 
(l'utilisateur peut être apprenant pour les activités "créée" ou un utilisateur "member/staff" - enseignant encadrant un "Projet Personnel et Professionnel" ou un conseiller de SUIO)  

##### Activités poussées par utilisateur staff

Ces activités sont disponibles en auto inscription ou sont obligatoires. 

Attributs d'une activités poussées par utilisateur staff
- un titre | Taille du champs : 80 caractères espaces inclus
- un descriptif | Taille du champs : 400 caractères espaces inclus
- des éléments associés : pièce jointe de format variable | Nombre minimum : 0| Nombre maximum : 30
- Une période (date et heure de début et date et heure de fin); la date et l'heure de fin constituent la "date butoir" (facultatif) 
- Un ensemble de sous-activités : il s'agit d'un découpage de l'Activité.| Nombre minimum : 0| Nombre maximum : 10 
- un statut : un statut est exclusif et évolutif. La liste des statuts possibles : 
 - non initiée : statut par défaut d'une activité présente sur l'IHM
 - en cours :   statut déclenché de 2 façons. 1- automatiquement, car la période est en cours (i.e. la date de début est passée) 2 - Si l'apprenant renseigne des éléments dans l'activité.
 - en attente de feedback : statut déclenché de 3 façons: 1 - par l'utilisateur apprenant qui sélectionne "Demander un feedback" 2- par l'enseignant PPP ou le conseiller SUIO manuellement 3- automatiquement sur la base d'une fin de période atteinte.
 - terminée : statut déclenché de 2 façons : 1 - automatiquement car la période est finie (i.e. la date de fin est passée) 2 - par l'enseignant PPP ou le conseiller SUIO manuellement
- des traces | Nombre minimum : 0| Nombre maximum : 30| 
- une ou plusieurs analyses réflexives | Nombre minimum : 0| Nombre maximum : 30| 
- des dates clés ou jalons (A VOIR AVEC GT PROJET DE VIE):  | Nombre minimum : 0| Nombre maximum : 30|

##### Activités créée par utilisateur "student" 

Ces activités sont créées par l'apprenant. 

RG : Il peut en créer jusqu'à 30. Au delà l'utilisateur est invité à supprimer d'anciennes activités créées. 
RG : Un système de notification avant suppression d'activités non consultées depuis plus de 3 mois (A VOIR AVEC GT PROJET DE VIE)

Attributs d'une activités créée par utilisateur "student" 
- un titre | Taille du champs : 80 caractères espaces inclus
- un descriptif | Taille du champs : 400 caractères espaces inclus
- des éléments associés : pièce jointe de format variable | Nombre minimum : 0| Nombre maximum : 30
- Une période (date et heure de début et date et heure de fin); la date et l'heure de fin constituent la "date butoir" (facultatif) 
- Un ensemble de sous-activités : il s'agit d'un découpage de l'activité.| Nombre minimum : 0| Nombre maximum : 10 
- un statut : un statut est exclusif et évolutif. La liste des statuts possibles : 
 - non initiée : statut par défaut d'une activité présente sur l'IHM
 - en cours :   statut déclenché de 2 façons. 1- automatiquement, car la période est en cours (i.e. la date de début est passée) 2 - Si l'apprenant renseigne des éléments dans l'Activité.
 - en attente de feedback : statut déclenché par l'utilisateur apprenant qui sélectionne "Demander un feedback" 
 - terminée : statut déclenché de 2 façons : 1 - automatiquement car la période est finie (i.e. la date de fin est passée) 2 - manuellement par l'utilisateur apprenant
- des traces | Nombre minimum : 0| Nombre maximum : 30| 
- une ou plusieurs analyses réflexives | Nombre minimum : 0| Nombre maximum : 30| 
- des dates clés ou jalons (A VOIR AVEC GT PROJET DE VIE):  | Nombre minimum : 0| Nombre maximum : 30
|
### NEW EPIC



### US non rattachées à un tableau

<!-- US_TABLE_START_3 -->
#### Tableau de fonctionnalités de l'épic : **[[EPIC][MVP] Gestion du profil](https://github.com/avenirs-esr/AVENIRS-Project/issues/3)**

*Légende :* ✅ Terminé · 🏁 En Recette · ⏳ En cours/Review · 📝 À faire · ❌ Won’t do

| Profil | US | Sprint | État | Mise à jour |
|---|---|:--:|:--:|---|
| Apprenant | [[EVOL] Modifier le bouton "Modifier" en "Modifier mon profil" dans "Me connaître"](https://github.com/avenirs-esr/AVENIRS-Project/issues/1719) | Sprint 15 | ✅ |  |
| Apprenant | [Consultation du profil](https://github.com/avenirs-esr/AVENIRS-Project/issues/69) | Sprint 1 | ✅ |  |
| Apprenant | [Empêcher la modification du nom et prénom de l'utilisateur apprenant dans la bio](https://github.com/avenirs-esr/AVENIRS-Project/issues/1188) | Sprint 11 | ✅ |  |
| Apprenant | [Modifier ma photo de couverture](https://github.com/avenirs-esr/AVENIRS-Project/issues/123) | Sprint 1 | 📝 |  |
| Apprenant | [Modifier ma photo de profil](https://github.com/avenirs-esr/AVENIRS-Project/issues/122) | Sprint 1 | 📝 |  |
| Apprenant | [Modifier mon profil](https://github.com/avenirs-esr/AVENIRS-Project/issues/96) | Sprint 3 | ✅ |  |
| Apprenant | [Modifier mon profil](https://github.com/avenirs-esr/AVENIRS-Project/issues/121) | Sprint 1 | ✅ |  |
| Apprenant | [Préparer la déconnexion de cofolio](https://github.com/avenirs-esr/AVENIRS-Project/issues/1074) | Sprint 13 | 🏁 |  |
| Apprenant | [Supprimer ma photo de profil ](https://github.com/avenirs-esr/AVENIRS-Project/issues/516) | Sprint 3 | ✅ |  |
<!-- US_TABLE_END_3 -->

<!-- US_TABLE_START_38 -->
#### Tableau de fonctionnalités de l'épic : **[[EPIC][MVP] Construire son projet de vie](https://github.com/avenirs-esr/AVENIRS-Project/issues/38)**

*Légende :* ✅ Terminé · 🏁 En Recette · ⏳ En cours/Review · 📝 À faire · ❌ Won’t do

| Profil | US | Sprint | État | Mise à jour |
|---|---|:--:|:--:|---|
| Apprenant | [[EVOL #543] Consulter le bilan réflexif d'une compétence déclarée](https://github.com/avenirs-esr/AVENIRS-Project/issues/1190) | Sprint 11 | ✅ |  |
| Apprenant | [[EVOL#730]Prendre en compte tous les éléments d'une catégorie lors d'une suppression groupée depuis la section "Qui je suis"](https://github.com/avenirs-esr/AVENIRS-Project/issues/876) | Sprint 8 | ✅ |  |
| Apprenant | [Ajouter un élément dans la section "Qui je suis"](https://github.com/avenirs-esr/AVENIRS-Project/issues/559) | Sprint 7 | ✅ |  |
| Apprenant | [Ajouter une catégorie optionnelle dans la section "Qui je suis"](https://github.com/avenirs-esr/AVENIRS-Project/issues/728) | Sprint 7 | ✅ |  |
| Apprenant | [Ajouter une compétence complémentaire](https://github.com/avenirs-esr/AVENIRS-Project/issues/61) | Sprint 3 | ✅ |  |
| Apprenant | [Ajouter une fiche futur possible](https://github.com/avenirs-esr/AVENIRS-Project/issues/893) | Sprint 20 | 📝 |  |
| Apprenant | [Ajouter une formation déclarée](https://github.com/avenirs-esr/AVENIRS-Project/issues/799) | Sprint 8 | ✅ |  |
| Apprenant | [Ajouter une rubrique dans une fiche "futur possible" "autre"](https://github.com/avenirs-esr/AVENIRS-Project/issues/988) | Sprint 20 | 📝 |  |
| Apprenant | [Ajouter une rubrique dans une fiche futur possible "césure"](https://github.com/avenirs-esr/AVENIRS-Project/issues/986) | Sprint 20 | 📝 |  |
| Apprenant | [Ajouter une rubrique dans une fiche futur possible "engagement associatif"](https://github.com/avenirs-esr/AVENIRS-Project/issues/985) | Sprint 20 | 📝 |  |
| Apprenant | [Ajouter une rubrique dans une fiche futur possible "formation"](https://github.com/avenirs-esr/AVENIRS-Project/issues/982) | Sprint 20 | 📝 |  |
| Apprenant | [Ajouter une rubrique dans une fiche futur possible "mobilité internationale"](https://github.com/avenirs-esr/AVENIRS-Project/issues/983) | Sprint 20 | 📝 |  |
| Apprenant | [Ajouter une rubrique dans une fiche futur possible "réorientation"](https://github.com/avenirs-esr/AVENIRS-Project/issues/987) | Sprint 20 | 📝 |  |
| Apprenant | [Ajouter une rubrique dans une fiche futur possible "service civique / VIE / VIA"](https://github.com/avenirs-esr/AVENIRS-Project/issues/984) | Sprint 20 | 📝 |  |
| Apprenant | [Choisir le nombre de compétences complémentaires affichées par page](https://github.com/avenirs-esr/AVENIRS-Project/issues/427) | Sprint 3 | ✅ |  |
| Apprenant | [Consulter l'aide à la construction du projet](https://github.com/avenirs-esr/AVENIRS-Project/issues/403) | Sprint 3 | ✅ |  |
| Apprenant | [Consulter la frise chronologique synthèse de mon parcours](https://github.com/avenirs-esr/AVENIRS-Project/issues/85) | — | 📝 |  |
| Apprenant | [Consulter la liste exhaustive de mes compétences complémentaires](https://github.com/avenirs-esr/AVENIRS-Project/issues/84) | Sprint 3 | ✅ |  |
| Apprenant | [Consulter la liste exhaustive de mes fiches futur possible](https://github.com/avenirs-esr/AVENIRS-Project/issues/890) | Sprint 20 | 📝 |  |
| Apprenant | [Consulter le chemin d'accès lors de l'ajout d'une compétence complémentaire](https://github.com/avenirs-esr/AVENIRS-Project/issues/401) | Sprint 3 | 🏁 |  |
| Apprenant | [Consulter le détail d'un élément de "Qui je suis" ](https://github.com/avenirs-esr/AVENIRS-Project/issues/734) | Sprint 7 | ✅ |  |
| Apprenant | [Consulter le détail d'une compétence déclarée](https://github.com/avenirs-esr/AVENIRS-Project/issues/543) | Sprint 6 | ✅ |  |
| Apprenant | [Consulter le détail d’une fiche futur possible "métier"](https://github.com/avenirs-esr/AVENIRS-Project/issues/921) | Sprint 20 | 📝 |  |
| Apprenant | [Consulter le détail d'une formation déclarée](https://github.com/avenirs-esr/AVENIRS-Project/issues/838) | Sprint 8 | ✅ |  |
| Apprenant | [Consulter ma bio récapitulative dans "Me connaitre"](https://github.com/avenirs-esr/AVENIRS-Project/issues/556) | Sprint 9 | ✅ |  |
| Apprenant | [Consulter une catégorie fixe de "Qui je suis"](https://github.com/avenirs-esr/AVENIRS-Project/issues/746) | Sprint 7 | ✅ |  |
| Apprenant | [Filtrer mes fiches futurs possibles](https://github.com/avenirs-esr/AVENIRS-Project/issues/891) | Sprint 20 | 📝 |  |
| Apprenant | [M'auto-positionner lors de l'ajout d'une compétence complémentaire](https://github.com/avenirs-esr/AVENIRS-Project/issues/392) | Sprint 3 | ✅ |  |
| Apprenant | [Modifier la période d'affichage de la frise chronologique synthèse de mon parcours](https://github.com/avenirs-esr/AVENIRS-Project/issues/243) | — | 📝 |  |
| Apprenant | [Modifier le détail d’une fiche futur possible TEST US GLOBALE](https://github.com/avenirs-esr/AVENIRS-Project/issues/950) | Sprint 20 | 📝 |  |
| Apprenant | [Modifier le détail de "Mes réflexions" dans une fiche futur possible](https://github.com/avenirs-esr/AVENIRS-Project/issues/954) | Sprint 20 | 📝 |  |
| Apprenant | [Modifier le détail de ma "Collecte d’informations" dans une fiche futur possible "autre"](https://github.com/avenirs-esr/AVENIRS-Project/issues/971) | Sprint 20 | 📝 |  |
| Apprenant | [Modifier le détail de ma "Collecte d’informations" dans une fiche futur possible "césure"](https://github.com/avenirs-esr/AVENIRS-Project/issues/969) | Sprint 20 | 📝 |  |
| Apprenant | [Modifier le détail de ma "Collecte d’informations" dans une fiche futur possible "engagement associatif"](https://github.com/avenirs-esr/AVENIRS-Project/issues/968) | Sprint 20 | 📝 |  |
| Apprenant | [Modifier le détail de ma "Collecte d’informations" dans une fiche futur possible "formation"](https://github.com/avenirs-esr/AVENIRS-Project/issues/965) | Sprint 20 | 📝 |  |
| Apprenant | [Modifier le détail de ma "Collecte d’informations" dans une fiche futur possible "mobilité internationale"](https://github.com/avenirs-esr/AVENIRS-Project/issues/966) | Sprint 20 | 📝 |  |
| Apprenant | [Modifier le détail de ma "Collecte d’informations" dans une fiche futur possible "réorientation"](https://github.com/avenirs-esr/AVENIRS-Project/issues/970) | Sprint 20 | 📝 |  |
| Apprenant | [Modifier le détail de ma "Collecte d’informations" dans une fiche futur possible "service civique / VIE / VIA"](https://github.com/avenirs-esr/AVENIRS-Project/issues/967) | Sprint 20 | 📝 |  |
| Apprenant | [Modifier le détail de ma "Collectes d’informations" dans une fiche futur possible "métier"](https://github.com/avenirs-esr/AVENIRS-Project/issues/953) | Sprint 20 | 📝 |  |
| Apprenant | [Modifier le détails d'un élément d'une catégorie de la section "Qui je suis"](https://github.com/avenirs-esr/AVENIRS-Project/issues/729) | Sprint 7 | ✅ |  |
| Apprenant | [Modifier ma bio dans la section "Qui je suis"](https://github.com/avenirs-esr/AVENIRS-Project/issues/726) | Sprint 9 | ✅ |  |
| Apprenant | [Modifier ma formation déclarée](https://github.com/avenirs-esr/AVENIRS-Project/issues/632) | Sprint 8 | ✅ |  |
| Apprenant | [Naviguer entre les fiches futur possible via le menu latéral](https://github.com/avenirs-esr/AVENIRS-Project/issues/933) | Sprint 20 | 📝 |  |
| Apprenant | [Naviguer sur la page "Bâtir mon projet"](https://github.com/avenirs-esr/AVENIRS-Project/issues/389) | Sprint 3 | ✅ |  |
| Apprenant | [Naviguer sur la page "Mon parcours"](https://github.com/avenirs-esr/AVENIRS-Project/issues/388) | Sprint 3 | ✅ |  |
| Apprenant | [Naviguer sur la page « Explorer mes futurs »](https://github.com/avenirs-esr/AVENIRS-Project/issues/889) | — | 📝 |  |
| Apprenant | [Rechercher une fiche futur possible](https://github.com/avenirs-esr/AVENIRS-Project/issues/892) | Sprint 20 | 📝 |  |
| Apprenant | [Supprimer un élément depuis la section "Qui je suis"](https://github.com/avenirs-esr/AVENIRS-Project/issues/730) | Sprint 7 | ✅ |  |
| Apprenant | [Supprimer une catégorie de la section "Qui je suis"](https://github.com/avenirs-esr/AVENIRS-Project/issues/731) | Sprint 7 | ✅ |  |
| Apprenant | [Supprimer une formation déclarée](https://github.com/avenirs-esr/AVENIRS-Project/issues/860) | Sprint 8 | ✅ |  |
| Apprenant | [Supprimer une/des fiche(s) futur possible depuis la liste exhaustive des fiches](https://github.com/avenirs-esr/AVENIRS-Project/issues/899) | Sprint 20 | 📝 |  |
| Apprenant | [Supprimer une/des fiche(s) futur possible depuis sa page de détail](https://github.com/avenirs-esr/AVENIRS-Project/issues/1012) | Sprint 20 | 📝 |  |
<!-- US_TABLE_END_38 -->

<!-- US_TABLE_START_67 -->
#### Tableau de fonctionnalités de l'épic : **[[EPIC][MVP] Eléments communs (plateforme)](https://github.com/avenirs-esr/AVENIRS-Project/issues/67)**

*Légende :* ✅ Terminé · 🏁 En Recette · ⏳ En cours/Review · 📝 À faire · ❌ Won’t do

| Profil | US | Sprint | État | Mise à jour |
|---|---|:--:|:--:|---|
| Apprenant | [[EVOLUTION]: Mise en oeuvre d'un contrôle sur les champs "lien"](https://github.com/avenirs-esr/AVENIRS-Project/issues/866) | Sprint 11 | ✅ |  |
| Apprenant | [Consulter le header de mon COFOLIO d'apprenant](https://github.com/avenirs-esr/AVENIRS-Project/issues/68) | Sprint 1 | ✅ |  |
<!-- US_TABLE_END_67 -->

<!-- US_TABLE_START_71 -->
#### Tableau de fonctionnalités de l'épic : **Epic #71**

*Légende :* ✅ Terminé · 🏁 En Recette · ⏳ En cours/Review · 📝 À faire · ❌ Won’t do

| Profil | US | Sprint | État | Mise à jour |
|---|---|:--:|:--:|---|
| Apprenant | [Créer un endpoint pour récupération des compétences](https://github.com/avenirs-esr/AVENIRS-Project/issues/105) | Sprint 1 | ✅ |  |
<!-- US_TABLE_END_71 -->

<!-- US_TABLE_START_574 -->
#### Tableau de fonctionnalités de l'épic : **[[EPIC][MVP] Gestion des formations](https://github.com/avenirs-esr/AVENIRS-Project/issues/574)**

*Légende :* ✅ Terminé · 🏁 En Recette · ⏳ En cours/Review · 📝 À faire · ❌ Won’t do

| Profil | US | Sprint | État | Mise à jour |
|---|---|:--:|:--:|---|
| Apprenant | [Consulter la liste exhaustive de mes formations déclarées](https://github.com/avenirs-esr/AVENIRS-Project/issues/553) | Sprint 8 | ✅ |  |
<!-- US_TABLE_END_574 -->

<!-- US_TABLE_START_584 -->
#### Tableau de fonctionnalités de l'épic : **[[EPIC][MVP] Gestion des expériences](https://github.com/avenirs-esr/AVENIRS-Project/issues/584)**

*Légende :* ✅ Terminé · 🏁 En Recette · ⏳ En cours/Review · 📝 À faire · ❌ Won’t do

| Profil | US | Sprint | État | Mise à jour |
|---|---|:--:|:--:|---|
| Apprenant | [Ajouter une expérience déclarée](https://github.com/avenirs-esr/AVENIRS-Project/issues/62) | Sprint 8 | 📝 |  |
| Apprenant | [Consulter la liste exhaustive de mes expériences déclarées](https://github.com/avenirs-esr/AVENIRS-Project/issues/659) | Sprint 8 | ✅ |  |
| Apprenant | [Consulter le détail d'une expérience déclarée](https://github.com/avenirs-esr/AVENIRS-Project/issues/239) | Sprint 8 | ✅ |  |
| Apprenant | [Consulter les éléments associés d'une expérience déclarée](https://github.com/avenirs-esr/AVENIRS-Project/issues/1088) | Sprint 11 | ✅ |  |
| Apprenant | [Modifier mon expérience déclarée](https://github.com/avenirs-esr/AVENIRS-Project/issues/814) | Sprint 8 | ✅ |  |
| Apprenant | [Supprimer une expérience déclarée](https://github.com/avenirs-esr/AVENIRS-Project/issues/18) | Sprint 8 | ✅ |  |
<!-- US_TABLE_END_584 -->

<!-- US_TABLE_START_9 -->
#### Tableau de fonctionnalités de l'épic : **[[EPIC][MVP] Edition et partage de synthèses](https://github.com/avenirs-esr/AVENIRS-Project/issues/9)**

*Légende :* ✅ Terminé · 🏁 En Recette · ⏳ En cours/Review · 📝 À faire · ❌ Won’t do

| Profil | US | Sprint | État | Mise à jour |
|---|---|:--:|:--:|---|
| Apprenant | [Widget "Consulter mes CV les plus récents"](https://github.com/avenirs-esr/AVENIRS-Project/issues/72) | Sprint 1 | 🏁 |  |
<!-- US_TABLE_END_9 -->

<!-- US_TABLE_START_573 -->
#### Tableau de fonctionnalités de l'épic : **[[EPIC][MVP] Gestion des compétences déclarées](https://github.com/avenirs-esr/AVENIRS-Project/issues/573)**

*Légende :* ✅ Terminé · 🏁 En Recette · ⏳ En cours/Review · 📝 À faire · ❌ Won’t do

| Profil | US | Sprint | État | Mise à jour |
|---|---|:--:|:--:|---|
| Apprenant | [Ajout d'une compétence du XXIe s en dur dans la liste "mes compétences délcarées"](https://github.com/avenirs-esr/AVENIRS-Project/issues/586) | Sprint 5 | ✅ |  |
| Apprenant | [Ajouter un champ bilan réflexif lors de l'ajout d'une compétence déclarée/complémentaire](https://github.com/avenirs-esr/AVENIRS-Project/issues/887) | Sprint 11 | ✅ |  |
| Apprenant | [Associer une activité à une compétence déclarée lors de son ajout](https://github.com/avenirs-esr/AVENIRS-Project/issues/366) | Sprint 14 | ✅ |  |
| Apprenant | [Consulter les compétences associées à une activité de "Construire mon projet de vie"](https://github.com/avenirs-esr/AVENIRS-Project/issues/1341) | Sprint 11 | ✅ |  |
| Apprenant | [Modifier une compétence déclarée](https://github.com/avenirs-esr/AVENIRS-Project/issues/702) | Sprint 6 | ✅ |  |
| Apprenant | [Supprimer une/des activité(s) associée(s) à une compétence déclarée](https://github.com/avenirs-esr/AVENIRS-Project/issues/1179) | Sprint 14 | ✅ |  |
<!-- US_TABLE_END_573 -->

<!-- US_TABLE_START_1 -->
#### Tableau de fonctionnalités de l'épic : **Epic #1**

*Légende :* ✅ Terminé · 🏁 En Recette · ⏳ En cours/Review · 📝 À faire · ❌ Won’t do

| Profil | US | Sprint | État | Mise à jour |
|---|---|:--:|:--:|---|
| Apprenant | [[PROJET COFOLIO]: Créer des tableaux automatisés dans les spécifications fonctionnelles Profil Apprenant](https://github.com/avenirs-esr/AVENIRS-Project/issues/522) | Sprint 3 | ✅ |  |
<!-- US_TABLE_END_1 -->

<!-- US_TABLE_START_1350 -->
#### Tableau de fonctionnalités de l'épic : **[[EPIC][V1] Gestion des kits](https://github.com/avenirs-esr/AVENIRS-Project/issues/1350)**

*Légende :* ✅ Terminé · 🏁 En Recette · ⏳ En cours/Review · 📝 À faire · ❌ Won’t do

| Profil | US | Sprint | État | Mise à jour |
|---|---|:--:|:--:|---|
| Apprenant | [Consulter le contenu textuel composant le kit](https://github.com/avenirs-esr/AVENIRS-Project/issues/1304) | Sprint 15 | ✅ |  |
| Apprenant | [Exporter mon kit](https://github.com/avenirs-esr/AVENIRS-Project/issues/1301) | Sprint 15 | ✅ |  |
| Apprenant | [Valoriser / dévaloriser une compétence déclarée dans le kit depuis le détail d’une compétence déclarée](https://github.com/avenirs-esr/AVENIRS-Project/issues/1307) | Sprint 15 | ✅ |  |
| Apprenant | [Valoriser / dévaloriser une expérience déclarée personnelle dans le kit depuis le détail d’une expérience déclarée personnelle](https://github.com/avenirs-esr/AVENIRS-Project/issues/1314) | Sprint 15 | 🏁 |  |
| Apprenant | [Valoriser / dévaloriser une expérience déclarée professionnelle dans le kit depuis le détail d’une expérience déclarée professionnelle](https://github.com/avenirs-esr/AVENIRS-Project/issues/1308) | Sprint 15 | 🏁 |  |
| Apprenant | [Valoriser / dévaloriser une formation déclarée dans le kit depuis le détail d’une formation déclarée](https://github.com/avenirs-esr/AVENIRS-Project/issues/1310) | Sprint 15 | 🏁 |  |
<!-- US_TABLE_END_1350 -->

<!-- US_TABLE_START_7 -->
#### Tableau de fonctionnalités de l'épic : **[[EPIC][V2] Gestion des pages libres](https://github.com/avenirs-esr/AVENIRS-Project/issues/7)**

*Légende :* ✅ Terminé · 🏁 En Recette · ⏳ En cours/Review · 📝 À faire · ❌ Won’t do

| Profil | US | Sprint | État | Mise à jour |
|---|---|:--:|:--:|---|
| Apprenant | [Supprimer une page libre](https://github.com/avenirs-esr/AVENIRS-Project/issues/626) | Sprint 18 | 📝 |  |
<!-- US_TABLE_END_7 -->

<!-- US_TABLE_START_1855 -->
#### Tableau de fonctionnalités de l'épic : **[[EPIC][MVP] Gestion des feedback](https://github.com/avenirs-esr/AVENIRS-Project/issues/1855)**

*Légende :* ✅ Terminé · 🏁 En Recette · ⏳ En cours/Review · 📝 À faire · ❌ Won’t do

| Profil | US | Sprint | État | Mise à jour |
|---|---|:--:|:--:|---|
| Apprenant | [Consulter le nombre de demande de feedback possible dans une activité de "Construire mon projet de vie"](https://github.com/avenirs-esr/AVENIRS-Project/issues/1608) | Sprint 13 | ✅ |  |
| Apprenant | [Consulter le(s) feedback(s) d'un conseiller sur une activité de "Construire mon projet de vie"](https://github.com/avenirs-esr/AVENIRS-Project/issues/1096) | Sprint 13 | ✅ |  |
| Apprenant | [Faire une demande de feedback dans une activité de "Construire son projet de vie"](https://github.com/avenirs-esr/AVENIRS-Project/issues/1098) | Sprint 13 | ✅ |  |
| Apprenant | [Mettre à jour une demande de feedback dans une activité de "Construire son projet de vie"](https://github.com/avenirs-esr/AVENIRS-Project/issues/1676) | Sprint 14 | 🏁 |  |
<!-- US_TABLE_END_1855 -->

<!-- US_TABLE_START_1858 -->
#### Tableau de fonctionnalités de l'épic : **[[EPIC][V2] Gestion des Activités](https://github.com/avenirs-esr/AVENIRS-Project/issues/1858)**

*Légende :* ✅ Terminé · 🏁 En Recette · ⏳ En cours/Review · 📝 À faire · ❌ Won’t do

| Profil | US | Sprint | État | Mise à jour |
|---|---|:--:|:--:|---|
| Apprenant | [Rechercher une AMS](https://github.com/avenirs-esr/AVENIRS-Project/issues/160) | — | 📝 |  |
<!-- US_TABLE_END_1858 -->

<!-- US_TABLE_START_1870 -->
#### Tableau de fonctionnalités de l'épic : **[[EPIC][V1] Gestion des expériences](https://github.com/avenirs-esr/AVENIRS-Project/issues/1870)**

*Légende :* ✅ Terminé · 🏁 En Recette · ⏳ En cours/Review · 📝 À faire · ❌ Won’t do

| Profil | US | Sprint | État | Mise à jour |
|---|---|:--:|:--:|---|
| Apprenant | [Associer une compétence déclarée à une expérience déclarée depuis le détail d’une expérience déclarée](https://github.com/avenirs-esr/AVENIRS-Project/issues/1090) | Sprint 15 | ✅ |  |
| Apprenant | [Associer une/des compétences déclarées et une/des traces à une expérience déclarée lors de son ajout](https://github.com/avenirs-esr/AVENIRS-Project/issues/365) | Sprint 15 | ✅ |  |
| Apprenant | [Associer une/des traces à une expérience déclarée depuis le détail d’une expérience déclarée](https://github.com/avenirs-esr/AVENIRS-Project/issues/1089) | Sprint 15 | ✅ |  |
| Apprenant | [Supprimer une ou plusieurs traces associées à une expérience déclarée](https://github.com/avenirs-esr/AVENIRS-Project/issues/1091) | Sprint 15 | ✅ |  |
<!-- US_TABLE_END_1870 -->

<!-- US_TABLE_START_1874 -->
#### Tableau de fonctionnalités de l'épic : **[[EPIC][V1] Gestion du profil](https://github.com/avenirs-esr/AVENIRS-Project/issues/1874)**

*Légende :* ✅ Terminé · 🏁 En Recette · ⏳ En cours/Review · 📝 À faire · ❌ Won’t do

| Profil | US | Sprint | État | Mise à jour |
|---|---|:--:|:--:|---|
| Apprenant | [Accepter les CGU](https://github.com/avenirs-esr/AVENIRS-Project/issues/1184) | Sprint 15 | 📝 |  |
| Apprenant | [Consulter les CGU](https://github.com/avenirs-esr/AVENIRS-Project/issues/1183) | Sprint 15 | 📝 |  |
<!-- US_TABLE_END_1874 -->

<!-- US_TABLE_START_1968 -->
#### Tableau de fonctionnalités de l'épic : **[[EPIC][MVP] Gestion des kits](https://github.com/avenirs-esr/AVENIRS-Project/issues/1968)**

*Légende :* ✅ Terminé · 🏁 En Recette · ⏳ En cours/Review · 📝 À faire · ❌ Won’t do

| Profil | US | Sprint | État | Mise à jour |
|---|---|:--:|:--:|---|
| Apprenant | [Consulter la page Mon "kit prêt à l'emploi"](https://github.com/avenirs-esr/AVENIRS-Project/issues/1305) | Sprint 14 | ✅ |  |
| Apprenant | [Consulter le contenu multimédia composant le kit](https://github.com/avenirs-esr/AVENIRS-Project/issues/1309) | Sprint 14 | ✅ |  |
| Apprenant | [Valoriser / dévaloriser une trace dans un kit depuis le détail d'une trace](https://github.com/avenirs-esr/AVENIRS-Project/issues/1303) | Sprint 14 | ✅ |  |
<!-- US_TABLE_END_1968 -->

<!-- US_TABLE_START_1865 -->
#### Tableau de fonctionnalités de l'épic : **[[EPIC][V1] Construire son projet de vie](https://github.com/avenirs-esr/AVENIRS-Project/issues/1865)**

*Légende :* ✅ Terminé · 🏁 En Recette · ⏳ En cours/Review · 📝 À faire · ❌ Won’t do

| Profil | US | Sprint | État | Mise à jour |
|---|---|:--:|:--:|---|
| Apprenant | [[EVOL] Ajouter l’affichage de la période depuis la liste exhaustive des expériences déclarées](https://github.com/avenirs-esr/AVENIRS-Project/issues/1716) | Sprint 15 | ✅ |  |
| Apprenant | [Associer une compétence déclarées à une formation déclarée](https://github.com/avenirs-esr/AVENIRS-Project/issues/644) | Sprint 16 | ✅ |  |
| Apprenant | [Trier mes expériences déclarées](https://github.com/avenirs-esr/AVENIRS-Project/issues/663) | Sprint 16 | ✅ |  |
<!-- US_TABLE_END_1865 -->

<!-- US_TABLE_START_1868 -->
#### Tableau de fonctionnalités de l'épic : **[[EPIC][V1] Gestion des compétences déclarées](https://github.com/avenirs-esr/AVENIRS-Project/issues/1868)**

*Légende :* ✅ Terminé · 🏁 En Recette · ⏳ En cours/Review · 📝 À faire · ❌ Won’t do

| Profil | US | Sprint | État | Mise à jour |
|---|---|:--:|:--:|---|
| Apprenant | [Associer une compétence déclarée à une expérience déclarée depuis le détail d’une compétence déclarée](https://github.com/avenirs-esr/AVENIRS-Project/issues/1077) | Sprint 15 | ✅ |  |
<!-- US_TABLE_END_1868 -->

<!-- US_TABLE_START_1872 -->
#### Tableau de fonctionnalités de l'épic : **[[EPIC][V1] Gestion des formations](https://github.com/avenirs-esr/AVENIRS-Project/issues/1872)**

*Légende :* ✅ Terminé · 🏁 En Recette · ⏳ En cours/Review · 📝 À faire · ❌ Won’t do

| Profil | US | Sprint | État | Mise à jour |
|---|---|:--:|:--:|---|
| Apprenant | [Associer une expérience déclarée à une formation déclarée](https://github.com/avenirs-esr/AVENIRS-Project/issues/643) | Sprint 16 | 🏁 |  |
| Apprenant | [Associer une trace à une formation déclarée](https://github.com/avenirs-esr/AVENIRS-Project/issues/642) | Sprint 16 | ✅ |  |
<!-- US_TABLE_END_1872 -->

<!-- US_TABLE_START_1873 -->
#### Tableau de fonctionnalités de l'épic : **[[EPIC][V1] Gestion des traces et des documents](https://github.com/avenirs-esr/AVENIRS-Project/issues/1873)**

*Légende :* ✅ Terminé · 🏁 En Recette · ⏳ En cours/Review · 📝 À faire · ❌ Won’t do

| Profil | US | Sprint | État | Mise à jour |
|---|---|:--:|:--:|---|
| Apprenant | [Filtrer mes traces associées](https://github.com/avenirs-esr/AVENIRS-Project/issues/149) | Sprint 7 | ✅ |  |
<!-- US_TABLE_END_1873 -->

<!-- US_TABLE_START_2657 -->
#### Tableau de fonctionnalités de l'épic : **Epic #2657**

*Légende :* ✅ Terminé · 🏁 En Recette · ⏳ En cours/Review · 📝 À faire · ❌ Won’t do

| Profil | US | Sprint | État | Mise à jour |
|---|---|:--:|:--:|---|
| Apprenant | [Accepter les CGU](https://github.com/avenirs-esr/AVENIRS-Project/issues/1184) | Sprint 16 | ✅ |  |
| Apprenant | [Consulter les CGU](https://github.com/avenirs-esr/AVENIRS-Project/issues/1183) | Sprint 16 | ✅ |  |
<!-- US_TABLE_END_2657 -->

<!-- US_TABLE_START_1888 -->
#### Tableau de fonctionnalités de l'épic : **[[EPIC][V3] Construire son projet de vie](https://github.com/avenirs-esr/AVENIRS-Project/issues/1888)**

*Légende :* ✅ Terminé · 🏁 En Recette · ⏳ En cours/Review · 📝 À faire · ❌ Won’t do

| Profil | US | Sprint | État | Mise à jour |
|---|---|:--:|:--:|---|
| Apprenant | [Ajouter un élément à la carte mentale](https://github.com/avenirs-esr/AVENIRS-Project/issues/1323) | Sprint 25 | 📝 |  |
| Apprenant | [Exporter la carte mentale](https://github.com/avenirs-esr/AVENIRS-Project/issues/1325) | Sprint 25 | 📝 |  |
| Apprenant | [Supprimer un élément de la carte mentale](https://github.com/avenirs-esr/AVENIRS-Project/issues/1324) | Sprint 25 | 📝 |  |
<!-- US_TABLE_END_1888 -->
