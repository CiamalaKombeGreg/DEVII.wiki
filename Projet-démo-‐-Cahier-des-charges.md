# Projet - Gestion de sites web

_Client(e)_ : Géraldine Durant
- Développeuse Full stack
- Back-end (Node JS)
- Front-end (JavaScript et Python)

Dans le cadre de **gestion de services web** (sites), la cliente souhaite faciliter la **maintenance de ces derniers via la création d'un logiciel regroupant des fonctionnalités et outils spécifiques approprié pour chaque sites**. Les sites en question sont tous héberger sur des serveurs différents nécessitant un switch constant entre chaque hébergeur pour pouvoir les vérifier.

_Destinataire_ : Ce logiciel est à destination de la cliente dans le cadre d'une utilisation personnel, il est donc fort de noter que l'autorisation pour utiliser ce produit revient uniquement aux propriétaires du site en question. Le principale but est de permettre d'alléger le travail nécessaire à la maintenance et gestion de sites web ainsi que de serveurs, cela devrait permettre de libérer du temps dans l'horaire d'activités du destinataire.

***

## Objectifs principaux

Le logiciel en question doit être capable de :

1. Centralisé la surveillance des sites
2. prévoir des investigations de chaque site en particulier via une interface de ligne de commande
3. configurer des tests personnaliser pour chaque site
4. communiquer avec chaque site, pouvoir rajouter et enlever des sites du gestionnaire

Le tout doit être utilisable via une interface graphique optimale et adapté à la maintenance de sites. **Il faut noter qu'une autorisation des hébergeurs/entreprises est nécessaire pour pouvoir rajouter un site sur le logiciel.**

## Spécificités du logiciel

Les droits du produit final seront entièrement remis au destinataire, il doit donc être compréhensible et accessible pour une potentiel modification. Le code du produit devra être réaliser en Python avec une remise d'un descriptif du logiciel et de son contenu (fonctions, variables, commentaires, etc.).

Si des Frameworks sont utilisées, privilégié ceux dont le destinataire a déjà connaissances : React, Angular, Django et Vu.

Il nous est aussi demandé d'implémenter une interface de ligne de commande lors d'investigation de site car ce dernier est l'interface de travail principale du destinataire.

## Exigences non fonctionnelles

* Sécurité renforcé avec chiffrement des données sensible
* Interface ergonomique et optimisé aux besoins du destinataire

## Contraintes

Des autorisations sont nécessaires pour la connectivité de chaque site sur le logiciel, ses autorisations reviennent des hébergeurs et entreprises concernés.

* Respect des réglementations de protections des données
* Produit codé et développé en python

## Résultat attendu

Le produit devra permettre de faciliter la gestion et maintenance de sites web se trouvant dans des hébergeurs différents en les regroupant sur un même logiciel, le tout via une interface graphique optimisé aux préférences du destinataire. De plus, le logiciel doit être modifiable et donc le code compréhensible au destinataire afin que cette dernière puisse débugger et le changer à ses préférences.

***

## Fonctionnalités attendus

* Un Dashboard principal permettra d'afficher et de pouvoir consulter l'état de chaque site connecté au logiciel. Cela comprend un indicateur de l'état du site (joignable, en fonctionnement, etc.) ainsi qu'un graphe présentant les performances directes de ce dernier

* Le Dashboard aura un panel indiquant des indices sur de potentielles problèmes du site sélectionner. Bien entendu, ce dernier donnera le type de problème possible : performances, codage, server, connectivité de l'IP, …

* On doit pouvoir investiguer chaque site en profondeur et cela via une interface de ligne de commande adapté à chaque site. Cette interface doit aussi être comprise à côté du Dashboard principale (celui où l'on vérifie l'état du site)

* Via l'interface de ligne de commande, l'on peut : observer l'états des ports du site, temps de chargement de la page d'accueil du site, afficher le type de site actuel, …

* Une option de customisation des tests à effectuer sur chaque site, il faut prendre en compte que chaque site peut avoir un type différent (statique, CMS, dynamique sur mesure, …). Le logiciel doit donc être capable d'adapter et configurer les tests nécessaires à chacun de ces types. Les tets comprennent par exemple une option permettant de spécifier les données à conserver dans l'historique des performances et disponibilités.

* Un système de notification précis sur le poste de travail principale notifiant le type de problème, l'endroit du problème ainsi qu'une description rapide de ce dernier. Cela permettra un temps de réaction plus court.

* Le système de notification peut être modifier pour convenir à la période et aux circonstances actuel du destinataire. Lors des périodes offline (week-end et nuit), le système privilégiera les SMS et mails en cas d'alerte et notification, cette option peut elle aussi être adapté par l'utilisateur.

***

## Gestion du projet
_Modèle de travail_ : Agile avec itération fréquentes (Feedback toutes les deux semaines)

### Planning du projet
1. Phase 1 (Mois 1) : Analyse des besoins et conception
2. Phase 2 (Mois 2-3) : Développement et réalisation de la première itération du produit (produit test/MVP).
3. Phase 3 (Mois 4-5) : Itérations continues et finalisation
4. Phase 4 (Mois 6) : Mise en pratique de l'itération final

_MVP_ : La première itération doit comprendre les fonctionnalités principales et basiques du logiciel : interface primitive avec affichage de l'état des sites ainsi que de leurs performances. Il doit être possible observer l'état en profondeur de chaque site via l'interface de ligne de commande.
