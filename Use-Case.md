Dieser Abschnitt beschreibt die konkrete Umsetzung eines MLOps Systems für den Projekt Use Case. Zuerst werden theoretische Überlegungen anhand des 
ML Canvas dargestellt. Der praktische Projektteil wird unter System Design und Implementierung skizziert. Die Beschreibung der Daten und der Features verdeutlicht der Abschnitt zum Feature Engineering, während die Ergebnisse des MLOps Systemaufbaus zuletzt dargestellt werden. 

# ML Canvas
Ein ML Canvas dient zur Strukturierung eines Machine Learning Projektes und hilft dabei, die Hauptanforderungen zur Realisierung des Projekts klar zu definieren. Mittelpunkt ist dabei die Value Proposition, welche beschreibt wie ein Nutzen für Kunden generiert wird. Davon ausgehend werden dann die Anforderungen in Bezug auf Training, Vorhersage und Evaluierung an die ML Komponenten genauer spezifiziert.

![MLCanvas](https://github.com/FWissmann/MLOps/assets/29774499/0baef36b-89eb-4c81-8025-396baa26c5ac)

_ML Canvas_

Die Value Proposition unseres Use Cases ist die Vorhersage im laufenden Semester, welcher Studierende "gut" oder "schlecht" am Ende des Semesters abschneiden wird. Damit können voraussichtlich "schlechtere" Studierende bereits während des Semesters zusätzlich gefördert werden. Ultimativ kann sich damit der Notendurchschnitt und damit die Durchfallquote verbessert werden. Alternative Anwendungsmöglichkeiten sind z.B. die gezielte Einteilung von Gruppen. 
Für die Vorhersage verwenden wir ein Regressions-ML-Modell, das die Abschlussnote in dem Modul im Bereich von 1,0 bis 5,0 prognostiziert. Die Datenquelle für das Modell ist die Aktivitäts-Log-Datei der RELAX-Plattform. Für das Modelltraining nutzen wir einmalig echte Daten, bestehend aus der Log-Datei des letzten Semesters und einer separaten Datei mit den Noten der Studierenden. Zusätzlich erhalten wir wöchentlich Echtdaten über den Studienverlauf, anhand derer das Modell angewendet werden soll. 
Um sicherzustellen, dass das ML-Modell weiterhin angemessene Ergebnisse liefert, implementieren wir ein Monitoring-System. Dadurch kann die Leistung des Modells überprüft und gegebenenfalls angepasst werden. Sollte das Modell Fehler zeigen, besteht die Möglichkeit, das Modell zu korrigieren oder ein ganz neues Modell in Produktion zu bringen. 

# System Design und Implementierung
In Anlehnung an das Best Practice Systemdesign ist zunächst der Systemaufbau des Projekt Use Cases darzustellen. Die Implementierung über Docker Container, die Definition von Pipelinekonventionen und Verzeichniskonventionen werden als wesentlichen Implementierungswerkzeuge gesondert beschrieben. 

## Projektdesign
In der nachfolgenden Abbildung ist das projektspezifische MLOps Design dargestellt, anhand dessen die zuvor theoretisch definierten Grundlagen zu den Architekturmustern und Praktiken in der Umsetzung aufgezeigt werden. 

![image](https://github.com/FWissmann/MLOps/assets/105710205/cc5f8dec-1ff8-47d7-854e-7a1c1b9586da)

_MLOps Projektdesign_

Das Projektdesign umfasst ähnliche Komponenten wie das Best Practice Design nach dem Pipes and Filters Architekturmuster und ist untergliedert in einen Experimentier- und Produktionsteil. Es fällt auf, dass am Anfang kein Feature Store steht, sondern ein Data Generator. Die Hauptaufgabe des Data Generators besteht darin, simulierte Daten anhand der Echtdaten zu erstellen. Das Ziel dabei ist es, Datentyp und Format ähnliche, aber nicht identische Daten zu reproduzieren. Mithilfe des Data Generators kann verdeutlicht werden, welche Daten zur Verfügung stehen und wie sie angewendet werden können. Auf diese Weise kann das Feature Engineering begonnen werden, ohne die Echtdaten zu "verbrauchen" und stärkt das Datenverständnis zu Beginn eines Projektes. Die simulierten Daten werden über ein Python-Script generiert, das als Output eine CSV-Datei erzeugt. Die CSV-Datei wird im Anschluss von der zweiten Komponente, der Datenanalyse, aus einem Repository eingelesen, um die Qualität der Daten in einem Data Unit Test zu überprüfen. Hierbei wird das Modul "Great Expectations" verwendet. Wenn die Analyse erfolgreich ist, wird das Ergebnis als Parquet-Datei im Local Repository gespeichert. Diese Schritte werde als Data Engineering umfasst.
Anschließend folgt das Model Engineering. Die ML-Modelle werden nicht manuell generiert, sondern mit der AutoML-Komponente "LudwigAI" automatisch erstellt. LudwigAI testet verschiedene ML-Algorithmen und gibt das am besten passende ML-Modell basierend auf den Inputdaten aus. Im Sinne des Experiment Trackings wird das Modell in der Model Registry gespeichert, wofür das Modul "mlflow" Verwendung findet.
Sobald ein geeignetes Data- und ML-Engineering gefunden ist, wird das ML-Modell in die Produktion gegeben. Im Projekt muss das ML-Modell keinem externen PC zur Verfügung gestellt werden, da sich alle Systemkomponenten auf einer virtuellen Maschine befinden. Der Benutzer kann über eine REST-Schnittstelle auf das bereitgestellte Modell zugreifen und erhält als Output die vorhergesagte Abschlussnote in dem angefragten Modul. Das Serving stellt ebenfalls das Modul LudwigAI zur Verfügung. 
Das Monitoring des Modells erfolgt über das Modul "whylogs", wobei "evidently" als Alternative verwendet werden kann. Die Überprüfung der Werte erfolgt manuell und nicht über fest definierte Schwellenwerte. Wenn eine Anpassung erforderlich ist, muss entweder ein neues Modell ausgewählt, oder ein neues Modell trainiert werden.
Die Handhabung des Versionings von Code, Modellen und Daten ist im Abschnitt [Konventionen](Use-Case#System-Design-und-Implementierung#Konventionen) aufgeschlüsselt. 

## Implementierung mit docker

Für die konkrete Umsetzung des Systems wurde zum großen Teil auf die Technologie Containerizing zurückgegriffen. Container bieten eine Möglichkeit, verschiedene Komponenten auf einem gemeinsamen Host voneinander zu trennen, ohne dabei den Overhead klassischer Virtualisierungstechniken wie virtueller Maschinen zu generieren. 
Es existieren verschiedene Anbieter für Containerizing, im konkreten Fall haben wir uns aufgrund der sehr breiten Unterstützung für docker entschieden. 
Dabei arbeiten wir zum großen Teil mit selbst erstellten Images, welche wir über [.dockerfiles](https://github.com/FWissmann/MLOps/tree/master/dockerfiles) generieren. Dies hat den Vorteil, dass wir zum einen jederzeit in der Lage sind zusätzliche Module in das Image zu installieren und zum anderen den Aufruf eines Skriptes direkt über das dockerfile zu hinterlegen.

![image](https://github.com/FWissmann/MLOps/assets/29774499/7cb1f9c3-38f7-46af-979e-588a9a34654f)


_Übersicht Docker Container_

Wie in der Abbildung "Übersicht Docker Container" zu sehen ist, existieren insgesamt acht Docker Container, wobei davon dauerhaft nur Zwei aktiv sind. Dies ist zum einen der Model Registry Container, zum anderen der Serving Container. Auf diese Beiden muss dauerhaft zugegriffen werden können. 
Die anderen Container werden bei Bedarf gestartet, arbeiten ihre Aufgabe ab, und beenden sich danach wieder.  

## Konventionen
Um die Übersicht über das Projekt zu bewahren, wurden verschiedene Konventionen etabliert. Diese sollen im Folgenden beschrieben werden. 
### Repository
Als Repository wurde von uns ein gemeinsames Github-Repository verwendet, welches öffentlich zugänglich ist. Dies ist unter [Link](https://github.com/FWissmann/MLOps) erreichbar. 
Da es sich bei unseren Trainingsdaten um personenbezogene Daten handelt, müssen diese mit besonderer Vorsicht behandelt werden. Für das Repositoy wurde daher der Grundsatz festgelegt, wonach keine sensitiven Daten öffentlich zugänglich sein dürfen. Um trotzdem eine Versionierung der Daten zu ermöglichen, wurde auf die Nutzung von DVC zurückgegriffen. 

![image](https://github.com/FWissmann/MLOps/assets/29774499/c8d50d73-79f7-4bf4-9f1a-aa696e47f88a)

_UML Klassendiagram für DVC_

DVC ermöglicht die Nutzung eines Remotestorages, wo sensible Daten gespeichert werden und mit einem separaten Passwort geschützt werden können. Wie im Klassendiagramm zu sehen ist, verweist eine mit Git versionierte Datei auf den Remote Storage und ermöglicht so die Versionierung über die üblichen Git-Commits. 

![image](https://github.com/FWissmann/MLOps/assets/29774499/556e9a37-d9cb-41e9-ad18-18521f59fa44)

_Ordnerstruktur_

In der Abbildung Ordnerstruktur ist zum einen unsere gewählte Ordnerstruktur sichtbar, die auf die Trennung von Daten, Konfig-Files, Source-Files, Modellen (MLFlow) und Dokumentation zielt. Zusätzlich ist auch sichtbar, dass die Ordner "data" und "MLFlow" nur über eine .gitkeep Datei in Git existieren, ihr tatsächlicher Inhalt liegt in der DVC-Repository. 
Damit wird die durchgängige Versionierung von Code, Model und Daten ermöglicht.

### Pipeline
Für die Erstellung von Pipelines wurde ebenfalls DVC verwendet, was eine direkte Versionierung nach einem Pipeline-Run ermöglicht. Insgesamt existieren drei verschiedene Pipelines, welche zum Modelltraining mit simulierten Daten, zum Training mit Echtdaten, und zur Nutzung der Echtdaten für Vorhersagen dienen.
Dabei sind alle drei Pipelines möglichst identisch aufgebaut, um die bestmögliche Wiederverwendbarkeit der einzelnen Komponenten zu ermöglichen. 

![image](https://github.com/FWissmann/MLOps/assets/29774499/2c87e013-3aef-491b-a08a-abfac2d41a65)

_Pipeline für Modeltraining mit Echtdaten_

Der prinzipielle Aufbau der Pipeline für das Modeltraining mit Echtdaten findet sich auch bei den anderen Pipelines wieder, es wird immer mit den Rohdaten gestartet, mit dem einzigen Unterschied bei den simulierten Daten, dass hier zunächst der Datengenerator ausgeführt wird. In der Folge werden die Daten mit Great Expectations gecheckt, danach wird ein Feature Engineering durchgeführt bei dem die beiden Rohdaten-Dateien in einer Datei zusammengeführt werden und anschließend wird ein erneuter Daten-Check mit den aufbereiteten Daten durchgeführt. 
Der letzte Schritt ist dann wieder unterschiedlich, beim Modelltraining wird die train-Stage aufgerufen, bei der Vorhersage die Rest-API, welche das jeweils aktuelle Produktionsmodell bereit stellt. Anschließend wird das Ergebnis über whylogs auf die Plattform WhyLabs geloggt.

Bei der Benennung der einzelnen Stages, der Zwischendateien und auch der Docker-Container, wurde auf Einheitlichkeit geachtet, um immer nachvollziehen zu können, um welche Stage oder welche Datei es sich aktuell handelt. Die Feature Engineering Stage für das Training der Echtdaten heißt z.B. data_prep_real während die gleiche Stage für die Vorhersage der Echtdaten data_prep_test heißt. Generiert wird von der Train Stage dann eine Datei namens `02_dataprep_realdata.csv` während die Test Stage `02_dataprep_testdata.csv` erzeugt. Hier ist auch die `02` im Dateinamen sichtbar, welche deutlich macht, dass wir uns aktuell in der 2. Phase der Pipeline befinden. 

Das gleiche Verfahren wurde auch für die Steuerung der Inputs und Outputs der Container verwendet. Diese sind mit Default-Werten vorbelegt, welche aber über Umgebungsvariablen überschrieben werden können. Der Container `dataprep_gx_single` kann z.B. von allen Pipelines verwendet werden, da hier in allen Fällen eine CSV-Datei als Input und ein Parquet-File als Output existiert. Für das Training mit den simulierten Daten erfolgt dann z.B. der Aufruf des Docker Containers auf diese Art: 

`--env DATAPREP_DATA_FILENAME=/app/data/02_dataprep/02_dataprep_simdata.csv --env DATAPREP_GX_DATA_FILENAME=03_dataprep_gx_simdata.parquet dataprep_gx_data:4`

während für die Test Pipeline dieser Aufruf erfolgt:

`--env DATAPREP_DATA_FILENAME=/app/data/02_dataprep/02_dataprep_testdata.csv --env DATAPREP_GX_DATA_FILENAME=03_dataprep_gx_testdata.parquet dataprep_gx_data:4`

Der einzige Unterschied besteht in den anderen Dateinamen, der Rest kann wiederverwendet werden. 

# Feature Engineering
Für diesen Abschnitt werden die Aspekte Datenbeschreibung und Herkunft der Rohdaten aufgezeigt. Des Weiteren wird auf das Feature Engineering eingegangen.

Folgende Features können für die Rohdaten, die reine Log-Datei aus der RELAX Plattform (moodle), aufgelistet werden:

![image](https://github.com/FWissmann/MLOps/assets/105710205/83803212-162a-4016-8217-2d7811c9606a)

_Features der Rohdaten_

In dem Use Case muss zwischen zwei Szenarien unterschieden werden. Es wird eine Datei benötigt, um das ML-Modell zu trainieren. Da die Abschlussnote von 1,0 bis 5,0 vorhergesagt werden soll, muss diese Zielvariable im Trainingsdatensatz enthalten sein. Im zweiten Fall soll die Abschlussnote regelmäßig anhand von z.B. wöchentlich aktualisierten Log-Daten vorhergesagt werden. In diesem Test- und später Produktionsdatensatz darf die Abschlussnote nicht im Datensatz enthalten sein. Dies führt zu der Erkenntnis, dass für die simulierten Daten aus dem Daten Generator eine neue Spalte ‚Abschlussnote‘ anhand der Log-Daten neu zu generieren ist. 

Nach dem Experimentierteil anhand der simulierten Daten stehen für die Prediction anhand der Echtdaten zwei CSV-Inputfiles zur Verfügung, eine Datei enthält die Log-Daten und eine Datei die Abschlussnote gruppiert nach Studierenden (Variable 'Vollständiger Name'). Die Rohdaten werden anonymisiert aus einem zweiten DVC Remote Storage bezogen. Die reine Log-Datei listet alle Log-Einträge auf, wodurch ein Studierender in mehreren Zeilen vorkommen kann. Im Notenfile hingegen kommt jeder Studierende nur einmal vor. In einer Feature Engineering Komponente war es deshalb notwendig, die Log-Daten ebenfalls nach Studierende zu gruppieren und die Anzahl an Log-Einträge je Studierender aufzusummieren. Weiters sind Überlegungen getroffen worden, welche Eigenschaften ein guter Studierender charakterisiert. Mit der Annahme, dass gute Studierende häufig Dateien bearbeiten, über die App und über den Browser, sowie über unterschiedliche Endgeräte (verschiedene IP-Adressen) auf die RELAX-Plattform zugreifen, wird nicht nur die Anzahl an Log-Einträge pro Studierender gezählt, sondern das Vorkommen des Elements 'Datei' in der Spalte 'Komponente', 'ws' und 'web' in der Variablen 'Herkunft', sowie die Anzahl an verschiedenen IP-Adressen. Im Hinblick auf das zweiten Szenario in der Produktion kann der Fall eintreten, dass bei wöchentlicher Aktualisierung der Prediction nur Log-Daten von wenigen Wochen vorliegen, während die Log-Datei beim Modelltraining den Zeitraum des gesamten Semesters umfasst. Um ein Missverständnis in der Interpretierung zu umgehen ist die Anzahl der Log-Einträge je Studierender in zwei Wochen Zeiträume (f1, f2, fn...) aufgeteilt worden. Fehlende Zeiträume in der Log-Datei werden mit dem Mittelwert der Logeinträge aus den vorhandenen Zeiträumen aufgefüllt. 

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

# Ergebnisse des MLOps Systemablaufs
Durch die Kombination der beiden Architekturmuster "Pipes and Filters" und "Repository" als Grundlage sowie den Praktiken von MLOps ist es uns gelungen, ein System zu entwickeln mit dem es möglich ist, Experimente durchzuführen, diese als Modell zu tracken, in die Produktion zu überführen und dieses Produktionsmodell dann zu monitoren.  
Dabei können Experimente beliebig oft wiederholt werden und durch den Einsatz einer Modell Registry miteinander verglichen werden. Auch werden die Daten und der Code, welche für das Experiment verwenden wurden, mithilfe eines Repository versioniert und können so jederzeit wieder zurückgeholt und verwendet werden. 
Durch die Verwendung von DVC ist es auch möglich, wöchentliche Datenupdates ohne Probleme zu integrieren, da dafür dann lediglich einmal die Pipeline neu aufgerufen werden muss und dann automatisch die neuen Daten abgerufen und integriert werden. 
Zusätzlich wurde mit der Verwendung von Whylabs die Voraussetzung für den Einsatz von automatischen Triggern bei Problemen mit der Qualität des Modells geschaffen. Dies ist im Rahmen dieses Projektes nicht passiert, kann aber über diese Plattform ohne Probleme geschehen. 