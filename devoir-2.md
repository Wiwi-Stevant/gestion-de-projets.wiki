# avant de commencer : 
faut aller sur le git du prof : [lien ici](https://github.com/xavierdubruille/git-exercises)  
ensuite faut faire un fork (faire une copie du repository)
<img width="1587" height="717" alt="image" src="https://github.com/user-attachments/assets/8efab7eb-a900-454f-a5e8-29c4ddd75dd2" />

ensuite, nous pouvons ouvrir wls pour avoir un terminal linux `wsl -d ubuntu` et cree un dossier de travail `mkdir devoir2` -> `cd devoir2`.  
une fois dans le dossier, on peut cloner notre fork (si on a une clef ssh on prend par ssh sinon on peut faire via http) : 
<img width="1587" height="717" alt="image" src="https://github.com/user-attachments/assets/6f1f9a54-b8ea-4aae-b989-26ffd71b733a" />

une fois le lien copier, on peux faire `git clone <le lien qu'on a copier>` dans notre dossier **devoir2**.

# chose a verifier avant.
il arrive que les branche ne sois pas cloner dans notre repository. pour le savoir, nous devons faire `git branch -a`. si le resultat ne resemble pas a cela, c'est que les bonche n'ont pas été cloner.
```sh
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/main
  remotes/upstream/ex1-rebase/feature
  remotes/upstream/ex1-rebase/main
  remotes/upstream/ex2-interactive-rebase
  remotes/upstream/ex3-merge/feature
  remotes/upstream/ex3-merge/main
  remotes/upstream/ex4-squash/feature
  remotes/upstream/ex4-squash/main
  remotes/upstream/ex5-cherrypick/feature
  remotes/upstream/ex5-cherrypick/main
  remotes/upstream/main
```
pour cloner les branche, nous devons faire `git remote add upstream https://github.com/xavierdubruille/git-exercises.git` puis `git fetch upstream`  
refaites `git branch -a` pour verifier que sa ai bien fonctionner