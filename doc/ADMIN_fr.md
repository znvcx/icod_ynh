### Réglages

Inscriptions, quotas, canaux proposés et surveillance se règlent dans l'application, page **Administration** (menu en haut à droite). Elle ne donne accès à aucun coffre.

Accès administrateur perdu ? Nomme un compte depuis le serveur :

```bash
cd __INSTALL_DIR__ && sudo -u __APP__ __NODEJS_DIR__/node --env-file=.env --disable-warning=ExperimentalWarning scripts/make-admin.mjs personne@exemple.org
```

Le code d'installation (`__SETUP_CODE__`) ne sert que tant que l'instance n'a aucun administrateur.

### Mot de passe oublié

Seul le **code de secours** de la personne rouvre son coffre. Un administrateur n'y peut rien : c'est voulu.

### Accès des proches

Garde la permission de l'application ouverte aux **visiteurs**. Si tu les retires, tes proches trouveront une page de connexion YunoHost le jour où ils en auront besoin.

### Changer d'adresse

Les prochains messages utilisent la nouvelle adresse. Les cartes déjà imprimées portent l'ancienne : leur code reste valable, mais réimprime-les. Si tu avais saisi une adresse publique à la main dans l'administration d'ICOD, corrige-la aussi.

### Envoyer avec la messagerie de ce serveur

Dans **Connexions**, choisis SMTP, avec le nom de ton domaine et un compte e-mail YunoHost. Si ICOD signale une adresse du réseau local, active « Autoriser le réseau local » dans l'administration. Un service extérieur en second canal reste une bonne idée.

### Données et sauvegardes

La base se trouve dans `__DATA_DIR__`. Les sauvegardes YunoHost l'incluent (copie cohérente, sans arrêter le service).

**Une archive YunoHost contient aussi le secret du serveur**, nécessaire pour la restaurer. Qui l'obtient peut lire les clés d'envoi et les métadonnées, mais pas les enveloppes. Garde tes archives dans un endroit protégé.

Après une restauration, la veille reprend où elle en était. Si l'échéance est passée, un rappel part d'abord : rien n'est transmis aux proches sans la suite normale des rappels.

### Arrêts

Service arrêté, veille arrêtée : ni rappel, ni envoi. Une adresse de surveillance (Healthchecks.io, Uptime Kuma sur une autre machine) te prévient.

### Journaux

```bash
journalctl -u __APP__ -n 100
```
