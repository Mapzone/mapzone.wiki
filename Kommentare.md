# Kommentare: Code, Commits, Pull-Requests

Bei jeder Kommunikation oder Dokumentation innerhalb einer Teamarbeit sollte man sich fragen: 

  **Welche Info braucht der andere an dieser Stelle tatsächlich, um gut arbeiten zu können?**

Diese Frage und die ehrliche Antwort darauf hilft ungemein beim Schreiben von **Kommentaren**. Es ist vollkommen egal wie lang oder kurz ein Kommentar ist oder ob er ungewöhnlich ist oder sonstwas. Einzig und allein der Effekt ist wichtig. Und der Effekt von Kommunikation sollte Informationsübertragung sein. Und in einem Projekt sollten diese Information "den anderen" und das gesamte Projekt voran bringen. Nur das zählt! alles andere ist vertane Zeit und verschwendete Ressourcen.

Die **grundlagende Form eines Commit-Kommentars** ist:

```text
#5: Data import UI and simple shapefile (http://github.com/Polymap4/polymap4-p4/issues/issue/5)

  - PipelineProcessorSite: make incubator available to processor 
  - currently used for FeatureRenderProcessor
  - this should be checked later
```

Zuerst die Referenz auf das Ticket, dann eine Zeile frei (fakultativ:), dann eine nähere Erläuterung.

Bei der **Erläuterung** ist es sehr wichtig in welchem **Kontext** man sich gerade bewegt. Wenn das Ticket alles wichtige enthält und der Commit exakt das umsetzt, dann reicht eben genau dieser Hinweis. Es muss mehr erläutert werden:

  * je **weiter weg** man sich vom Ticket befindet
  * die Zusammenhänge **größer und weitläufiger** werden
  * die Dinge **generell komplex** sind

**Weit weg** und **größer und weitläufiger** bezieht sich auf den semantischen Kontext des Codes oder Konzeptes. Eine Klasse mit 100 Zeilen Code, die genau eine Azfgabe erfüllt, braucht villeicht nur eine Zeile Beschreibung, fertig. Der Code ist die Beschreibung. Wenn sich ein Konzept aber über Packages und Module und Plugins erstreckt und komplexe Dinge, wie zeitliche Abhängigkeiten enthält, dann sind 100 Zeilen vielleicht gerade genug.

  **Welche Info braucht der andere an dieser Stelle tatsächlich, um gut arbeiten zu können?**

Grundsätzlich beantwortet ein **Kommentar** folgende Fragen:

  * Wie war die Ausgangssituation?
  * Was spezifisch wurde gemacht, um in dieser Situation das Ziel zu erreichen?
  * Wie ist jetzt/danach die Situation?

Diese Form sollte auch beim Schreiben von Ticket-Beschreibungen verwendet werden. Nur das dabei als zweites ein Konzept oder ein eben ein Konjunktiv steht.

Und nochmal:

  **Welche Info braucht der andere an dieser Stelle tatsächlich, um gut arbeiten zu können?**
