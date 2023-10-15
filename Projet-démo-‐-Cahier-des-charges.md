# Projet - Gestion de sites webs

_Client(e)_ : Géraldine Durant
- Développeuse Full stack
- Back-end (Node JS)
- Front-end (JavaScript et Python)

Dans le cadre de **gestion de services webs** (sites), la cliente souhaite facilité la **maintenance de ces derniers via la création d'un logiciel regroupant des fonctionnalités et outils spécifiques approprié pour chaque sites**. Les sites en questions sont tous héberger sur des serveurs différents nécessitant un switch constant entre chaque hébergeurs pour pouvoir les vérifier.

_Destinataire_ : Ce logiciel est a destination de la cliente dans le cadre d'une utilisation personnel, il est donc fort de noter que l'autorisation pour utiliser ce produit revient uniquement aux propriétaires du site en question. Le principale but est de permettre d'alléger le travail nécessaire à la maintenance et gestion de sites webs ainsi que de serveurs, cela devrait permettre de libérer du temps dans l'horaire d'activités du destinataire.

***

## Objectifs principaux

Le logiciel en question doit être capable de :

1. Centralisé la surveillance des sites
2. prévoir des investigations de chaque site en particulier via une interface de ligne de commande
3. configurer des tests customiser pour chaque site
4. communiquer avec chaque site, pouvoir rajouter et enlever des sites du gestionnaire

Le tout doit être utilisable via une interface graphique optimale et adapté à la maintenance de sites. **Il faut noter qu'une autorisation des hébergeurs/entreprises est nécessaire pour pouvoir rajouter un site sur le logiciel.**

## Spécificités du logiciel

Les droits du produits final seront entièrement remis au destinataire, il doit donc être compréhensible et accessible pour une potentiel modification. Le code du produit devra être réaliser en Python avec une remise d'un descriptif du logiciel et de son contenu (fonctions, variables, commentaires, etc.).

Si des frameworks sont utilisées, privilégié ceux dont le destinataire à déjà connaissances : React, Angular, Django et Vu.

Il nous est aussi demandé d'implémenter une interface de ligne de commande lors d'investigation de site car ce dernier est l'interface de travail principale du destinataire.

## Résultat attendu

Le produit devra permettre de faciliter la gestion et maintenance de sites webs se trouvant dans des hébergeurs différents en les regroupant sur un même logiciel, le tout via une interface graphique optimisé aux préférences du destinataire. De plus, le logiciel doit être modifiable et donc le code compréhensible au destinataire afin que cette dernière puisse débugger et le changer à ses préférences.

***

## Fonctionnalités attendus

* Un Dashboard principale permettra d'afficher et de pouvoir consulter l'état de chaque site connecté au logiciel. Cela comprend un indicateur de l'état du site (joignable, en fonctionnement, etc.) ainsi qu'un graphe présentant les performances direct de ce dernier.
* Le Dashboard aura un panel indiquant des indices sur de potentielles problèmes du site sélectionner. Bien entendu, ce dernier donnera le type de problème possible : 
   - Performances (délai au temps de chargement de la page)
   - Codage (erreur 500)
   - server (pas d'accès à la base de donnée)
   - connectivité de l'IP
* On doit pouvoir investigué chaque site en profondeur et cela via une interface de ligne de commande