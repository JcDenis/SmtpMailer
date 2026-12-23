# SmtpMailer : guide d'utilisation

SmtpMailer fait envoyer les e-mails de Dotclear par un serveur SMTP au lieu de la fonction `mail()` de PHP. Il sert, par exemple, quand votre hébergement n'envoie pas de mails, ou quand vous voulez passer par la messagerie de votre fournisseur.

L'auteur le décrit comme un plugin « incomplet, qui répond à son besoin » : utilisez-le en connaissance de cause.

Le plugin n'a pas de page d'administration. Il se règle en ajoutant des lignes dans le fichier `config.php` de Dotclear.

## Sommaire

* [Régler le serveur SMTP](#régler-le-serveur-smtp)
* [Réglages facultatifs](#réglages-facultatifs)
* [Mails envoyés depuis la page de connexion](#mails-envoyés-depuis-la-page-de-connexion)
* [Ce que le plugin envoie](#ce-que-le-plugin-envoie)
* [Tester l'envoi](#tester-lenvoi)
* [Quand l'envoi échoue](#quand-lenvoi-échoue)
* [Bon à savoir](#bon-à-savoir)

## Régler le serveur SMTP

Ouvrez le fichier `inc/config.php` de Dotclear et ajoutez ces lignes à la fin, avec vos propres valeurs :

```php
define('SMTP_MAILER_HOST', 'smtp.mon-hebergeur.net');
define('SMTP_MAILER_USERNAME', 'identifiant');
define('SMTP_MAILER_PASSWORD', 'mot-de-passe');
define('SMTP_MAILER_FROM', 'blog@mon-domaine.net');
define('SMTP_MAILER_STARTTLS', true);
```

* `SMTP_MAILER_HOST` : le nom du serveur SMTP.
* `SMTP_MAILER_USERNAME` et `SMTP_MAILER_PASSWORD` : l'identifiant et le mot de passe de la boîte.
* `SMTP_MAILER_FROM` : l'adresse de l'expéditeur de tous les mails.
* `SMTP_MAILER_STARTTLS` : `true` pour le chiffrement STARTTLS sur le port 587, `false` pour le chiffrement SSL direct sur le port 465.

Les quatre premières lignes sont obligatoires. Sans elles, le plugin ne fait rien et Dotclear garde son envoi habituel. Dans ce cas, un avertissement s'affiche sur le tableau de bord des super administrateurs, avec la liste des lignes manquantes.

## Réglages facultatifs

Ces lignes, à ajouter après les précédentes, s'adaptent aux serveurs particuliers :

```php
define('SMTP_MAILER_ENCRYPTION', 'starttls');
define('SMTP_MAILER_PORT', 587);
define('SMTP_MAILER_AUTH', true);
define('SMTP_MAILER_VERIFY_PEER', true);
```

* `SMTP_MAILER_ENCRYPTION` : le chiffrement, `'starttls'`, `'smtps'` (SSL direct) ou `'none'` (aucun). Il remplace `SMTP_MAILER_STARTTLS`.
* `SMTP_MAILER_PORT` : le port du serveur. Par défaut : 587 avec STARTTLS, 465 avec SSL direct, 25 sans chiffrement.
* `SMTP_MAILER_AUTH` : `false` pour envoyer sans identifiant ni mot de passe, si le serveur le permet.
* `SMTP_MAILER_VERIFY_PEER` : `false` pour accepter un serveur dont le certificat n'est pas reconnu (certificat auto-signé, par exemple).

## Mails envoyés depuis la page de connexion

Les plugins ne sont pas chargés sur la page de connexion de l'administration. Sans réglage de plus, le mail de récupération du mot de passe part donc avec l'envoi habituel de Dotclear.

Pour l'envoyer aussi par SMTP, ajoutez cette ligne dans `config.php`, après les lignes `SMTP_MAILER_…` :

```php
require_once __DIR__ . '/../plugins/SmtpMailer/src/_mail.php';
```

Adaptez le chemin si vos plugins sont dans un autre dossier.

## Ce que le plugin envoie

Une fois les lignes ajoutées, tous les mails de Dotclear et des plugins passent par le serveur SMTP : notifications, mails de test, etc.

Dans le message reçu :

* l'adresse de l'expéditeur est toujours `SMTP_MAILER_FROM`, avec le nom « Dotclear », ou le nom donné par Dotclear ou le plugin qui envoie le mail ;
* quand Dotclear ou un plugin demande une autre adresse d'expéditeur, elle devient l'adresse de réponse (sauf s'il indique déjà une adresse de réponse, qui est alors la seule utilisée) : répondre au mail écrit donc à la bonne personne ;
* le texte est envoyé en UTF-8, en texte brut, ou en HTML si le plugin qui envoie le mail le demande ;
* les autres en-têtes ajoutés par un plugin sont conservés.

## Tester l'envoi

Le plugin testMail permet d'envoyer un mail depuis l'administration, pour vérifier la configuration :

1. Ouvrez « Testeur de mail » dans le menu « Plugins ».
2. Saisissez une adresse, un sujet et un message.
3. Cliquez sur « Envoyer ».
4. Vérifiez dans la boîte de réception.

## Quand l'envoi échoue

Un mail qui ne part pas provoque une erreur, que la page qui l'envoie peut afficher. Selon la version de Dotclear et le plugin, l'erreur n'est pas toujours affichée : regardez alors le journal du blog, avec le plugin dcLog.

Chaque échec y est noté avec le composant « SmtpMailer », la cause de l'erreur, le destinataire et le sujet. Le texte du message n'y est pas écrit, car il peut contenir un lien de récupération du mot de passe. Par exemple, pour un mauvais mot de passe : « SMTP Error: Could not authenticate. ».

![Une ligne du journal pour un mail non envoyé](img/journal-echec.png)

Les causes les plus courantes :

* un mot de passe ou un identifiant faux : « Could not authenticate » ;
* un serveur injoignable, ou un mauvais port : « Could not connect to SMTP host » ;
* un certificat que PHP ne reconnaît pas : « certificate verify failed » (voir `SMTP_MAILER_VERIFY_PEER`).

## Bon à savoir

* Le mot de passe SMTP est écrit en clair dans `config.php` : protégez ce fichier.
* Un mail en échec n'est pas renvoyé.
* Si un autre plugin fournit déjà sa propre fonction d'envoi, SmtpMailer n'est pas utilisé et un avertissement s'affiche sur le tableau de bord des super administrateurs.
* Le plugin utilise la bibliothèque PHPMailer, fournie avec lui.
