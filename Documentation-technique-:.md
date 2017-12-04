* ## Comment installer le projet ?
### Prérequis : 
Il faut avoir installé au préalable node.js et npm (Voir le site https://nodejs.org/en/). 

L’utilisation d’un serveur local (comme Wamp par exemple) est nécessaire.
### Pour installer le projet : 
Télécharger le dossier complet du repository et le mettre à la racine de son serveur local. Ensuite, dans sa console de commande, se placer dans le dossier todo-list-app puis taper la commande npm install.
### Comment utiliser le projet ?
Il suffit d'écrire dans la barre d’adresse de son navigateur, {adresse de son serveur local}/todo-list-app/index.html suivi d'"entrer". Par exemple, http://localhost/todo-list-app/index.html suivi d'"entrer".

* ## Technologies employées :
Le code Javascript utilise node.js. 

Les tests sont écrits en Jasmine.

* ## La structure du code :
Pour le code, le fichier app.js est celui qui lance l’application. Il fait appel au fichier contrôleur controller.js.

Le fichier model.js gère les données en lien avec le fichier store.js qui est en lien avec le stockage local. 

Le fichier view.js s’occupe de l’affichage en lien avec le fichier template.js qui gère le contenu de l’affichage.

* ## Les tests :
### Comment les exécuter ?
Il suffit d'écrire dans la barre d’adresse de son navigateur, {adresse de son serveur local}/todo-list-app/test/SpecRunner.html suivi d'"entrer". Par exemple, http://localhost/todo-list-app/test/SpecRunner.html suivi d'"entrer".
### Comment en rajouter ?
Suivre la documentation Jasmine sur  https://jasmine.github.io/pages/docs_home.html. 


Il est possible de compléter ces tests qui se trouvent dans le fichier todo-list-app/test/ControllerSpec.js

* ## Préconisations :
Le code Javascript de ce projet respecte la camelCase.

Chaque méthode y est précédée de commentaires expliquant le but de la méthode ainsi que les paramètres appelés et les valeurs éventuelles de retours.

