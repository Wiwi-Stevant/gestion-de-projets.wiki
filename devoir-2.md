# avant de commencer : 
## faire un fork
faut aller sur le git du prof : [lien ici](https://github.com/xavierdubruille/git-exercises)  
ensuite faut faire un fork (faire une copie du repository)
<img width="1587" height="717" alt="image" src="https://github.com/user-attachments/assets/eb2aac0d-4bec-4ba8-933b-13e141ce0221" />
**!!! Attention !!!**, penser bien a décocher *copy the main branch only*  
<img width="1207" height="669" alt="image" src="https://github.com/user-attachments/assets/96d4b1a4-c877-4352-a637-49eea3d2d7fe" />
<img width="1207" height="669" alt="image" src="https://github.com/user-attachments/assets/96d4b1a4-c877-4352-a637-49eea3d2d7fe" />


## clone du fork
ensuite, nous pouvons ouvrir wls pour avoir un terminal linux `wsl -d ubuntu` et cree un dossier de travail `mkdir devoir2` -> `cd devoir2`.  
une fois dans le dossier, on peut cloner notre fork (si on a une clef ssh on prend par ssh sinon on peut faire via http) : 
<img width="1587" height="717" alt="image" src="https://github.com/user-attachments/assets/6f1f9a54-b8ea-4aae-b989-26ffd71b733a" />

une fois le lien copier, on peux faire `git clone <le lien qu'on a copier>` dans notre dossier **devoir2**.

## Ex1 : 
initier les branche main et feature avec `git switch ex1-rebase/main` et `git switch ex1-rebase/feature` ensuite faites `git rebase ex1-rebase/main`
