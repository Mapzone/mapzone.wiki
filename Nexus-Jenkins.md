# Nexus

Die Basis-URL von Nexus ist: http://build.mapzone.io/nexus/

Unsere getjars.build.xml Scripts können (fast?) alle unseren eigenen Nexus und alternativ eine Liste mit externen Maven-Repos verwenden. Damit**Eclipse** unseren Nexus benutzt muss unter *Preferences->Ant->Runtime-Properties* folgendes eingetragen werden:

  - nexusURL = http://build.mapzone.io/nexus/content/groups/public/