## Présentation de [*bagpipes*](https://github.com/apigee-127/bagpipes)
*bagpipes* permet de définir un enchaînement d'opérations (ou fittings) par configuration, on peut y ajouter des opérations sans code par pure configuration ou ajouter une opération définie par un code js.

On trouvera des [exemples d'utilisation sur github](https://github.com/apigee-127/bagpipes-examples/).

## Ajouter une opération personnalisée
Dans cet exemple on veut ajouter une opération permettant d'extraire l'identifiant du tenant utilisé, et charger le tenant correspondant pour pouvoir l'utiliser dans le contrôleur de la route appelée.

Cette opération doit avoir lieu après l'appel à l'extraction des paramètres de la route où se trouve l'identifiant du tenant et avant le l'appel au contrôleur. La documentation est [ici](https://github.com/apigee-127/bagpipes#user-defined-fittings).

1/ Tout d'abord on ajoute l'opération à la configuration
```yaml
# swagger configuration file

# values in the swagger hash are system configuration for swagger-node
swagger:

  fittingsDirs: [ api/fittings ]
  ...

  # values defined in the bagpipes key are the bagpipes pipes and fittings definitions
  # (see https://github.com/apigee-127/bagpipes)
  bagpipes:
    ...
    _tenantLoader:
      name: tenantLoader
      myparam: mes paramètres

    # pipe for all swagger-node controllers
    swagger_controllers:
      - onError: json_error_handler
      - cors
      - _tenantLoader
      - swagger_security
      - _swagger_validate
      - express_compatibility
      - _router
    ...
```

On voit que *_tenantLoader* a été ajouter dans *bagpipes* et dans *swagger_controllers*. Le premier correspond à la définition de la nouvelle opération, le second à son insertion dans la liste des opérations.

2/ On créer le code correspondant, le fichier contenant le code doit se trouver dans l'un des répertoires spécifié dans le tableau *fittingsDirs* de la configuration

```javascript
const debug = require('debug')("notifSender:info");

// créateur de l'opération
module.exports = function create(fittingDef) {
  // fittingDef contient la configuration de l'opération, 
  console.log(`the parameters are ${JSON.stringify(fittingDef)}`);
  // affiche { "name": "tenantLoader", "myparam": "mes paramètres" }
 
  // la méthode de l'opération
  return function tenant(context, callBack) {
    const params = context.request.swagger.params;
    const tenantId = params.tenantId && params.tenantId.value || null;
    if (tenantId !== null) {
      console.log(`Do something with the tenant "${tenantId}"`);
    }
    // la callback doit être appelée pour passé à l'opération suivante
    if (tenantId === 'unknow') {
      // s'il y a une erreur on appellera : callback(Error('error'));
      // on pourra préciser le statusCode et le code
      const error = Error('unknow tenant');
      error.statusCode = 404;
      error.code = 'UNKNOW_ERROR';
      callback(error);
    }
    else {
      // on appelle la callback sans argument
      callBack();
      // ou avec une valeur de résultat
      // callback(null, result);
    }
  }
}
```
On voit que créer une nouvelle opération n'est pas compliqué. Il faut juste appeler la callback sinon l'enchaînement d'opérations n'aboutit pas.

## Utiliser des paramètres personnalisés dans la définition de la méthode d'API
On peut ajouter des champs personnalisés dans un fichier swagger à partir du moment où on le [préfixe par `x-`](https://apihandyman.io/writing-openapi-swagger-specification-tutorial-part-9-extending-the-openapi-specification/). C'est ainsi que `x-swagger-router-controller` est défini pour spécifier le contrôleur qui implémente les méthodes de l'API.

Au niveau du *fitting* il est possible de récupérer ce paramètre dans l'objet *swagger*. Par exemple :

```yaml
...
paths:
  ...
  /admin/tenants/{tenant}/settings:
    x-swagger-router-controller: tenantsAdmin
    get:
      operationId: getAdminTenantSettings
      x-tenantLoader: tenant
      ...
      parameters:
        - name: tenant
          in: path
          description: Le nom du tenant
          required: true
          type: string
        ...
      responses:
        ...
```
Dans la définition de l'operation on ajoute *x-tenantLoader* en lui
donnant pour valeur le nom du paramètre dans lequel se trouve
l'identifiant du tenant, ici *tenant*.

Dans le code du *fitting* on peut récupérer l'identifiant du paramètre et donc le paramètre dans les éléments de la requête ainsi :

```javascript
  // récupération du noeud swagger
  const swagger = context.request.swagger;

  // récupération du paramètre personnalisé contenant le nom du paramètre 
  const tenantPrm = swagger.operation['x-tenantLoader'];

  // récuparation de l'id du tenant parmi les paramètres de la requête
  const tenantId = tenantPrm && swagger.params[tenantPrm] && swagger.params[tenantPrm].value || null;
```