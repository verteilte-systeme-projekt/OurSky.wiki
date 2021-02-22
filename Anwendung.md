**Erstes Einloggen ins OpenStack Dashboard (Horizon) als Admin**
1. Führe `kolla-ansible -i multinode post-deploy` im Terminal aus.
2. Führe `bash /etc/kolla/admin-openrc.sh` aus.
3. Mit `cat /etc/kolla/admin-openrc.sh` kann man sich ansehen:
- OS_AUTH_URL: für die IP-Adresse (nur bis zum Doppelpunkt)
- OS_USERNAME: für den Nutzername
- OS_PASSWORD: für das Passwort
4. Mit diesen Daten kann man sich als Admin in [OpenStack Dashboard (Horizon)](http://wally135.cit.tu-berlin.de/auth/login/) einloggen.