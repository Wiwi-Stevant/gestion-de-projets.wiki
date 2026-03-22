# avant de commencer : 
## faire un fork
faut aller sur le git du prof : [lien ici](https://github.com/xavierdubruille/git-exercises)  
ensuite faut faire un fork (faire une copie du repository)
<img width="1587" height="717" alt="image" src="https://github.com/user-attachments/assets/eb2aac0d-4bec-4ba8-933b-13e141ce0221" />
## clone du fork
ensuite, nous pouvons ouvrir wls pour avoir un terminal linux `wsl -d ubuntu` et cree un dossier de travail `mkdir devoir2` -> `cd devoir2`.  
une fois dans le dossier, on peut cloner notre fork (si on a une clef ssh on prend par ssh sinon on peut faire via http) : 
<img width="1587" height="717" alt="image" src="https://github.com/user-attachments/assets/6f1f9a54-b8ea-4aae-b989-26ffd71b733a" />

une fois le lien copier, on peux faire `git clone <le lien qu'on a copier>` dans notre dossier **devoir2**.

## Ex1 : 
### mise en place : 
on peux commencer par créé un dossier pour faire l'ex 1. ensuite, nous devons faire la branche **ex1-rebase/main** avec `git checkout -b ex1-rebase/main main`.  
maintenant, on peux faire le fichier qui vas nous servir pour les commit (ex : menu.txt). on peut mtn faie le comit : 
```bash
git add .
git commit -m "ce qu'on veux"
```

une fosi le premier comit fait, on peux passer à la 2eme branche en faisant `git checkout -b ex1-rebase/feature`. ici on peux remodifier le fichier et refaire un commit. apres avoir fait le comit sur la branche **feature** ont retourne sur la branche main (`git switch ex1-rebase/main`) et on fait 2 commit en rajoutant les contacte et l'horaire du resto. 

### début : 
on peux revenir sur la branche feature (`git switch ex1-rebase/feature`). ensuite on fait `git rebase ex1-rebase/main`, et il devrais nous retourner un message d'erreur comme celui ci : 
```sh
Fusion automatique de Ex1/menu.md
CONFLIT (contenu) : Conflit de fusion dans Ex1/menu.md
erreur : impossible d'appliquer efa50c3... edit : nouvelle page dans menu.md
astuce : Resolve all conflicts manually, mark them as resolved with
astuce : "git add/rm <conflicted_files>", then run "git rebase --continue".
astuce : You can instead skip this commit: run "git rebase --skip".
astuce : To abort and get back to the state before "git rebase", run "git rebase --abort".
astuce : Disable this message with "git config advice.mergeConflict false"
Impossible d'appliquer efa50c3... edit : nouvelle page dans menu.md
```
ensuite on vas retourner dans le ficher et supprimer tout les ***<<<<<< HEAD***, ***=========*** et ***>>>>>>>***.  
on fait un `git add .` puis un `git rebase --continue`, on ferme avec **Ctrl + X** et c'est bon.  on peut aussi faire `git log --oneline --graph --all` pour voir si tout a fonctionner mais jsp ce qu'il faut regarder.

***

## Ex2 : 