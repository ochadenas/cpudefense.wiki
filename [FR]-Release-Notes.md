# Notes de version

## Version 1.65

Nouvelles fonctionnalités :
- Ajout des « Succès » (32 pour le moment)

Divers :
- Améliorations du processus de compilation (merci à grimreaper)
- Nettoyage du code
- Version cible du SDK : 37

## Version 1.64

Nouvelles fonctionnalités :
- Le bouton pour acheter plusieurs améliorations est disponible pour tous les types de puces (problème n°262).

Corrections de bugs :
- Les conditions requises pour les héros ont été corrigées, Sid Meier est à nouveau disponible (problème n°267).
- SHR et SHL avaient un effet limité au-delà d'une certaine puissance de puce (problème n°265).
- Les puces ACC sont redessinées après la fin du temps de recharge (problème n°264).

Divers :
- Les positions des boutons pour la vente et l'achat multiple pour les améliorations de puces ont été inversées (problème n°263).
- Le bouton « verrouillage du défilement » a été déplacé en haut de l'écran.
- L'affichage à 7 segments a désormais un contour profilé, ce qui le rend légèrement plus joli.


## Version 1.63

Nouvelles fonctionnalités :
- Ajout de boutons permettant d'acheter plusieurs puces SUB ou SHR à la fois
- Nouveau bloc LED sur l'écran d'accueil

Corrections de bugs :
- Correction des conditions relatives à Margaret Hamilton
- Correction de la mise en page de la boîte de dialogue « Réinitialiser tous les héros ? »
- Correction d’un autre petit bug dans la vue des modules de mémoire

Divers :
- Nouvelle couleur de héros pour Sid Meier. De plus, certaines conditions des héros ont été modifiées et adaptées à la description figurant sur le wiki.

## Version 1.62

Nouvelles fonctionnalités :
- Nouvelle héroïne pour la série ENDLESS : Karen Spärck Jones. Cette héroïne augmente le nombre d’attaquants utilisant le même chemin, ce qui facilite leur gestion.

Corrections de bugs :
- Correction d’un plantage du jeu sur les systèmes exécutant une version Android inférieure à 15 (problème n°354).

Divers :
- Mise à jour des traductions.

## Version 1.61

Nouvelles fonctionnalités :
- Une faible ligne simule une image « gravée » sur l'écran du terminal.

Corrections de bugs :
- Correction d'erreurs de mise en page, suppression de la barre de titre.
- Dans la vue « modules de mémoire », la ligne supérieure pouvait dépasser les limites du rectangle.
- Les restrictions des niveaux pour les héros et héroïnes ne s'appliquent plus à la série « Turbo ». Correction du problème n° 252.

Divers :
- Mise à jour des traductions.


## Version 1.60

Nouvelles fonctionnalités :
- Les boutons Zoom avant / Zoom arrière peuvent être désactivés dans la fenêtre Paramètres.
- La fenêtre „À propos“ a été remplacée par une nouvelle activité „Extras“ que l’on peut faire défiler vers la gauche et la droite, offrant plus d’espace pour des éléments supplémentaires.
- Une horloge à affichage 7 segments a été ajoutée à l’activité „Extras“.
- Une visualisation „barettes de mémoire“ a été ajoutée pour représenter les informations collectées dans le jeu. Cela est purement cosmétique et n’a aucune fonctionnalité de jeu. Remarque : Les informations ne sont enregistrées qu’à partir de la version 1.59.
- La section „Notes de version“ a été supprimée. À la place, l’application du navigateur est appelée pour afficher les notes de version sur le web.
- L’affichage 7 segments dispose désormais d’un point décimal.
- Traduction chinoise ajoutée (merci à lalala_233).

Corrections de bugs :
- Le défilement a été rendu moins fluide mais plus réactif.
- Correction d’un bug qui faisait disparaître l’image du CPU après la perte d’une vie.

Divers :
- Le fichier de sauvegarde obsolète „prefs.xml.xml“ est définitivement supprimé.


## Version 1.59

Nouvelles fonctionnalités :
- Le zoom s´effectue désormais à l´aide de boutons plutôt qu´en pinçant avec deux doigts.
- La sélection des niveaux défile automatiquement jusqu´à la fin de la liste.

Corrections de bugs :
- Ajustements supplémentaires pour le mode « Edge-to-Edge »
- Correction du bug #249 (espérons-le)
- Lors de l´importation des sauvegardes, le message concernant les versions différentes était incompréhensible.


## Version 1.58

Nouvelles fonctionnalités :
- La partie peut être exportée et restaurée dans la boîte de dialogue « Paramètres »
- L'affichage du jeu prend désormais en charge le mode « edge to edge » (plein écran)

Corrections de bugs :
- Correction d'un problème de défilement (issue #247)
- Correction de l'affichage des puces MEM comportant plusieurs registres internes (issue #233)
- L'ajout de puces supplémentaires pouvait entraîner une boucle infinie lors de la création d'un niveau

Divers :
- Le niveau minimum du SDK est passé de 21 à 23 (correspondant à Android 6)
- Intégration de versions plus récentes de certaines bibliothèques système.


## Version 1.57

Nouvelles fonctionnalités :
- Aucune.

Corrections de bogues :
- Optimisation du code désactivée afin d'éviter le plantage de l'application

Divers :
- Utilisation du SDK cible 36

## Version 1.56

Nouvelles fonctionnalités :
- L'affichage du jeu peut être redimensionné à l'aide du geste de « pincement ».

Corrections de bugs :
- Correction des types de puces disponibles et du nombre de vagues pour les niveaux 22 et 32
- Amélioration de la visibilité du contour autour des puces MEM actives (issue #233).
- La disposition graphique des niveaux avait tendance à être plutôt allongée sur les appareils de grande taille.

Divers :
- Les héros partant en vacances doivent être resélectionnés à chaque fois qu'un niveau de congé est sélectionné (issue #210).


## Version 1.55

Nouvelles fonctionnalités :
- Traduction en italien ajoutée

Correction de bugs :
aucune

Divers :
- mise à jour de l'environnement de compilation, modernisation de l'API



## Version 1.54

Nouvelles fonctionnalités :
- Ajout d'un texte explicatif au niveau 98. Résout le problème #214.

Correction de bugs :
- La vente de puces créées par von Neumann pouvait produire des quantités d'informations insensées. Ces puces ne se vendent plus que pour 8 bits maximum. Résout le problème #211.
- Les puces créées par von Neumann sont désormais limitées au niveau 10. Résout le problème #207.


## Version 1.53

Nouvelles fonctionnalités :
- Ajout d'un bouton « fast forward rapide » (doit être activé dans les paramètres)

Corrections de bugs :
- le numéro de niveau n'était pas affiché en hex lorsqu'on échouait à un niveau

Divers :
- Le mode « fast forward » est devenu légèrement plus lent
- Nouvelle entrée « Le saviez-vous ».
