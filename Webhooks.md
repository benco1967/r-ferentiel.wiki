Les webhooks sont sont définis dans les paramètres du service. Il s sont définis dans un tableau ainsi :

```javascript
"webhooks": [
  {
    "topic": "PUT+*/horses/(:reference)",
    "callback": "url/to/call/the/webhook/{reference}",
    "method": "PUT",
    "headers": {
      "Authorization": "Basic YWRtaW46Q…zFXMGVtS1E="
    }
  },
  ...
]
```

Les éléments définissant le webhook sont : 
+ **topic :** définit le pattern déclenchant l'appel du webhook, on y trouve la méthode et le modèle de l'url
+ **callback :** définit l'url à appeler, elle peut reprendre les paramètres définis dans le modèle de l'url de déclenchement
+ **method :** définit la méthode d'appel de la callback
+ **headers :** définit les entêtes à passer lors de l'appel de la callback, on y trouve classiquement les entêtes d'authentification