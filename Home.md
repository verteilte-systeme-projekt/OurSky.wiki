Willkommen zu unserem OurSky Wiki!

Ziel dieses Projekts ist es ein **Cloud Computing System mit integrierten Selbstheilungskonzepten** zu entwickeln.

Für die Cloudplattform, auf dem Nutzer Applikationen hosten können, haben wir **OpenStack** verwendet.
Für das Bereitstellen des Betriebes von einer OpenStack-Cloud haben wir **kolla-ansible** benutzt.
Als Untersystem für OpenStack wird **Docker** verwendet.

OpenStack wird mit Monitoring (für die Server und OpenStack Container) ausgestattet:
- **Prometheus**: bietet eine TimeSeries-Datenbank und eine starke Abfragesprache zur Überwachung verschiedener Komponenten von OpenStack 
- **Grafana**: bietet Standard-Dashboards für die mit Prometheus erfassten Metriken sowie Funktionalitäten, um Alarme zu konfigurieren und zu versenden<br/><br/>
oder<br/><br/>
- **Elasticsearch**: bietet einen verteilten Datenspeicher zum Indizieren und Analysieren von Protokollen, die von den OpenStack-Helm-Diensten erzeugt werden
- **Kibana**: bietet Visualisierungen für in Elasticsearch indizierte Protokolle

Nutzer können
 - sich in OpenStack registrieren, anmelden und abmelden.
 - virtuelle Netzwerke nutzen
 - VMs erstellen und benutzen
 - sich die Metriken zu Ceph, Kubernetes, Nodes, Container, MariaDB, RabbitMQ und OpenStack ansehen 

## Wichtige Seiten

### [Architektur](Architektur)
### [Konfiguration](Konfiguration)
### [Installation](Installation)
### [Host Networking](Host-Networking)