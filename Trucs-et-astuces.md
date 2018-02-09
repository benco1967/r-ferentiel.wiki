- [Installation](#installation)
  * [Utiliser *swagger* en local](#utiliser--swagger--en-local)
- [Développement](#d-veloppement)
  * [Utilisation des fichiers et variables de configuration](#utilisation-des-fichiers-et-variables-de-configuration)
  * [Utilisation de la suite [*swagger-express-mw*](https://www.npmjs.com/package/swagger-express-mw)](#utilisation-de-la-suite---swagger-express-mw---https---wwwnpmjscom-package-swagger-express-mw-)
     + [Ajouter un contrôle d'accès](#ajouter-un-contr-le-d-acc-s)
     + [Modifier l'enchaînement du pipe](#modifier-l-encha-nement-du-pipe)
     + [Pourquoi utilise-t-on swagger 2.0 et non OpenAPI 3.0 ?](#pourquoi-utilise-t-on-swagger-20-et-non-openapi-30--)
  * [Utilisation de Symbol en JS](#utilisation-de-symbol-en-js)

[*Table of contents generated with markdown-toc*](http://ecotrust-canada.github.io/markdown-toc/)


# Installation
## Utiliser *swagger* en local
Comme l'indique [ce billet de blog](http://putaindecode.io/fr/articles/npm/install-g/), il est déconseillé d'installer globalement des packages pour éviter le syndrôme : 
>  chez moi ça marche. 

En revanche, si on installe swagger localement certaine  il est impossible de faire fonctionner l'éditeur en ligne `swagger project edit`, on se retrouve avec un message `Cannot GET /`. Pour que cela fonctionne il faut ajouter le package *swagger-editor* comme indiqué dans l'[issue 480](https://github.com/swagger-api/swagger-node/issues/480). Pour cela on utilisera la commande :
```sh
npm i swagger-editor --save-dev
```
Cette commande permet d'installer *swagger-editor* en local et ce en mode développement uniquement
# Développement
## Utilisation des fichiers et variables de configuration
Node utilise *node-config* dont la [documentation](https://github.com/lorenwest/node-config/wiki) explique l'utilisation. Cela permet de sélectionner le bon fichier de configuration en fonction du mode et des variables d'environnement.

Les fichiers de configuration sont au format JSON et sont dans le dossier *config* de l'application

```
myApp/
├── api  
│   └── ...
├── config/
|   ├── test.json
|   ├── production.json
|   ├── development.json
│   └── custom-environment-variables.json
├── test/
│   └── ...
└── ...
```
- Pour passer en mode test on peut définir la variable `process.env.NODE_ENV = 'test';` comme dans cet [exemple](http://www.scotchmedia.com/tutorials/express/authentication/1/06)
- Pour réaliser [le mapping de variables d'environnement](https://github.com/lorenwest/node-config/wiki/Environment-Variables) sur certains champs de la configuration on peut utiliser le fichier *custom-environment-variables.json*
- *Swagger Express* a la très mauvaise idée de modifier la configuration qui est normalement immutable. Aussi il faut : soit appeler `SwaggerExpress.create(config, ...` avant tout autre appel à la configuration ; soit mettre la variable d'environnement *ad hoc* pour rendre la configuration mutable `process.env.ALLOW_CONFIG_MUTATIONS = true;` (c'est tolérable pour le test pas en production)

## Utilisation de la suite [*swagger-express-mw*](https://www.npmjs.com/package/swagger-express-mw)
Le projet [*swagger-express*](https://github.com/apigee-127/swagger-express) encapsule plusieurs éléments dont [*swagger-node-runner*](https://github.com/theganyo/swagger-node-runner), [*swagger-node*](https://github.com/swagger-api/swagger-node) et [*swagger-tools*](https://github.com/apigee-127/swagger-tools). Il permet d'automatiser la création d'une application basée sur *node+express+swagger*. L'application par défaut se base sur un enchaînement de middlewares gérés par un système  intégré nommé [*bagpipes*](https://github.com/apigee-127/bagpipes), il est possible de modifier le pipe dans le fichier de configuration pour l'adapter à ses besoins.

### Ajouter un contrôle d'accès
La sécurité de l'API est assurée par *swagger-security*. On peut définir au niveau du fichier de configuration de swagger (*swagger.yaml*) la méthode de sécurisation de chaque API. Pour chaque méthode on devra définir un handler qui contrôle l'accès. Ces handlers sont enregistrés soit dans le fichier de configuration soit lors de la création de l'application elle-même.

### Modifier l'enchaînement du pipe
Voir la [page dédiée](Modifier l'enchaînement du pipe swagger-express)

### Pourquoi utilise-t-on swagger 2.0 et non OpenAPI 3.0 ?
Le générateur de code *swagger-codegen* se base sur un parser qui ne lisait que la version 2, c'est désormais il lit la version 3, mais le générateur n'a pas encore été mise à jour (au 25/01/2018) voir l'[issue #6598 de *swagger-codegen*](https://github.com/swagger-api/swagger-codegen/issues/6598).

## Utilisation de Symbol en JS
L'utilisation de [Symbol](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol) est utile, elle permet la méta-programmation comme expliquée dans ce [post](https://www.keithcirkel.co.uk/metaprogramming-in-es6-symbols/).

L'exemple le plus évident est la mise en oeuvre de paramètres internes privés pour un objet. 
