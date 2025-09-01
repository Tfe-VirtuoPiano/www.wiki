Bienvenue sur la page du wiki qui servira à accueillir toutes les vidéos/photos démo du projet

# Espace de travail 

Les circonstances de développement de ce Tfe se sont révélées assez particulières, n'ayant pas assez de place dans ma chambre, j'ai été contraint de trouver un endroit pouvant accueillir mon ordinateur et mon Piano. 

J'ai donc établi mon espace de travail dans mon garage on la lumière du jour ne pénètre pas et ou mon téléphone sert de fournisseur d'accès à internet puisque le wifi domestique ne vient pas jusqu'ici.

On dit qu'il faut toujours séparer l'espace de vie de l'espace de travail, eh ben voilà chose faite. 

(Merci Maman pour les photos :heart: )

<img src="https://github.com/user-attachments/assets/9bbe3b34-f95f-425e-9385-ed89e6b422c7" width="400"/>
<img src="https://github.com/user-attachments/assets/8e40859d-8736-4da5-9c33-50fc6a0d54f5" width="700"/>
<img src="https://github.com/user-attachments/assets/f2670cad-4190-470b-9c57-df349401f99c" width="700"/>
<img src="https://github.com/user-attachments/assets/5a98b86b-8808-4fbd-8e7b-285fad6596f5" width="400"/>


# Commun à tout les modes 

Pour tout les modes de jeu excepté la partie VR, la connexion au backend est lancé automatiquement au début d’exécution du programme avec mes
identifiants
Je stocke ainsi mon token et mon userId pour les futurs interactions avec le backend dans les différentes séquences de jeu  

<img width="456" height="286" alt="image" src="https://github.com/user-attachments/assets/21caf76f-92db-49cf-8967-64cb66ae71b2" />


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

<img width="600" height="380" alt="image" src="https://github.com/user-attachments/assets/41fdc55b-d007-40e3-b73f-72ce4a83e431" />


# Mode Jeu 

Bref état des lieux, le mode de jeu me permet de jouer toutes les musiques disponibles, c'est à dire les morceaux publique de la librairie de jeu, ainsi que les musiques importées / composées. 

Les morceaux sont jouées sur un clavier dans un espace 3d avec les notes du morceaux défilant sans interruption
un retour visuel est donné pour la touche de piano pressée ainsi que pour la note jouée (la note devient verte)

Après avoir choisi le morceau, les notes vont défiler au tempo de la musique en question, et trois métrique vont être collectées : 
- le score, qui va être incrémenté à chaque bonne note jouée avec des points
- le multiplicateur, qui va lui aussi être incrémenté à chaque bonne note jouée et qui va avoir un impact sur la quantité de points ajouté au score
- le combo, qui est juste une métrique informative 

Le combo et le multiplicateur sont remis à leur valeur par défaut quand une mauvaise note est jouée

A la fin du morceau, une api est appelée pour enregistrer cette session de jeu dans la base de de données

## Import du morceau 

Pour cette démo et celle d'après je vais importer un morceau de type gamme via le site web 

<img width="300" height="350" alt="image" src="https://github.com/user-attachments/assets/a911b6a6-aac9-4617-a8fc-afdd48475b4d" />
<img width="700" height="270" alt="image" src="https://github.com/user-attachments/assets/05e3eb0d-3758-4bbf-b841-83ec6f011d41" />

## Sélection du morceau                                      

Sur unity, j'ai une interface qui me permet via une api, de charger toutes les chansons disponibles au jeu depuis la base de données et d'en sélectionner une pour pouvoir la jouer 

<img width="500" height="600" alt="image" src="https://github.com/user-attachments/assets/13a572f4-aef1-468c-a1ab-8c4c13bf4fa5" />

- **Résultat de l'appel api**
<img width="450" height="100" alt="image" src="https://github.com/user-attachments/assets/adca031d-025f-4b5a-9a05-d5d2254a63a1" />


## Session de jeu 

Voici le contrôleur principal de la session de jeu, il me permet de démarrer d'avoir une vue d'ensemble sur la session en cours, j'y ai des raccourcis pour : 
- **Démarrer la session**
- **Mettre la session en pause**
- **Recommencer la session**
- **Raccourcis d'autres menus**
- **Voir les scores en temps réel**
- **Voir la chanson qui va être jouée**
- **etc...*


<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/00011655-6f3d-4732-b61f-06e2e7c2851d" />

**Sauvegarde automatique du score en base de données à la fin de la chanson** 

<img width="398" height="78" alt="image" src="https://github.com/user-attachments/assets/3c427d77-0a70-4892-9b5a-fff5f3c8b6fc" />

**Interface de jeu**

<img width="1929" height="634" alt="image" src="https://github.com/user-attachments/assets/29f3c2bd-20a9-455b-8c5f-1fdc1b76ad5d" />


## Vidéos démo

[Vidéo interface](https://drive.google.com/file/d/1wIi61t-U_DOIwNfK6MeMEafglHKRDCCC/view?usp=sharing)

[Vidéo Garage](https://drive.google.com/file/d/1f5o7RGgymyiFhqWxqITi4uLR4fFfEhiD/view?usp=sharing)

## Retour sur le site pour voir l'historique se mettre à jour

<img width="534" height="286" alt="image" src="https://github.com/user-attachments/assets/3d0ea637-8b52-4200-9a42-2f479308b91e" />


# Mode Apprentissage 

Le mode apprentissage ressemble a première vue beaucoup au mode jeu, mais excepté la ressemblance au niveau de l'interface, la séquence de jeu et tout autre. 

Les notes dans le mode apprentissage s'arrêteront de défiler tant qu'elles ne sont pas jouées, permettant ainsi d'avancer au rythme de celui qui joue. 

Trois métriques sont récoltées dans ce mode ci : 
- **Le nombre de notes correctes** : notes jouées au bon moment au bon endroit 
- **Le nombre de mauvaises notes** : notes jouées trop tôt, notes en dehors de la partition etc ...
- **Le nombre de notes manquées** : ce sont les notes qui se sont arrêtées trop longtemps sans qu'elles ne soient jouées 

Ces trois métriques vont servir au site web pour attribuer une note de performance et une note de précision 

En plus de ça, ce mode admet plus de contrôle sur la session, voici les paramètres qu'on peut influencer : 
- **Le tempo de la chanson => +/- rapide** 
- **On peut faire boucler la chanson sur plusieurs mesures pour pouvoir s'entraîner sur une partie particulière**
- **On peut choisir la main avec la quelle on veut jouer (gauche/droite/les deux), les notes sont activées/désactivées en conséquence** 
- **Activer ou désactiver l'arrêt du défilement des notes**

Ici, l'enregistrement en base de données est manuel, laissant la possibilité d'arrêter la session uniquement quand on le souhaite 

## Séléction du morceau 

Même système que pour le mode jeu, on charge les musiques via api, et on choisit dans une interface dédiée

## Session D'apprentissage

Voici le contrôleur principal du mode qui permet toutes les fonctionnalités de contrôle que j'ai cité plus haut 

<img width="601" height="779" alt="image" src="https://github.com/user-attachments/assets/081900b6-bc5c-464e-bffd-60c7e36de81f" />

**Retour de l'api après enregistrement manuel**

<img width="763" height="40" alt="image" src="https://github.com/user-attachments/assets/3d39b7e4-6549-4e16-9973-9c1cd4748af2" />

## Interface de jeu

<img width="1079" height="400" alt="image" src="https://github.com/user-attachments/assets/0becf70c-a4a3-4709-9b14-76659c30f30f" />
<img width="1087" height="400" alt="image" src="https://github.com/user-attachments/assets/13313440-b5c9-455d-85ea-5f0f261277c1" />

## Vidéos démo 

[Vidéo interface main droite](https://drive.google.com/file/d/1hNrnV4UD2Q5j8fHKJ8US34Wrjzf_aUKP/view?usp=sharing)

[Vidéo interface main gauche](https://drive.google.com/file/d/1wPtRjEhvfUVXh0DYRiOOpj61QAgiUJWe/view?usp=sharing)

[Vidéo interface deux mains](https://drive.google.com/file/d/1EIcaHz2MAxIK1cZBHOGo0aRVXl9ayTdl/view?usp=sharing)

[Vidéo garage deux mains](https://drive.google.com/file/d/1f6IADtIDLCVs0Mif-Ix9KqxYyV6QVDbK/view?usp=sharing)

## Retour sur le site web 

Voilà les sessions effectuées pendant la démo 

<img width="1155" height="200" alt="image" src="https://github.com/user-attachments/assets/1c3283c6-3d9f-4f48-ad2c-ae550714fd30" />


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

[Vidéo Garage](https://drive.google.com/file/d/1ZzytWEPWRyd1zsVpXCjrP544ZUdpZLBF/view?usp=sharing)

### Placage des ancres et calibration d'un clavier 

Pour pouvoir placer le clavier de jeu par dessus le clavier réel de piano, l'utilisateur doit placer deux ancres aux extrémités
du clavier réel. 

Le clavier est ensuite placé et persisté en interpolant la position des deux ancres. 

Pour le moment c'est un objet quelconque qui est placé, mais dans la version finale, ça sera un clavier stylisé et transparent qui laissera les touches réelles visibles. Il y aura aussi des paramètres pour permettre une gestion plus fine du clavier si la position n'est pas exactement superposé au clavier réel (hauteur, gauche-droite, nombre de touches, etc ...)

[Vidéo garage](https://drive.google.com/file/d/1WcfNDgtXAjZFd3djANthUesmxkT9t1V9/view?usp=sharing)

### Prototype de menu du jeu 

La dernier élément intégré a cette séquence d'évènements est l'apparition du prototype du menu du jeu, avec le quel on peut aussi intéragir 

[Vidéo garage](https://drive.google.com/file/d/1j1gts2mHFp33Xu2zOzWAun0ITMkScsNN/view?usp=sharing)


# Site web 

Je vous invite à aller voir par vous mêmes, vous pouvez vous connecter avec mon compte pour avoir un set de données complet: 
- mail : **ldevroye1@gmail.com**
- mot de passe : **Lilian123** 
- lien : **[Virtuo piano](https://virtuo-piano.vercel.app/auth/login)**

Soyez curieux, baladez-vous, cliquez partout,..
