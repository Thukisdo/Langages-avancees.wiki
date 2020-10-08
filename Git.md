Page écrite par **Théophile**
_modifié par Thukisdo_

Tous les droits et les remerciements lui reviennent.

# Guide utilisation git
# Créer un répository
### Depuis votre machine local
Pour créer un repository localement on utilise les commandes suivante :
```bash
mkdir MonProjet
cd MonProjet
git init
touch main.c
git add MonProjet/main.c
git commit -m "Premier commit !"
```
Ici, on créer un dossier dans lesquel on va mettre notre repo git. Puis, on créer le repo avec `git init`. 
Finalement, on ajouter un fichier et on éffectue le 1er `commit`.

**Attention : `git init` ne doit étre fait qu'une fois par repo ! Vous risquez de supprimer l'ancien si vous le faites 
2 fois !**


La commande `git add` permet **d'ajouter vos changements** au prochains commit.
La commande `git commit` permet de **validez tous vos changements**. Nous entrerons dans les détails des commits par la 
suite.

Ensuite, il faut lier votre repo local avec le repo distant (GitHub, GitLab, etc...)
```bash
git remote add origin <lien de votre repo github>
git push -u origin master
```
La commande `git remote add` permet d'ajouter un repo distant. Ici, il s'agit du repo "origin".
La commande `push` va permettre d'envoyer les modifications sur github.

### Depuis github
Il y a une alternative plus simple au `git init` qui consiste à `cloner` un repository deja existant sur github, pour cela il faut faire :
```bash
git clone <lien de votre repo github>
```
C'est bon vous avez votre repo de pret surtout ne pas faire de : `git init` ou de  `git remote` ! En effet, en clonant,
git va automatiquement configurez votre repo local.

#Travaillez avec Git
## Envoyer des modifications
Une fois que vous avez travaillez sur votre repo local, vous risquez d'avoir envie d'envoyer votre travail sur github
(Pour que les autres puissent le récuperer par exemple !).

Pour cela, la démarche est toujours la même :
* Voir quel fichiers on été modifié
* Ajouter vos modifications au prochains commit
* Créer un commit
* Synchronisez avec github

### Voir les fichiers modifier
Voir les fichier modifier, rien de plus simple :
```bash
git status
```
La commande `git status` vous montrera l'états actuel de votre repo local :
* Elle vous affichera si votre repo local et le repo distant sont synchronisé, autrement dit si vous avez des commit de 
retard ou d'avance par rapport a GitHub ou GitLab.
* Elle vous affichera les fichiers qui ont été modifié
* Elle vous affichera les fichiers qui ont été créer
* Elle fous affichera les fichiers qui ont été supprimé

### Ajouter des modifications
Il est nécessaire d'ajouter les nouveaux fichier, mais aussi de confirmez les modifications au fichiers existant :
```bash
git status                        // Pour voir ce qu'on doit ajouter
git add ficher.txt fichier2.txt   // On ajouter les fichiers au prochain commit
```

`git add` peut s'utiliser avec des expressions réguliere, comme le reste de votre terminal :

```bash
git add *.txt   // On ajouter tout les .txt au prochain commit
```

Si vous faites de nouveau un `git status`, vous pourrez voir en vert les modifications que vous venez d'ajouter.

### Supprimez des fichiers
Il est parfois nécessaire de supprimer ou de déplacer des fichiers ou des dossiers. C'est déja plus compliqué de l'ajout :
En effet, si vous avez modifier un fichier depuis le dernier commit, git refusera de le supprimer pour éviter de perdre
votre travail.

Il y a trois solutions a ce probléme :
```bash
git status                   // Pour voir ce qu'on doit supprimer
git rm --cached fichier.txt  // On supprime le fichier.txt
```
En utilisant l'option `--cached`, vous indiquez a git qu'il ne doit pas "vraiment" supprimer le fichier, mais qu'il
doit le gardez intact, juste ne pas le prendre en compte pour le prochain `commit`.

```bash
git rm -f fichier.txt
```
**Attention : ici vous indiquez a git qu'il doit suppimez de force le fichier ! Je vous recommande de ne faire ceci
que si vous acceptez de perdre définitivement le fichier.**

Finalement, la solution la plus élégante :
```bash
git add -A
```
La commande `git add -A` va ajoutez **toutes** les modifications. Autrement dit, elle va validez toutes les suppressions,
tout les ajouts, et toutes les modifications de fichier.

Je vous invite a faire un `git status` pour voir que tout a bien fonctionné.
 
### Commit
Ici, `git commit` confirmera les modifications. Par défaut, git commit vous ouvrira un éditeur de texte : pas de panique !
Il s'agira en général de l'éditeur `Nano` ou `vim` ! Si vous ne savez pas les utiliser, `ctrl + x` ou `:q` vous 
permettront de quitter ce mode.

Tout commit doit avoir un message, c'est un récapitulatif de pourquoi vous avez ait un commit : Quels modifications ?
Quel bug ? etc...

Vous pouvez ajouter le commentaire via `Nano` ou `vim`, ou bien utiliser directement :
```bash
git commit -m"<commentaire>"
```
Si tout se passe bien, git status ne devrait plus rien vous affichez : vos modifications sont maintenant validés.

### Synchronisez avec le repo distant
La plupart d'entre vous seront tentez de directement faire `git push`. Puis, en voyant que sa ne marche pas, vous allez
paniquez et faire `git init`, et ainsi détruire votre repo.

Git refusera votre `push` si vous avez des `commit` en retard.
```bash
git status
> La branche master est en retard de 3 commits par rapport a la branche distante origin/master
git push
> Impossible de pousser des modifications sur la réference distante origin/master : master est en en retard de
> 3 commits par rapport a la branche distante origin/master
> Recuperez les modifications d'abord (git pull)
```

Il faut donc d'abord rattrapez votre retard ! (Si vous en avez, bien sur).
Pour cela, rien de plus simple, il suffit de faire `git pull`, il y aura alors deux possibilités :
* Git est capable de fusionner automatiquement votre commit avec les commits en retard
    * Vous n'avez rien a faire ! Vous pouvez `git push` !
* Git ne peut pas fusionner automatiquement
    * Vous allez devoir faire une fusion manuelle ! La méthode est plus bas !
    
Une fois que vous avez rattraper le retard et fusionnez vos branches, vous pouvez `git push`.
Vous pouvez reprendre le travail, est recommencez le moment venu !
## Fusion
Il arrive que git ne soit pas capable de fusionnez automatiquement votre travail local, avec le travail distant :
Vous allez devoir faire une fusion manuelle ! Vous rentrerez en mode fusion automatiquement si nécessaire :

```bash
git status
```
Vous affichera un message si vous etes en mode fusion, et les fichiers qui ont besoin d'une fusion seront listés comme 
d'habitude. Si vous ouvrez ces fichier, vous vous rendrez compte qu'ils sont étrange : en effet, des lignes sont apparus !

Ces lignes correspondent au conflits qui doivent etre fussioné.
```
int main() {
>>>> origin master
    std::cout << "J'adore le"
>>>> master
    std::cout << "J'adore les fraises !"
<<<<
    return 0;
}
```
Vous pouvez voir ici les deux versions du fichier qui existe :
* Sur GitHub, le main affiche "J'adore le"
* Sur votre repo local, le main affiche "J'adore les fraises !"

Vous allez donc devoir choisir lesquel des deux vous voulez, et effacez l'autre !
Une fois que vous avez résolu les conflits, vous pouvez `git add` le fichier.

Une fois que vous avez résolu tout les conflits, `git commit` confirmera puis vous fera quitter le mode fusion.
C'est terminer, vous pouvez désormais reprendre le travail ou push.

## Utilisation avancé
### Les branches
De base vous utilisez la branch master c'est la branche par defaut de git. Il est possible plusieurs branches : par exemple,
vous pourriez avoir une branche dédié au bug, une branche dédié a ajouter de nouvelles fonctionnalités, etc...
Pour créer une nouvelle branche on utilise la commande : 
```bash
git branch test
```
Pour se positionner sur une branche on utilise la commande :
```bash
git checkout test
```
Pour faire les deux commande en même temps faire :
```bash
git checkout -b autreTest
```
Pour afficher les branch :
```bash
git branch
```

### Fusion de deux branches
Il est possible de fusionner deux branches pour fusionner le contenue de la branche B sur la A (il faut être positionner sur la branche A) faire :
```shell
git merge B
```
Dans le meilleurs des cas cela fonctionne sans rien faire d'autre mais dans la majorité des cas 
il y aura des conflits et il faudra faire une fusion manuelle.

### Git push
Si vous créez une branche en local, elle n'existera pas sur le repo distant, vous ne pourrez donc pas `git push`.
Pour cela, rien de plus simple :
```bash
git push -u 
```
Ici, `-u` indique au push de créer une branche sur le repo distant ! Il n'est donc nécessaire de le faire que la premiere fois
que vous pushez la branche.

### Utilisation
Vous utilisez correctement les branches, je vous conseille de suivre cette méthode :
* Créer une branche pour corriger un bug, ajouter une fonctionnalité, (etc...) Par exemple, prenons la branche `Bug#001`
* Travaillez sur cette branche, faire des commit, (etc...)
* Une fois que vous avez terminez, push la branch sur le repo distant
* Vous rendre sur le repo distant (GitHub.com, GitLab.com, etc...). Vous pourrez alors créer une `merge request`.
Il s'agit d'une demande, **visible de tout le monde**, qui indiquera que vous souhaitez intégrez la branche `bug#001` 
dans la `branche` `master`. Une fois la demande validé, toutes les modifications de `bug#001` seront `fusionné` a `master`.
Vous pouvez alors supprimer `bug#001`, et créer la branche `bug#002` !

## Voir qui fait quoi
Lorsque vous bossez en groupe c'est toujours bien de savoir qui écrit quoi on peut le voir avec la commande :
```shell
git blame fichier.txt
```
Pour savoir quelle commit renvoie à quelle ligne il faut faire :
```shell
git show le_sha
```
Le sha est écrit au début de chaque ligne lors du `git blame` exemple de sha : `sha ^05b1233` (il ne faut pas écrire `sha ^`)


# **_Pour résumer_**


* **Une fois par projet** : créer le repo local
    ```bash
    git init                        // Initialise ou REINITIALISE un depo git
    git add fichier.txt             // Ajoute un premier fichier
    git commit -m"<message>"        // créer le premier commit
    git remote add origin <lien>    // configure le branche distante
    git push                        // Pousse les modifs sur origin
    ```
    OU
    ```bash
    git clone <lien>                // Clone un repo existant
    ```
* **Réguliérement** : ajoutez les modifications
    ```bash
    git status                      // Affiche le status de votre repo
    git add fichier.txt             // Ajouer les modifications d'un fichier
    git rm --cached fichier2.txt    // Supprime (en conservant) un fichier de git
    git commit -m"<message>"        // Regroupe les changements
    ```
  Synchronisez avec le repo distant :
    ```bash
    git status              // Pour voir si vous avez besoin de pull
    (optionnel : git pull)
    (optionnel : fusion manuelle)
    git push                // Pousse les modif sur origin
    ```
  Recuperez les changements :
    ```bash
    git pull                // Récupere depuis origin
    ```
* **Quand nécessaire** : Gerez les branches
    ```bash
    git branch bug001       // créer une branche
    git checkout bug001     // change de branche
    git branch              // affiche les branches
    git merge master        // fusionne la branche actuelle avec master
    git checkout master     // Revient sur master
    git branch -d bug001    // supprime la branche local bug001
    ```
* **ATTENTION** :
    ```bash
    git rm -f               // Détruit définitivement un fichier
    git rebase              // Rebase la branche actuelle sur un autre commit
    ```
* **DANGER** : Consultez quelqu'un qui s'y connait, vous risquez de tout détruire,
    **Il n'y a aucun retour en arriere**, courrez pour votre vie :
    ```bash
    git push -f             // Détruit le repo git distant, et le remplace par le local
                            // C'est le meilleur moyen de se faire licensier
    git init                // JAMAIS aprés la première fois
                            // DETRUIT l'ancien repo, créer un repo vide : vous devez cloner ou tout recommencez
    git clone
                            // DETRUIT l'ancien repo, clone un repo distant : vous devez refaire vos changements
    ```