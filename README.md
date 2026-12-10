# SmartCoffee

SmartCoffee ist ein Java-Schulprojekt, das einen Kaffeeautomaten als lokale Swing-Anwendung simuliert. Über die Oberfläche lassen sich Münzen einwerfen und sechs Getränke auswählen. Die Anwendung berechnet Wechselgeld anhand des Münzbestands und speichert Bestellungen, Zahlungen und Münzbestand in SQLite.

## Lokal starten

Voraussetzungen sind ein JDK ab Version 17, Maven und eine grafische Desktop-Umgebung.

```bash
git clone https://github.com/Voyeger12/SmartCoffee.git
cd SmartCoffee
mvn compile exec:java
```

Maven lädt den SQLite-JDBC-Treiber aus der [`pom.xml`](pom.xml) selbst. Die Anwendung legt `smartcoffee.db` im aktuellen Arbeitsverzeichnis an und erstellt beim Start fehlende Tabellen. Für einen Versuch mit frischen Daten reicht es, die Datei zu löschen.

## Aufbau

| Datei | Aufgabe |
| --- | --- |
| [`Main.java`](src/main/java/de/gfn/coffee/Main.java) | Startet das Swing-Fenster auf dem Event Dispatch Thread. |
| [`SmartCoffeeGUI.java`](src/main/java/de/gfn/coffee/SmartCoffeeGUI.java) | Getränkewahl, Münzeinwurf, Fortschrittsanzeige und Wartungsdialog. |
| [`Kaffeeautomat.java`](src/main/java/de/gfn/coffee/Kaffeeautomat.java) | Prüft Zutaten und Gerätezustand und verarbeitet die Bestellung. |
| [`Muenzwechsler.java`](src/main/java/de/gfn/coffee/Muenzwechsler.java) | Verwaltet Guthaben und Münzbestand und berechnet die Rückgabe. |
| [`DatabaseManager.java`](src/main/java/de/gfn/coffee/DatabaseManager.java) | Legt die SQLite-Tabellen an und verwaltet Bestellungen, Zahlungen und Münzbestand über JDBC. |

## Manuell prüfen

Einen Espresso für 80 Cent zunächst mit zu wenig Guthaben auswählen und auf die Meldung achten. Anschließend auf insgesamt 1 Euro ergänzen und erneut bestellen. Bei vorhandenem Wechselgeld sollte die Anwendung 20 Cent Rückgabe anzeigen. Nach einem Neustart sollte der Zähler die gespeicherte Bestellung weiter berücksichtigen. Im Repository liegen keine automatisierten Tests.
