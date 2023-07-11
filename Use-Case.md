Der Abschnitt beschreibt die konkrete Umsetzung eines MLOps Systems für den Projekt Use Case. Zuerst werden theoretische Überlegungen anhand des 
ML Canvas dargestellt. Der praktische Projektteil wird unter System Design und Implementierung skizziert. Die Beschreibung der Daten und der Features verdeutlicht der Abschnitt zum Feature Engineering, während die Ergebnisse des MLOps Systemaufbaus zuletzt dargestellt werden. 

# ML Canvas
noch offen

# System Design und Implementierung
In Anlehnung an das Best Practice Systemdesign ist zunächst der Systemaufbau des Projekt Use Cases darzustellen. Die Implementierung über Docker Container, die Definition von Pipelinekonventionen und Verzeichniskonventionen, werden als wesentlichen Implementierungswerkzeuge gesondert beschrieben. 

## Projektdesign
In der nachfolgenden Abbildung ist das projektspezifische MLOps Design dargestellt, anhand dessen die zuvor theoretisch definierten Grundlagen zu den Architekturmustern und Praktiken in der Umsetzung aufgezeigt werden. 

![image](https://github.com/FWissmann/MLOps/assets/105710205/cc5f8dec-1ff8-47d7-854e-7a1c1b9586da)

Es umfasst ähnliche Komponenten wie das Best Practice Systemdesign nach dem Pipes and Filters Architekturmuster und ist in einem Experimentier- und Produktionsteil unterteilt. Es fällt auf, dass am Anfang kein Feature Store steht, sondern ein Data Generator. Die Hauptaufgabe des Data Generators besteht darin, simulierte Daten anhand der Echtdaten zu erstellen. Das Ziel dabei ist es, ähnliche, aber nicht identische Daten zu reproduzieren. Dabei wird beispielsweise der gleiche Datentyp und das gleiche Format verwendet. Mithilfe des Data Generators kann verdeutlicht werden, welche Daten zur Verfügung stehen und wie sie angewendet werden können. Auf diese Weise kann das Feature Engineering begonnen werden, ohne die Echtdaten zu "verbrauchen".
Die simulierten Daten werden über ein Python-File generiert und als Output eine CSV-Datei erzeugt. Diese CSV-Datei wird im Anschluss von der zweiten Komponente, der Datenanalyse, aus einem Repository eingelesen, um die Qualität der Daten in einem Data Unit Test zu überprüfen. Hierbei wird das Modul "Great Expectations" verwendet. Wenn die Analyse erfolgreich ist, wird das Ergebnis als Parquet-Datei im Local Repository gespeichert. Diese Schritte werde als Data Engineering umfasst.
Anschließend folgt das Model Engineering. Die ML-Modelle werden nicht manuell generiert, sondern automatisch mithilfe des Moduls "LudwigAI" erstellt. LudwigAI testet verschiedene Algorithmen und gibt das am besten passende ML-Modell basierend auf den Inputdaten aus. Im Sinne des Experiment Trackings wird das Modell in der Model Registry gespeichert, wofür das Modul "mlflow" verwendet wird.
Sobald ein geeignetes Data- und ML-Engineering gefunden wurde, wird das Modell in die Produktion gegeben. Im Projekt bedeutet das nicht, dass das Modell einem externen PC zur Verfügung gestellt werden muss, da sich alle Systemkomponenten auf einer virtuellen Maschine befinden. Der Benutzer kann über eine REST-Schnittstelle auf das bereitgestellte Modell zugreifen und erhält als Output die vorhergesagte Abschlussnote in dem angefragten Modul. Das Serving stellt ebenfalls das Modul LudwigAI zur Verfügung. 
Das Monitoring des Modells erfolgt über das Modul "whylogs", wobei "evidently" als Alternative verwendet werden kann. Die Überprüfung der Werte erfolgt manuell und nicht über fest definierte Schwellenwerte. Wenn eine Anpassung erforderlich ist, muss entweder ein neues Modell ausgewählt oder ein neues Modell trainiert werden.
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
Einen Ausschnitt aus den Beispieldaten ist in der Abbildung zu sehen, anhand dessen die Entwicklung des Daten Generators erfolgt ist.
![image](https://github.com/FWissmann/MLOps/assets/105710205/fb9f0847-af86-4c34-a987-8b64597303ff)

Zusammenfassend können folgende Features der Rohdaten aufgelistet werden:
![image](https://github.com/FWissmann/MLOps/assets/105710205/61598337-3fc9-4170-8c38-ffc34fbcdd46)

Im Allgemeinen muss zwischen zwei Szenarien unterschieden werden. Es wird eine Datei benötigt, um das ML-Modell zu trainieren. Da die Abschlussnote von 1,0 bis 5,0 vorhergesagt werden soll, muss diese Zielvariable im Trainingsdatensatz enthalten sein. Im zweiten Fall soll die Abschlussnote regelmäßig anhand von z.B. wöchentlich aktualisierten Log-Datei vorhergesagt werden. In diesem Test- und später Produktionsdatensatz darf die Abschlussnote nicht im Datensatz enthalten sein. Dies führt zu der Erkenntnis, dass für die simulierten Daten eine neue Spalte ‚Abschlussnote‘ generiert werden muss. 

# Ergebnisse des MLOps Systemablaufs
Reproduzierbarkeit in neuen Verzeichnis
Wiederholen von Experimenten --> Vergleich
Monitoring --> WhyLabs
Übertragung von Experimenten in Produktion
Vorbereitung für wöchentliche Datenupdates erfolgreich