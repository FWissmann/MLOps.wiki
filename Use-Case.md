Der Abschnitt beschreibt die konkrete Umsetzung eines MLOps Systems für den Projekt Use Case. Zuerst werden theoretische Überlegungen anhand des 
ML Canvas dargestellt. Der praktische Projektteil wird unter System Design und Implementierung skizziert. Die Beschreibung der Daten und der Features verdeutlicht der Abschnitt zum Feature Engineering, während die Ergebnisse des MLOps Systemaufbaus zuletzt dargestellt werden. 

# ML Canvas
Ein ML Canvas dient zur Strukturierung eines Machine Learning Projektes und hilft dabei, die Hauptanforderungen zur Realisierung des Projekts klar zu definieren. Mittelpunkt ist dabei die Value Proposition, welche beschreibt wie ein Value für Kunden generiert wird. Davon ausgehend werden dann die Anforderungen in Bezug auf Training, Vorhersage und Evaluierung an die ML Komponenten genauer spezifiziert.
![MLCanvas](https://github.com/FWissmann/MLOps/assets/29774499/0baef36b-89eb-4c81-8025-396baa26c5ac)
Für die Vorhersage verwenden wir ein Regressions-ML-Modell, das die Abschlussnote in dem Modul im Bereich von 1,0 bis 5,0 prognostiziert. Die Datenquelle für das Modell ist die Aktivitäts-Log-Datei der RELAX-Plattform. Für das Modelltraining nutzen wir einmalig echte Daten, bestehend aus der Log-Datei des letzten Semesters und einer separaten Datei mit den Noten der Studierenden. Zusätzlich erhalten wir wöchentlich Echtdaten über den Studienverlauf, anhand derer das Modell angewendet werden soll. 
Um sicherzustellen, dass das ML-Modell weiterhin angemessene Ergebnisse liefert, implementieren wir ein Monitoring-System. Dadurch kann die Leistung des Modells überprüft und gegebenenfalls angepasst werden. Sollte das Modell Fehler zeigen, besteht die Möglichkeit, das Modell zu korrigieren oder ein ganz neues Modell in Produktion zu bringen.

# System Design und Implementierung
In Anlehnung an das Best Practice Systemdesign ist zunächst der Systemaufbau des Projekt Use Cases darzustellen. Die Implementierung über Docker Container, die Definition von Pipelinekonventionen und Verzeichniskonventionen, werden als wesentlichen Implementierungswerkzeuge gesondert beschrieben. 

## Projektdesign
In der nachfolgenden Abbildung ist das projektspezifische MLOps Design dargestellt, anhand dessen die zuvor theoretisch definierten Grundlagen zu den Architekturmustern und Praktiken in der Umsetzung aufgezeigt werden. 

![image](https://github.com/FWissmann/MLOps/assets/105710205/cc5f8dec-1ff8-47d7-854e-7a1c1b9586da)

_MLOps Projektdesign_

Das Projekt Systemdesign umfasst ähnliche Komponenten wie das Best Practice Design nach dem Pipes and Filters Architekturmuster und ist untergliedert in einen Experimentier- und Produktionsteil. Es fällt auf, dass am Anfang kein Feature Store steht, sondern ein Data Generator. Die Hauptaufgabe des Data Generators besteht darin, simulierte Daten anhand der Echtdaten zu erstellen. Das Ziel dabei ist es, Datentyp und Format ähnliche, aber nicht identische Daten zu reproduzieren. Mithilfe des Data Generators kann verdeutlicht werden, welche Daten zur Verfügung stehen und wie sie angewendet werden können. Auf diese Weise kann das Feature Engineering begonnen werden, ohne die Echtdaten zu "verbrauchen" und stärkt das Datenverständnis zu Beginn eines Projektes. Die simulierten Daten werden über ein Python-Script generiert, das als Output eine CSV-Datei erzeugt. Die CSV-Datei wird im Anschluss von der zweiten Komponente, der Datenanalyse, aus einem Repository eingelesen, um die Qualität der Daten in einem Data Unit Test zu überprüfen. Hierbei wird das Modul "Great Expectations" verwendet. Wenn die Analyse erfolgreich ist, wird das Ergebnis als Parquet-Datei im Local Repository gespeichert. Diese Schritte werde als Data Engineering umfasst.
Anschließend folgt das Model Engineering. Die ML-Modelle werden nicht manuell generiert, sondern mit der AutoML-Komponente "LudwigAI" automatisch erstellt. LudwigAI testet verschiedene ML-Algorithmen und gibt das am best-passendste ML-Modell basierend auf den Inputdaten aus. Im Sinne des Experiment Trackings wird das Modell in der Model Registry gespeichert, wofür das Modul "mlflow" Verwendung findet.
Sobald ein geeignetes Data- und ML-Engineering gefunden ist, wird das ML-Modell in die Produktion gegeben. Im Projekt muss das ML-Modell keinem externen PC zur Verfügung gestellt werden, da sich alle Systemkomponenten auf einer virtuellen Maschine befinden. Der Benutzer kann über eine REST-Schnittstelle auf das bereitgestellte Modell zugreifen und erhält als Output die vorhergesagte Abschlussnote in dem angefragten Modul. Das Serving stellt ebenfalls das Modul LudwigAI zur Verfügung. 
Das Monitoring des Modells erfolgt über das Modul "whylogs", wobei "evidently" als Alternative verwendet werden kann. Die Überprüfung der Werte erfolgt manuell und nicht über fest definierte Schwellenwerte. Wenn eine Anpassung erforderlich ist, muss entweder ein neues Modell ausgewählt, oder ein neues Modell trainiert werden.
Die Handhabung des Versionings von Code, Modellen und Daten ist im Abschnitt [Konventionen](Use-Case#System-Design-und-Implementierung#Konventionen) aufgeschlüsselt. 

## Implementierung mit docker
- Aufbau eines gekapselten Systems – darstellen welche tools einen eigenen docker container haben 

- Jeder Container bei uns ein ‚Filter‘ ?  

## Konventionen

- Pipeline, Versioning, sensitive Daten… 

- Versioning von Code, Model, Daten  

- Verweis auf GitHub Verzeichnis  

### Pipeline
Namenskonventionen
Schaubild Präsentation

### Verzeichnisse
keine Speicherung sensitive Daten in Github
Ordnerstruktur
Abbildung + UML Klassendiagramm

# Feature Engineering
Für diesen Abschnitt werden die Aspekte Datenbeschreibung und Herkunft der Rohdaten aufgezeigt. Des Weiteren wird auf das Feature Engineering eingegangen.

Folgende Features können für die Rohdaten, die reine Log-Datei aus der RELAX Plattform (moodle), aufgelistet werden:

![image](https://github.com/FWissmann/MLOps/assets/105710205/83803212-162a-4016-8217-2d7811c9606a)

_Features der Rohdaten_

In dem Use Case muss zwischen zwei Szenarien unterschieden werden. Es wird eine Datei benötigt, um das ML-Modell zu trainieren. Da die Abschlussnote von 1,0 bis 5,0 vorhergesagt werden soll, muss diese Zielvariable im Trainingsdatensatz enthalten sein. Im zweiten Fall soll die Abschlussnote regelmäßig anhand von z.B. wöchentlich aktualisierten Log-Daten vorhergesagt werden. In diesem Test- und später Produktionsdatensatz darf die Abschlussnote nicht im Datensatz enthalten sein. Dies führt zu der Erkenntnis, dass für die simulierten Daten aus dem Daten Generator eine neue Spalte ‚Abschlussnote‘ anhand der Log-Daten neu zu generieren ist. 

Nach dem Experimentierteil anhand der simulierten Daten stehen für die Prediction anhand der Echtdaten zwei CSV-Inputfiles zur Verfügung, eine Datei enthält die Log-Daten und eine Datei die Abschlussnote gruppiert nach Studierenden (Variable 'Vollständiger Name'). Die reine Log-Datei listet alle Log-Einträge auf, wodurch ein Studierender in mehreren Zeilen vorkommen kann. Im Notenfile hingegen kommt jeder Studierende nur einmal vor. In einer Feature Engineering Komponente war es deshalb notwendig, die Log-Daten ebenfalls nach Studierende zu gruppieren und die Anzahl an Log-Einträge je Studierender aufzusummieren. Weiters sind Überlegungen getroffen worden, welche Eigenschaften ein guter Studierender charakterisiert. Mit der Annahme, dass gute Studierende häufig Dateien bearbeiten, über die App und über den Browser, sowie über unterschiedliche Endgeräte (verschiedene IP-Adressen) auf die RELAX-Plattform zugreifen, wird nicht nur die Anzahl an Log-Einträge pro Studierender gezählt, sondern das Vorkommen des Elements 'Datei' in der Spalte 'Komponente', 'ws' und 'web' in der Variablen 'Herkunft', sowie die Anzahl an verschiedenen IP-Adressen. Im Hinblick auf das zweiten Szenario in der Produktion kann der Fall eintreten, dass bei wöchentlicher Aktualisierung der Prediction nur Log-Daten von wenigen Wochen vorliegen, während die Log-Datei beim Modelltraining den Zeitraum des gesamten Semesters umfasst. Um ein Missverständnis in der Interpretierung zu umgehen ist die Anzahl der Log-Einträge je Studierender in zwei Wochen Zeiträume (f1, f2, fn...) aufgeteilt worden. Fehlende Zeiträume in der Log-Datei werden mit dem Mittelwert der Logeinträge aus den vorhandenen Zeiträumen aufgefüllt. 

Die erste Abbildung zeigt einen Abschnitt einer unbearbeiteten Log-Datei. Die zweite Abbildung zeigt das Notenfile, während die dritte Abbildung das neu generierte Dataframe aufzeigt, welches der AutoML-Komponente übergeben wird.

![image](https://github.com/FWissmann/MLOps/assets/105710205/dbbe8a2b-98f9-4113-987b-5de724ce5e21)

_Ausschnitt aus der Log-Datei (Echtdaten)_

![image](https://github.com/FWissmann/MLOps/assets/105710205/149ef76d-4c11-4ddc-8067-7b6b09fef1ba)

_Ausschnitt aus dem Notenfile (Echtdaten)_

![image](https://github.com/FWissmann/MLOps/assets/105710205/10963557-2ea3-41c2-8e3c-ecfac9f7e5d2)
_Ausschnitt aus dem Dataframe nach dem Feature Engineering Teil 1_

![image](https://github.com/FWissmann/MLOps/assets/105710205/83ebba6d-6c73-4833-a512-47f140a2ca57)

_Ausschnitt aus dem Dataframe nach dem Feature Engineering Teil 2_


Nach näherer Betrachtung des Notenfiles fällt auf, dass für rund 1/3 der Studierende keine Abschlussnote zugeordnet ist.
Es wird angenommen, dass diese Studierende das Modul in diesem Semester nicht abgeschlossen haben, weshalb fehlende Werte mit 
der Note 5.0 aufgefüllt werden.

# Ergebnisse des MLOps Systemablaufs, 
Reproduzierbarkeit in neuen Verzeichnis
Wiederholen von Experimenten --> Vergleich
Monitoring --> WhyLabs
Übertragung von Experimenten in Produktion
Vorbereitung für wöchentliche Datenupdates erfolgreich

Ergebnisse: was kann man erreichen - nicht drauf anlegen was ist das Beste - ja, Architektur fkt. In dem Sinne Datenupdates, Pipeline kann man neu starten - wenn keine neue daten hat man Simulation - Monitoring kann man Abweichungen zeigen 1x sim data Ergebnis, i1x vergleich real data - abw. Durch whylogs erkannt, deshalb neu trainiert > im Bezug MLOps Mechanik - neues Modell einbetten 
