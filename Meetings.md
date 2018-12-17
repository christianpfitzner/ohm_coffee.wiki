Overview of the main contents of the weekly meeting and other documents

## Meeting Dec 12, 2018
* Lukas:
* Simon: 
* Daniel: Grundlegendes Problem (ROS) behoben, da das falsche Workspace gebaut wurde (wollte Parameter des amcl erst auf meinen Lapopt ändern/optimieren und dann erst am Coffeebot)
* Angelika: Lukas Node für Publisher/Subscriber Koordination schreiben 

#### Zielsetzung bis zum 19.12.2018
* Lukas:
* Simon:
* Daniel: amcl launch optimieren/bearbeiten und testen mit RViz
* Angelika: Mehr Infos zur App , evtl Dynamisch neu benutzer hinzufügen 

## Meeting Dec 05, 2018
* Lukas: Publisher und Subscriber in ohm_coffee geschrieben
* Simon: 
* Daniel: amcl launch optimieren/bearbeiten
* Angelika: Publisher und Subscriber in ohm_coffee geschrieben

#### Zielsetzung bis zum 12.12.2018
* Lukas: Node für Publisher/Subscriber Koordinaten schreiben 
* Simon: Vermeidung von Kollisionen 
* Daniel: amcl launch optimieren/bearbeiten
* Angelika: App zusätzliche Informationen, Lukas Node für Publisher/Subscriber Koordination schreiben 


## Meeting Nov 28, 2018
* Lukas: Yaml file erstellt mit Navigationsdaten
* Simon: Hardware läuft, Versorgung passt
* Daniel: Grundlegende Navigations Tutorials
* Angelika: neuer Server über Linux direkt

#### Zielsetzung bis zum 05.12.2018
* Lukas:verknüpfung der Android-ID mit Navigationsdaten 
* Simon: Map vom Labor erstellen 
* Daniel: amcl launch optimieren/bearbeiten  
* Angelika: Knoten ROS erstellen und FIFO file erstellen

## Meeting Nov 21, 2018
* Lukas: Auf Arvis mit Maus Koordinaten eingeben und fährt hin
* Simon: neu Gazebo aufgespielt
* Daniel: 
* Angelika:Kommunikation mit NetBeans erstellt, Textfile speicher Nachricht, MAC-Adresse kann nicht ausgelesen werden, Android-Id

#### Zielsetzung bis zum 28.11.2018
* Lukas: Kubuki soll fahren 
* Simon: Kubuki soll fahren 
* Daniel:  Kubuki soll fahren 
* Angelika: NetBeans aufs Board, Rosknoten erstellen  

## Meeting Nov 14, 2018
* Lukas: Kubuki kann mit dem Controller gesteuert werden
* Simon:  Board neu aufgesetzt, Sorce für Kamera auf Board installiert
* Daniel: Lokalisierung in Gazebo
* Angelika: App Button und Layout erstellt

#### Zielsetzung bis zum 21.11.2018
* Lukas: Navigation bekannte Karte von A nach B 
* Simon: Board auf Kubuki befestigen, Map erstellen 
* Daniel: Lokalisierung in Gazebo
* Angelika: Netzwerk kommunikation Android informieren. Login oder HandyID. oder MAC Adresse. Feste Position vom schreibtisch, Butto Sprache und Bild Copyright

## Meeting Nov 06, 2018
* Board platt machen, da Kernel nicht funktioniert, neu aufsetzten
* Angelika: Fehlerbehebung bei Android Studio
* Lukas: Tutorials bearbeitet
* Benutzer werden feste Positionen am Schreibtische zugewiesen zugewiesen
* Ssh wurde installiert mit ssh nvidia@141.75.135.216 und Passwort
* Zugang zu zwei Computern mit Account erstellt
* **top** wie Task-Manager 
* **scp** was soll kopiert werden (z.B. .txt) wohin --> nvidia@141.75.135.216:~/ Passwort wieder eingeben

#### Zielsetzung bis zum 14.11.2018
* Lukas: Board neu aufsetzten
* Angelika: Button und Layout App
* Daniel: Lokalisierung in Gazebo integrieren
* Simon: Bilddaten in RVIS einlesen

## Meeting Oct 31, 2018
* Lukas: Kubuki mit Controller läuft
* Simon: Kamera läuft, zeigt erste Bilder
* Daniel: Gazebo weiter bearbeiten
* Angelika: Bilder in App eingefügt, Doku gemacht
* zwei Links von Christian für GitHub [GitHub Einführung](https://rogerdudler.github.io/git-guide/index.de.html) und SHH Link [SHH](https://ubuntuforums.org/showthread.php?t=1656263)

#### Zielsetzung bis zum 6.11.2018
* Angelika: App aufs Handy laden, Konzept für ohm_coffee App machen
* Daniel: wie letzte Woche (Vortrag in der nächsten Woche im Projektseminar)
* Simon: Bilddaten analysieren und die Kamera auf Herz und Nieren testen 
* Lukas: Simulation um die Kamera zu erweitern, um von den tf-Daten ausgehend die Navigation in Angriff zu nehmen
* Überlegung Kaffeemaschine
* Christian: Ubuntu für die Arbeitsgruppe eingerichtet

## Meeting Oct 24, 2018
* Lukas: Probleme bei der Steuerung vom Kubuci mit Controller
* Simon: virtuelle Maschine unterstützt Realsense (Kamera) nicht
*  Daniel: Gazebo eingerichtet
*  ROS-Knoten: Die Daten (Sensordaten) vom Controller werden übersetzt in geometrische Daten, damit die Turtlesim per Controller läuft
* Im Borad heißt der Ordner ohm_coffee

#### Zielsetzung bis zum 31.10.2018
* 10 min Kurs GitHub und SSH
* Angelika: weitere Schritte in Android Studio und  "Installation" von Android Studio in Wiki beschreiben
* Daniel: weitere Schritte mit Gazebo 
* Simon: weiter mit Realsense 
* Lukas: cmd topic über launchfile änderbar machen
* Überlegung Kaffeemaschine
* Christian: Ubuntu für die Arbeitsgruppe eingerichtet
## Meeting Oct 17, 2018
* Zeit und Besprechungen in Wiki
* eine andere Kaffeemaschine bestellen, da alte zu schwer und zu viel Leistung braucht
* Kamera wurde an Simon übergeben
* Odometrie Thema hat Daniel erhalten 

#### Zielsetzung bis zum 24.10.2018
* Simon: Kamera in Betrieb nehmen, GitHub
* Daniel: Odometrie mit ROS Knoten 
* Lukas: Kubuci mit Controller (PS3) ansteuern
* Angelika: Android Studio in betrieb nehmen und "Hello World"

## Meeting Oct 10, 2018
Ziel des Projektes: Kaffee sollte beim Besteller ankommen (autonomes fahren)
#### Dokumentation: 
* Google Drive (Lukas)
* GitHub (Englisch) -> Account (Christian)
* Probleme beschreiben und erklären
* Wiki Seite (koordiniert durch …)
* Softwarevisualisierung ???
#### Organisation:
* Wöchentliches Treffen 11:30 KA 640
* Roboter Kobuki Übergabe am 12.10.2018
* DC/AC Wandler evtl. bestellen
* Leistung der Kaffeemaschine überprüfen evtl. Akku bestellen
* Evtl. neue Kaffeemaschine
#### Themenaufteilung:
* Navigation (Antrieb, …) -> Lukas 
* Lokalisierung (Laserscanner, Kamera, …) -> Simon
* Usability (App, WLAN, Sprachsteuerung, …) -> Angelika
* Tegra2Board -> alle
* Bildverarbeitung (Software, …) -> Daniel 
* Projektmanagement 
* Hardware (Kaffeemaschine, Akku, …) -> Simon (Recherche) ???
#### Zielsetzung bis 17.10.2018
* Zeitplan (Abgabe 17.10.2018)
* Strukturplan (Abgabe 17.10.2018)
* Schließberechtigung (17.10.2018) Christian

