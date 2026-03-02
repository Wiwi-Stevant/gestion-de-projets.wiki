# Manipulation et création de commits avec Git
## Objectif :
Cette séance a pour but de vous faire pratiquer les commandes Git fondamentales liées à
l’initialisation d’un projet et à la gestion des fichiers.
À l’issue de cet exercice, vous serez en mesure de créer des commits de manière structurée et
d’analyser l’évolution de votre travail à travers l’historique.

### Outils nécessaires : 
Pour accomplir les tâches demandées, vous devrez mobiliser les commandes suivantes :
- git init : pour initialiser votre dépôt.
- git add : pour préparer vos fichiers.
- git commit : pour enregistrer vos modifications.
- git log : pour consulter votre historique.

Il vous est également recommandé d’utiliser ces commandes de diagnostic :
- git status : pour vérifier l’état de votre répertoire de travail.
- git diff : pour visualiser les changements non indexés.
- git show : pour examiner le détail d’un commit.

***
  
## étapes :  
### Préparation de l'environnement Git :  
Tout d'abord, nous allons créer le dossier où nous allons travailler. J'ai appelé le dossier *tp1_git*, en faisant `mkdir tp1_git`. Une fois le dossier créé, nous pouvons ouvrir celui-ci avec `cd tp1_git`.
ensuite, nous devons initialiser notre projet git grâce à la commande `git init`.
<img width="993" height="327" alt="image" src="https://github.com/user-attachments/assets/016ecf1a-2dc3-4b92-9a68-c8b0741e0c96" />

***

### Premier commit :  
Maintenant que tout est prêt, nous pouvons créer le fichier **README.md** avec la commande `touch README.md`. Après cela, nous pouvons écrire dedans grâce à un éditeur de texte (nano ou vim). pour ma part, je vais utiliser nano (`nano README.md`) et y écrire cela :  
```md
teaching-git
======

Un projet qui sert de bac à sable pour s’entrainer à manipuler git et Github.
```
Une fois le fichier **README.md** fini, on peut passer au commit.  
Avant de commit, nous devons mettre les fichiers dans "l'enveloppe" grâce à ***git add***. Donc on peut faire `git add README.md` ou `git add .` car il n'y a que le **README** pour le moment.

Il est conseillé de faire un `git status` pour vérifier l'état du commit, mais je l'ai oublié.  
Et pour finaliser le commit, nous devons faire `git commit -m "doc (README): title and summary"`.
<img width="942" height="439" alt="image" src="https://github.com/user-attachments/assets/2b57ff11-1df0-4a23-9868-84d1d88f1e59" />

Après le premier commit, les logs ressemblent à ça :
<img width="981" height="421" alt="image" src="https://github.com/user-attachments/assets/7b236844-be18-42f9-ae75-65576074a3ed" />

***

### Maths.py
Cette étape est relativement semblable à celle du **README**. nous allons créer un fichier ***maths.py*** (`touch maths.py`) et y mettre le contenu présent dans les logs grâce à `nano maths.py`.  
**Attention**, quand on copie-colle depuis le PDF, il remplace les tabs par un simple espace. Il faut donc rajouter 3 espaces avant les lignes concernées.
```py
def add(a, b):
    """Compute the sum of two numbers"""
    return a + b
```

Après avoir fini **maths.py**, on peut faire les :  
```sh
git add maths.py
git status 
git commit -m "feat (maths): addition function

The addition [1] is a mathematic operation where two numbers are added together.

Closes: #25

[1]: https://en.wikipedia.org/wiki/Addition"
```
<img width="1904" height="500" alt="image" src="https://github.com/user-attachments/assets/ba067195-2a13-4ddf-9328-405068941f53" />

***

### Modification de maths.py : 
Pour modifier **maths.py**, c'est comme avant, `nano maths.py`. Et nous allons changer l'ancienne ligne de commentaires par la nouvelle et ajouter le code à la fin, en se référant aux logs fournis.
```diff
def add(a, b):
-    """Compute the sum of two numbers"""
+    """Compute the sum of two numbers"""
   return a + b
+
+if __name__ == ’__main__’:
+    assert add(1,2)==3
+    assert add(1,0)==1
+    assert add(-2,1)==-1
+    print("ok")
```
Après cela on peut de nouveau commit avec (**Attention à bien mettre les \ au `\"ok\"`**):  
```sh
git add maths.py
git status
git commit -m "chore (maths): missing tests for add

A new function was introduced in b8f7566 but the unittest were missings. This commit adds a way to test the code along with some tests for that function.
To run the tests simply start maths.py right away instead of importing it. It exists with a non-zero status code and a message when a test break. It prints \"ok\" and exits with a zero status code when all tests passed.

$ python3 maths.py # "py maths.py" on windows
ok
$
"
```
<img width="998" height="753" alt="image" src="https://github.com/user-attachments/assets/11b73200-22d6-4f98-9684-2ee5f36f8833" />

***

### Vérification : 
On peut maintenant tester de faire `git log -p` pour s'assurer que nous avons **les mêmes logs** que dans le PDF.
<img width="926" height="730" alt="image" src="https://github.com/user-attachments/assets/bc47e166-0d07-4fe3-8aed-fe4cddf82ddd" />
<img width="908" height="456" alt="image" src="https://github.com/user-attachments/assets/a4c46c65-fe71-41dc-a67f-3d79c0bec214" />
<img width="960" height="403" alt="image" src="https://github.com/user-attachments/assets/4004115b-5200-47cb-adaf-6ef2be04d18b" />

Nous voyons que nous avons presque les mêmes résultats que dans les logs fournis. La seule différence (en plus des noms d'utilisateur, les hachages et les dates) est le commentaire dans le fichier **maths.py** car le commentaire que nous avons dû remplacer est le même que l'ancien. Nous n'avons donc pas le comparatif sur cette ligne dans le dernier commit.

