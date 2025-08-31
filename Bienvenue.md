Bienvenue sur la page du wiki qui servira à accueillir toutes les vidéos/photos démo du projet

# Espace de travail 

Les circonstances de développement de ce Tfe se sont révélées assez particulières, n'ayant pas assez de place dans ma chambre, j'ai été contraint de trouver un endroit pouvant accueillir mon ordinateur et mon Piano. 

J'ai donc établi mon espace de travail dans mon garage on la lumière du jour ne pénètre pas et ou mon téléphone sert de fournisseur d'accès à internet puisque le wifi domestique ne vient pas jusqu'ici.

On dit qu'il faut toujours séparer l'espace de vie de l'espace de travail, eh ben voilà chose faite. 

(Merci Maman pour les photos)

<img src="https://github.com/user-attachments/assets/9bbe3b34-f95f-425e-9385-ed89e6b422c7" width="400"/>
<img src="https://github.com/user-attachments/assets/8e40859d-8736-4da5-9c33-50fc6a0d54f5" width="700"/>
<img src="https://github.com/user-attachments/assets/f2670cad-4190-470b-9c57-df349401f99c" width="700"/>
<img src="https://github.com/user-attachments/assets/5a98b86b-8808-4fbd-8e7b-285fad6596f5" width="400"/>



# Mode composition 

Bref état des lieux, la démo du mode composition permet de s'enregistrer en train de jouer un morceau de piano avec un retour visuel sympathique et colorée sur l'interface de jeu. 

A la fin de l'enregistrement l'application a enregistré toutes les notes jouées dans le format midi.

Avec ce fichier on peut : 
- soit l'exporter à la main puis utiliser la feature d'importation du site web pour l'enregistrer en base de données
- soit utiliser la feature dans unity directement qui appelle une api du backend et qui enregistre la musique en base de données également 

## Vidéo d'enrengistrement 

Me voilà en train de jouer et d'enregistrer une parte d'un morceau de Sofiane pamart, veuillez excuser la qualité du son/vidéo, je n'ai pas le meilleur téléphone du monde et l'acoustique dans un garage n'est pas la meilleure non plus.

 
### Vidéo dans mon garage
[Vidéo Démo](https://drive.google.com/file/d/1Vw9TE0stf6Jjs_IamEcaKORxsrlYnme8/view?usp=sharing)
### Retour visuel in game (Vidéo + photo) 
[Vidéo Démo](https://drive.google.com/file/d/1JSounWLdbeYzuS7mDF8i4cQa0N5hFKLq/view?usp=sharing)

<img width="2538" alt="Ecran" src="https://github.com/user-attachments/assets/42700dcc-2c2b-4ffb-90c0-b6d156c807b4" />

## Export du fichier 

Voici le midi qui est sorti de cette session d'enregistrement démo

[Fichier Midi](https://drive.google.com/file/d/1Kkpag061ZxNqEqGB7NciU_lKShdaHr-5/view?usp=sharing)

### Enregistrement via api 

Sur la démo unity, on peut à la fin de l'enregistrement, enregistrer directement le morceau via une api en remplissant les champs nécessaires via une interface dédiée 

<img width="400" height="450" alt="image" src="https://github.com/user-attachments/assets/696c2b64-a123-424f-9804-b0b3190b80aa" />
<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/8343df31-2074-4045-b94f-19206e54eb87" />


### Enregistrement via importation sur le site web 



On peut aussi si on le souhaite utiliser le fichier midi pour importer manuellement la chanson sur la page dédiée du site web 



<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/bf09711f-e447-4fb8-97e8-34fc49460319" />



Cette façon de faire permet plus de contrôle puisqu'on peut prévisualiser la chanson 



<img width="1100" height="400" alt="image" src="https://github.com/user-attachments/assets/b2734c1a-4fe7-42d3-9a2f-68ab8e8626f7" />

### Chansons disponible au jeu 

Une fois les chansons importées, elles seront disponible pour les autres mode de jeu

<img width="937" height="495" alt="image" src="https://github.com/user-attachments/assets/41fdc55b-d007-40e3-b73f-72ce4a83e431" />


# Mode Jeu 
# Mode Apprentissage 


# Partie Réalité virtuelle 

Comme vous avez pu le remarquer, les démos présentées jusqu'ici se passent dans un environnent 3d, ce qui est déjà bien, mais les différents modules manquent cruellement d'intégration avec un espace en réalité mixte.

En effet, au moment ou j'écris ces lignes je n'ai pas réussi à appréhender correctement tout les aspects concernant la Réalité virtuelle.
Cette technologie et toutes ces ramifications sont à l'heure actuelle encore relativement opaques pour moi.
Je sens malgré tout que je l'objectif touche du doigt et que je ne suis pas loin du but. 

Concernant cette partie du TFE voici les objectifs qui ont été atteints : 

### Toutes les dépendances techniques sont implémentées 
[cfr Cahier des charges](https://docs.google.com/document/d/1GDbSacdepJEOklj0wwEAS3M6s7CGyYghPAHPshr6oz8/edit?usp=sharing)

- **Rig XR et calibration de l’environnement**
- **Passthrough**
- **Utiliser les mains comme contrôleur**
- **Suivi des mains**
- **Calibration du clavier physique**

### Authentification 

J'ai un formulaire de connexion qui permet via une api de s'authentifier au près du site web 
L'interface est "cliquable" via les mains de l'utilisateur, de loin via un RayCast mais aussi de près grâce au toucher
Les input de texte font apparaître un clavier de saisie virtuel qui réagit au toucher 

[Video]()

### Placage des ancres et calibration d'un clavier 

Pour pouvoir placer le clavier de jeu par dessus le clavier réel de piano, l'utilisateur doit placer deux ancres aux extrémités
du clavier réel. 

Le clavier est ensuite placé et persisté en interpolant la position des deux ancres. 

Pour le moment c'est un objet quelconque qui est placé, mais dans la version finale, ça sera un clavier stylisé et transparent qui laissera les touches réelles visibles. Il y aura aussi des paramètres pour permettre une gestion plus fine du clavier si la position n'est pas exactement superposé au clavier réel (hauteur, gauche-droite, nombre de touches, etc ...)

### Prototype de menu du jeu 

La dernier élément intégré a cette séquence d'évènements est l'apparition du prototype du menu du jeu, avec le quel on peut aussi intéragir 





# Site web 