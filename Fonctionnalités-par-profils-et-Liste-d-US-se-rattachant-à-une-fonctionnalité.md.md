# # Profil : Apprenant 

## ****Macro-fonctionnalités (EPIC)****

•	****Gestion du profil****	https://github.com/avenirs-esr/AVENIRS-Project/issues/3 
				
Gestion du profil et des éléments relatifs à la personnalisation et l'individualité d'un utilisateur

•	****Gestion des compétences****	https://github.com/avenirs-esr/AVENIRS-Project/issues/4	

Gestion des "compétences APC" c'est-à-dire celles qui sont visées par la formation de l'utilisateur et qu'il DOIT suivre et réussir.	
	
•	****Gestion des traces****	https://github.com/avenirs-esr/AVENIRS-Project/issues/5 

Gestion des traces individuelles ou partagées de l'utilisateur. Une trace est un document visant à illustrer d'un niveau d'une compétence, il est normalement accompagné d'un écrit réflexif.	
				
•	****Gestion des Activités de Mises en Situations (AMS)****	https://github.com/avenirs-esr/AVENIRS-Project/issues/6 

Gestion des activités de mises en situation. Il s'agit de Situation d'Apprentissage et d'Evaluation (SAé), Situation d'Apprentissage Professionnelle (SAP) etc.
					
•	****Gestion des pages libres****	https://github.com/avenirs-esr/AVENIRS-Project/issues/7

Les pages libres sont des zones de rédaction, consultation, cocréation de réflexions plus ou moins abouties	
				
•	****Réalisation de bilans****	https://github.com/avenirs-esr/AVENIRS-Project/issues/8 

Réalisation de bilans intermédiaires, pour jurys etc. Il s'agit de fonctionnalités invitant à la prise de recul global mêlant compétences APC ET compétences extra scolaire aussi parfois appelées "complémentaires" ou "personnalisées".		[A VOIR SI ON GARDE]	

•	****Edition et partage de synthèses****	https://github.com/avenirs-esr/AVENIRS-Project/issues/9
 	
Ensemble de fonctionnalités permettant l'édition de synthèse (CV, rapports, extract etc.)	

## ****Description des fonctionnalités (Users Stories)****

### Gestion des compétences 

En APC l'apprenant a des compétences "visées par ma formation actuelle" et des compétences dites complémentaires. Les premières font l'objet d'une évaluation et d'un suivi par les enseignants, il doit les développer et réussir à atteindre un niveau satisfaisant. 
Les compétences complémentaires, qui sont laissées à la discrétion de l'étudiant, sont quant à elles gérées dans l'entrée menu "Construire mon projet de vie" et rattachées à l'EPIC "Gestion du projet de vie". 

Les compétences APC sont gérées dans l'entrée du menu "Réussir ma formation" puis dans le sous menu "mes compétences".
 
Origine de la donnée : alimentation automatique depuis SI Scolarité ou alimentation manuelle par un autre profil établissement (ex: Enseignant, Ingénieur pédaogique etc.) 

RG : Seules les compétences rattachées aux formations travaillées en APC pour lequel l'apprenant à une inscription administrative active sont présentes dans ce sous-menu.

RG : Un apprenant peut avoir plusieurs inscriptions administratives actives et suivre plusieurs formations auquel cas pour chaque formation il aura une liste des compétences travaillées 

RG : Dans le cas où les formations sont des établissements différents de l'ESR COFOLIO consolide les informations de façon transparente

Eléments caractéristiques d'une compétence APC : 

Les attributs d'une compétence : 
- niveaux de compétence : une compétence peut avoir entre 1 et 5 niveaux (à vérifier) ; un niveau de compétence est exclusif. 
- un titre
- un statut : la liste des statuts possibles : 





