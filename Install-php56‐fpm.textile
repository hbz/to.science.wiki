h1. Install php56-fpm

h2. This belongs to the frontend installation 


h3. With YaST2 install : 

bc.. php56, php56-curl, php56-devel, 
php56-dom, php56-fastcgi, php56-fpm,
php56-gd, php56-json, php56-mbstring,
php56-mysql, php56-openssl, php56-pdo .

bc.. sudo service apache2 reload

h3. Konfigure php56-fastcgi (fpm)

p. We are following [Apache FastCGI and PHP-FPM Configuration](https://en.opensuse.org/SDB:Apache_FastCGI_and_PHP-FPM_configuration) . But we downgrade from php7 to php5.  We move from "pre-fork" to "event" driven.

bc.. sudo systemctl stop apache2

p. Install php56-fpm as an independent service

bc.. sudo cp /etc/php56/fpm/php-fpm.conf.default  /etc/php56/fpm/php-fpm.conf
# Then edit php-fpm.conf as follows:
    user = toscience
    group = users
    listen = 127.0.0.1:10000

bc.. cd /etc/php56/conf.d
cp dom.ini fpm.ini
# Then edit fpm.ini:
    extension=fpm.so

b. Link to the start script:

bc.. sudo su
ln -s /usr/lib/systemd/system/php56-fpm.service  /etc/systemd/system/php-fpm.service
systemctl enable --now php56-fpm
systemctl start php56-fpm.service

p. Check if it runs on port 10000

bc.. ss -lnpt | grep 10000

</p><p># Konfiguriere Apache2 PHP5 mit dem FastCGI Process Manager (FPM)<br># Apache entsprechend konfigurieren (für event, fcgi und php):<br>sudo zypper install apache2-event   (oder mit yast2 installieren)<br>sudo zypper install apache2-mod_fcgid   (oder mit yast2 installieren)</p><p>Deinstallieren: apache2-prefork, apache2-mod_php56<br>vim /etc/sysconfig/apache2<br>   APACHE_MODULES="setenvif proxy  proxy_fcgi fcgid" müssen enthalten sein<br>   APACHE_MPM="event"<br># Eine Datei anlegen:<br>edit /etc/apache2/conf.d/mod_fcgid.conf<br>folgenden Inhalt am Ende einfügen:<br>DirectoryIndex index.php<br>&lt;FilesMatch "\.php$"&gt;<br>    SetHandler "proxy:<a href="fcgi://127.0.0.1:10000/" rel="nofollow">fcgi://127.0.0.1:10000/</a>"<br>    #CGIPassAuth on<br>&lt;/FilesMatch&gt;<br>sudo a2enmod proxy<br>sudo a2enmod proxy_fcgi<br>sudo a2enmod setenvif<br>sudo a2enmod fcgid</p><p><br>sudo service php56-fpm restart</p><p>sudo systemctl restart apache2</p><p>mysql muss gestartet sein; sudo systemctl start mariadb</p><p># Test von PHP5 und der Apache-Konfiguraton für PHP:</p><p># Den Apachen aufs Drupal zeigen lassen:<br>in /etc/apache2/vhosts.d eine Datei site.conf anlegen:<br>cat site.conf<br>&lt;VirtualHost *:80&gt;<br>    ServerName localhost<br>    ServerAlias localhost<br>    ServerAdmin admin@localhost<br>    DocumentRoot /opt/toscience/drupal</p><p>    ErrorLog /var/log/apache2/localhost-error_log<br>    CustomLog /var/log/apache2/localhost-access_log combined</p><p>    &lt;Directory "/"&gt;<br>        Options FollowSymLinks<br>        AllowOverride None<br>    &lt;/Directory&gt;</p><p>    &lt;Directory "/opt/toscience/drupal"&gt;<br>        Options Indexes FollowSymLinks<br>        AllowOverride All<br>        RewriteCond %{REQUEST_URI} !^server_status<br>        Require all granted<br>    &lt;/Directory&gt;</p><p>&lt;/VirtualHost&gt;</p><p>erzeuge eine Datei /opt/toscience/drupal/info.php mit folgendem Inhalt:</p><div class="code panel pdl conf-macro output-block" style="border-width: 1px;" data-hasbody="true" data-macro-name="code"><div class="codeContent panelContent pdl">
<div><div id="highlighter_252292" class="syntaxhighlighter sh-confluence nogutter  java">
<?php phpinfo();
--


</div></div>
</div></div><p>Gehe im Browser zu <a href="http://edoweb-test2.hbz-nrw.de/info.php" class="external-link" rel="nofollow">http://edoweb-test2.hbz-nrw.de/info.php</a> . Es kommt eine Seite "PHP Version 5.6.40" mit genauen Installationsdetails.</p><p><span><br></span></p><!--EndFragment-->
</body>
</html>Mit YaST2 installieren: php56, php56-curl, php56-devel, php56-dom, php56-fastcgi, php56-fpm, php56-gd, php56-json, php56-mbstring, php56-mysql, php56-openssl, php56-pdo .

sudo service apache2 reload
# Konfiguriere php56-fastcgi (fpm):
# Folge https://en.opensuse.org/SDB:Apache_FastCGI_and_PHP-FPM_configuration + Niko (php7 => php5; www.conf wird nicht benötgt)
sudo systemctl stop apache2
# weg von pre-fork, hin zu event

# Installiere php56-fpm als eigenständigen Dienst
sudo cp /etc/php56/fpm/php-fpm.conf.default  /etc/php56/fpm/php-fpm.conf
  user = toscience
  group = users
# hier den Port ändern!
  listen = 127.0.0.1:10000

cd /etc/php56/conf.d
cp dom.ini fpm.ini
vim fpm.ini
extension=[fpm.so](http://fpm.so/)
wq

Verlinke Startskript:

cd  /etc/systemd/system/php-fpm.service

ln -s /usr/lib/systemd/system/php56-fpm.service

ln -s /usr/lib/systemd/system/php56-fpm.service

sudo systemctl enable --now php56-fpm

sudo systemctl start php56-fpm.service
# läuft es auf Port 10000 ?
ss -lnpt | grep 10000

# Konfiguriere Apache2 PHP5 mit dem FastCGI Process Manager (FPM)
# Apache entsprechend konfigurieren (für event, fcgi und php):
sudo zypper install apache2-event   (oder mit yast2 installieren)
sudo zypper install apache2-mod_fcgid   (oder mit yast2 installieren)

Deinstallieren: apache2-prefork, apache2-mod_php56
vim /etc/sysconfig/apache2
   APACHE_MODULES="setenvif proxy  proxy_fcgi fcgid" müssen enthalten sein
   APACHE_MPM="event"
# Eine Datei anlegen:
edit /etc/apache2/conf.d/mod_fcgid.conf
folgenden Inhalt am Ende einfügen:
DirectoryIndex index.php
<FilesMatch "\.php$">
    SetHandler "proxy:fcgi://127.0.0.1:10000/"
    #CGIPassAuth on
</FilesMatch>
sudo a2enmod proxy
sudo a2enmod proxy_fcgi
sudo a2enmod setenvif
sudo a2enmod fcgid


sudo service php56-fpm restart

sudo systemctl restart apache2

mysql muss gestartet sein; sudo systemctl start mariadb

# Test von PHP5 und der Apache-Konfiguraton für PHP:

# Den Apachen aufs Drupal zeigen lassen:
in /etc/apache2/vhosts.d eine Datei site.conf anlegen:
cat site.conf
<VirtualHost *:80>
    ServerName localhost
    ServerAlias localhost
    ServerAdmin admin@localhost
    DocumentRoot /opt/toscience/drupal

    ErrorLog /var/log/apache2/localhost-error_log
    CustomLog /var/log/apache2/localhost-access_log combined

    <Directory "/">
        Options FollowSymLinks
        AllowOverride None
    </Directory>

    <Directory "/opt/toscience/drupal">
        Options Indexes FollowSymLinks
        AllowOverride All
        RewriteCond %{REQUEST_URI} !^server_status
        Require all granted
    </Directory>

</VirtualHost>

erzeuge eine Datei /opt/toscience/drupal/info.php mit folgendem Inhalt:
<?php phpinfo();

Gehe im Browser zu http://edoweb-test2.hbz-nrw.de/info.php . Es kommt eine Seite "PHP Version 5.6.40" mit genauen Installationsdetails.