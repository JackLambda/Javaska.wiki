## Objectif principal

Création et mise en place d'une interface Client <-> Utilisateur

#### Sous-objectif 1 : Menu

* Réflexion sur le menu d'accueil (Style Police ; Taille ; Emplacement ; Animation ? ; Background ? ; Musique ? ;)
* Création et ajout d'un menu d'accueil basique : Menu V0.1

#### Sous-objectif 2 : UI

* Réflexion sur l'interface utilisateur in game (Donnée(s) nécessaire(s) à afficher ? ; Pertinence ? ; Taille - Emplacement ? ;)
* Création et ajout d'une UI basique : UI V0.1

#### Objectif(s) auxiliaire(s)

* Réflexion sur la mise en place d'un tableau des scores (de ce fait, réflexion sur un compteur kill/death, gestion des données, kill tag..?)

#### Commentaire

Ici, on note encore une fois un ajout plus conséquent de contenu visuel que technique mais l'un ne va pas sans l'autre et le tableau des scores amène à se poser des questions sur la mise en place d'un compteur kill/death dans les prochaines versions.

#### Synthèse générale

A ce stade du développement, nous avons donc un projet qui commence doucement à prendre forme, si rien n'a été laissé de coté nous avons : 

* Un client qui se lance -> Loading screen = Initialisations des variables + Chargement des ressources
* Un menu d'accueil
* Une session qui se lance -> render = Rendu + affichage de la scène
* Possibilité d'effectuer des déplacements latéraux et de sauter
* Possibilité de tirer un projectile qui -> Si touche cible ennemie -> Cible meurt