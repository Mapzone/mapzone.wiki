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
   * addprinc mapzone/admin (Passwort vergeben und aufschreiben/merken, bei mir, Joerg, aktuell WZP4sUnb)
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
### Ubuntu (= Host)
 * sudo apt-get install krb5-user libpam-krb5 libpam-ccreds auth-client-config
 * danach sudo dpkg-reconfigure krb5-config ausführen oder direkt die /etc/krb5.conf editieren, sollte dann so aussehen, also ähnlich wie auf dem Server

```
[libdefaults]
        default_realm = EXAMPLE.COM

[realms]
        EXAMPLE.COM = {
                kdc = 192.168.56.101
                admin_server = 192.168.56.101
        }
```

 * mit kinit mapzone/admin@EXAMPLE.COM sollte hier nun auch die Token-Vergabe klappen

### Windows7 (z.B. extra VirtualBox)
 * analog zu http://computing.help.inf.ed.ac.uk/kerberos-windows
 * da ich ein 32bit Windows7 in der VirtualBox laufen habe, habe ich, wie in der Anleitung vorgeschlagen die MIT Variante installiert: http://computing.help.inf.ed.ac.uk/kerberos-mit-windows
 * nach der Installation befindet sich eine krb5.ini in C:\Windows, die sieht so aus, wie die krb5.conf unter Linux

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

 * mit dem Network Identity Manager kann man dann ebenfalls testen, ob die Token-Vergabe klappt, in dem man Credential -> New Credentials -> Obtain new credentials... auswählt, z.B. mapzone/admin als Namen eingibt (EXAMPLE.COM sollte schon als realm gesetzt sein)

## Browser
### Firefox
 * about:config (und Sicherheitsabfrage bestätigen)
 * folgende Werte setzen: (hier habe ich die IP festvergeben, man könnte auch stattdessen DNS-Namen / DNS-Patterns angeben, die zu den Einträgen in der domain_realm Sektion der krb5.conf / krb5.ini passen
   * network.negotiate-auth.delegation-uris: 192.168.2.101
   * network.negotiate-auth.trusted-uris: 192.168.2.101
### Chrome
 * https://ping.force.com/Support/PingFederate/Integrations/How-to-configure-supported-browsers-for-Kerberos-NTLM#chrome

### Internet Explorer
 * https://ping.force.com/Support/PingFederate/Integrations/How-to-configure-supported-browsers-for-Kerberos-NTLM#ie

### Safari
 * https://ping.force.com/Support/PingFederate/Integrations/How-to-configure-supported-browsers-for-Kerberos-NTLM#safari

### Hinweis
 * Unter Ubuntu wird trotz Konfiguration das Negotiate ignoriert (oder Firefox ist doch falsch konfiguriert), unter Windows7 in der VirtualBox mit Internet Explorer kommt die Abfrage nach Benutzername/Passwort (sollte eigentlich nicht, wahrscheinlich stimmt der Eintrag in der KDC nicht) und danach wird eine neue Request an den Server gesendet
 * Zugriff auf den Server, der auf dem Host läuft, funktioniert unter Windows in der VirtualBox via der Adresse 10.0.2.2:8080/dashboard (dazu muss NAT und Host-Only aktiv sein)

## SPNEGO Token format
 * https://msdn.microsoft.com/en-us/library/ms995330#http-sso-2_topic1

## SPNEGO im Servlet
 * filter servlet Konfiguration in plugin.xml
 * links
   * http://sourceforge.net/p/spnego/discussion/1003769/thread/59a047e4/
   * http://spnego.sourceforge.net/client_keytab.html
   * http://michael-behrendt.net/blog/2011/01/kerberos-keytab-uberprufen-mit-java-boardmitteln/

 
 * http://www.leischner.inf.fh-bonn-rhein-sieg.de/aa/thesis/ba06kerberos-stojceski.pdf
   * Seite 37: Vergleich von MIT und Heimdal Keberos: Heimdal unterstützt OpenLDAP als Backend (Stand 2006)
   * Seite 48: Die derzeitige SAMBA-Konfiguration soll beibehalten werden. 
Diese unterstützt in der derzeitigen Konfiguration keine Anmeldung über ein nicht-
Microsoft-KDC (z.B. MIT oder Heimdal). Deshalb muss das Kerberos-TGT sowie das 
AFS-Ticket über Zusatzsoftware beschafft werden.


Der Windows Client muss in einer Domäne sein 
 * siehe [Was ist der Unterschied zwischen einer Domäne, einer Arbeitsgruppe und einer Heimnetzgruppe?](http://windows.microsoft.com/de-de/windows7/what-is-the-difference-between-a-domain-a-workgroup-and-a-homegroup)
 * dazu muss Samba auf dem Ubuntu Server installiert sein (ist schon) und dieses konfiguriert werden, dass die Workgroup in der /etc/samba/smb.conf der Workgroup in Windows gleicht: also in unserem Fall: EXAMPLE.COM
 * unter Windows muss man auf Computer (= Arbeitsplatz) -> Eigenschaft -> Computername (Tab) -> Ändern: und dann auf Domäne umschalten und dort EXAMPLE.COM eingeben
 * http://www.tecchannel.de/server/linux/2040285/smb_protokoll_unter_linux_samba_4_als_active_directory_domain_controller/
 * https://help.ubuntu.com/community/Samba/Kerberos
 * https://wiki.samba.org/index.php/Samba_%26_Active_Directory
 * https://help.ubuntu.com/community/ActiveDirectoryWinbindHowto