Diese Seite beschreibt die Installation einer Buildumgebung zum Test in einer lokalen Virtual Machine. Die Ergebnisse hieraus haben wir auf unserem Server **build.mapzone.io** installiert -> [[Buildumgebung]].

# VirtualBox
## Netzwerk
 * Voraussetzung: VM ist ausgeschaltet (z.B. ACP)
 * Einstellung -> Netwerk -> Netzwerkadapter: Netzwerkbrücke, Name: wlan0
 * 2. Netzwerk-Adapter: Host-only adapter, vbox0 (Voraussetung: vorher bei VirtualBox globalen Einstellungen bei Netzwerk Hostonly Netzwerk mit + eins hinzugefügt)
 * auf VM console ```ifconfig -a | grep ".10"``` ausführen, um die aktuelle IP rauszubekommen
 * VM ist erreichbar vom Host unter 192.168.0.103, später für Nexus dann z.B. http://192.168.0.103:8081/nexus und Jenkins http://192.168.0.103:8080

## Gemeinsamer Order
### Links:
http://en.ig.ma/notebook/2012/virtualbox-guest-additions-on-ubuntu-server
https://wiki.debianforum.de/Virtualbox#Gemeinsame_Ordner

 * Guest Additions einlegen (dabei herunterladen)
 * Guest Additions installieren (siehe Links)
 * vor VM-Start den gemeinsamen Ordner in der VirtualBox VM Config einbinden

```
sudo mkdir mnt/Gemeinsam
sudo mount -t vboxsf Gemeinsam mnt/Gemeinsam
```

# SUDO-Rechte
## Links
http://mixeduperic.com/ubuntu/how-to-setup-a-user-or-group-with-sudo-privileges-on-ubuntu.html

 * wird später beim Anlegen neuer Gruppen und Nutzer benötigt

# Java

## Links
http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html

``` 
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
```

 * Java-Home ist dann 

``` 
/usr/lib/jvm/java-8-oracle/
``` 

# ANT

``` 
http://ftp-stud.hs-esslingen.de/pub/Mirrors/ftp.apache.org/dist//ant/binaries/apache-ant-1.9.6-bin.tar.gz
sudo tar -xvzf apache-ant-1.9.6-bin.tar.gz
sudo cp apache-ant-1.9.6-bin /usr/local/ant
``` 

# Maven

``` 
wget http://ftp-stud.hs-esslingen.de/pub/Mirrors/ftp.apache.org/dist/maven/maven-3/3.3.3/binaries/apache-maven-3.3.3-bin.tar.gz
sudo tar -xvzf apache-maven-3.3.3-bin.tar.gz
sudo cp -r apache-maven-3.3.3-bin /usr/local/maven
sudo chown -hR jenkins /usr/local/maven
``` 

## .m2/settings.xml
### Links
https://maven.apache.org/settings.html#Servers
https://developer.jboss.org/wiki/MavenSettingsExample-Users

``` 
sudo nano /home/jenkins/.m2/settings.xml
``` 

``` 
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0" 
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
    <!--localRepository>[default ist /home/jenkins/.m2/repository]</localRepository-->
	<mirrors>
		<mirror>
			<id>nexus</id>
			<mirrorOf>*</mirrorOf>
			<url>http://localhost:8081/nexus/content/groups/public</url>
		</mirror>
	</mirrors>
	<servers>
		<server>
			<id>polymap4-snapshots</id>
			<username>admin</username>
			<password>30mapnexus</password>
		</server>
		<server>
			<id>polymap4-releases</id>
			<username>admin</username>
			<password>30mapnexus</password>
		</server>
	</servers>
</settings>
``` 

 * polymap4-snapshots, polymap4-releases werden dann bei distributionManagement und repositories in der parent config pom.xml verwendet

# GIT

``` 
sudo apt-get install git
``` 
 * das Git command wird später von Jenkins benötigt

# Nexus

## Links:
https://books.sonatype.com/nexus-book/reference/install-sect-service.html

```
sudo wget http://www.sonatype.org/downloads/nexus-latest-bundle.tar.gz
sudo tar -xvzf nexus-latest-bundle.tar.gz
sudo cp -r nexus-2.11.4-01 /usr/local/nexus
sudo groupadd nexus
sudo useradd -m -g nexus nexus
sudo passwd nexus
  --> 30mapnexus
sudo cp /user/local/nexus/bin/nexus /etc/init.d/nexus
sudo chmod 755 /etc/init.d/nexus
sudo chown root /etc/init.d/nexus
sudo nano /etc/init.d/nexus
   NEXUS_HOME="..." -> NEXUS_HOME="/usr/local/nexus"
   #RUN_AS_USER= -> RUN_AS_USER=nexus
   #PIDDIR="." -> PIDDIR="/home/nexus"
sudo chmod 755 /etc/init.d/nexus
sudo chown root /etc/init.d/nexus
sudo cp -r sonatype-work /home/nexus/sonatype-work
sudo chown -hR nexus:nexus /usr/local/nexus
sudo chown -hR nexus:nexus /home/nexus/sonatype-work
sudo nano /usr/local/nexus/conf/nexus.properties
  -> nexus-work=/home/nexus/sonatype-work/nexus
  -> application-port=8081 ggf ändern
  -> application-host=0.0.0.0 ggf ändern
```

## P2 Unterstützung einrichten
  
```
cd /usr/local/nexus/nexus/WEB-INF/plugin-repository
wget https://repository.sonatype.org/content/groups/forge/org/sonatype/nexus/plugins/nexus-p2-bridge-plugin/2.11.4-01/nexus-p2-bridge-plugin-2.11.4-01-bundle.zip
wget https://repository.sonatype.org/content/groups/forge/org/sonatype/nexus/plugins/nexus-p2-repository-plugin/2.11.4-01/nexus-p2-repository-plugin-2.11.4-01-bundle.zip
sudo apt-get install unzip
unzip nexus-p2-bridge-plugin-2.11.4-01-bundle.zip
unzip nexus-latest-bundle.tar.gz 
```
  
## Nexus als service einrichten und starten:
  
```
cd /etc/init.d
sudo update-rc.d nexus defaults
service nexus start
 -> 30mapnexus
tail -f /usr/local/nexus/logs/wrapper.log
```

## Credentials in Web-Oberfläche:
 * initial: admin / admin123
 * rechts oben auf admin, aufklappen und profile, dort kann man Passwort ändern

## Credentials in Datei
 * sonatype-work/nexus/conf/security.xml -> Usernames mit gehashten Passwörtern

## Web-Oberfläche
 * als admin einloggen
 * links auf Repositories

### Proxy repositories anlegen
 * http://www.intalio.org/public/maven2
 * http://download.osgeo.org/webdav/geotools
 * https://maven.repository.redhat.com/earlyaccess/
 * http://milton.io/maven
 * http://repo.boundlessgeo.com/main
 * http://maven.geo-solutions.it

### Hosted Repositories
 * Polymap4 Releases
 * Polymap4 Snapshots

### Public Repositories
 * gerade erstellte Proxy repositories und Hosted Repositories hinzufügen

### Optional: Polymap4 P2 Repository auch als Repository hosten
 * Voraussetzung: polymap4_target ist über HTTP erreichbar
 * add -> proxy repository -> 
   * id: polymap4_target
   * name: Polymap4 Target Platform
   * provider: P2
   * remote storage location: http://localhost/polymap4_target/
   * expiration settings alle auf -1
 * P2 repository wäre dann http://localhost:8081/nexus/content/repositories/polymap_target/

# Update Site

## Links
https://wiki.eclipse.org/Equinox/p2/Publisher

## Windows
```
java -jar C:/eclipse/EclipseMapzone/plugins/org.eclipse.equinox.launcher_1.3.0.v20140415-2008.jar -application org.eclipse.equinox.p2.publisher.FeaturesAndBundlesPublisher -metadataRepository file:/C:/eclipse/repository -artifactRepository file:/C:/eclipse/repository -source C:\eclipse\EclipseMapzone\targetplatform -compress -publishArtifacts
```

## Ubuntu

```
java -jar /home/joerg/eclipse/eclipse/plugins/org.eclipse.equinox.launcher_1.3.0.v20140415-2008.jar -application org.eclipse.equinox.p2.publisher.FeaturesAndBundlesPublisher -metadataRepository file:/home/joerg/eclipse/rep/ -artifactRepository file:/home/joerg/eclipse/rep/ -source /home/joerg/eclipse/polymap4_target -compress -publishArtifacts
```

## Repository hosten
http://www.perl-community.de/bat/poard/thread/16360

```
Alias /polymap4_target/ "C:/eclipse/repository/"

<Directory "C:/eclipse/repository/">
    AllowOverride None
    Options None
    Order allow,deny
    Allow from all
</Directory>
```

```
http://localhost/polymap4_target/
```


# Jenkins

## Links:
https://wiki.jenkins-ci.org/display/JENKINS/Installing+Jenkins+on+Ubuntu

### Install
```
wget -q -O - https://jenkins-ci.org/debian/jenkins-ci.org.key | sudo apt-key add -
sudo sh -c 'echo deb http://pkg.jenkins-ci.org/debian binary/ > /etc/apt/sources.list.d/jenkins.list'
sudo apt-get update
sudo apt-get install jenkins
```

### User
```
sudo userdel jenkins
sudo useradd -m jenkins
sudo passwd jenkins
  --> 30mapjenkins
usermod -a -G admin jenkins
```

### Config

```
sudo nano /usr/local/jenkins/jenkins.xml
```
 * arguments: --httpPort=8080 ggf ändern

### Web-Site:
 - Manage Jenkins

### Security/User management
 * http://stackoverflow.com/questions/10825614/how-can-i-add-a-username-and-password-to-jenkins
 * Manage Jenkins > Configure Global Security -> Enable Security (Jenkins Own User Database)
 * https://wiki.jenkins-ci.org/display/JENKINS/Standard+Security+Setup 
 * auf Role-based einstellen, Nutzer namens anonymous hinzufügen und für diesen keine Rechte vergeben, so dass man wirklich gezwungen ist, sich anzumelden, um die Build-Jobs sehen zu können

### Plugins	
 * All changes plugin	
 * Build Environment Plugin
 * Build Pipeline Plugin
 * Build With Parameters
 * CAS Plugin	
 * Compact Columns
 * Copy Artifact Plugin
 * Copy project link plugin
 * Dashboard View
 * DiskCheck Plugin
 * disk-usage plugin
 * Environment File Plugin
 * Environment Injector Plugin
 * Fingerprint Plugin
 * (Git plugin - indirekt via GitHub plugins)
 * Git Changelog
 * Github Authentication plugin
 * GitHub plugin
 * GitHub Pull Request Builder
 * Google Login Plugin
 * Green Balls
 * Job Configuration History Plugin
 * Join Plugin
 * Kerberos SSO plugin
 * Maven Dependency Update Trigger
 * Maven Release Plug-in Plug-in
 * Maven Repository Server Plugin
 * Multijob plugin
 * Parameterized Remote Trigger Plugin
 * Promoted Builds Plugin
 * Repository Connector
 * Reverse Proxy Auth Plugin
 * Role-based Authorization Strategy
 * Shelve Project Plugin
 * Slack Notification Plugin
 * xUnit plugin
 * Xvnc plugin

CVS und Subversion Plugin deaktivieren (die sind vorinstalliert, lassen sich nicht deinstallieren, aber zu mindestens deaktivieren).
 
### Manage Jenkins -> Configure System
 * JDK Installationen
   * Automatisch installieren abwählen
   * Name: JDK 1.8
   * JAVA_HOME: /usr/lib/jvm/java-8-oracle/
 * Git installations
   * sollte schon voreingestellt sein durch unser vorheriges Installieren von git
 * ANT installations
   - Automatisch installieren abwählen
   - Name: ANT 1.9.6
   - Pfad: /usr/local/ant
 - Maven installations
   - Automatisch installieren abwählen
   - Name: Maven 3.3.3
   - Pfad: /usr/local/maven
 - Maven Project Configuration
   - MAVEN_OPTS=-Xmx512m
 - Jenkins Location
   - Jenkins URL: http://192.168.0.100:8080/ (sollte schon voreingestellt sein) <- muss geändert werden, wenn IP-Adresse sich ändert, merkt man an Fehlermeldung, dass Reverse-Proxy nicht aufgelöst werden kann
   - E-Mail-Adresse des Systemadministrators: joerg@mapzone.io (oder dann die dezidierte Jenkins-Mail-Adresse)
 - Global Slack Notifier Settings

## Jenkins installations-Ordner

```
/var/lib/jenkins
```
 * hier finden sich auch die Ordner jobs und workspace

## Log file:
```
tail -f /var/log/jenkins/jenkins.log
```

## SSH-Key
### Links
https://help.github.com/articles/generating-ssh-keys/


