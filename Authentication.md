# Authentication mit SPNEGO
## Kerberos Server einrichten
 * VirtualBox mit Ubuntu Server analog zu http://hussainweb.me/install-ubuntu-server-14-04-virtualbox/ aufsetzen, mit folgenden Abweichungen
   * statt 16GB reichen 8GB bei der Festplatte
   * Bei Sprachkonfiguration ensprechend alles deutsch
   * Computer-Name: mapzone
   * Username: mapzone
   * Password: 4Mu687Hv
   * wenn package Manager angezeigt wird, Software selektieren: zusätzlich DNS, Samba, mit q aus dem package manager raus
   * ansonsten alles installieren lassen
   * vor dem sudo apt-get upgrade vllt noch sudo apt-get update aufrufen
   * die VirtualBox via ACP Event wieder schließen und noch den zweiten Network-Adapter hinzufügen (man muss in der aktuellen Version keine IP-Adresse eingeben, die legt VirtualBox automatisch fest)
     * Datei -> Einstellungen -> Netzwerk -> Host-only Netzwerke -> + (ergibt vboxnet0)
     * in den Einstellungen der Virtual Machines: Netzwerk -> Angeschlossen an: Host-only Adapter, Name: vboxnet0
 * Kerberos im VirtualBox-Image installieren analog zu https://help.ubuntu.com/lts/serverguide/kerberos.html
   * sudo apt-get install krb5-kdc krb5-admin-server
   * bei den Server-Adressen 192.168.56.101 angeben (das ist die spätere feste IP des aktuellen VirtualBox-Images) und als realm EXAMPLE.COM, kann mich nicht erinnern, ob der hier schon abgefragt wurde
   * sudo krb5_newrealm
   * realm: EXAMPLE.COM
   * sudo kadmin.local
   * addprinc mapzone/admin (Passwort vergeben und aufschreiben/merken)
   * addprinc <weiterer Username, z.B. der entsprechende Windows-Username> (Passwort = Windowspasswort)
   * quit
   * sudo nano /etc/krb5kdc/kadm5.acl und mapzone/admin@EXAMPLE.COM * ergänzen (oder den Eintrag mit admin so lassen) <-- das ist die Vergabe der Admin-Rechte
   * sudo service krb5-admin-server restart
   * kinit mapzone/admin (fragt nach Passwort, wenn nach Eingabe kein Fehler kommt, hat es geklappt)
   * mit Aufruf von `klist` in der Console sollte man sehen, dass ein Token vergeben wurde
   * Schritt 5 aus der Anleitung sowie die Konfiguration des zweiten KDC habe ich weggelassen 


sudo nano /etc/krb5.conf aufrufen und folgende Werte ergänzen/kontrollieren, falls durch die vorher gehende Setup noch nicht geschehen

```
[libdefaults]
        default_realm = EXAMPLE.COM

[realms]
        EXAMPLE.COM = {
                kdc = 192.168.56.101
                admin_server = 192.168.56.101
        }

[domain_realm]
        192.168.56.101 = EXAMPLE.COM
```

domain_realm kann glaube ich weggelassen werden, dass ist nur nötig, wenn man keine IP-Adresse angibt, sondern z.B. localhost. Die hier verwendet IP-Adresse ist die von VirtualBox im Host-Only-Modus siehe später.


## Client einrichten