Wir verwenden Jenkins zum Bauen und Nexus zum Verwalten der Artefakte...

# Jenkins

Die Basis-URL ist http://build.mapzone.io/jenkins/.
Die Anmeldung erfolgt automatisch mit dem aktuellen github account. Zugriff auf jenkins haben nur Personen, die auch Zugriff auf das Mapzone Repository in github haben. 
Damit das funktionier ist bei github unser Jenkins für [oAuth](https://github.com/organizations/Mapzone/settings/applications) konfiguriert.

Jenkins ist installiert mit dem Nutzer **jenkins** auf dem Server **mapzone.io**.
Dort in **/home/jenkins/jenkins** befinden sich die Startskripte. 
In **/home/jenkins/.jenkins** befindet sich das Jenkins Workdirectory.

## github

Damit Jenkins auf github zugreifen kann, existiert im github ein separater Nutzer **mapzoneBuild**. 
Dieser ist den Projekten **Polymap4** und **Mapzone** zugewiesen und hat Developerrechte.
Die Anmeldung geschieht mittels RSA private Key aus **.ssh/mapzoneBuild_rsa**.

Umgekehrt ist es so, dass der Jenkins als **webhook** im github eingerichtet ist, bspw. bei [mapzone](https://github.com/organizations/Mapzone/settings/hooks).
Bei jedem Push wird ein Signal an den Jenkins gesendet und er beginnt mit dem Ausführen der zugehörigen Jobs.

## Jobs
Im Jenkins gibt es für jedes Plugin einen separaten Buildjob. Die Plugins selbst werden mit Maven und [Tycho](https://eclipse.org/tycho/) gebaut und enthalten ein **pom.xml**.
Um die Konfiguration zu vereinfachen gibt es 2 Seed Projekte [polymap](http://build.mapzone.io/jenkins/job/org.polymap.seed/) und [mapzone](http://build.mapzone.io/jenkins/job/io.mapzone.seed/). 
Diese enthalten ein Groovy-File aus dem alle anderen Jobs erzeugt werden. 
Dabei werden die Job-Configs einfach überschrieben. 
Das ganze erledigt die [Job DSL](https://jenkinsci.github.io/job-dsl-plugin/#path/mavenJob).

Die Jobs erzeugen die Artefakte und deployen diese in den Nexus.

# Nexus
Die Basis-URL von Nexus ist: http://build.mapzone.io/nexus/.
Nexus ist ebenfalls im Home vom User Jenkins auf **mapzone.io** installiert.

Im Nexus gibt es 4 separate Repositories in die unsere Artefakte deployed werden. 
Für Polymap ohne Passwort zugänglich:
  - http://build.mapzone.io/nexus/content/repositories/polymap4-releases/
  - http://build.mapzone.io/nexus/content/repositories/polymap4-snapshots/

Für Mapzone nur mit Passwort zugänglich:
  - http://build.mapzone.io/nexus/content/repositories/mapzone-releases/
  - http://build.mapzone.io/nexus/content/repositories/mapzone-snapshots/

Um darauf Zuzugreifen ist der Nutzer **mapzone: 123ZoneMap** notwendig.

Diese Repositories sind jeweils wieder in 2 Gruppen zusammengefasst.
  - ohne Passwort: http://build.mapzone.io/nexus/content/groups/public/
  - mit Passwort: http://build.mapzone.io/nexus/content/groups/mapzone/
Das Erstere enthält alles von polymap und **ALLE** externen Repositories.
Das Zweitere enthält das Erstere und zusätzlich die beiden obigen mapzone Repositories.

Admin auf dem Nexus ist: admin: mapZone4327

## getjars
Unsere **getjars.build.xml** Scripts können alle unseren eigenen Nexus verwenden. 
Alternativ ist meist auch eine Liste mit externen Maven-Repos konfiguriert. 
Damit **Eclipse** unseren Nexus benutzt, muss unter *Preferences->Ant->Runtime-Properties* folgendes eingetragen werden:
  - nexusURL = http://build.mapzone.io/nexus/content/groups/public/