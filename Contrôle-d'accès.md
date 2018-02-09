## Table des matières
- [Éléments du contrôle d'accès](#-l-ments-du-contr-le-d-acc-s)
  * [Les Rôles](#les-r-les)
  * [Le contrôle d'accès par token JWT](#le-contr-le-d-acc-s-par-token-jwt)
  * [Le mapping groupes => rôles](#le-mapping-groupes----r-les)
  * [L'autorisation d'accès dans la configuration swagger](#l-autorisation-d-acc-s-dans-la-configuration-swagger)
- [Algorithme de sécurisation de l'API](#algorithme-de-s-curisation-de-l-api)
- [Accès d'administration du service](#acc-s-d-administration-du-service)
  * [Accès à l'administration générale du service (hors tenant)](#acc-s---l-administration-g-n-rale-du-service--hors-tenant-)
  * [Initialisation d'un tenant](#initialisation-d-un-tenant)
  * [Restriction sur le rôle *adm*](#restriction-sur-le-r-le--adm-)

[Table of contents generated with markdown-toc](http://ecotrust-canada.github.io/markdown-toc/)

## Éléments du contrôle d'accès

### Les Rôles
On distinguera au moins trois rôles :
- **adm** : (*administrator*), l'administrateur du service qui a tous les droits sur le service
- **mng** : (*manager*), l'administrateur d'un tenant qui a tous les droits sur son tenant
- **usr** : (*user*), qui a accès au fonctions du tenant auquel il est affilié, mais pas à son administration

Chacun de ces rôles peut être décliné en sous rôles offrant plus ou moins de droits dans chacun des rôles de base.

**NB :** les identifiants des rôles sont courts car ils sont encapsulés dans le token, les allonger augmente inutilement la taille du token.

### Le contrôle d'accès par token JWT
Le token géré avec [JWT](https://jwt.io/) permet d'embarquer des informations dans un objet. Chaque token devra embarquer le champ personnalisé :
- **Grp** : (*groups*), qui définit la liste des rôles que l'utilisateur authentifié possède pour chaque tenant auquel il a accès

**NB :** les identifiants des champs sont courts car ils sont encapsulés dans le token, ils commencent par une majuscule pour suivre la norme de JWT.

### Le mapping groupes => rôles
La configuration du tenant d'un service contient la définition de la table d'association des groupes et des rôles. Ainsi cette table permet de connaître les rôles associés à un groupe.

### L'autorisation d'accès dans la configuration swagger
On ajoute des champs personnalisés aux opérations définies dans le fichier de configuration *swagger*. Ces champs permettent de préciser les rôles autorisés à accéder à l'opération.

## Algorithme de sécurisation de l'API
Le security handler doit intégrer un algorithme capable de récupérer les informations précédentes et de dire si le token permet où non d'accéder à l'API. Les étapes sont les suivantes :

- récupération du token s'il est valide
  - s'il est invalide => erreur 401
  - s'il est valide => on continue 
  
```json
{
  "iss": "account-manager",
  "Grp": {
    "test": [ "marketing", "utilisateur" ],
    "autreTenant": [ "chef" ]
  },
  "iat": 1516197048,
  "exp": 1547733048
}
```

- récupération du tenant s'il existe, sinon on est dans une API d'administration
  - le tenant par exemple *test* ou  *admin* si pas de tenant
- récupération des groupes contenus dans le champs *Grp* du token pour le tenant
  - ici `["marketing", "utilisateur"]` pour le tenant *test*
- récupération du *groupRoleMapping* dans la configuration du tenant
  - ici pour *test* on a par exemple

```json
{
  "marketing": [ "snd" ],
  "administrateur": [ "mng", "usr" ],
  "utilisateur": [ "usr" ]
}
```

- mapping pour obtenir l'ensemble des rôles exercés donnés par les groupes du token
  - concaténation des groupes correspondants au *marketing*+*utilisateur* `[ "snd", "usr" ]`
- récupération dans la description *swagger* de l'opération des rôles autorisés dans le champ supplémentaire (par exemple *x-allowedRoles*)
  - par exemple `[ "adm", "snd" ]`
- vérification qu'au moins un des rôles issu du token est présent dans les rôles autorisés
  - ici c'est le cas puisque *snd* est présent dans l'ensemble des rôles exercés et dans la liste des rôles autorisés. *L'accès à l'opération demandée est autorisé.*

Si l'utilisateur est un super-admin (*adm* du groupe *admin* pour le pseudo-tenant *admin*) cela shunte la vérification et donne tous les droits [voir ci-dessous](#acc-s-d-administration-du-service)

## Accès d'administration du service

### Accès à l'administration générale du service (hors tenant)
L'algorithme précédent est complété avec un *adminGroupRoleMapping* par défaut pour le cas où il n'y a pas de tenant identifié dans la requête, comme c'est le cas pour toute l'API d'administration du service qui n'est pas lié à un tenant. On utilise dans ce cas le pseudo tenant *admin*, cet identifiant de tenant est réservé et il n'est pas possible de créer un tenant avec cet identifiant. Il faudra alors veiller à ce que le *Grp* du token contienne le tenant *admin* qui sera utilisé et que le rôle associé à ce groupe soit bien *adm*.

### Initialisation d'un tenant
À sa création les rôles des groupes dans le tenant ne sont pas initialisés. On se retrouve dans le dilemme de la poule et de l’œuf, pour ajouter le rôle de *mng* à un groupe il faut être dans un groupe mappé avec le rôle de *mng* ! On doit donc trouver une méthode pour initialiser le tenant et configurer le mapping initial. Deux solutions sont possibles :
+ mettre une configuration par défaut à l'initialisation qui contient un groupe arbitraire mappé sur le rôle *mng*
+ autoriser les super-administrateurs, identifiés comme tel en faisant parti du groupe *admin* du pseudo-tenant *admin*

La première solution à l'inconvénient de forcer la main de l'administrateur du tenant (*mng*) de faire parti d'un groupe arbitraire qui peut ne pas être présent ne permettant pas l'accès ou au contraire rentrer en collision avec un groupe existant et donnant des privilèges trop importants à quelqu'un.

La seconde solution est la plus simple puisque le système d'administration est déjà en place pour l'administration générale du service. Néanmoins elle a l'inconvénient de nécessiter une intervention de l'administrateur du service (*adm*) pour initialiser le tenant en ajoutant le mapping en accord avec les instructions de l'administrateur du tenant (*mng*).

### Restriction sur le rôle *adm*
L'administrateur du service ne peut pas obtenir le rôle *adm* par un autre tenant que le pseudo-tenant *admin*. En effet, si un administrateur de tenant *mng* définissait un mapping sur *adm*, il pourrait augmenter ses privilèges, ce qui n'est pas souhaitable.

Donc le rôle *adm* ne peut être défini que pour le mapping par défaut de *adminGroupRoleMapping*, le mapping d'un tenant ne peut contenir que les rôles *mng* et *usr*, la commande de mise à jour des rôles d'un tenant doit prendre en compte cette restriction.

Le mapping *adminGroupRoleMapping* est défini dans les paramètres de configuration du service sa valeur par défaut est :

```json
"adminGroupRoleMapping": {
    "admin": ["adm"]
}
```
