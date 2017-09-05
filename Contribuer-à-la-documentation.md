## Introduction
La documentation est un pilier essentiel de tout projet open source. 
> Vous avez identifier une faute de français ? Il manque une page à ce wiki ? Nous vous invitons à prendre part à ce magnifique chantier.

> Canal de discussion : [#co_doc_wiki](https://chat.lescommuns.org/channel/co_doc_wiki).

## Lire la documentation
Deux liens différents permettent d'accéder à la documentation de Communecter :
* [github.com/pixelhumain/wiki/wiki](https://github.com/pixelhumain/wiki/wiki/)
* [wiki.communecter.org](https://wiki.communecter.org/)

> Même si les sites sont différents, le contenu est identique.

## Créer un compte github (obligatoire)
Si vous souhaitez éditer la documentation il faut vous inscrire sur github. C'est rapide et gratuit :smile:.
1. [Cliquez ici](https://github.com/join) et remplissez le petit formulaire
2. À la 2ème étape choisissez "Unlimited public repositories for free"
3. Sautez la 3ème étape en cliquant sur "skip this step" à côté du bouton "Submit"
4. Ouvrez vos mails pour valider votre adresse

## Modifier une page
1. Retrouver la page que vous souhaitez de modifier : [github.com/pixelhumain/wiki/wiki](https://github.com/pixelhumain/wiki/wiki/)

> Astuce : en cliquant ici vous accéderez à un moteur de recherche.

> ![](https://hackmd.communecter.org/uploads/upload_ad5faf29148cbda87d7351250948e156.png)

2. Cliquez sur le bouton d'édition en haut à droite.

![](https://hackmd.communecter.org/uploads/upload_88a338b79888e6d8d422197ad40a2410.png)

3. Modifiez le contenu et cliquez sur "Save Page".

Votre modification sera affichée sur wiki.communecter.org après de la mise à jour automatique qui a lieu chaque nuit.
> Pour mettre à jour manuellement [wiki.communecter.org](https://wiki.communecter.org/) il faut lancer le script sur [cette page](https://wiki.communecter.org/Github-Wiki-to-Gitbook/generate-gitbook-from-github.php) (le chargement prendra une dizaine de secondes).

## Markdown ?
Markdown est le langage utilisé par github (et Communecter) pour mettre en forme du texte. Exemples : **\*\*Texte en gras\*\*** _\_Texte en italique\__.

Il existe de nombreux guides pour débuter. En voici un : [pense-bête markedown](https://github.com/jamstatic/jamstatic-fr/wiki/Pense-b%C3%AAte-Markdown).

> Si son usage vous fait peur, il existe des éditeurs visuels comme [StackEdit](https://stackedit.io/).

## Créer une page
Il suffit de cliquer sur "New Page" à côté du bouton "Edit".
> Le nom des pages du wiki ne doit pas contenir de caractères spéciaux comme "?" ou "(" par exemple.

## Modifier le sommaire
Le sommaire dans la barre latérale de droite doit contenir des pages du wiki sous forme de `[[liens internes]]` sans modification de majuscules ou minuscules par rapport au nom du fichier. [Il ne peut pas contenir de liens externes](https://github.com/GitbookIO/gitbook/issues/300).

## Liens internes
Dans l'ensemble du wiki, les liens internes doivent toujours être notés `[[Nom de la page]]` et jamais `[Nom de la page](https://github.com/pixelhumain/wiki/wiki/Nom-de-la-page)`.

## Fonctionnement technique
Un script automatique converti le wiki de Github vers un format interprété par [Gitbook](https://github.com/GitbookIO/gitbook). En savoir + : [[Gitbook à partir de GitHub Wiki]].

## À faire
Sujets a documenter :
* Qui sommes-nous ?
* Guide utilisateur
* Foire Aux Questions
* Installer Communecter chez soi
* Docker Communecter (https://github.com/pixelhumain/docker)