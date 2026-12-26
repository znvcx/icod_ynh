### Settings

Registrations, quotas, available channels and monitoring are managed in the app itself, under **Administration** (menu at the top right). It gives access to no vault.

Lost administrator access? Promote an account from the server:

```bash
cd __INSTALL_DIR__ && sudo -u __APP__ __NODEJS_DIR__/node --env-file=.env --disable-warning=ExperimentalWarning scripts/make-admin.mjs person@example.org
```

The setup code (`__SETUP_CODE__`) only works while the instance has no administrator.

### Forgotten password

Only the person's own **recovery code** reopens their vault. An administrator cannot help: this is by design.

### Access for loved ones

Keep the app's permission open to **visitors**. If you remove them, your loved ones will find a YunoHost login page on the day they need it.

### Changing the address

New messages use the new address. Cards already printed carry the old one: their code remains valid, but print them again. If you typed a public address by hand in ICOD's administration, update it as well.

### Sending with this server's own mail

In **Connexions**, choose SMTP, with your domain name and a YunoHost mail account. If ICOD reports a local network address, enable "Autoriser le réseau local" in its administration. An external service as a second channel is still a good idea.

### Data and backups

The database lives in `__DATA_DIR__`. YunoHost backups include it (a consistent copy, without stopping the service).

**A YunoHost archive also contains the server secret**, which is needed to restore it. Whoever gets it can read sending keys and metadata, but not the envelopes. Keep your archives somewhere safe.

After a restore, the watch resumes where it was. If the due date has passed, a reminder goes out first: nothing is sent to loved ones without the normal series of reminders.

### Downtime

When the service is stopped, so is the watch: no reminder, no sending. A monitoring address (Healthchecks.io, or Uptime Kuma on another machine) will warn you.

### Logs

```bash
journalctl -u __APP__ -n 100
```
