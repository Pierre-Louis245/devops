# Lab4 : Tests continus 

## Objectif du lab
Le but de ce lab est d'utiliser l'applications API utilisateur préparée et de lancer les tests. De plus, nous allons créer la fonction utilisateur GET

## 1. Fonctions clés de controller
### create(user, callback)
Cette fonction va enregistrer un nouvel utilisateur dans la base Redis. Elle vérifie que le champ username est présent à l'aide des conditions if avant d'ajouter les données. De plus, on va utiliser db.hmset pour enregistrer l'objet dans redis et éviter les utilisateurs d'avoir le même nom.
### get(username, callback)
Cette fonction va venir récupérer les informations d'un utilisateur via Redis. Si le nom d'utilisateur n'existe pas alors on renvoie une erreur. On utilise db.hgetall pour obtenir les informations de l'utilisateur.

## 2. Route GET
Dans le fichier user.js du document routes nous avons créé une route userRouter.get. Elle permet de gérer les requêtes GET /user/username. La constante username = req.params.username permet de récupérer le nom de l'utilisateur directement depuis l'URL. On utilise ensuite la fonction userController.get qui permet de récupérer les informations de l'utilisateur. S'il n'est pas retrouvé alors un message d'erreur est envoyé. 

## 3. Tests unitaires et API
### Tests unitaires : user.controller.js
Dans un premier bloc nous allons créer un utilisateur. On donne ses informations que l'on récupère avec l'utilisation de la fonction userController.get placé dans un if pour savoir si l'utilisateur existe. Cela permet de voir si la méthode get est capable de savoir si l'utilisateur existe ou non. 

### API REST : user.router.js
On va maintenant faire les testes d'API REST qui permettent de simuler de vraies requêtes http sur le serveur Express. Tout d'abord, nous allons voir si l'utilisateur existe réellement en faisant un post. Puis nous allons le récupérer en faisant un get qui est supposé appartenir au lien de l'URL. 
Enfin, pour le cas ou l'utilisateur n'existe pas on renvoie un message d'erreur. 
