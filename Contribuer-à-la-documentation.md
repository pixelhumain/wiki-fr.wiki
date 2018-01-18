_Traduction anglaise: [Contribute to the documentation](https://github.com/pixelhumain/wiki-en/wiki/Contribute-to-the-documentation)_

# Contribuer à la documentation
## Introduction

**La documentation est un pilier essentiel de tout projet open source. En contribuant vous permettez de rendre la plateforme plus facile d'accès. Merci à vous 👍.**

> Documenter ne nécessite aucune compétence technique particulière.

Communauté autour de la documentation : **[communecter.org/#documentationCommunecter](https://www.communecter.org/#page.type.organizations.id.59e888b940bb4e1a3c19e0fd)**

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
> Pour mettre à jour manuellement [wiki.communecter.org](https://wiki.communecter.org/) il faut lancer le script sur [cette page](https://wiki.communecter.org/fr/update-gitbook.php) (le chargement prendra une dizaine de secondes).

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
Les images doivent être partagée via [le cloud de communecter](https://cloud.communecter.org/index.php/apps/files/?dir=/Communecter/Guides%20and%20methods%20to%20rule%20the%20common/Ressources%20wiki&fileid=881).

> [Tutoriel vidéo](https://cloud.communecter.org/index.php/s/T5rUQNamZM5rfym)

## Fonctionnement technique
Un script automatique converti le wiki de Github vers un format interprété par [Gitbook](https://github.com/GitbookIO/gitbook). En savoir + : [[Gitbook - configuration]].

## Ressources
- [Pourquoi la documentation compte ?](https://www.youtube.com/watch?v=2EJGIudYcnM) - Sarah Haïm-Lubczanski - PHP Tour Lyon 2014
- [Comment écrire une documentation logicielle](https://fr.wikihow.com/%C3%A9crire-une-documentation-logicielle) - WikiHow