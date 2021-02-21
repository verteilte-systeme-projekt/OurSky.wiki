[Ubuntu]<br/>
1. Wenn nicht bereits vorhanden, installiere Python:<br/>
    `sudo apt install python3`<br/>
2. Die benötigten Packages installieren:<br/>
    `apt install -y python3-venv python3-dev libffi-dev gcc libssl-dev`<br/>
3. Um später Virtual Environments zu kreieren, venv installieren (wenn nicht bereits vorhanden):<br/>
    `pip install venv`<br/>
4. Importiere venv:<br/>
    `python3 -c 'import venv'`<br/>
5. Erstelle eine Virtual Environment (das Verzeichnis für das Virtual Environment muss noch nicht vorhanden sein):<br/>
    `python3 -m venv Pfad/zum/Verzeichnis/des/Environments/`<br/>
6. Aktiviere das Virtual Environment:<br/>
    `source Pfad/zum/Verzeichnis/des/Environments/bin/activate`<br/>
7. Installiere die folgenden Vorraussetzungen (genau diese Versionen, da es mit anderen Versionen potenziell nicht funktioniert (wir sprechen aus Erfahrung)):<br/>
    `pip install kolla-ansible==9.0.0.0rc3 ansible<2.10 ansible_runner==1.4.7`<br/>
8. Kopiere die Verzeichnisse "defaults" und "tasks" ins _Pfad/zum/Verzeichnis/des/Environments/share/kolla-ansible/ansible/roles/kibana/_<br/>
    `cp -v -r Pfad/zum/Projekt/OurSky/Setup/kibana-patches/ Pfad/zum/Verzeichnis/des/Environments/share/kolla-ansible/ansible/roles/kibana/`<br/>
9. **Host Bootstrap**<br/>
Bootstrappe dein Host-Rechner. Ansible fragt zunächst nach deinem sudo (zukünftiges)-Passwort.<br/>
    `ansible-playbook -i Pfad/zum/Projekt/OurSky/Setup/inventory/multinode Pfad/zum/Projekt/OurSky/Setup/bootstrap_host.yml -K`<br/>
10. **Pre-Bootstrap**<br/>
Pre-Bootstrappe deine OpenStack Nodes:
    `ansible-playbook -i Pfad/zum/Projekt/OurSky/Setup/inventory/multinode Pfad/zum/Projekt/OurSky/Setup/bootstrap_nodes.yml`<br/>
Es geht weiter...