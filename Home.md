Willkommen zu unserem OurSky Wiki!

Ziel dieses Projekts ist es ein **Cloud Computing System mit integrierten Selbstheilungskonzepten** zu entwickeln.

Für die Cloudplattform, auf dem Nutzer Applikationen hosten können, haben wir **OpenStack** verwendet.
Für das Bereitstellen des Betriebes von einer OpenStack-Cloud haben wir **kolla-ansible** benutzt.
Als Untersystem für OpenStack wird **Docker** verwendet.

OpenStack wird mit Monitoring (für die Server und OpenStack Container) ausgestattet:
- **Prometheus**: bietet eine TimeSeries-Datenbank und eine starke Abfragesprache zur Überwachung verschiedener Komponenten von OpenStack 
- **Grafana**: bietet Standard-Dashboards für die mit Prometheus erfassten Metriken sowie Funktionalitäten, um Alarme zu konfigurieren und zu versenden

Nutzer können
 - sich in OpenStack registrieren, anmelden und abmelden.
 - virtuelle Netzwerke nutzen
 - VMs erstellen und benutzen
 - sich die Metriken zu Ceph, Kubernetes, Nodes, Container, MariaDB, RabbitMQ und OpenStack ansehen 

## Wichtige Seiten

### Installation
### Konfiguration
### [Host Networking](https://github.com/verteilte-systeme-projekt/OurSky/wiki/Host-Networking)

**OpenStack**<br/>
![](https://github.com/verteilte-systeme-projekt/OurSky/raw/master/media/OpenStack_Infrastruktur_Aufbau.png)<br/>
(Bildquelle: https://www.scaleuptech.com/de/wp-content/uploads/2016/06/OpenStack_Infrastruktur_Aufbau.png)

**Docker**<br/>
![](https://github.com/verteilte-systeme-projekt/OurSky/raw/master/media/Docker-under-the-hood.png)<br/>
(Bildquelle: https://wiki.openstack.org/w/images/6/6c/Docker-under-the-hood.png)

**Grafana**<br/>
![](https://github.com/verteilte-systeme-projekt/OurSky/raw/master/media/redesign-dashboard_home.png)<br/>
(Bildquelle: https://grafana.com/static/img/grafana/redesign-dashboard_home.png)