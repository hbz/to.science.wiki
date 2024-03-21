<html><body>
<!--StartFragment--><h1>F&uuml;r Test:&nbsp;</h1><h2>Aufsetzen einer pywb-Instanz auf dem Hauptrechner (edoweb-test2)</h2><p>Installation &auml;hnlich wie im <a href="https://service-wiki.hbz-nrw.de/pages/viewpage.action?pageId=28377094#AdminHandbuchRegal+Drupal-pywb">Service-wiki</a> beschrieben. Es wird wieder ein dedizierter Nutzer "wayback" mit Homeverzeichnis /opt/wayback angelegt. Die Installation der pywb erfolgt dann in diesen Verzeichnis, nicht direkt unter /opt. Das ist damit &auml;hnlich strukturiert, wie wir es f&uuml;r den <a class="confluence-link" href="https://dienst-wiki.hbz-nrw.de/display/EDO2/to.science+Verzeichnisstruktur" data-linked-resource-id="1353252892" data-linked-resource-version="11" data-linked-resource-type="page" data-linked-resource-default-alias="to.science Verzeichnisstruktur" data-base-url="https://dienst-wiki.hbz-nrw.de">Rest des to.science Zoos planen</a>.</p><p>Auf die Installation von uwsgi wird zun&auml;chst verzichtet, das hatte auf den produktiven waybacks Probleme gemacht. Das Port 8080 schon belegt ist, starten wir mit "-p 8081"</p>
# useradd -d /opt/wayback -m wayback # su wayback $ cd $ mkdir pywb $ cd pywb $ python3 -m venv venv $ . venv/bin/activate $ pip install pywb $ wb-manager init lesesaal $ wb-manager init weltweit
--


<p class="auto-cursor-target">sudo service apache2 reload</p></li></ol><p><br /></p><p><br /></p><p><br /></p><!--EndFragment-->
</body>
</html>Für Test: 
Aufsetzen einer pywb-Instanz auf dem Hauptrechner (edoweb-test2)

Installation ähnlich wie im [Service-wiki](https://service-wiki.hbz-nrw.de/pages/viewpage.action?pageId=28377094#AdminHandbuchRegal+Drupal-pywb) beschrieben. Es wird wieder ein dedizierter Nutzer "wayback" mit Homeverzeichnis /opt/wayback angelegt. Die Installation der pywb erfolgt dann in diesen Verzeichnis, nicht direkt unter /opt. Das ist damit ähnlich strukturiert, wie wir es für den [Rest des to.science Zoos planen](https://dienst-wiki.hbz-nrw.de/display/EDO2/to.science+Verzeichnisstruktur).

Auf die Installation von uwsgi wird zunächst verzichtet, das hatte auf den produktiven waybacks Probleme gemacht. Das Port 8080 schon belegt ist, starten wir mit "-p 8081"

# useradd -d /opt/wayback -m wayback
# su wayback
$ cd
$ mkdir pywb
$ cd pywb
$ python3 -m venv venv
$ . venv/bin/activate
$ pip install pywb
$ wb-manager init lesesaal
$ wb-manager init weltweit



Unit file:

[Unit]
Description=PyWB Application
After=network.target

[Service]
User=wayback
WorkingDirectory=/opt/pywb
Environment="PATH=/opt/pywb/venv/bin"
#ExecStart=/opt/pywb/Python3/bin/uwsgi --ini pywb.ini
ExecStart=/opt/pywb/venv/bin/pywb -p 8081
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target

Starten

# systemctl enable pywb.service
# systemctl start pywb.service

Der Apache benötigt noch diverse module, um als loadbalancer zu funktionieren:

# a2enmod slotmem_shm
# a2enmod lbmethod_bybusyness
# a2enmod proxy_balancer




https://wayback.edoweb-test2.hbz-nrw.de/

Weiter hier: /opt/pywb/ks.install.txt  – Anlegen symbolischer Links zu den Basisverzeichnissen der WARC-Dateien in den einzelnen Sammlungen.

Dann pywb-Skripte installieren :

cd /opt/pywb

git clone https://github.com/hbz/pywb.bin  bin

Vorgehen nach dem README: [pywb.bin/README.md at master · hbz/pywb.bin (github.com)](https://github.com/hbz/pywb.bin/blob/master/README.md)

Erstaufbau der Indexe

Einrichten des crobjobs für den User wayback:

# m h  dom mon dow   Befehl
# Indexierung neu geharvesteter Webschnitte (Python-Wayback)
0 * * * * /opt/pywb/bin/ks.auto_add.sh >> /opt/pywb/logs/ks.auto_add_cron.log




Apache-Konfiguration:

in /opt/toscience/conf/site.ssl.conf  in der Konfiguration von api.edoweb-test2.hbz-nrw.de 2 Weiterleitungen einfügen:

    # weiter zur lastverteilten pywb
    RewriteRule ^/wayback(.*) https://wayback.edoweb-test2.hbz-nrw.de/lesesaal$1 [R=301,L]
    RewriteRule ^/weltweit(.*) https://wayback.edoweb-test2.hbz-nrw.de/weltweit$1 [R=301,L]

Mehr nicht hier.

eine Datei /etc/apache2/vhosts.d/[wayback.edoweb2.hbz-nrw.de](http://wayback.edoweb-test2.hbz-nrw.de/).conf anlegen: 

<VirtualHost *:443>

    ServerName wayback.edoweb2.hbz-nrw.de
    ServerAdmin edoweb@hbz-nrw.de

    SSLEngine on
    SSLCertificateFile /etc/apache2/ssl.crt/edoweb2_hbz-nrw_de.pem
    SSLCertificateKeyFile /etc/apache2/ssl.key/edoweb2.hbz-nrw.de-key.no_enc.pem
    #SSLCertificateChainFile /etc/ssl/chain/chain.txt
    SSLProtocol ALL -SSLv2 -SSLv3
    SSLCipherSuite ECDHE-RSA-AES128-SHA256:AES128GCM-SHA256:HIGH:!MD5:!aNULL:!EDH:!RC4

    AddDefaultCharset UTF-8
    CustomLog logs/wayback.edoweb2_access.log common
    LogLevel debug

    RewriteEngine On
    ProxyPreserveHost On

    ErrorDocument 403 https://www.edoweb2.hbz-nrw.de/node/2

    <Location "/lesesaal">
        # localhost, hbz PCs, Andres' PC, Peters PC, über hbz VPN angebundene PCs
        require ip 127.0.0.1 10.1.1 10.1.2.19 10.1.2.38 10.0.0 10.6.0.0 10.7.0.0 10.10.0
        # hbz-Server  edoweb-test, edoweb-rlp.de, edoweb-dev
        require ip 193.30.112.89 193.30.112.176 193.30.112.177
        # LBZ Lesesaal Adressen
        require ip 141.26.254 141.26.253 80.153.33.115 143.93.253.98 217.198.244.65 217.198.244.66 217.198.244.67 217.198.244.68 217.198.244.69 217.198.244.70 217.198.244.71 217.198.244.72 217.198.244.73 217.198.244.74 217.198.244.75 217.198.244.76 217.198.244.77 217.198.244.78 217.198.244.79 217.198.244.80 217.198.244.81 217.198.244.82 217.198.244.83 217.198.244.84 217.198.244.85 217.198.244.86 217.198.244.87 217.198.244.88 217.198.244.89 217.198.244.90 217.198.244.91 217.198.244.92 217.198.244.93 217.198.244.94 217.198.244.95
    </Location>

    <Location "/weltweit">
    </Location>

    # LoadBalancing
    <Location "/balancer-manager">
        AuthType Basic
        AuthName "Load Balancer"
        AuthUserFile "/etc/apache2/passwd"
        Require user admin
        SetHandler balancer-manager
    </Location>

    Header add Set-Cookie "ROUTEID=wb.%{BALANCER_WORKER_ROUTE}e; path=/" env=BALANCER_ROUTE_CHANGED
    <Proxy "balancer://pywb">
        #BalancerMember uwsgi://wayback.hbz-nrw.de:9181
        #BalancerMember uwsgi://wayback2.hbz-nrw.de:9181
        BalancerMember http://tardis-01.hbz-nrw.de:9180 route=1
        BalancerMember http://tardis-02.hbz-nrw.de:9180 route=2
        ProxySet lbmethod=bybusyness
    </Proxy>

    ProxyPass /balancer-manager !
    ProxyPass           "/" "balancer://pywb/" stickysession=ROUTEID
    ProxyPassReverse    "/" "balancer://pywb/" stickysession=ROUTEID

</VirtualHost>

<VirtualHost *:80>
    ServerName wayback.edoweb2.hbz-nrw.de
    ServerAdmin edoweb@hbz-nrw.de
    Redirect permanent / https://wayback.edoweb2.hbz-nrw.de/
</VirtualHost>

sudo service apache2 reload