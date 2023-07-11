Im nachfolgenden Abschnitt werden wichtige Architekturmuster in der MLOps Systemarchitektur aufgezeigt und anschließend anhand der Best Practice Systemarchitektur für MLOps Systemen verdeutlicht. 

# Wichtige Architekturmuster
Die Architekturmuster Pipes and Filters und Repository sind wesentlich für die MLOps Systemarchitektur, weshalb die Grundlagen zu den zwei Architekturmuster wiederholt werden. 

## Pipes and Filters
Pipes and Filters findet als Architekturmuster in Systemen zur Verarbeitung und Umwandlung von Eingabedaten Anwendung. Es teilt die Systemaufgaben auf in Verarbeitungsstufen, sog. Filter, die durch Datenflüsse, sog. Pipes, verbunden sind. Die Serienschaltung von mehreren Filtern wird als Pipeline bezeichnet. Durch die sehr starke Entkopplung der Verarbeitungsstufen können Anpassungen wie ein Austausch oder eine Erweiterung von Komponenten mit geringem Aufwand realisiert werden. Einzelne Zustände werden explizit gespeichert und können bei einem fehlerbehafteten Zustand einfach wiederhergestellt werden.  Die Abbildung visualisiert den Aufbau einer Pipeline unter Benennung der Datenquelle (Input) und der Ausgabe (Datensenke).
![image](https://github.com/FWissmann/MLOps/assets/105710205/07b98fe7-24ad-4179-ac7d-d73f04bb0e36)

## Repository
In Zusammenarbeit mit dem Architekturmuster Pipes and Filters können Repositories die Entkopplung von Verarbeitungsschritten weiter verstärken. Das Architekturmuster setzt an der Idee an, Verarbeitungsschritte nicht über eine Kontrollflusssteuerung, sondern über gemeinsam genutzte Daten zu koppeln.  Die Integration von Repositories zur losen Kopplung verdeutlicht abschließend die nachstehende Abbildung.

![image](https://github.com/FWissmann/MLOps/assets/105710205/b423bc78-80aa-47de-af5c-d52ad78eca0b)

# Aufbau und Funktion
Nachfolgend wird anhand der Abbildung auf das Best Practice Design einer MLOps Anwendung eingegangen, bevor später im Abschnitt [System Design und Implementierung] (Projektdesign) erläutert wird, wie das Best Practice Modell für das Projekt Anwendung gefunden hat.