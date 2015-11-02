# Java

## Links
http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html

``` 
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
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
sudo userdel jenkins
sudo useradd -m jenkins

### Config
sudo nano /usr/local/jenkins/jenkins.xml
 -> arguments: --httpPort=8080 ggf ändern

### Security/User management
 - http://stackoverflow.com/questions/10825614/how-can-i-add-a-username-and-password-to-jenkins
 - Manage Jenkins > Configure Global Security -> Enable Security (Jenkins Own User Database)
 - https://wiki.jenkins-ci.org/display/JENKINS/Standard+Security+Setup 

### Web-Site:
 - Manage Jenkins
 
### Manage Jenkins -> Configure System
 - Git installations
 - ANT installations
 - Maven installations
 - Maven Project Configuration
 - Jenkins Location
 - GitHub Plugin Configuration
 - Git plugin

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
sudo cp user/local/nexus/bin/nexus /etc/init.d/nexus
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

## P2 Unterstützung einrichten:
  
```
cd /usr/local/nexus/nexus/WEB-INF/plugin-repository
wget https://repository.sonatype.org/content/groups/forge/org/sonatype/nexus/plugins/nexus-p2-bridge-plugin/2.11.4-01/nexus-p2-bridge-plugin-2.11.4-01-bundle.zip
wget https://repository.sonatype.org/content/groups/forge/org/sonatype/nexus/plugins/nexus-p2-repository-plugin/2.11.4-01/nexus-p2-repository-plugin-2.11.4-01-bundle.zip
(sudo apt-get install unzip)
unzip nexus-p2-bridge-plugin-2.11.4-01-bundle.zip
unzip nexus-latest-bundle.tar.gz 
```
  
## Nexus als service einrichten und starten:
  
```
cd /etc/init.d
update-rc.d nexus defaults
service nexus start
 -> 30mapnexus
tail -f /usr/local/nexus/logs/wrapper.log
```

## Credentials in Web-Oberfläche:
 - initial: admin / admin123
 - rechts oben auf admin, aufklappen und profile, dort kann man Passwort ändern
 - Credentials in Datei: sonatype-work/nexus/conf/security.xml -> Usernames mit gehashten Passwörtern

## Web-Oberfläche
 - als admin einloggen
 - links auf Repositories
 - add -> proxy repository -> 
   - id: polymap4_target
   - name: Polymap4 Target Platform
   - provider: P2
   - remote storage location: http://localhost/polymap4_target/
   - expiration settings alle auf -1

http://localhost:8081/nexus/content/repositories/polymap_target/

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
	<profiles>	
		<profile>
            <id>jenkins</id>
            <repositories>
                <repository>
                    <id>jenkins</id>
                    <url>${env.Jenkins.Repository}</url>
                    <releases>
                        <enabled>true</enabled>
                    </releases>
                    <snapshots>
                        <enabled>true</enabled>
                    </snapshots>
                </repository>
            </repositories>
            <pluginRepositories>
                <pluginRepository>
                    <id>jenkins</id>
                    <url>${env.Jenkins.Repository}</url>
                    <releases>
                        <enabled>true</enabled>
                    </releases>
                    <snapshots>
                        <enabled>true</enabled>
                    </snapshots>
                </pluginRepository>
            </pluginRepositories>
        </profile>  
	</profiles>	
</settings>
```

# Update Site

## Links:
https://wiki.eclipse.org/Equinox/p2/Publisher

```
java -jar C:/eclipse/EclipseMapzone/plugins/org.eclipse.equinox.launcher_1.3.0.v20140415-2008.jar -application org.eclipse.equinox.p2.publisher.FeaturesAndBundlesPublisher -metadataRepository file:/C:/eclipse/repository -artifactRepository file:/C:/eclipse/repository -source C:\eclipse\EclipseMapzone\targetplatform -compress -publishArtifacts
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
