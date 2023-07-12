Der Abschnitt beschreibt die konkrete Umsetzung eines MLOps Systems für den Projekt Use Case. Zuerst werden theoretische Überlegungen anhand des 
ML Canvas dargestellt. Der praktische Projektteil wird unter System Design und Implementierung skizziert. Die Beschreibung der Daten und der Features verdeutlicht der Abschnitt zum Feature Engineering, während die Ergebnisse des MLOps Systemaufbaus zuletzt dargestellt werden. 

# ML Canvas
noch offen

# System Design und Implementierung
In Anlehnung an das Best Practice Systemdesign ist zunächst der Systemaufbau des Projekt Use Cases darzustellen. Die Implementierung über Docker Container, die Definition von Pipelinekonventionen und Verzeichniskonventionen, werden als wesentlichen Implementierungswerkzeuge gesondert beschrieben. 

## Projektdesign
In der nachfolgenden Abbildung ist das projektspezifische MLOps Design dargestellt, anhand dessen die zuvor theoretisch definierten Grundlagen zu den Architekturmustern und Praktiken in der Umsetzung aufgezeigt werden. 

![image](https://github.com/FWissmann/MLOps/assets/105710205/cc5f8dec-1ff8-47d7-854e-7a1c1b9586da)

Das Projekt Systemdesign umfasst ähnliche Komponenten wie das Best Practice Design nach dem Pipes and Filters Architekturmuster und ist untergliedert in einen Experimentier- und Produktionsteil. Es fällt auf, dass am Anfang kein Feature Store steht, sondern ein Data Generator. Die Hauptaufgabe des Data Generators besteht darin, simulierte Daten anhand der Echtdaten zu erstellen. Das Ziel dabei ist es, Datentyp und Format ähnliche, aber nicht identische Daten zu reproduzieren. Mithilfe des Data Generators kann verdeutlicht werden, welche Daten zur Verfügung stehen und wie sie angewendet werden können. Auf diese Weise kann das Feature Engineering begonnen werden, ohne die Echtdaten zu "verbrauchen" und stärkt das Datenverständnis zu Beginn eines Projektes. Die simulierten Daten werden über ein Python-Script generiert, das als Output eine CSV-Datei erzeugt. Die CSV-Datei wird im Anschluss von der zweiten Komponente, der Datenanalyse, aus einem Repository eingelesen, um die Qualität der Daten in einem Data Unit Test zu überprüfen. Hierbei wird das Modul "Great Expectations" verwendet. Wenn die Analyse erfolgreich ist, wird das Ergebnis als Parquet-Datei im Local Repository gespeichert. Diese Schritte werde als Data Engineering umfasst.
Anschließend folgt das Model Engineering. Die ML-Modelle werden nicht manuell generiert, sondern mit der AutoML-Komponente "LudwigAI" automatisch erstellt. LudwigAI testet verschiedene ML-Algorithmen und gibt das am best-passendste ML-Modell basierend auf den Inputdaten aus. Im Sinne des Experiment Trackings wird das Modell in der Model Registry gespeichert, wofür das Modul "mlflow" Verwendung findet.
Sobald ein geeignetes Data- und ML-Engineering gefunden ist, wird das ML-Modell in die Produktion gegeben. Im Projekt muss das ML-Modell keinem externen PC zur Verfügung gestellt werden, da sich alle Systemkomponenten auf einer virtuellen Maschine befinden. Der Benutzer kann über eine REST-Schnittstelle auf das bereitgestellte Modell zugreifen und erhält als Output die vorhergesagte Abschlussnote in dem angefragten Modul. Das Serving stellt ebenfalls das Modul LudwigAI zur Verfügung. 
Das Monitoring des Modells erfolgt über das Modul "whylogs", wobei "evidently" als Alternative verwendet werden kann. Die Überprüfung der Werte erfolgt manuell und nicht über fest definierte Schwellenwerte. Wenn eine Anpassung erforderlich ist, muss entweder ein neues Modell ausgewählt, oder ein neues Modell trainiert werden.
Die Handhabung des Versionings von Code, Modellen und Daten ist im Abschnitt [Konventionen](Use-Case#System-Design-und-Implementierung#Konventionen) aufgeschlüsselt. 

## Implementierung mit docker
Abbildung Präsentation ohne Repos
Beschreibung

## Konventionen

### Pipeline
Namenskonventionen
Schaubild Präsentation

### Verzeichnisse
keine Speicherung sensitive Daten in Github
Ordnerstruktur
Abbildung + UML Klassendiagramm

# Feature Engineering
Für diesen Abschnitt werden die Aspekte Datenbeschreibung und Herkunft der Rohdaten beschrieben. Des Weiteren wird auf das Feature Engineering und die Data Analysis eingegangen.

Folgende Features können für die Rohdaten, die reine Log-Datei aus der RELAX Plattform (moodle), aufgelistet werden:
![image](https://github.com/FWissmann/MLOps/assets/105710205/83803212-162a-4016-8217-2d7811c9606a)

In dem Use Case muss zwischen zwei Szenarien unterschieden werden. Es wird eine Datei benötigt, um das ML-Modell zu trainieren. Da die Abschlussnote von 1,0 bis 5,0 vorhergesagt werden soll, muss diese Zielvariable im Trainingsdatensatz enthalten sein. Im zweiten Fall soll die Abschlussnote regelmäßig anhand von z.B. wöchentlich aktualisierten Log-Datei vorhergesagt werden. In diesem Test- und später Produktionsdatensatz darf die Abschlussnote nicht im Datensatz enthalten sein. Dies führt zu der Erkenntnis, dass für die simulierten Daten aus dem Daten Generator eine neue Spalte ‚Abschlussnote‘ zu generieren ist. 

[unvollständig]

# Ergebnisse des MLOps Systemablaufs
Reproduzierbarkeit in neuen Verzeichnis
Wiederholen von Experimenten --> Vergleich
Monitoring --> WhyLabs
Übertragung von Experimenten in Produktion
Vorbereitung für wöchentliche Datenupdates erfolgreich