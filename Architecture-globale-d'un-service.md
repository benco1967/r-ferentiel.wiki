L'architecture de Copernik est basée sur des micro-services.
La liste des micro-services disponibles est [ici](services).

## Robustesse

Un service doit être robuste au pannes des autres services qu'il utilise.

## Configuration du service

La [configuration d'un service](configuration%20d'un%20service) doit permettre de gérer plusieurs aspects :

- le cycle de développement : test, developpement, production
- les tenants
- les rôles et accès
- l'internationalisation
- ...

## API

Outre l'API liée aux fonctions rendues propre à chaque service, on trouvera une API récurrente sur chacun de service l'API de [découverte](design-d'API#d%C3%A9couverte-du-service) et d'[administration](design-d'API#administration-du-service).
Le design de ces API doit être normalisé afin d'offrir la meilleure qualité de service et une interopérabilité.

## Contrôle d'accès

Tout service doit [contrôler les accès](contr%C3%B4le-d'acc%C3%A8s) aux ressources et services qu'il expose. Cela se fait par l'intermédiaire de token [JWT](https://jwt.io/) permettant d'identifier l'auteur de l'appel à l'API et d'ainsi lui donner accès ou pas à la ressource ou fonction demandée.

# La persistance des objets

- La persistence des objets peut se faire selon deux modalités *snapshot* ou *historique*. Dans la première c'est directement l'objet qui est sérialisé. Dans la seconde ce sont les patch successifs qui le sont. Voir les [détails ici](Persistance des objets#deux-approches-de-la-persistance).
- La [gestion de la version](Persistance des objets#g%C3%A9rer-la-version) est un aspect important pour gérer l'évolution des schémas de données.
- La plupart des services sont multi-tenants et doivent donc [gérer des tenants](Persistance des objets#g%C3%A9rer-les-tenants).


