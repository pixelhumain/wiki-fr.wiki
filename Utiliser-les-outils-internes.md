# Nextcloud

## Présentation
Nextcloud est un logiciel de cloud collaboratif. [Lisez le manuel utilisateur](https://fr.wikibooks.org/wiki/Manuel_utilisateur_Nextcloud#Qu.27est-ce_que_Nextcloud_.3F) pour avoir une présentation plus complète.

Notre instance est disponible à cette adresse : https://cloud.communecter.org
Nous avons choisi cet outil car c'est un logiciel libre, open source et il s'appuie sur des standards ouverts. 

https://cloud.communecter.org/


## Synchronisation Android (Agenda et/ou Contacts)
_Inspiré de ce tuto : https://wiki.zaclys.com/index.php/Synchronisation_des_agendas,_des_t%C3%A2ches_et_des_contacts_sous_Android_(DavDroid)_

L'application DAVdroid vous permettra de visualiser [les agendas personnels ou partagés](https://cloud.communecter.org/index.php/apps/calendar/) sur votre smartphone. Vous pouvez la télécharger gratuitement et légalement sur [F-Droid](https://f-droid.org/repository/browse/?fdfilter=davdroid&fdid=at.bitfire.davdroid), ou pour quelques euros sur [Google Play](https://play.google.com/store/apps/details?id=at.bitfire.davdroid&referrer=utm_source%3Dhomepage), afin de soutenir son développement.
> L'application mobile [Nextcloud](https://play.google.com/store/apps/details?id=com.nextcloud.client&hl=fr) simplifie la synchronisation des contacts et calendriers. Il suffit d'ouvrir l'application, d'aller dans Paramètres et de cliquer sur Configurer la synchronisation de l'agenda et du calendrier. Cela ouvrira DavDroid et configura automatiquement l’accès au serveur, vous n'aurez plus qu'à taper votre mot de passe.

### Lancer l'application DAVdroid pour y ajouter le compte à synchroniser.
* Cliquez sur "Ajouter un compte"
* Sélectionnez "Connexion avec une URL et un nom d'utilisateur"
* Indiquez l'adresse WebDAV du Nextcloud Communecter : `https://cloud.communecter.org/remote.php/dav`

> Note : l'adresse `https://cloud.communecter.org/remote.php/caldav` permet de ne synchroniser que les calendriers et `https://cloud.communecter.org/remote.php/carddav` que les contacts.

* Rentrer ensuite votre nom d'utilisateur et votre mot de passe. C'est les même que vous utilisez pour vous connecter à cloud.communecter.org.

![](https://cloud.communecter.org/index.php/s/SA5TG8Ty2vM8rkX/download)

* Une fois la connexion avec le serveur établie, indiquez le nom de votre choix et cliquez sur Créer un compte

> Pour synchroniser également les catégories de contacts, vous devez changer l'option "Méthode pour les contacts de type groupe" dans les paramètres du compte **avant** de synchroniser les contacts pour la première fois.

* Sélectionnez les données à synchroniser (contacts et agendas) et lancer l'opération.