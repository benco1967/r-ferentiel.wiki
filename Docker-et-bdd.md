## Développement, tests et déploiement
Lors des phases de mise au point l'utilisation de container pour gérer la base de données est pratique. Elle permet notamment de gérer plusieurs jeux de données et de passer rapidement de l'un à l'autre.

En revanche, lors du déploiement certains déconseillent fortement l'usage de containers pour héberger les bases de données, voir notamment cette [note de blog](https://myopsblog.wordpress.com/2017/02/06/why-databases-is-not-for-containers/).

## Le container pour Mongo
Le projet [mongo-container](https://github.com/frodenas/docker-mongodb) permet de définir un container hébergeant Mongo. Son [README.md](https://github.com/frodenas/docker-mongodb/blob/master/README.md) permet de savoir comment le démarrer.

+ Pour le test :

```sh
$ docker run -d \
    --name mongo_myservice_test \
    -e MONGODB_USERNAME=test \
    -e MONGODB_PASSWORD=test \
    -e MONGODB_DBNAME=test_db \
    -p 27017:27017 \
    -v /tmp/myservice_test_db:/data \
    mongo_micro
```

+ Pour le développement

```sh
$ docker run -d \
    --name mongo_myservice_dev \   
    -e MONGODB_USERNAME=myusername \
    -e MONGODB_PASSWORD=mypassword \
    -e MONGODB_DBNAME=dev_db \
    -p 27017:27017 \
    -v /tmp/myservice_dev_db:/data \
    mongo_micro
```

+ Pour passer de l'un à l'autre

```sh
$ docker kill mongo_myservice_test && docker start mongo_myservice_dev
$ docker kill mongo_myservice_dev && docker start mongo_myservice_test
```
+ Pour gérer plusieurs jeux de données il suffit de créer un container par jeux de données et de modifier le mapping du dossier contenant les données par exemple `-v /tmp/myservice_set_1:/data` pour le jeu 1 et `-v /tmp/myservice_set_2:/data` pour le jeu 2. Les deux containers ainsi déclarés utiliseront chacun leur jeu.