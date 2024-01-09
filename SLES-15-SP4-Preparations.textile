h2. Instructions for SLES 15 SP4

h3. Create Linux User 'toscience'

p. Create a Linux User "toscience" with yast2. Created an encrypted passwort:

bc.. head -c 300 /dev/urandom | tr -cd '[a-zA-Z0-9-_]' | head -c 16

p. choose home directory: /opt/toscience 
add to groups "users, root"

Make the user a sudoer. Add one line to /etc/sudoers :
edit /etc/sudoers

bc.. toscience    ALL = (root) /bin/su

h3. Install system programs maven, git, java, mariadb 

p. sudo su toscience
   Install maven, maven-local and xmvn with yast2.
   Install git:

bc.. zypper ref
zypper in git

p. java11-openjdk has been installed by default.                                                                                            elasticsearch-1.* is not compatible with java11, we need java8.                                                       

Install Java 8 with zypper, this will install the official SuSE package:

bc.. zypper search -s jdk
Do you want to run 'zypper search-packages' now? yes
Following packages were found in following modules:
java-1_8_0-openjdk            Legacy Module (sle-module-legacy/15.3/x86_64)          SUSEConnect --product sle-module-legacy/15.3/x86_64
java-1_8_0-openjdk-demo       Legacy Module (sle-module-legacy/15.3/x86_64)          SUSEConnect --product sle-module-legacy/15.3/x86_64
java-1_8_0-openjdk-devel      Legacy Module (sle-module-legacy/15.3/x86_64)          SUSEConnect --product sle-module-legacy/15.3/x86_64
java-1_8_0-openjdk-headless   Legacy Module (sle-module-legacy/15.3/x86_64)          SUSEConnect --product sle-module-legacy/15.      

SUSEConnect --product sle-module-legacy/15.3/x86_64
  Successfully registered system
zypper install java-1_8_0-openjdk-devel

p. This will also install java-1_8_0-openjdk and java-1_8_0-openjdk-headless

Deinstall Java 11 with yast.

bc.. java -version
openjdk version "1.8.0_312"
OpenJDK Runtime Environment (IcedTea 3.21.0) (build 1.8.0_312-b07 suse-3.61.3-x86_64)
OpenJDK 64-Bit Server VM (build 25.312-b07, mixed mode)

p. Install mariadb with yast2 installieren (instead of mysql-server).      

bc.. systemctl enable mariadb.service
rcmysql start  

h3. Install apache2

Install apache2 with yast2.                                                                                  

Install Apache Modules:

bc.. 
 sudo a2enmod proxy proxy_mod proxy_http rewrite mod_access_compat proxy_http mpm_event http2 proxy_fcgi setenvif
 systemctl start apache2.service
 # tail -99f /var/log/apache2/access_log
 sudo  chkconfig -a apache2   #  to start apache2 already while system reboot