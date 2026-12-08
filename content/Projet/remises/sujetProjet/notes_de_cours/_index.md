+++
title = "Note de cours"
weight = 2
+++

## 1. Introduction

Avez-vous déja eu une idée de logiciel en tête, et qu'après des heures de développement l'application agit de façon imprévue? Ce comportement inatendu s'appelle de l'émergence. Alors qu'est ce que l'émergence et comment pouvons-nous s'assurer que nos logiciels agissent comme ils sont supposé?

### Qu'est-ce que l'émergence?

Lorsque l'on décrit l'émergence dans les logiciels, il est nécessaire de revenir à la base, la création de la vie. En effet, l'émergence est lorsque plusieurs éléments simples, lors d'une interaction se crée de nouveau comportement qui émerge de ceux-ci. Donc, on a aucun moyen de deviner la nouvelle chose qui apparait de ces interactions en regardant seulement un élément isolé.

Voici quelques exemples simple qu'on retrouve dans la nature :

- **Les colonies de fourmis**. Une seule fourmi seule est assez limité dans ses capacités, et suit des règles simples comme suivre une odeur et déposer des phéromones. Cependant, lorsque des milliers ou mêmes des millions se retrouve ils créent des colonies et des structures complexes avec chaque fourmi qui possède un rôle hierarchique crucial a leur survie. Leur comportement intelligent émerge de la colonie et aucune caractéristique de la fourmi ne peut décrire ce comportement inatendu.

- **L'eau liquide**. L'eau est un comportement émergent qui provient de la simple molécule H₂O, lorsque des grandes quantités de molécule et d'atome se retrouve ils créent la caractéristique de l'eau liquide que nous connaissons.

![Comportement émergent de l'intelligence des fourmis](fourmi.png)

En tant qu'être humain, nous sommes un résultat purement émergent. Rappelons-nous que tout est à la base construit d'atome, par la suite ceux-ci se joignent pour devenir des molécules, pour ensuite faire des cellules vivantes. Nous sommes faites de milliards de ces cellules, les caractéristiques simples d'un atome n'a aucune caractéristique de faire des êtres humains pouvant penser et se régénérer. C'est le phénomène de l'émergence!

### L'émergence dans les systèmes complexes

Maintenant que nous connaissons ce qu'est l'émergence, comment celle-ci se produit dans des systémes complexes artificielle? Les humains s'évolue toujours grâce a l'émergence, c'est pour cela que nous savons pas ce que nous réserve les recherches futurs. 

Une structure hiérarchique peut émerger et lorsque plusieurs composants intéragissent ensemble cela crée des motifs structurel et organisationnel. Voici une exemple d'émergence structurel crée par la conception humaine :

- **L'automobile**. La voiture n'est pas crée en une seule simple invention, c'est la conception de plusieurs pièces (roues, moteur, etc.) qui crée la voiture que nous connaissons aujourd'hui. C'est avec des centaines et des centaines d'années d'ingénierie humain qu'émerge cette invention. Avec la création du premier moteur à combustion, personne n'a pu deviner ou prédire la création de la voiture, elle émerge avec l'interaction de plusieurs composants sans aucune règle.

- **Le traffic**. Après l'invention de l'automobile, un autre problème émerge sans aucune prédiction. Une fois la production de voiture globaliser, chaque véhicule intéragit entre eux et cette interaction fait émerger le traffic.

![L'émergence du traffic](traffic.png)

> [!INFO]
> L'émergence dans des systémes complexes d'ingénierie ne peut pas être étudier en analysant chacun des composants individuellement. Voila la caractéristique principal de l'émergence.


## 2. Émergence dans les logiciels

Maintenant que nous pouvons expliquer des comportements émergents dans notre société, qu'en est-il pour les logiciels? L'émergence est une réalité beaucoup plus fréquente et réelle pour la conception de logiciel. La complexité et les possibilités d'interaction de ceux-ci, font d'un logiciel impossible de prédire son comportement réelle en production.

L'importance de tester une application avant sa publication est crucial, mais ne peut jamais 100% du temp prédire son comportement réelle. C'est des comportement qui émerge lorsque chaque composants et utilisateurs interagissent entre eux.

**Il existe deux type d'émergence dans les logiciels :**

### Émergence subie

Les comportements inprévisible du logiciel que personne n'a conçue, malgré la compréhension total du logiciel et des test rigoureux.

- **Concurrence :** lorsque plusieurs actions fait par des utilisateurs au même moment cause des erreurs inatendus.
- **Tempête de retries :** lors d'une action spécifique sur un service en panne cause des essais en boucle ce qui ralentit encore plus ce service.
- **Panne en cascade :** une série de panne qui se propage par l'utilisation d'un et de l'autre.
- **Cas limite spécifique :** des interactions de fonction qui font un résultat défaillant seulement visible à l'interaction.

![Tempête de retries](panne.png)

> [!WARNING]
> Ces problèmes émerge seulement à l'interaction et sont invisible à l'oeil nue.

### Émergence recherchée

Dans certains cas, le logiciel est crée spécialement pour avoir un comportement inattendu ou dynamique pour avoir un comportement global que personne n'a codé. Voici quelques exemple de cette émergence :

- **Algorithme dynamique :** selon les préférences de l'utilisateur modifier les interactions que celui-ci peut avoir. (ex. préférence d'achat, *scrolling* réseaux sociaux etc.)
- **Génération procédural :** dans les jeux vidéos, la génération de carte, bruit ou texture peuvent être généré procéduralement afin d'avoir des milliers de possibilité sans nécessairement tout coder à la main.

![Génération de terrain procédural](procedural.png)

- **Réseau neuronal :** pour le développement de système intelligent et l'apprentissage automatique.
- **Simulation :** par exemple la simulation de traffic, est de milliers d'agent qui se déplace avec des règles simples qui fait un résultat réaliste. Voici une ressource intérressante sur la programmation de simulation de fluide :

{{< youtube rSKMYc1CQHE >}}


### Émergence organisationnel d'écosystème

En reprenant notre exemple du traffic, ceci est un structure d'organisation qui se forme lors de l'intéraction de nombreux véhicule. Ce concept est pareil dans les logiciels. La structure interne d'un logiciel est émergente : l'architecture, le design et la programmation sont toute des aspects critiques pour faire fonctionner un logiciel. 

La performance, fiabilité et la facilité de modification est le résultat de tout ces aspects qui interagissent ensemble qui font le logiciel.

![Architecture d'un logiciel](architecture.png)

Voici quelques exemples communs d'émergence organisationnel d'écosystème :

**1. La Loi de Conway**

> "Toute organisation qui conçoit un système, au sens large, concevra une structure qui sera la copie de la structure de   communication de l’organisation." - M. Conway 

Une organisation technologique lors de la conception de divers produit émerge une architecture que personne n'a prédit. La communication nombreuses entre chaque personne, qui parle à qui, qui dépend de qui, qui valide quoi, dessine l'ensemble du projet. Donc une structure émerge de ce système.

**2. La loi d'Hyrum**

> "Avec assez d’utilisateurs, tout comportement observable de ton API, même non documenté, sera utilisé par quelqu’un. Le « contrat réel » émerge de l’usage, pas de la spécification." - H, Wright

Si une interface possède assez d'utilisateur, le design se émergera collectivement avec l'utilisation du logiciel. La direction d'implementation du logiciel suit une documentation explicite de l'application et implicite prise par l'utilisation. 

### Exemples de comportement émergent

Dès les années 1970, plusieurs mathématicien recherche déja à expliquer ces comportements émergents. Grâce aux règles simples d'un composant, ceux-ci remarque rapidement que l'interaction entre eux-même émerge des comportements inprévisible.

**Les Boids**

Développé par le mathématicien *Craig W. Reynolds* en 1986, celui-ci simule une bande d'oiseau en vol. Chaque boids (oiseau) possède des règles simples, mais lors d'interaction entre eux ils simulent très réalistiquement des oiseaux en vols. Aucune caractéristique des règles simples de chaque boids ne décrit ce comportement, par contre il émerge. Voici ces trois règles :

- *La cohésion* : chaque boids est attiré de l'un des autres.
- *La séparation* :  2 boids ne peuvent pas se trouver à la même endroit.
- *l'alignement* : chaque boids essaye de suivre un même chemin pour rester ensemble.

Ces règles simples crée des zones autour de chaque boids, une zone de répulsion, une zone d'orientation et une zone d'attraction.

![Simulation comportement boids](boids.gif)

*Ces règles simples crée l'illusion du comportement d'oiseau volant ensemble, cette simulation est beaucoup utilisé pour simuler ceux-ci dans les jeux vidéos ou films.*