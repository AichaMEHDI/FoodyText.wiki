Welcome to the FoodyText wiki!

**###  les bonnes pratiques **



Git

Les branches

## Nommage
Une branche commence par le type d'action qu'elle effectue :


feature : fonctionnalité à ajouter

bugfix : correction de bugs

Puis suivi par un / et par [numéro du ticket].
Exemple :
feature/23

## Création d'une branche
La création d'une nouvelle branche se fait toujours à partir de la branche origin/develop :
git checkout -b [nom de la branche (voir la section nommage)] --track origin/develop

## Envoyer la branche sur le repository
Pour envoyer une branche sur le repository il suffit de faire la même commande que pour envoyer un commit :
git push origin [nom de la branche]

**### Les commits**

## Nommage
Les commits s'écrivent de façon atomique tel que :
Adopte un git : Commits atomiques - la bonne approche
Université de Lille : Découper ses commits
Un commit commence toujours avec un tag de la forme [#numéro du ticket] comportant le numéro du ticket auquel il appartient, puis de l'action effectué en anglais.
Exemple :
[#23] Create user entity

**## Création d'un commit**

La création de commit s’effectue par l'ajout des modifications/ajouts à git.
L'ajout de modifications ce fait par la commande :
git add -p
Il demandera de valider chaque modifications.
Pour ajouter un fichier il suffit de faire :
git add [chemin du fichier]
ATTENTION !!
Ne jamais faire :
git add .
Elle prend tous les fichiers et cela peut poser des problèmes.
Enfin pour créer le commit il suffit de faire :
git commit -m "[message du commit (voir la section nommage)]"

## Envoyer le commit sur le repository
Avant de push le commit sur le repository avec :
git push origin [nom de la branch]
Il faut rebase depuis la branche develop du repository pour récupérer les modifications déjà effectué :
git fetch
git rebase origin/develop

**### Les merge requests**

Une merge request est effectuée uniquement une fois que vous pensez avoir complété les actions à effectuer dans le ticket.
Elles s’effectuent toujours sur la branche origin/develop.

## Nommage
Le nom d'une merge commence par # et le numéro du ticket, puis de ce que rajoute ou modifie la requête en anglais.
Exemple :
#23 - Add user entity

Créer une merge request seffectue sur l'interface graphique gitHub
