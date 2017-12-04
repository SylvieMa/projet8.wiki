* ## Comment installer le projet ?
### Avertissement : 
L’utilisation d’un serveur local (comme Wamp par exemple) est nécessaire.
### Pour installer le proje : 
Télécharger le dossier complet du repository et le mettre à la racine de son serveur local. Ensuite, dans sa console de commande, se placer dans le dossier todo-list-app/node-modules puis taper la commande npm install.
### Comment utiliser le projet ?
Il suffit d'écrire dans la barre d’adresse de son navigateur, localhost/todo-list-app/index.html suivi '"entrer".

* ## Technologies employées :
Le code utilise vanillajs.
Les tests sont écrits en Jasmine (voir documentation sur  https://jasmine.github.io/pages/docs_home.html).

* ## La structure du code :
Pour le code, le fichier app.js est celui qui lance l’application. Il fait appel au fichier contrôleur controller.js. Le fichier model.js gère les données en lien avec le fichier store.js qui est en lien avec le stockage local. Le fichier view.js s’occupe de l’affichage en lien avec le fichier template.js qui gère le contenu de l’affichage.

* ## Les tests :
### Comment les exécuter ?
Sur son ordinateur, aller dans le dossier todo-list-app/test et double-clicker sur SpecRunner.html
### Comment en rajouter ?
Ils se trouvent dans le fichier todo-list-app/test/ControllerSpec.js


