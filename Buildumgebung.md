Wir verwenden Jenkins und Nexus zum Bauen.

# Jenkins

Die Basis-URL ist http://build.mapzone.io/jenkins/.
Die Anmeldung erfolgt automatisch mit dem aktuellen github account. Zugriff auf jenkins haben nur Personen, die auch Zugriff auf das Mapzone Repository in github haben.

Jenkins ist installiert mit dem Nutzer **jenkins** auf dem Server **mapzone.io**.
Dort in **/home/jenkins/jenkins** befinden sich die Startskripte. 
In **/home/jenkins/.jenkins** befindet sich das Jenkins Workdirectory.

Damit Jenkins auf github zugreifen kann, existiert im github ein separater Nutzer **mapzoneBuild**. 
Dieser ist den Projekten **Polymap4** und **Mapzone** zugewiesen und hat Developerrechte.
Die Anmeldung geschieht mittels RSA private Key aus **.ssh/mapzoneBuild_rsa**.

# Nexus

Die Basis-URL von Nexus ist: http://build.mapzone.io/nexus/

Unsere getjars.build.xml Scripts können (fast?) alle unseren eigenen Nexus verwenden. Alternativ ist meist auch eine Liste mit externen Maven-Repos konfiguriert. Damit **Eclipse** unseren Nexus benutzt, muss unter *Preferences->Ant->Runtime-Properties* folgendes eingetragen werden:

  - nexusURL = http://build.mapzone.io/nexus/content/groups/public/