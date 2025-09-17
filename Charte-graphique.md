# LE LOGOTYPE

Plusieurs versions sont disponibles. Le logo principal à utiliser est sur fond blanc avec baseline. Il est possible de l’utiliser sur fond bleu avec une prédominance de blanc dans le texte. Pour des usages en plus petites dimensions, il est possible de l’utiliser sans sa baseline. [FAVICON À DÉFINIR - CAPTURE ECRAN A VENIR]

<img width="932" height="581" alt="Capture d’écran 2025-08-20 à 15 40 46" src="https://github.com/user-attachments/assets/3cd89825-1c97-4345-bd30-403634d19764" />

* Formats fournis : SVG & PNG

* Laisser un espace minimal de 16px autour : 

<img width="1083" height="508" alt="Capture d’écran 2025-08-20 à 15 40 18" src="https://github.com/user-attachments/assets/95615fed-3166-427f-a9d3-d6e21fbb739b" />

* Règles d’utilisation : 

<img width="1061" height="560" alt="Capture d’écran 2025-08-20 à 15 39 57" src="https://github.com/user-attachments/assets/142fbefe-10c8-4952-be54-6588f45802aa" />



# LES GAMMES COLORIMÉTRIQUES

## La gamme principale

La gamme principale se compose de bleus et de gris. L’interface est plutôt claire dans son ensemble avec des jeux de gris et des touches de bleu profond, notamment pour les boutons et les survols.

<img width="752" height="342" alt="Capture d’écran 2025-08-25 à 11 48 11" src="https://github.com/user-attachments/assets/168e599a-c7ea-47b8-981b-e3e24fb364a0" />


## La gamme secondaire

Afin de compléter cette gamme relativement sobre, 12 couleurs ont été définies pour accompagner la visibilité des compétences. Chaque couleur correspond à une compétence. L’association est prédéfinie en amont dans le code, il n’y a pas de personnalisation possible. Cette palette spécialement conçue pour les compétence repose sur 4 couleurs principales déclinées en 4 autres en ton clair et 4 dernières en ton foncé.

<img width="750" height="210" alt="Capture d’écran 2025-08-25 à 11 48 18" src="https://github.com/user-attachments/assets/f9bd0cae-bccb-4dc7-8302-48eb48e09be8" />


## La gamme tertiaire

Une dernière gamme vient compléter les deux précédentes. Moins prédominante, elle n’en reste pas moins essentielle. La sobriété de l’interface voulu permet de mettre en lumière cette troisième palette. Il s’agira essentiellement de couleurs surlignant accentuations et alertes dans la navigation : les badges, les statuts et les notifications. 

Ces couleurs se regroupent en deux tons pour deux types d’usages : il est possible d’utiliser le ton foncé en fond avec du texte blanc par-dessus (pour les notifications notamment) mais l’usage pré-requis est la bichromie ton sur ton. Ainsi, cette troisième palette permet d’offrir aux couleurs des deux premières palettes, un sous-ton. Elle embarque également d’autres nouvelles couleurs qui permettent de répondre aux nombreux statuts et badges disponibles dans l’interface. 


## Contrastes à respecter

Les couleurs utilisées dans ce design system respectent les critères d’accessibilité définis par le RGAA. La majorité d’entre elles proviennent directement du DSFR, garantissant leur conformité et leur robustesse. Les nouvelles teintes ajoutées ont été conçues en respectant les normes de contraste (notamment les exigences équivalentes au critère 3.2.1 WCAG). Chaque combinaison de couleurs a été préalablement testée et validée afin d’assurer une lisibilité optimale et une accessibilité renforcée.

<img width="757" height="388" alt="Capture d’écran 2025-08-25 à 11 49 02" src="https://github.com/user-attachments/assets/2f4cb3ba-b91f-4e1d-a183-d9e7a3d5a67f" />

Site de vérification d'accessibilité des contrastes : https://www.siegemedia.com/contrast-ratio

# LA POLICE DE CARACTÈRES

## Luciole, la police principale

* La police utilisée dans COFOLIO est Luciole, téléchargeable [ici](https://luciole-vision.com/fr/index.html). Créée en collaboration par le Centre Technique Régional pour la Déficience Visuelle et le studio typographies.fr, Luciole a été pensée pour offrir la meilleure expérience de lecture possible pour les malvoyants. Grâce à son contraste fort entre ses deux graisses "regular" et "bold" mais aussi une différenciation prononcée entre toutes les lettres, elle permet une lisibilité de lecture claire et agréable. Son caractère amical apporte une atmosphère légère et positive. Elle est utilisée pour tous les types de textes, en regular ou en bold, de 12 jusqu’à 48 px.
<img width="484" height="277" alt="Capture d’écran 2025-08-20 à 15 49 29" src="https://github.com/user-attachments/assets/76639684-513d-4078-a777-5eee29d5d67d" />

* Les règles de hiérarchie :
     * H1 62/94
     * H2 48/56
     * H3 40/60
     * H4 32/48
     * H5 26/40
     * H6 20/30
     * Body Subtitles S1 20/30 regular ou bold
     * Body Subtitles S2 18/27 regular ou bold
     * Body B1 16/24 regular ou bold
     * Body B2 14/21 regular ou bold
     * Caption 12/18
     * Button 14/14
<img width="451" height="671" alt="Capture d’écran 2025-08-20 à 15 55 54" src="https://github.com/user-attachments/assets/899d3862-ee06-43d8-b57f-29c7d53ab085" />



# LES COMPOSANTS UI

L’interface utilisateur de COFOLIO repose sur un ensemble de composants standardisés, réutilisables et cohérents. Ces composants constituent la base du design system et garantissent une expérience homogène, intuitive et accessible sur l’ensemble de la plateforme.

Chaque composant a un rôle précis (navigation, action, affichage d’information, mise en page) et répond à des règles fonctionnelles, ergonomiques et graphiques définies en amont. Leur bonne utilisation assure :
* La cohérence visuelle : respect de la charte graphique et maintien d’une identité claire.
* L’efficacité fonctionnelle : interactions compréhensibles, fluides et prévisibles pour l’utilisateur.
* L’accessibilité : respect des bonnes pratiques (contraste, lisibilité, navigabilité clavier, lecteurs d’écran).
* L’évolution constante : composants documentés, modulaires et réutilisables dans différents contextes.

La documentation qui suit décrit en détail chacun de ces composants : leur rôle, leurs variantes, leurs propriétés, leur comportement, ainsi que leurs contraintes techniques et ergonomiques. Cette approche permet aux équipes de conception et de développement de partager une vision commune et d’assurer une continuité tout au long du cycle de vie du produit.

Les composants sont répartis en quatre catégories, elles-mêmes scindées par sous-catégories.

## Catégorie Navigation et structure de page

### Le header :

### Le Footer :

### Le menu latéral :

### La pagination :

## Catégorie Composants interactifs et boutons

### Boutons : 
**Bouton principal (Primary Button)**
* Description : Sert à déclencher une action principale sur une page (valider, sauvegarder, publier). Variantes :
* Styles : 
* Tailles : 
* États : Enabled, Hover, Disabled
Propriétés : Texte facultatif (max. 25 caractères, verbe d’action), Icône facultative à gauche, au moins un des deux éléments doit être présent. Issue à privilégier : utilisation texte + icône
Comportement :
* Clic = exécute l’action définie par le contexte (soumission, redirection, ouverture modale).
* Si désactivé = aucune action, curseur non interactif.
* Contraintes : Responsive : s’adapte en largeur 100% sur mobile avec texte qui disparait au besoin.
* Exemple visuel : [capture des 5 états du bouton].

### Autres boutons : 

### Sélecteur : 

### Stepper : 

### Filtres : 

### Drop and down : 

### Accordéons : 

## Catégorie Affichage de contenu et widget

### Widget :

### Blocs Texte :

### Cards :

### Tableaux :

## Catégorie Fenêtres d'information et modales

### Messages d'alerte :

### Drawer:

### Fenêtre modale :

### Messagerie :


# LA BIBLIOTHÈQUE ICONOGRAPHIQUE

La bibliothèque d’icônes est issue de [RemixIcon](https://remixicon.com/) ou du kit Material Design de [Iconify](https://icon-sets.iconify.design/mdi/). Il est possible d’ajouter des icône issus de ces deux bibliothèques en veillant à respecter le style iconographique recommandé : linéaire et minimaliste. 

Les icônes sont généralement utilisés à côté des titres, dans les badges et dans certains composants UI « Card ». Leur taille est de 24x24 px à l’exception des badges où leur dimension est de 16x16 px. La couleur est souvent associé à la couleur du texte associé.

