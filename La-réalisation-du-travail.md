Le travail est effectué à l'aide de **tickets** représentant des **histoires**.

### Plateforme utilisée

Afin de rester cohérent dans l'utilisation de GitHub comme place centrale d'UPK, nous utilisons le système de tickets (*Issues*) inclus dans cette plateforme. Elle offre tous les outils nécessaires à l'utilisation de la méthodologie Scrum. 

### La création d'une histoire

Une histoire est soit : 
* Une **Feature** (fonctionnalité) à réaliser sur UPK (système/script, création d'un model, écriture d'un tutoriel) et est spécifiée par le Product Owner ou le Scrum Master (si c'est un besoin technique)
* Un **Bug** (problème) remonté par un membre de l'équipe ou un utilisateur

Une fois le titre choisi, il est nécessaire de renseigner un titre précis, clair, concis et pratique à retrouver. Le corps du ticket doit quand à lui expliquer clairement et de façon détaillée le but de l'histoire, ce qui doit être fait et si besoin fournir schéma, maquette, source de données ou tout autre document permettant d'effectuer le meilleur travail possible.

Il est également indispensable de renseigner [les tags](Les-tags-(labels)) et le sprint (dit *milestone*, voir [L'organisation du travail](L'organisation-du-travail)) dans lequel s'inscrit l'histoire. Si l'histoire ne doit pas être réalisée dans le sprint actuel, le tag d'avancement doit être *Icebox* et il ne doit pas y avoir de sprint renseigné.

A sa création, une histoire ne doit pas être assigné. Seul un créateur peut choisir de réaliser telle ou telle histoire : c'est donc à lui (et à lui seul) de s'assigner le ticket.

### Cycle de vie d'un ticket

Une fois qu'un créateur s'est assigné un ticket, il doit s'en chargé jusqu'à ce que le travail soit terminé. Il peut soit commiter son travail étape par étape, soit d'un seul coup une fois ce dernier complètement terminé. Dans tous les cas, le titre du commit doit comporter obligatoire au tout début le numéro du ticket entre crochet. Exemple : 
> [#3] Optimisation de l'algo de capture de pokémons.

De plus, après chaque commit, le créateur doit ajouter un commentaire dans le ticket attitré respectant la mise en page suivante : 
> [@short_hash_commit] Titre du commit
> - Texte du commit

Exemple : 
> [@a3c1d85] Gestion des messages sur objets
> - Importation du model d'arbre coupable
> - Création d'un nouveau skin pour les messages d'objets
> - Généralisation du script Speak en Message : Message gère tous les messages affichables, Speak hérite de Message et redéfinit la méthode Look (pour que les deux protagonistes se regardent)
> - Initialisation des valeurs avancées directement dans les scripts Speak et Message
> - Résolution d'un bug prenant en compte les balises HTML dans la taille d'un mot, et donc faisant des aberrations de saut de ligne

Attention, chaque commit est identifié de manière unique par son **hash**. Normallement, ce dernier est relativement long (ex : *a3c1d858f653d1b9512ecd854830dce621074a4e*), mais GitHub vous propose souvent une version raccourcit de ce dernier (ex : *a3c1d85*). Ce version offre les mêmes possibilités et est plus simple à utiliser : merci donc d'employer celle-ci ! Vous pouvez accéder à un commit en connaissant son *hash* ou *short hash* avec l'URL : 
> https://github.com/FinalArt/UnityPokemonKit/commit/hash_ou_short_hash_sans_@

A l'issue d'un test, la personne qui a testé doit également écrire un commentaire en renseignant le commit de la version d'UDK qu'elle possède et avec la mise en page suivante : 
> **Accepted** ou **Rejected** | Testé en version_sprint sur [@short_hash_commit] 
> * Raison du rejet *(si rejected)*

Exemple : 
> **Rejected** | Testé en 0.1 sur [@a3c1d85]
> * Il ne faut pas pouvoir "parler" à un panneau si on est derrière

Enfin, il est possible au créateur de discuter ou justifier des éléments causant le rejet directement par commentaires dans le ticket.

### Les tags (labels)

Le système de tickets de GitHub permet de créer et d'utiliser des tags. Ainsi, chaque ticket est définit par quatre types de tags (labels) : 
* Le type d'histoire
* Le(s) type(s) de travail demandé
* L'avancement du travail
* Les points attribuées

Voici un exemple de tags pour une histoire demandant une nouvelle fonctionnalité (feature) dans le domaine de la programmation, en cours de réalisation et à laquelle on a attribué 2 points : 

<div align="center">
 <img src="http://img11.hostingpics.net/pics/236365Feature.png">
 <img src="http://img15.hostingpics.net/pics/190986Code.png">
 <img src="http://img15.hostingpics.net/pics/282309InProgress.png">
 <img src="http://img15.hostingpics.net/pics/3768882pts.png">
</div>

Et voici un second exemple avec un bug graphique qui ne doit pas être traité tout de suite : 

<div align="center">
 <img src="http://img11.hostingpics.net/pics/601496Bug.png">
 <img src="http://img15.hostingpics.net/pics/439226Graphic.png">
 <img src="http://img15.hostingpics.net/pics/780493Icebox.png">
</div>

#### Tag du type d'histoire
Un seul parmi ceux ci-dessous peut être choisi.
<div align="center">
 <img src="http://img11.hostingpics.net/pics/236365Feature.png">
 <img src="http://img11.hostingpics.net/pics/601496Bug.png">
</div>

#### Tags du type de travail
Le créateur du ticket est libre de choisir un ou plusieurs domaines concernés : 
* **Code** : programmation d'un système ou d'un script
* **Graphic** : interfaces ou sprites (2D)
* **Model** : models ou animations (3D)
* **Music** : musiques ou sons
* **Map** : maps scénarisées
* **Data** : manipulation de données ou mise en place de stratégies de combat
* **Tutorial** : réalisation de documents multi-supports expliquant comment utiliser UPK

<div align="center">
 <img src="http://img15.hostingpics.net/pics/190986Code.png">
 <img src="http://img15.hostingpics.net/pics/439226Graphic.png">
 <img src="http://img15.hostingpics.net/pics/734590Model.png">
 <img src="http://img15.hostingpics.net/pics/809091Music.png">
 <img src="http://img15.hostingpics.net/pics/427337Map.png">
 <img src="http://img15.hostingpics.net/pics/669316Data.png">
 <img src="http://img15.hostingpics.net/pics/931763Tutorial.png">
</div>

#### Tag d'avancement
Dans le cas où l'histoire ne doit pas être réalisée dans le sprint, on la place dans la Icebox avec le tag noir du même nom et on ne lui assigne pas de points. Dans le cas où elle doit est effectuée dans le sprint, on lui donne un tag d'avancement approprié et un nombre de points.
Seul ce tag est amené à changer au cours de la vie du ticket, en fonction de l'avancement de l'histoire : 
* **Icebox** : le ticket ne doit pas être traité (il ne fait pas partie du sprint)
* **Todo** : en attente de prise en charge (il fait partie du sprint)
* **In progress** : le travail est en cours
* **Done** : le travail est terminé
* **Accepted** : le travail a été vérifié et accepté, le ticket doit être fermé
* **Rejected** : il y a un problème dans le travail rendu, le créateur doit reprendre ce qu'il a fait en passant le ticket en *In progress*, puis une fois la correction effectuée le repasser en *Done*

<div align="center">
 <img src="http://img15.hostingpics.net/pics/780493Icebox.png">
 <img src="http://img15.hostingpics.net/pics/164988Todo.png">
 <img src="http://img15.hostingpics.net/pics/282309InProgress.png">
 <img src="http://img15.hostingpics.net/pics/448659Done.png">
 <img src="http://img15.hostingpics.net/pics/603755Accepted.png">
 <img src="http://img15.hostingpics.net/pics/722071Rejected.png">
</div>

#### Tag des points
Lorsqu'une histoire de type *feature* est écrite, il faut savoir si elle va être réalisée dans le sprint actuel. Si oui, il est nécessaire lui attribuer un certain nombre de points. Cette dernière représente à la fois la complexité et le temps nécessaire pour réaliser l'histoire. *Ex : une histoire à 2 points sera forcément plus dure à réaliser qu'une histoire à 1 point.* Ces points sont représentés par des tags noirs numérotés de 1 à 5. 