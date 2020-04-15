C:\Program Files (x86)\Graphviz2.38\bin\

plantuml plugin


# Setup der Entwicklungsumgebung

Die folgenden Tools werden empfohlen:

* Git
* JDK
* Maven
* IntelliJ Community

Optionale Tools:

* Postman
* Graphviz / Plant-UML Plugin


## GIT 

* Download [64-bit Git for Windows](https://git-scm.com/download/win)
* Setup durchführen

## JDK

Oracle JDK 11 noch nicht auf dem Laufwerk
Download von Oracle erfordert Registrierung
* Installer ausführen
* Setzen der folgenden Systemumgebungsvariablen
  * path (binary Pfad der Java-Installation)
  * java_home (main path of java installation)
* Installation prüfen in cmd-Shell durch `javac --version`

## MAVEN

* [Download von Apache](https://maven.apache.org/download.cgi)
* [Infos von Apache](https://maven.apache.org/guides/getting-started/windows-prerequisites.html)
* Geeignete Maven Version liegt auf dem Software-Pool `W:\SoftwarePoolEntwicklung\Java\Maven`
* Mindestens Maven 3.3 benoetigt
* Ein JDK 1.7 oder höher muss installiert sein, ggf prüfen mit cmd / `javac --version`
* Maven unzippen und an geeigneten Ort verschieben (z.B. `C:\Programme`)
* Umgebungsvariable PATH um binary path der Installation ergänzen
* Intstallation prüfen in der Shell mit `mvn -v`

Maven wurde beim Zugriff auf Maven Central (https://mvnrepository.com/) lange durch den Zscaler blockiert. Hinweise zur Behebung siehe Guru. Es scheint mittlerweile eine generelle Lösung zu geben, einfach mal versuchen, ob auf maven central zugegriffen werden kann.

## IDE: IntelliJ

Für die Entwicklung von Spring ist IntelliJ Community geeignet, für JEE-Anwendungen wird die kostenpflichtige Ultimate benötigt.

* Google-Suche "IntelliJ Download" 
* Installation Community-Edition
* Auswahl-Fragen während der Installation
  * Options
     * Add Folder as Project" auswählen, andere Auswahlen nach belieben
  * Plugins auswählen, empfohlen sind die folgenden Plugins. Später leicht zu ändern
     * Maven
     * JUnit 
  * Farbschema (dunkel / hell) nach Belieben, später leicht änderbar
  
## IDE: Spring-Tool-Suite 4

Eine Eclipse-basierte Alternative für die Spring-Entwicklung ist die "Spring-Tool-Suite" ([STS](https://spring.io/tools#main))


## Postman

[Download page](https://www.postman.com/downloads/)