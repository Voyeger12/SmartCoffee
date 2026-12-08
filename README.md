# SmartCoffee

SmartCoffee ist ein Java-Schulprojekt, das einen Kaffeeautomaten als lokale Swing-Anwendung simuliert. Über die Oberfläche lassen sich Münzen einwerfen und sechs Getränke auswählen. Die Anwendung berechnet Wechselgeld anhand des Münzbestands und speichert Bestellungen, Zahlungen und Münzbestand in SQLite.

## Lokal starten

Voraussetzungen sind ein JDK ab Version 17 und eine grafische Desktop-Umgebung.

```bash
git clone https://github.com/Voyeger12/SmartCoffee.git
cd SmartCoffee
```

Im Projektordner einen Unterordner `lib` anlegen und [`sqlite-jdbc-3.42.0.0.jar`](https://repo.maven.apache.org/maven2/org/xerial/sqlite-jdbc/3.42.0.0/sqlite-jdbc-3.42.0.0.jar) dort ablegen. Die Version entspricht der Abhängigkeit in der [`pom.xml`](pom.xml). Die Java-Dateien liegen im Klon direkt im Projektordner, daher werden sie hier mit `javac` kompiliert. Das enthaltene [Projektarchiv](Smart%20Coffee%20%282%29.zip) enthält zusätzlich die Maven-Verzeichnisstruktur mit `src/main/java`.

```bash
javac --release 17 -encoding UTF-8 -d out Main.java SmartCoffeeGUI.java Kaffeeautomat.java Muenzwechsler.java DatabaseManager.java
```

**Windows**

```powershell
java -cp "out;lib/sqlite-jdbc-3.42.0.0.jar" de.gfn.coffee.Main
```

**macOS/Linux**

```bash
java -cp "out:lib/sqlite-jdbc-3.42.0.0.jar" de.gfn.coffee.Main
```

Die Anwendung verwendet `smartcoffee.db` im aktuellen Arbeitsverzeichnis. Beim Start legt sie fehlende Tabellen an. Für einen Versuch mit frischen Daten lässt sich die Anwendung aus einem separaten Arbeitsverzeichnis mit absoluten Klassenpfaden starten.

## Aufbau

| Datei | Aufgabe |
| --- | --- |
| [`Main.java`](Main.java) | Startet das Swing-Fenster auf dem Event Dispatch Thread. |
| [`SmartCoffeeGUI.java`](SmartCoffeeGUI.java) | Getränkewahl, Münzeinwurf, Fortschrittsanzeige und Wartungsdialog. |
| [`Kaffeeautomat.java`](Kaffeeautomat.java) | Prüft Zutaten und Gerätezustand und verarbeitet die Bestellung. |
| [`Muenzwechsler.java`](Muenzwechsler.java) | Verwaltet Guthaben und Münzbestand und berechnet die Rückgabe. |
| [`DatabaseManager.java`](DatabaseManager.java) | Legt die SQLite-Tabellen an und verwaltet Bestellungen, Zahlungen und Münzbestand über JDBC. |

## Manuell prüfen

Einen Espresso für 80 Cent zunächst mit zu wenig Guthaben auswählen und auf die Meldung achten. Anschließend auf insgesamt 1 Euro ergänzen und erneut bestellen. Bei vorhandenem Wechselgeld sollte die Anwendung 20 Cent Rückgabe anzeigen. Nach einem Neustart sollte der Zähler die gespeicherte Bestellung weiter berücksichtigen. Im Repository liegen keine automatisierten Tests.
