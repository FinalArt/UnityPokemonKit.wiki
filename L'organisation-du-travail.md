Le projet UPK emploie la méthodologie Agile Scrum, empruntée au monde professionnel du développement logiciel.

### Qu'est ce qu'une méthodologie Agile ?

Une méthodologie dite **Agile** définit un cadre de gestion de projet qui se veut plus pragmatique qu’une méthode de développement traditionnelle (comme le *Cycle en V*). En effet, elle raisonne avant tout *produit* et non *projet*, avec un processus de développement itératif et incrémental.

Il existe un certain nombre de méthodologies Agiles, dont voici une liste non exhaustive : 
* Rapid Application Development (RAD, 1991)
* **Scrum** (1996)
* Feature Driven Development (FDD, 1999)
* Extreme programming (XP, 1999)
* Adaptive software development (ASD, 2000)
* Crystal clear (2004)

L’équipe de développement UPK emploie la méthodologie Agile **Scrum**, qui permet une certaine flexibilité face à l’évolution des priorités et des besoins de l'utilisateur.

### Quels sont les acteurs de Scrum ? Quelles sont leurs attributions ?

Dans la méthodologie Scrum, il existe trois entités principales distinctes : 
* Le **Product Owner** spécifiant les fonctionnalités à implémenter.
* Les **Développeurs** transformant les besoins exprimés en fonctionnalités concrètes
* Le **Scrum Master** s’assurant que la méthodologie est correctement appliquée

Toutefois, nous avons dû adapter cette organisation à nos propres besoins, comme le recommande le Manifeste Agile c'est ce que l'on appelle une *scrumayonnaise*). Ainsi, dans UPK : 
* Le **Product Owner** spécifie les fonctionnalités, les éléments graphiques, les comportements, les données à implémenter. De plus, il s'assure de la conformité et du bon fonctionnement du travail réalisé par les *créateurs*. Dans l'idéal, ses compétences techniques doivent être limitées (il doit penser *fonctionnel* et non *développement*) et il doit disposer de solides connaissances métier (un savoir faire dans la création de jeux vidéos Pokémon).
* Les **Créateurs** (les *Développeurs* dans Scrum) ne sont pas chargés uniquement du code, mais peuvent travailler aussi bien sur de la programmation, de la mise en scène, de la création graphique 2D/3D ou sonore, de la réalisation de tutoriels écrits ou filmés et de la maintenance de données.
* Le **Scrum Master** fait partie des créateurs, mais à une vue d'ensemble sur le projet ainsi que des aptitudes à comprendre et travailler sur l'intégralité des domaines liés au projet. Il gère l'équipe, tout en assurant un maximum de liberté individuel, et s'assure du bon fonctionnement de la méthodologie.

### Principe de fonctionnement

#### Backlog produit
En début de projet, une liste des fonctionnalités à implémenter est établie : c’est le **backlog du produit**. Ce dernier est complété au fur et à mesure de l'avancement du projet. Chaque fonctionnalité se voit donner une importance définie de manière relative par rapport aux autres. *Ex : une fonctionnalité avec une importance de "2" est plus importante qu'une fonctionnalité avec une importance de "1".*

#### Sprint
Le développement prend place dans ce qu’on nomme un **sprint** : une période comprise normalement entre 2 et 4 semaines, que l’on répète jusqu’à la fin du projet. L'équipe d'UPK a fait le choix de fixer les sprints à 4 semaines, soit 1 mois : l'absence de synchronisme entre les créateurs ne permet pas des sprints trop fréquents (il faut que chacun est le temps d'effectuer son travail, quand il le peut).

#### Backlog sprint
À chaque début de sprint, un ensemble de fonctionnalités issues du backlog produit sont sélectionnées, selon leur ordre de priorité, pour être traitées dans ce sprint : c'est **le backlog du sprint**. Chaque fonctionnalité devient une **histoire** sous la forme d'un **ticket** (détaillés [ici](La-réalisation-du-travail)). Enfin, à chaque fin de sprint, un produit potentiellement livrable est mis à disposition du client. Cette version doit apporter la plus grande valeur métier possible.

<div align="center">
	<img src="http://img11.hostingpics.net/pics/185147Orgamethodoscrum.png"/>
</div>

#### Scrums (mélées)
La méthodologie Scrum s'appuie sur un travail journalier, dans un contexte professionnel. Toutefois, étant donné les occupations de chacun, il est nécessaire d'adapter son fonctionnement. Ainsi, les créateurs peuvent travailler quand bon leur semble durant toute la semaine. En revanche, des **mêlées** (*scrum* en anglais) hebdomadaires (et non pas quotidiennes comme définit par la méthodologie) se tiendront le weekend. Durant ces dernières, chacun devra prendre parole à tour de rôle afin de : 
* Présenter ce qu'il a fait cette semaine
* Les problèmes qu'il a rencontré et les potentielles solutions envisagées
* Ce qu'il a prévu de faire pour la semaine suivante

De telles réunions sont très importantes afin que chacun puisse suivre l'avancée des autres, mais aussi pour que le projet puisse avoir une réelle communication interne. Quelques règles sont à respecter durant ces réunions : 
* Un ordre de passage sera définit dès le premier scrum. Il devra être respecté pour tous ceux qui suivent.
* Seule la personne qui a la parole à le droit de s’exprimer. Elle peut toutefois interroger d'autres personnes qui auront de ce fait le droit de répondre.
* Tout le monde doit écouter ce qui est dit, ne pas faire autre chose et ne pas intervenir sans y être invité (même le Scrum Master).
* Généralement, le Scrum Master passe en dernier pour présenter sa partie, mais aussi pour faire un point sur l'avancée du projet et les événements importants survenus. 

#### Rétrospectives
Enfin, il se tiendra après la fin de chaque sprint une **rétrospective de sprint** où toute l'équipe (Product Owner, Scrum Master et créateurs) complétera à la façon d'un brainstorming un ensemble de catégories : 
* Ce qu'il faut *arrêter*
* Ce qu'il faut *diminuer*
* Ce qu'il faut *garder*
* Ce qu'il faut *augmenter*
* Ce qu'il faut *commencer*

Une fois le brainstorming finit, deux éléments dans chaque catégorie seront sélectionnés. Pour chacun d'entre eux, une personne devra se proposer pour faire office de garant de la bonne application de la résolution. Une résolution ne peut avoir qu'un seul garant, mais une personne peut garantir plusieurs résolutions.

### Quatre valeurs fondamentales 

Les méthodes agiles prônent 4 valeurs fondamentales (entre parenthèses, les citations du manifeste) :

* **L'équipe** (« Les individus et leurs interactions, plus que les processus et les outils ») : dans l'optique agile, l'équipe est bien plus importante que les outils (structurants ou de contrôle) ou les procédures de fonctionnement. Il est préférable d'avoir une équipe soudée et qui communique, composée de développeurs/ créateurs (éventuellement à niveaux variables), plutôt qu'une équipe composée d'experts fonctionnant chacun de manière isolée. La communication est une notion fondamentale.
* **L'application** (« Des logiciels opérationnels, plus qu'une documentation exhaustive ») : il est vital que l'application fonctionne. Le reste, et notamment la documentation technique, est une aide précieuse mais non un but en soi. Une documentation précise est utile comme moyen de communication. La documentation représente une charge de travail importante, mais peut pourtant être néfaste si elle n'est pas à jour. Il est préférable de commenter abondamment le code lui-même, et surtout de transférer les compétences au sein de l'équipe (on en revient à l'importance de la communication).
* **La collaboration** (« La collaboration avec les clients, plus que la négociation contractuelle ») : le client doit être impliqué dans le développement. On ne peut se contenter de négocier un contrat au début du projet, puis de négliger les demandes du client. Le client doit collaborer avec l'équipe et fournir un compte rendu continu sur l'adéquation du logiciel avec ses attentes.
* **L'acceptation du changement** (« L'adaptation au changement, plus que le suivi d'un plan ») : la planification initiale et la structure du logiciel doivent être flexibles afin de permettre l'évolution de la demande du client tout au long du projet. Les premières livraisons du logiciel vont souvent provoquer des demandes d'évolution.

*(issu de [Wikipédia](https://www.wikiwand.com/fr/M%C3%A9thode_agile#/Quatre_valeurs_fondamentales))*

### Douze principes généraux

Ces quatre valeurs se déclinent en 12 principes généraux communs à toutes les méthodes agiles :

1. La plus haute priorité est de satisfaire le client en livrant rapidement et régulièrement des fonctionnalités à forte valeur ajoutée.
2. Le changement est accepté, même tardivement dans le développement, car les processus agiles exploitent le changement comme avantage concurrentiel pour le client.
3. La livraison s’applique à une application fonctionnelle, toutes les deux semaines à deux mois, avec une préférence pour la période la plus courte.
4. Le métier et les développeurs doivent collaborer régulièrement et de préférence quotidiennement au projet.
5. Le projet doit impliquer des personnes motivées. Donnez-leur l'environnement et le soutien dont elles ont besoin et faites leur confiance quant au respect des objectifs.
6. La méthode la plus efficace pour transmettre l'information est une conversation en face à face.
7. L’unité de mesure de la progression du projet est un logiciel fonctionnel (ce qui exclut de comptabiliser les fonctions non formellement achevées).
8. Les processus agiles promeuvent un rythme de développement soutenable (afin d’éviter la non qualité découlant de la fatigue).
9. Les processus agiles recommandent une attention continue à l'excellence technique et à la qualité de la conception.
10. La simplicité et l'art de minimiser les tâches parasites, sont appliqués comme principes essentiels.
11. Les équipes s'auto-organisent afin de faire émerger les meilleures architectures, spécifications et conceptions.
12. À intervalle régulier, l'équipe réfléchit aux moyens de devenir plus efficace, puis accorde et ajuste son processus de travail en conséquence.

Une méthode qualifiée d'agile doit donc se composer d'un ensemble de pratiques instrumentant le cadre décrit par les 12 principes généraux agiles et en conséquence s'inscrire dans le respect des quatre valeurs fondamentales ayant inspiré le Manifeste agile.

*(issu de [Wikipédia](https://www.wikiwand.com/fr/M%C3%A9thode_agile#/Douze_principes_g.C3.A9n.C3.A9raux))*