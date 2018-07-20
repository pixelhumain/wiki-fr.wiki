# Zero Waste / Communecter

## Bonjour
Bienvenue sur la documentation Communecter. Cet espace est dédié à la communauté Zéro Déchet, par l'intermédiaire des groupes locaux de Zero Waste France. Si vous ne connaissez pas l'une de ces organisations nous vous invitons à lire la présentation de [Communecter](https://wiki.communecter.org/fr/d%C3%A9couvrir-communecter.html) ou celle de [Zero waste France](https://www.zerowastefrance.org/fr/zero-waste-france).

> Le canal de discussions commun est accessible ici : [co_zerowaste](https://chat.lescommuns.org/channel/co_zerowaste).

## Cartographie des commerçants
### Avant-propos
Le 27 juin 2017, 1800 adresses de magasins vendant des produits en vrac ont été publiées par [Zero Waste Paris](https://www.zerowasteparis.fr/) sur Communecter. Ces adresses ont été transmises notamment par les sites "Terre et Avenir" et "Zero Waste For Life".

Cette action a permis de structurer la gestion commune d'une base de données ouverte des lieux zéro déchet. Les réunir sur Communecter présente plusieurs avantages : 
- **Participation au bien commun** : toutes les données sont en open data et accessibles gratuitement via une API
- **Gestion plus efficiente** : les groupes locaux alimentent les cartes régionales et nationales, et vice-versa
- **Réutilsation facilitée** : n'importe qu'elle organisation peut, en autonomie, créer une carte zéro déchet localisée sur son territoire
- **Contribution intégrée** : comme Wikipédia, Communecter est alimenté par ces utilisateur·ices
- **Mise en réseau des acteurs** : chaque lieu zéro déchet peut, s'il le souhaite, participer à l'animation de Communecter.org (réseau social libre et sans but lucratif) en publiant son actualité, et en intéragissant avec sa communauté
- **Coût mutualisé** : chaque amélioration de l'outil bénéficie à l'ensemble des parties prenante

> Pour mieux comprendre le contexte de ce partenariat nous vous invitons à lire [cet article](http://www.les-communs-dabord.org/zerowastecommunecter/), [cette présentation](https://docs.google.com/presentation/d/1lQ6B2wR78RdQlIG8MaOV7Feor8x_6JTOlDtKAff6WcQ) ou [ce document](https://docs.google.com/document/d/1hYyK4sx7Rmn2vGpnCiGoed4GbbfM1sOurV7KpQqfB3Q/edit).

### Tags
La clé de ce projet a été d’établir un socle de mot clé commun (tag) permettant le partage de points d’intérêts aux différentes échelles.

> Les mots clés ont été choisies selon leur existence dans Wikipedia ou le dictionnaire universel Wikidata. [Wikidata](https://www.wikidata.org) est garant de la définition des termes et de leur éventuel traduction.

> **[LISTE DE RÉFÉRENCE](https://docs.google.com/spreadsheets/d/1VDa2DKVRVdMWNsCVg3arg1TRY2XRhEe9sR6wqPyS-7s/edit#gid=0)**

* Outillothèque
* Ludothèque
* Médiathèque
* Bibliothèque
* Emballage
* Recyclage
* Compost
* Textile
* Verre
* Don
* Informatique
* Occasion
* Outils
* Jouets
* Puériculture
* Ressourcerie
* Recyclerie
* Électroménager
* Friperie
* Meubles
* Fablab
* RepairCafé
* Réparation
* Chocolaterie
* Salon de thé
* Accepte Contenant
* Caviste
* Poissonnerie
* Primeur
* Restaurant
* Vrac
* Miel
* Boucherie
* Boulangerie
* Épicerie
* Fromagerie
* Pâtisserie
* Traiteur
* thé café
* Droguerie
* Jardinerie
* Cosmétique
* MCMD
* Produits biologiques
* 100% Vrac

### Créer une carte locale Zéro Déchet
> Cartes fonctionnelles : [Strasbourg](https://zds.fr/adressesfaq/carte-zero-dechet/), [Paris](http://paris.zerowastefrance.org/la-carte), [Nancy](https://www.communecter.org/network/default/index?src=https://gist.github.com/ZD-Nancy/592f55afee69418185e8ee0680949b73/raw/ZD-Nancy), [Val de Marne](https://www.communecter.org/network/default/index?src=https://gist.githubusercontent.com/Simroubriff/6990001299dd617c51c749cd41514d39/raw/be787989feec923ccc7930943186781ef6971ce6/Transition-VAL-DE-MARNE), [Lyon](https://www.communecter.org/network/default/index?src=https://gist.githubusercontent.com/Simroubriff/9eb49b0c9655d4f5e80ec71cd62d26b5/raw/7726c2658dc353543720264c45d038f883e242f7/VracLyon)

![](http://hackmd.co.tools/uploads/upload_151e636e825d3cc3f1c140004ac1472f.png)

1. Copiez l'exemple de configuration ci-dessous dans un nouveau [gist.github.com](http://gist.github.com/). _Inscription obligatoire mais gratuite._
2. Modifier `title`, `shortDescription` et ajoutez votre territoire sur `searchLocalityREGION` vers la fin du code. _Vous pouvez également utiliser 
`searchLocalityDEPARTEMENT` ou `
searchLocalityNAME` (ville)._ [En savoir +](https://wiki.communecter.org/fr/network---cr%C3%A9er-une-carte.html#searchlocalityregion)
2. Ajoutez un nom se terminant par `.json`, cliquez sur `Create public gist`, puis sur `Raw` (en haut à droite de votre code).
3. Ouvrez un nouvel onglet avec l'URL suivante : `https://www.communecter.org/network/default/index?src=LienDuRAW`. _Ceci est votre carte, vous pouvez d'ors et déjà partager cet URL._
4. En ajoutant le code suivant dans une page de vos site, vos utilisateurs pourront utiliser la carte sans quitter le site de votre groupe local : `<iframe src="https://www.communecter.org/network/default/index?src=LienDuRAW" width="100%" height="700px" frameborder="0"></iframe>`

> Un chat d'entraide est disponible ici : [co_zerowaste](https://chat.lescommuns.org/channel/co_zerowaste)

```json
{
   "name":"Carte Zéro Déchet",
   "mode":"server",
   "skin":{
      "title":"Carte Zéro Déchet TERRITOIRE",
      "shortDescription":"Carte du Groupe Local Zero Déchet TERRITOIRE",
      "displayScope":false,
      "docs":true,
      "displayCommunexion":true,
      "displayNotifications":false,
      "profilBar":false,
      "breadcrum":true,
      "displayButtonGridList":false,
      "class":{
         "mainContainer":false
      },
      "iconeAdd":false,
      "iconeSearchPlus":false,
      "loginTitle":"",
      "front":{
         "organization":true,
         "project":false,
         "event":false,
         "community":false,
         "dda":false,
         "live":false,
         "search":false,
         "need":false,
         "poi":true
      },
      "menu":{
         "aroundMe":false,
         "connectLink":false,
         "add":true,
         "detail":true,
         "news":true,
         "directory":true,
         "gallery":true
      }
   },
   "filter":{
      "types":false,
      "paramsFiltre":{
         "conditionBlock":"or",
         "conditionTagsInBlock":"and"
      },
      "linksTag":{
         "Je me nourris":{
            "tagParent":"Alimentation",
            "background-color":"#f5f5f5",
            "image":"Alimentation.png",
            "tags":{
               "Caviste (Vrac)":[
                  "Caviste",
                  "Vrac"
               ],
               "Épicerie (Vrac)":[
                  "Épicerie",
                  "Vrac"
               ],
               "Épicerie (100% Vrac)":[
                  "Vrac",
                  "Épicerie",
                  "100% Vrac"
               ],
               "Chocolaterie (Vrac)":[
                  "Vrac",
                  "Chocolaterie"
               ],
               "Miel (Vrac)":[
                  "Vrac",
                  "Miel"
               ],
               "Thé café (Vrac)":[
                  "Vrac",
                  "thé café"
               ],
               "Traiteur (Vrac)":[
                  "Vrac",
                  "Traiteur"
               ]
            }
         },
         "Je prends soin de moi et de ma maison":{
            "tagParent":"Maison",
            "background-color":"#f5f5f5",
            "image":"Logement.png",
            "tags":{
               "Cosmétique (Vrac)":[
                  "Cosmétique",
                  "Vrac"
               ],
               "Droguerie (Vrac)":[
                  "Droguerie",
                  "Vrac"
               ]
            }
         },
         "Je donne j'echange et j'achète d'occasion":{
            "tagParent":"Equipement",
            "background-color":"#f5f5f5",
            "image":"Equipement.png",
            "tags":{
               "Don":"Don",
               "Ressourcerie":"Ressourcerie",
               "Meubles (Occasion)":[
                  "Meubles",
                  "Occasion"
               ],
               "Électroménager (Occasion)":[
                  "Électroménager",
                  "Occasion"
               ],
               "Informatique (Occasion)":[
                  "Informatique",
                  "Occasion"
               ],
               "Jouets (Occasion)":[
                  "Jouets",
                  "Occasion"
               ],
               "Outils (Occasion)":[
                  "Outils",
                  "Occasion"
               ],
               "Puériculture (Occasion)":[
                  "Puériculture",
                  "Occasion"
               ],
               "Friperie":"Friperie",
               "Vêtements (Occasion)":[
                  "Vêtements",
                  "Occasion"
               ]
            }
         },
         "Je fais moi même ou je répare":{
            "tagParent":"Réparation",
            "background-color":"#f5f5f5",
            "image":"Reparation.png",
            "tags":{
               "Réparation":"Réparation",
               "Fablab":"Fablab",
               "Repair Café":"RepairCafé",
               "Couturier":"Couturier"
            }
         },
         "J'emprunte":{
            "tagParent":"Surface",
            "background-color":"#f5f5f5",
            "image":"Loisir.png",
            "tags":{
               "Bibliothèque":"Bibliothèque",
               "Ludothèque":"Ludothèque",
               "Médiathèque":"Médiathèque",
               "Outillothèque":"Outillothèque"
            }
         },
         "Je composte et je recycle":{
            "tagParent":"Conteneur",
            "background-color":"#f5f5f5",
            "image":"Service.png",
            "tags":{
               "Compost":"Compost",
               "Emballage (recyclage)":[
                  "Emballage",
                  "Recyclage"
               ],
               "Textile (recyclage)":[
                  "Textile",
                  "Recyclage"
               ],
               "Verre (recyclage)":[
                  "Verre",
                  "Recyclage"
               ]
            }
         }
      }
   },
   "add":{
      "organization":true
   },
   "result":{
      "displayImage":true,
      "displayType":true,
      "fullLocality":true,
      "datesEvent":false,
      "displayShortDescription":true
   },
   "request":{
      "sourcekey":"zeroDechet",
      "pagination":1000,
      "searchType":[
         "organizations"
      ],
      "searchLocalityREGION":[
         "Île-de-France"
      ],
      "searchTag":[
         "Recyclage",
         "Compost",
         "Ressourcerie",
         "Friperie",
         "Occasion",
         "Don",
         "Fablab",
         "RepairCafé",
         "Réparation",
         "Bibliothèque",
         "Ludothèque",
         "Médiathèque",
         "Outillothèque",
         "Ressourcerie",
         "Vrac"
      ]
   }
}
```

## Foire Aux Questions
Lorsqu'ils sont importés, au bout de combien de temps apparaissent-ils sur la carte ?
Quelques secondes suffisent. S'ils n'apparaissent pas, soit la carte est mal configurée, soit il y a un bug ([déclarer un bug](https://wiki.communecter.org/fr/tester-l%27outil.html)).

## Amélioration de l'outil
> En savoir plus sur le [modèle économique de Communecter](https://wiki.communecter.org/fr/mod%C3%A8le-%C3%A9conomique.html).

Open Atlas (association portant Communecter) peut accompagner des groupes locaux pour répondre à des appels à projets incluant une partie dédiée à la cartographie. Une réponse positive permettra d'améliorer ce bien commun pour l'ensemble des utilisatrices et utilisateurs, y compris les membres des autres groupes locaux.
Les améliorations peuvent concerner par exemple : 
- Rendre l'interface plus intuitive
- Améliorer le système de filtre
- Simplifier la création de cartes
- Développer l'application mobile
- Permettre de choisir les infos apparaissant sur la carte
- ...
- _Les idées ne manquent pas : [améliorations proposées](https://wiki.communecter.org/fr/proposer-des-am%C3%A9liorations.html)_

## Cartographie des groupes locaux
> Pour participer au référencement des groupes locaux sur Communecter ça se passe sur **[ce fichier](https://docs.google.com/spreadsheets/d/1OVARbzgGevQaXo7NbZZ14XLYuVZPsKHzrdFQxw-FrD0/edit?usp=sharing)**. Une fois les données essentielles complétées, une importation automatique sera effectuée et nous générons une carte alternative à la [Google Maps présente sur le site de Zéro Waste France](https://www.zerowastefrance.org/fr/agir-citoyens).

## Réseau social Zéro Déchet
Au delà de la cartographie Communecter est un réseau social libre et éthique. La fonction [Actualité](https://www.communecter.org/#live) permet de partager de l'information locale et/ou thématisée. Pour accéder aux publications concernant les déchets : 
![](https://cloud.co.tools/index.php/s/q7Se2So3xx3NCpN/preview)

Vous pouvez également préciser le territoire sur lequel vous souhaitez publier.