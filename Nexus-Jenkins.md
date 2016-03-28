# Nexus

Die Basis-URL von Nexus ist: http://build.mapzone.io/nexus/

Unsere getjars.build.xml Scripts können (fast?) alle unseren eigenen Nexus verwenden. Alternativ ist meist auch eine Liste mit externen Maven-Repos konfiguriert. Damit **Eclipse** unseren Nexus benutzt, muss unter *Preferences->Ant->Runtime-Properties* folgendes eingetragen werden:

  - nexusURL = http://build.mapzone.io/nexus/content/groups/public/