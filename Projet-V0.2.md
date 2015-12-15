## Objectif principal : 

Ajout d'une fonction "Attaquer" pour l'entité "Player"

#### Sous-objectif 1 : Qu'est-ce que cela implique ?

* Mise en place d'un système de santé (Ajout d'une propriété "Point de vie" à l'entité "Player")
* Mise en place d'un système d'attaque : Grosseur du projectile ? ; Gravité ? ; Tire rectiligne ? ; Vitesse du projectile ? ;
* Mise en place d'une physique sur le projectile (Collision nécessaire pour déclencher un trigger. Si projectile touche Player, alors Point de vie perdu)
* Système d'attaque : Visée à la souris = Get cursor position ; Le projectile est tiré en direction du curseur de la souris
* Réflexion sur la collision du projectile : Définition d'une Hitbox ? ; Pixel perfect ? ;

#### Commentaire

L'ajout d'une fonction "Attaquer" est primordiale et doit être rapidement mis en place dans le projet. C'est le centre névralgique qui va définir le dynamisme des parties via ses paramétrages (Vitesse, gravité, temps de recharge...). L'ajout d'une fonction n'est pas si simple, on ne peut pas seulement appuyer sur le bouton "Attaque" pour que l'attaque s’exécute convenablement. Pour qu'une attaque soit fonctionnelle à 100%, il faut que l'action "Attaquer" retire des points de vie à l'adversaire, car c'est le principe d'une attaque, faire perdre de la santé. Un attribut "Point de vie" doit donc être créé pour l'entité Player, pour que l'action "Attaque" puisse la faire tomber à 0 pour tuer l'adversaire. Un système de collisions "Projectile" / "Player" doit donc être mis en place.

#### Synthèse générale

Nous avons un projet qui a fait un grand pas en avant en se voyant ajouter une fonction "Attaque".

Nous pouvons donc : 

* Lancer une scène dans le Game Engine
* Se déplacer dans la scène et sauter
* Lancer un projectile qui, si il touche un ennemi, le tue