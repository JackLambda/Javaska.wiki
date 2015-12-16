## Objectif principal : 

Création et ajout d'une fonction "Attaquer" pour l'entité "Player", attaque qui lancera un projectile

#### Commentaire

Avant de se lancer à bras le corps dans cette étape, posons nous quelques questions. Comment fonctionne précisement une fonction "Attaquer" et, dans notre cas, un lancement de projectile ?

Plusieurs choses rentrent en comptes. Nous devons tout d'abord créer une entité "Porjectile", qui sera la base de notre attaque. Ensuite, il faut réfléchir à l'avenir, et comme un système de skin sera mis en place, nous devons réflechir à comment procéder pour que lorsque le joueur changera son skin d'armes (arme + boule d'énergie + apparance projectile), l'apparance du projectile s'adapte immédiatement.

Ensuite, le projectile ne tombe pas du ciel par magis, il va donc falloir lui attribuer un point d'origine (point de départ du projectile et de l'animation). Nous devons ensuite parametrer des attributs pour le projectile qui vont définir sa dynamique dans le gameplay (vitesse, acceleration, rapport à la gravité...). De plus, pour qu'une attaque soit effective, elle doit toucher sa cible, un système de collision doit donc être instaurer sur le projectile.

Pour finir, à quoi sert une attaque ? -> à affaiblir / tuer sa cible. Comment tuer un être immortel ? Eh oui, notre entité "Player" n'a pas d'attribut "Point de vie", comment pourrait-on les faire descendre à 0 pour le tuer alors ? -> NOus devons donc créer un attribut "Point de vie" pour l'entité "Player".

#### Synthèse V0.2

Dans cette version, nous allons donc :

* Créer un attribut "Point de vie"
* Créer une entité "Projectile"
* Définir un point d'origine de "Projectile"
* Parametrer "Projectile" (Vitesse...)
* Créer et ajouter une collision à "Projectile"

#### Sous-objectif 1 : Et iSbq dit "Que la vie soit !"

* Réflexion et recherche sur le système de points de vie
* Création d'un attribut / d'une classe "Point de vie" pour l'entité "Player"

#### Sous-objectif 2 : Projectile à tous les étages

* Dans le Game Engine, nous allons créer une nouvelle entité "Projectile", qui sera le résultat de notre action "Attaquer". Cette entité se verra attribuer des parametres un peu plus tard.
* Nous allons maintenant définir un point d'origine pour "Projectile", point duquel il partira lors de l'action "Attaquer". Grâce à la création de ce point, nous allons pouvoir commencer nos essais de tire et nos parametrages.
* Nous allons à présent effectuer les premiers parametrages du projectile, pour qu'il réponde à nos critères (dynamisme, nerveux, fluide...). Nous allons donc jouer sur sa vitesse, son acceleration, sa taille et son rapport à la gravité.
* Pour finir, nous allons lui ajouter un attribut de collision, car comment toucher l'ennemi si le Game Engine ne détecte pas que le projectile touche la cible ?

#### Commentaire

L'ajout d'une fonction "Attaquer" est primordiale et doit être rapidement mis en place dans le projet. C'est le centre névralgique qui va définir le dynamisme des parties via ses paramétrages (Vitesse, gravité, temps de recharge...). L'ajout d'une fonction n'est pas si simple, on ne peut pas seulement appuyer sur le bouton "Attaque" pour que l'attaque s’exécute convenablement. Pour qu'une attaque soit fonctionnelle à 100%, il faut que l'action "Attaquer" retire des points de vie à l'adversaire, car c'est le principe d'une attaque, faire perdre de la santé. Un attribut "Point de vie" doit donc être créé pour l'entité Player, pour que l'action "Attaque" puisse la faire tomber à 0 pour tuer l'adversaire. Un système de collisions "Projectile" / "Player" doit donc être mis en place.

#### Synthèse générale

Nous avons un projet qui a fait un grand pas en avant en se voyant ajouter une fonction "Attaque".

Nous pouvons donc : 

* Lancer une scène dans le Game Engine
* Se déplacer dans la scène et sauter
* Lancer un projectile qui, si il touche un ennemi, le tue