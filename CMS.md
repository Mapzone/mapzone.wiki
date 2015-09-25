Das CMS auf mapzone.io ist integraler Bestandteil der eigentlichen Software zur Steuerung der Welt :), dem **Controller**. Mit dem CMS werden folgende **Inhalte** verwaltet:

  - **Website** (alle möglichen Texte inklusive Blog, Howtos, etc.)
  - Texte innerhalb der normalen **Programmoberfläche** (Willkommen, Erklärungen etc.)
  - Label in der UI (inklusive **I18N**)

Da alles in einer Software läuft, kann man das alles über einen Weg verwalten, alles hat dasselbe Layout/Design und aus den Texten können einfach Funktionen aufgerufen werden und vice versa.

## Content bearbeiten

Zur Bearbeitung des Contents gibt es eine **WebDAV**-Schnittstelle: http://mapzone.io/webdav/CMS

Diese URL kann ganz normal **gemountet** werden. Die Inhalte des CMS erscheinen dann als Dateien im **Filesystem**. Darüber erfolgt auch die Bearbeitung. Die Texte können Markdown enthalten (siehe unten) und werden deshalb mit \*.md Extension gespeichert. Die verschiedenen **Unterverzeichnisse** bestimmen die Intension des jeweiligen Textes.

  * /frontpage: jedes File ergibt eine Block auf der Frontpage; alphabetisch sortiert
  * /ui: Erklärungstexte und I18N für die UI
  * /howto: ...
  * /blog: ...
  * /images: ...

Um also einen neuen Textblock auf der Frontpage anzulegen, genügt es eine eine neue Datei unter /frontpage anzulegen. Die Sortierung des Dateinamens bestimmt die Sortierung auf der Frontpage. zum Abgucken kann man 1welcome.md verwenden. Fertig.

Man kann die URL auch **direkt im Browser** eingeben. Dann bekommt man eine sehr einfache HTML Oberfläche, mit der es möglich ist den Content direkt im Browser zu verwalten und vor allem Texte zu editieren. Wenn man gerade nicht den eigenen Rechner hat, ist das eine einfache Alternative. In der HTML-Oberfläche ist auch eine kurze Erläuterung zu Markdown im Allgemeinen und speziellen Erweiterungen bei uns.

**Versionen** gibt es im Moment nicht. Auch keine Historie etc. Das können wir später machen. Es existiert nur die aktuelle Version jedes Files. Im Moment auch kein leicht zu restarierendes Back, also seit vorsichtig.

## Markdown

Markdown ist einfach und effektiv. Im Netz gibt es viele Beschreibungen. Für uns hat Markdown den speziellen Vorteil, dass man nicht so leicht verführt wird individuelle Layout/Designs in den Texten zu verwenden, die dann später nur sein schwer zu vereinheitlichen sind. Markdown verwenden wir auch bei der Programmierung der Oberfläche und es wird auch für Features wie Bemerkungen etc. für die Nutzer verwendet.