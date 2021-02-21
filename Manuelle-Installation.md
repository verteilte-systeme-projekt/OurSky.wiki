[Ubuntu]<br/>
1. Wenn nicht bereits vorhanden, installiere Python:<br/>
    sudo apt install python3
2. Die benötigten Packages installieren:
    apt install -y python3-venv python3-dev libffi-dev gcc libssl-dev
3. Um später Virtual Environments zu kreieren, venv installieren (wenn nicht bereits vorhanden):
    pip install venv
4. Importiere venv:
    python3 -c 'import venv'
5. Erstelle eine Virtual Environment (das Verzeichnis für das Virtual Environment muss noch nicht vorhanden sein):
    python3 -m venv Pfad/zum/Verzeichnis/des/Environments/
6. Aktiviere das Virtual Environment:
    source Pfad/zum/Verzeichnis/des/Environments/bin/activate
7. Installiere die folgenden Vorraussetzungen (genau diese Versionen, da es mit anderen Versionen potenziell nicht funktioniert (wir sprechen aus Erfahrung)):
    pip install kolla-ansible==9.0.0.0rc3 ansible<2.10 ansible_runner==1.4.7
8. Weiter...