
# Deux approches de la persistance

***Remarques sur les ORMs*** : Les ORMs ne sont pas forcément la panacée ils donnent la fausse impression que l'objet stocké en base est le même que celui manipulé par le serveur et même par le client. Or rien n'est plus faux. En effet, pour des raisons de droits d'accès ou de structuration des données, la base de données, le serveur et le client voient chacun l'objet sous un angle différent et donc avec des propriétés différentes.

## Snapshot d'objet
*Mongoose* est l'ORM de référence *nodejs* pour *mongodb*. Il a l'avantage d'être très souple d'utilisation et très customisable. On peut notamment définir un système de validation des objets manipulé qui est très utile en combinaison avec la validation de *swagger*.

## Historique d'objet
Dans ce cas on ne stocke pas l'objet lui même mais les patches qui ont été réalisés depuis sa création. Les objets étant gérés sous forme de JSON, le formats des patches est [JSON Patch](http://jsonpatch.com/). L'important dans l'historique est de connaître : quoi, qui, quand, comment. 

À ces patches on associera donc :
+ l'id de l'objet et le tenant concernés (pour savoir quel objet est modifié et dans quel contexte), 
+ la date de valeur (pour savoir quand la modification a été effectuée) 
+ l'éditeur et son rôle (pour savoir qui a réaliser la modification et avec quel rôle il a opéré)
+ le patch lui-même

ainsi il sera possible d'avoir un historique complet de chaque modification ayant été réalisée sur l'objet.

Exemple :
```json
{
  "id": "47e42395-c854-4ef8-a182-89009391dad7",
  "tenant": "test",
  "date": ISODate("2018-01-22T17:33:43Z"),
  "user": "9b4c7fef-f641-4160-828e-14085614382d",
  "role": "usr",
  "patches": [
    { "op": "replace", "path": "/baz", "value": "boo" },
    { "op": "add", "path": "/hello", "value": ["world"] },
    { "op": "remove", "path": "/foo"}
  ]
}
```

*Remarque :* le tenant n'a de sens que pour un service multi-tenant 

# Gérer les tenants

La plupart des services sont multi-tenants, plusieurs modes sont possibles :
1. duplication du service, dans ce cas on ne peut pas à proprement parler de service multi-tenant car chaque instance ne gère qu'un unique tenant
1. un seul service mais une base de données par tenant, cela peut être exigé par le client pour isoler ses données de celles des autres clients
1. un seul service mais une collection (table) par tenant, cela est assez proche de la solution précédente
1. un seul client et une seule collection, le tenant est défini pour chaque objet et un filtrage sur le tenant est effectué à chaque requête

Il est possible que plusieurs de ces solutions soient mixées :
- le service est globalement géré dans le 4ème mode, mais un client exige d'isoler ses données, on crée alors une instance du service rien que pour ce client comme dans le 1er mode, afin de déporter ses données sur une seconde base (2ème cas) 
- le service est globalement géré dans l'un des trois derniers modes, mais une paire de client consomment autant de ressources que l'ensemble des autres, on les isolera alors sur une instance afin de répartir la charge.

# Gérer la version

Il est important de gérer une version pour chaque objet. En effet, la structuration de l'objet peut évoluer et il faut être capable de suivre la mise à jour du schéma associé. L'utilisateur final de l'objet lui ne doit voir que le schéma courant. Ainsi si l'objet est sous un schéma plus ancien il faut le mettre à jour par étapes successives afin de l'amener au dernier schéma en cours. Voir cet [exemple d'implémentation](Exemple d'implémentation de la gestion de version).

# Bonnes pratiques
- mettre la date de création et la date de dernière modification
- [utiliser les containers](Docker-et-bdd) pour gérer la base de données lors des phases de test et de développement


