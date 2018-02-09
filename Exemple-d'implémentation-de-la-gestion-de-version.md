Dans cet exemple prenons les champs de description d'une adresse au sein d'un objet dont le schéma évolue dans le temps.

- La *version 0* de l'objet (*NB :* il n'y a pas de champ de version, implicitement c'est 0)

```javascript
{
    ...
    "addressStreet": "rue d'Alembert",
    "addressZipCode": "35000",
    "addressCityName": "Rennes",
    ...
}
```

- La *version 1*

```javascript
{
    "_version": 1
    ...
    "address": {
        "street": "rue de Gauss",
        "zipCode": "56230",
        "cityName": "Questembert"
    },
    ...
}
```

- La *version 2*

```javascript
{
    "_version": 2
    ...
    "address": {
        "street": "rue du Rennes",
        "city" : {
            "zipCode": "35700",
            "name": "Saint Malo"
        }
    },
    ...
}
```

Pour gérer ces trois objets il est nécessaire de créer des convertisseurs qui seront capable de faire évoluer l'objet d'une version à la suivante. Un exemple de script à appeler pour mettre progressivement l'objet à jour pourrait être :

```javascript
var CONVERTERS = [
  // convertion d'un objet de la version 0 à la version 1
  function(obj) { 
    obj.address = {
      street: obj.addressStreet,
      zipCode: obj.addressZipCode,
      cityName: obj.addressCityName
    };
    delete obj.addressStreet;
    delete obj.addressZipCode;
    delete obj.addressCityName;
    obj._version = 1;
  },
  // convertion d'un objet de la version 1 à la version 2
  function(obj) { 
    obj.address.city = {
      zipCode: obj.address.zipCode,
      name: obj.address.cityName
    };
    delete obj.address.zipCode;
    delete obj.address.cityName;
    obj._version = 2;
  }
];
// appel en boucle des convertisseurs afin de porter l'objet jusqu'à la version courante
while ( obj._version < CONVERTERS.length ) {
  CONVERTERS[obj._version]();
}
```
À l'issu de cette transformation, on peut même supprimer le numéro de version puisque l'utilisateur final n'a pas à connaître cette dernière et de toutes façons c'est toujours la valeur courante, ce qui n'apporte aucune information.

```javascript
delete obj._version;
```