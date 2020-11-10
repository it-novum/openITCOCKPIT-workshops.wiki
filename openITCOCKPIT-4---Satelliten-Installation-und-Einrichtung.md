Dieser Abschnitt beschreibt das Vorgehen, wie ein neues openITCOCKPIT Satelliten System im HTTP-Pull Modus eingerichtet wird.

Der openITCOCKPIT Monitoring Server fragt in einem regelmäßigen Intervall die Checkergebnisse aller Satelliten-Systeme ab. Die Verbindung wird automatisch mit HTTPS gesichert.

# Arbeiten am openITCOCKPIT Monitoring Server
```
apt-get install -y openitcockpit-module-distribute
ln -s /opt/openitc/nagios/etc/resource.cfg /opt/openitc/nagios/rollout/resource.cfg
```

## Satellite in openITCOCKPIT erstellen
![Create Satellite in openITCOCKPIT Web Interface](https://openitcockpit.io/img/workshops/oitc-create-satellite.png)

Neuen Host und **Service** auf dem Satelliten erstellen
![Deplay new Host on Satellite Server](https://openitcockpit.io/img/workshops/host-on-satellite.jpg)

***


# Arbeiten am openITCOCKPIT Satellite Server
## Installation des NSTA
```
apt-get install -y openitcockpit-nsta
```

Konfiguration nach `/opt/openitc/etc/nsta/nsta.ini` kopieren **und API Key ersetzen**
```ini
[nsta]
satellite-id=1
api-key=8ba75d39aeff1219350f5f74865...
mode=https_pull
```

```
systemctl restart nsta.service
```