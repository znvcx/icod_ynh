# ICOD pour YunoHost

[ICOD](https://github.com/znvcx/icod) (*In Case Of Death*) te demande régulièrement un signe de vie. Si tu ne réponds plus, tes proches reçoivent tes instructions, chiffrées de bout en bout. Ce dépôt contient son paquet YunoHost. Il n'est pas dans le catalogue officiel : on l'installe par son adresse.

## Avant de commencer

- YunoHost 12.1.17 ou plus récent.
- Un domaine avec un certificat HTTPS (**Domaines**, puis **Certificat**). Sans lui, le navigateur refuse de chiffrer.
- Une adresse que tu garderas : elle figure sur les cartes imprimées de tes proches.

## Installer

Depuis l'administration web :

1. Ouvre **Applications**, puis **Installer**.
2. Tout en bas, choisis « Installer une application personnalisée » et colle `https://github.com/znvcx/icod_ynh`.
3. Choisis le domaine et le chemin (`/icod` par défaut).
4. Laisse les inscriptions fermées si tu es seul à l'utiliser. Tes proches n'ont pas besoin de compte.

Ou en ligne de commande :

```bash
sudo yunohost app install https://github.com/znvcx/icod_ynh
```

## Première connexion

1. Crée ton compte avec le **code d'installation** affiché à la fin. Il devient administrateur.
2. Garde le **code de secours** : lui seul remplace un mot de passe oublié.
3. Suis la liste de la page d'accueil : un canal (Mailgun, SMTP, ntfy…), un proche, une enveloppe.
4. Démarre la veille, puis lance la **répétition générale** pour voir ce que tes proches recevraient.
5. Dans **Administration**, donne une **adresse de surveillance** : un serveur arrêté ne prévient personne.

ICOD a ses propres comptes. Il n'utilise pas le portail YunoHost : ton mot de passe sert à ouvrir ton coffre dans le navigateur, et le serveur ne doit pas le connaître.

## Mettre à jour

```bash
sudo yunohost app upgrade icod -u https://github.com/znvcx/icod_ynh
```

## Sauvegarder et restaurer

```bash
sudo yunohost backup create --apps icod
sudo yunohost backup restore NOM_DE_L_ARCHIVE --apps icod
```

L'archive contient la base et le secret du serveur. Elle ne permet pas de lire les enveloppes, mais range-la dans un endroit protégé.

## En cas de problème

```bash
sudo yunohost service log icod
sudo yunohost service restart icod
```

Accès administrateur perdu, changement d'adresse : la marche à suivre est dans [doc/ADMIN_fr.md](doc/ADMIN_fr.md).

## Fonctionnement du paquet

- Node.js 22 est installé à part, sans toucher à celui du système.
- L'application écoute seulement en local ; nginx la relaie et garde sa politique de sécurité stricte.
- L'application reste ouverte aux visiteurs, pour que les proches ouvrent leurs enveloppes.
- La base SQLite est dans `/home/yunohost.app/icod`.
- Le changement de domaine ou de chemin est pris en charge, et les liens des messages suivent.

## Licence

MIT, comme ICOD.
