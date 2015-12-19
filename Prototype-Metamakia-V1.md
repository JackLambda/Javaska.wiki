## Objectif principal

Réaliser un prototype jouable répondant aux critères basique et pragmatique du Game Concept

#### Sous-objectif 1 : La Map

* Il faut qu'elle réponde aux core features du projet, c'est à dire : dynamisme, nervosité, fluidité et le plus important les wall jump. Le level design de la map prototype doit donc être réfléchis au préalable, pour que le testeur puisse s'essayer directement au point fort du déplacement du personnage et s’apercevoir rapidement si : Son approche convient, la prise en mains, le fun qu'il procure, son utilité vis-à-vis des autres core features.
* Nous devons donc avoir une map au format 16:9 de 1920x1080 (30x17 tiles de x64), présentant des une surface et des une disposition des murs pensée pour un mécanisme de wall jump.

#### Sous-objectif 2 : Player

* La partie la plus importante du prototype, car c'est cette base qui va déterminer tout le reste des interactions du joueur avec l'environnement. Nous devons donc, "basiquement", travailler sur les trois C.

###### Character

Nous aurons une entité physique "Player" de 128x64. Sa vitesse sera modérément élevé et son accélération très élevé pour qu'il n'y ait pas de temps mort ou de ralentissement entre la position statique -> en mouvement ainsi que le changement de sens. Cela viendrait casser la dynamique de jeu, et ne répondrait pas aux besoin de fluidité et de nervosité. Il faut que le personnage répondent rapidement aux décisions du joueur, pour que celui-ci soit mettre de ses choix et non pas tributaire de la cadence imposé par le jeu.  