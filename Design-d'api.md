## table des matières
- [Préambule sur le design d'API](#pr-ambule-sur-le-design-d-api)
- [Découverte du service](#d-couverte-du-service)
- [Administration du service](#administration-du-service)
  * [Administration des tenants](#administration-des-tenants)
     + [Configuration d'un tenant](#configuration-d-un-tenant)
  * [Administration des droits et rôles](#administration-des-droits-et-r-les)

[Table of contents generated with markdown-toc](http://ecotrust-canada.github.io/markdown-toc/)

## Préambule sur le design d'API
Tous les services se doivent de répondre à certaines normes afin de pouvoir convenablement et facilement travailler avec les autres, et assurer ainsi leur inter-opérabilisté. Il doit notamment faciliter sa découverte via l'interrogation de ses API. Cela fait parti des [bonnes pratiques](https://blog.octo.com/designer-une-api-rest/) de design d'API RESTful en suivant les règles [HATEOAS](http://jeremybarthe.com/slides/humantalks-hateoas). 

## Découverte du service

L'API principale pour découvrir un service est `https://mon-service/admin` :
- `/admin` qui retourne l'information générale du service (_title_ + _description_) et dans l'entête _Link_ une liste d'urls permettant de découvrir le service (les liens ci-après)
- `/admin/status` qui retourne l'état courant du service et de ses dépendances (base de données,...)
- `/admin/version` qui retourne la version du service
- `/admin/license` qui retourne la license d'exploitation du service
- `/admin/roles` qui retourne les différents rôles gérés par le service
- `/admin/swagger.json` qui retourne la définition swagger de l'API complète du service

L'ensemble des urls précédentes sont accessibles sans droit particuliers, en revanche, il peut arriver qu'il soit nécessaire d'être authentifié pour y avoir accès. Hormis la license qui suit le format de syndication _Atom [RFC 4946](https://tools.ietf.org/html/rfc4946)_ au format XML (_content-type: text/xml_), les API répondent avec des JSON (_content-type: application/json_).

D'autres urls ne sont disponibles que si on a une accréditation suffisante.

## Administration du service

### Administration des tenants
La plupart des services sont multi-tenants. Dans ce cas l'url de base pour gérer les tenants est :
- `/admin/tenants` qui retourne la liste des tenants disponibles pour ce service
L'accès à cette partie de l'administration est bien sûr accessible qu'avec un rôle d'administrateur du service.

Les tenants sont gérés avec une API REST pouvant contenir toute ou partie des opérations CRUD suivantes :
- `GET /admin/tenants` récupération de la liste des tenants
- `POST /admin/tenants` création d'un tenant
- `GET /admin/tenants/{tenantId}` récupération d'un tenant
- `PUT /admin/tenants/{tenantId}` mise à jour d'un tenant
- `PATCH /admin/tenants/{tenantId}` mise à jour partiel d'un tenant
- `DELETE /admin/tenants/{tenantId}` suppression d'un tenant

**Remarque :** La création d'un tenant peut être gérée par la configuration et non par un appel à l'API.

#### Configuration d'un tenant
Il faut distinguer deux parties dans les paramètres des configurations d'un tenant :
- configuration privée accessible à l'*admin* du service
  `/admin/tenants/{tenantId}/settings`
- configuration publique accessible au *manager* du tenant
  `/{tenantId}/settings`

(cf. [Rôles](#administration-des-droits-et-r-le))

La configuration du tenant accessible au *manager* peut aussi comprendre :
- i18n : `/{tenantId}/i18n/{lang}` : qui permet de modifier certains textes en fonction du tenant et de la langue
- authentication : `/{tenantId}/authentication` : qui permet de définir les paramètres du système d'authentification pour le tenant
- roles : `/{tenantId}/roles/mapping` : qui permet de définir le mapping entre les groupes issus de l'*Account-Management* et les rôles du service du tenant
- status : `/{tenantId}/status` : qui permet de connaître l'état de fonctionnement du tenant

### Administration des droits et rôles
L'entête de la requête doit contenir un JWT incluant l'identité et le(s) rôle(s) afin d'identifier précisément l'auteur de la requête et ses droits.

On distinguera au moins trois rôles :
- **adm** : *admin* l'administrateur du service qui a tous les droits sur le service
- **mng** : *manager* l'administrateur d'un tenant qui a tous les droits sur son tenant
- **usr** : *utilisateur* qui a accès au fonctions du tenant auquel il est affilié, mais pas à son administration

Voir les détails dans la [page dédiée](contrôle-d'accès)