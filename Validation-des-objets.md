S’assurer de la validité des données manipulées est essentielle pour assurer l'intégrité des données stockées. Côté API il faut vérifier que les données transitant sont valides et côté stockage il faut vérifier que les données poussées dans la base de données ne vont pas la corrompre.

## Cycle de validation des données
Dans une API CRUD RESTful le cycle de validation des données avec *swagger* est le suivant :

![](http://www.plantuml.com/plantuml/png/bL4xRiCm3Drr2W8PUWTxYP6c7o13KQJT5Pi9bCgYGL5JqGFq5XthS-XYPJdLG3AK2t_l4O_aEejdAMDq5hZckSvzcUhCNW8b6333vDcFzLiOS-jMjsfTrxpw68Oh64qaM6j3IPWYChox8_6R0qWa2Ee1dbxswZ4DLjDmTMVMrC-UWnH6RSB1PsoD3FxaGrgEwFQRXyj37fFWwSyM8mtX67ehg4O5RisMcq2yeSCP1SQGeNx1cGgt_vHcokwtLvRROR_a_sBiDXyNZrk0wvnB52-jFeacjrQ6Vkm7)

*Swagger* utilise les définitions des paramètres et des résultats pour valider automatiquement les entrées et les sorties de l'API. 

Dans le cas du `PATCH` il faut vérifier que les patch sont au bon format (ce que *swagger* fait fait incomplètement voir note qui suit), mais il faut aussi vérifier que l'objet modifié par ces patch soit lui aussi valide. Cette opération n'est pas gérer par *swagger* il doit être fait à la main.

**NB :** Actuellement (20/02/2018) le format *swagger* n'est pas capable de prendre totalement en charge les spécificités de *JSONPatch*, il est donc conseillé d'effectuer une seconde vérification des patch passés en paramètres afin de s'assurer que le format est correct. On trouvera le schéma du [*JSONPatch*](https://github.com/fge/sample-json-schemas/blob/master/json-patch/json-patch.json) qui ne peut pas encore être utilisé par *swagger*.
