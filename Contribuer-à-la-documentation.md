# Contribuer à la documentation

## Introduction

**La documentation est un pilier essentiel de tout projet open source. En contribuant vous permettez de rendre la plateforme plus facile d'accès. Merci à vous 👍.**

> Documenter ne nécessite aucune compétence technique particulière.

Communauté autour de la documentation : **[communecter.org/#documentationCommunecter](https://www.communecter.org/#documentationCommunecter)**

## Lire la documentation
Deux liens différents permettent d'accéder à la documentation :
* **[github.com/pixelhumain/wiki/wiki](https://github.com/pixelhumain/wiki/wiki/)**
* **[wiki.communecter.org](https://wiki.communecter.org/)**

> Même si les sites sont différents, le contenu est identique.

## Créer un compte github (obligatoire)
Si vous souhaitez éditer la documentation il faut vous inscrire sur github. C'est rapide et gratuit :smile:.
1. [Cliquez ici](https://github.com/join) et remplissez le petit formulaire
2. À la 2ème étape choisissez "Unlimited public repositories for free"
3. Sautez la 3ème étape en cliquant sur "skip this step" à côté du bouton "Submit"
4. Ouvrez vos mails pour valider votre adresse

## Modifier une page
1. Cliquez sur le bouton "Éditer"
2. Cliquez sur "Save Page"

![](https://cloud.communecter.org/index.php/apps/files_sharing/ajax/publicpreview.php?x=1920&y=617&a=true&file=Capture%2520d%25E2%2580%2599%25C3%25A9cran_2017-10-09_16-13-32.png&t=TmAChAkDzsiz4Bc&scalingup=0)



Votre modification sera affichée sur wiki.communecter.org après de la mise à jour automatique qui a lieu chaque nuit.
> Pour mettre à jour manuellement [wiki.communecter.org](https://wiki.communecter.org/) il faut lancer le script sur [cette page](http://wiki.communecter.org/fr/update-gitbook.php) (le chargement prendra une dizaine de secondes).

## Créer une page
1. Accédez au [wiki via Github](https://github.com/pixelhumain/wiki/wiki/)
2. Cliquer sur "New Page" à côté du bouton "Edit".
> Le nom des pages du wiki ne doit pas contenir de caractères spéciaux comme "?" ou "(" ou ":" par exemple.

## Markdown ?
Markdown est le langage utilisé par github (et Communecter) pour mettre en forme du texte. Exemples : **\*\*Texte en gras\*\*** _\_Texte en italique\__.

Il existe de nombreux guides pour débuter. En voici un : [pense-bête markedown](https://github.com/jamstatic/jamstatic-fr/wiki/Pense-b%C3%AAte-Markdown).

> Si son usage vous fait peur, il existe des éditeurs visuels comme [StackEdit](https://stackedit.io/).

## Modifier le sommaire
Le sommaire dans la barre latérale de droite doit contenir des pages du wiki sous forme de `[[liens internes]]`. [Il ne peut pas contenir de liens externes](https://github.com/GitbookIO/gitbook/issues/300).

## Titres

Le \# titre de 1er niveau doit systématiquement apparaître en début de page et indique le nom de la page.

Les \#\# et \#\#\# peuvent être utilisés comme on le souhaite après dans la page.

## Liens internes
Dans l'ensemble du wiki, les liens internes doivent toujours être notés `[[Nom de la page]]` et jamais `[Nom de la page](https://github.com/pixelhumain/wiki/wiki/Nom-de-la-page)`.

## Images
Les images doivent être chargées sur [le cloud de communecter](https://cloud.communecter.org/index.php/apps/files/?dir=/Communecter/Guides%20and%20methods%20to%20rule%20the%20common/Ressources%20wiki&fileid=881).

Il faut ensuite les partager publiquement en cliquant sur les 3 petits points à droite -> "détails" :

![](https://cloud.communecter.org/index.php/apps/files_sharing/ajax/publicpreview.php?x=1880&y=604&a=true&file=1.png&t=gyabO5FzAOEdkab&scalingup=0)

Puis "partage" et cocher "partager par lien public" :

![](https://cloud.communecter.org/index.php/apps/files_sharing/ajax/publicpreview.php?x=1880&y=604&a=true&file=2.png&t=4CgnrUyoxYOeOIC&scalingup=0)

Et enfin copier l'URL, la coller dans la barre d'adresses du navigateur et faire un clic droit sur l'image -> "copier l'adresse de l'image" :

![](https://cloud.communecter.org/index.php/apps/files_sharing/ajax/publicpreview.php?x=1880&y=604&a=true&file=3.png&t=f96ZjViMsV5jX4z&scalingup=0)

Reste plus qu'à coller cette URL dans la page du Wiki de Github en code markdown :
```
![texte alternatif](coller ici l'URL qu'on vient de copier)
```

## Fonctionnement technique
Un script automatique converti le wiki de Github vers un format interprété par [Gitbook](https://github.com/GitbookIO/gitbook). En savoir + : [[Gitbook - configuration]].

## À faire
Sujets a documenter :
* Qui sommes-nous ?
* Guide utilisateur
* Foire Aux Questions
* Installer Communecter chez soi
* Docker Communecter (https://github.com/pixelhumain/docker)