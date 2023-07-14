Im nachfolgenden Abschnitt werden wichtige Architekturmuster in der MLOps Systemarchitektur aufgezeigt und anschließend anhand der Best Practice Systemarchitektur für MLOps Systeme verdeutlicht. 

# Wichtige Architekturmuster
Die Architekturmuster Pipes and Filters und Repository sind wesentlich für die MLOps Systemarchitektur, weshalb die Grundlagen zu diesen zwei Architekturmuster wiederholt werden. 

## Pipes and Filters
Pipes and Filters findet als Architekturmuster in Systemen zur Verarbeitung und Umwandlung von Eingabedaten Anwendung. Es teilt die Systemaufgaben auf in Verarbeitungsstufen, sog. Filter, die durch Datenflüsse, sog. Pipes, verbunden sind. Die Serienschaltung von mehreren Filtern wird als Pipeline bezeichnet. Durch die sehr starke Entkopplung der Verarbeitungsstufen können Anpassungen wie ein Austausch oder eine Erweiterung von Komponenten mit geringem Aufwand realisiert werden. Einzelne Zustände werden explizit gespeichert und können bei einem fehlerbehafteten Zustand einfach wiederhergestellt werden.  Die Abbildung visualisiert den Aufbau einer Pipeline unter Benennung der Datenquelle (Input) und der Ausgabe (Datensenke).

![image](https://github.com/FWissmann/MLOps/assets/105710205/07b98fe7-24ad-4179-ac7d-d73f04bb0e36)

_Pipes and Filters Architekturmuster_

## Repository
In Zusammenarbeit mit dem Architekturmuster Pipes and Filters können Repositories die Entkopplung von Verarbeitungsschritten weiter verstärken. Das Architekturmuster setzt an der Idee an, Verarbeitungsschritte nicht über eine Kontrollflusssteuerung, sondern über gemeinsam genutzte Daten zu koppeln.  Die Integration von Repositories zur losen Kopplung verdeutlicht abschließend die nachstehende Abbildung.

![image](https://github.com/FWissmann/MLOps/assets/105710205/b423bc78-80aa-47de-af5c-d52ad78eca0b)

_Architekturmuster Repository_

# Aufbau und Funktion
Nachfolgend wird anhand der Abbildung auf das Best Practice Design einer MLOps Anwendung eingegangen, bevor später im Abschnitt [Projektdesign](Use-Case#Projektdesign) erläutert wird, wie das Best Practice Modell für das Projekt Anwendung gefunden hat.
![image](https://github.com/FWissmann/MLOps/assets/105710205/a50ea887-c925-4a8a-9e7c-7757690313f6)

_Best Practice MLOps Systemdesign_

Die Best-Practice MLOps Systemarchitektur besteht im Wesentlichen aus zwei Teilen: dem Experimentierteil und dem Produktionsteil. Alle Elemente sind entsprechend des Pipes and Filters Architekturmusters über Datenflüsse miteinander verbunden, während die Daten aus Repositories bezogen werden.  

Der Prozess beginnt mit dem Feature-Store, der die Rohdaten, also die unverarbeiteten Inputdaten, in einem Repository speichert. Anschließend folgt die Data Analysis zur Gewährleistung der Datenqualität. 
Nachdem die Datenqualität gewährleistet ist, beginnt der eigentliche Experimentierteil. Dieser beinhaltet Aufgaben wie das Feature Engineering und die Vorbereitung der Daten für das Modell-Training. Während des Experimentierprozesses wird das CI/CD-Prinzip angewendet. CI/CD bezieht sich auf den automatisierten Prozess der Integration von Codeänderungen, dem Testen und der kontinuierlichen Bereitstellung von Modellen in einer Produktionsumgebungen. Die Ergebnisse aus dem Data Engineering werden in einem Source Repository gespeichert, die Ergebnisse aus dem Model Engineering sind in einem Model Repository zu sichern.  Das Ziel des Experimentierteils ist die geeignetste Vorgehensweise für das Data- und Model-Engineering zu ermitteln. Sobald die optimale Vorgehensweise bekannt ist, wird sie abgespeichert und das ML-Modell in die Produktion gegeben. 

Auch im Produktionsteil beginnt der Prozess mit dem Feature-Store. Die Rohdaten werden mithilfe des ausgewählten Data Engineering und Model Engineering bearbeitet. Das trainierte Modell wird im Model Repository abgespeichert und als Produktionsmodell ausgewählt. Die Modellparameter wie beispielsweise die Precision oder der R2-Wert (abhängig vom ML-Modell), werden im ML-Metadata Store gesichert. Nach dem Training wird der Prediction Service je nach Use Case für externe User zur Verfügung gestellt. Die Ergebnisse der Prediction werden im Monitoring Prozessabschnitt überwacht. Ist eine Abweichung festzustellen, also ein Trigger ausgelöst, werden geeignete Maßnahmen zur Korrektur der Abweichung eingeleitet, z.B. durch Anpassung des Feature Engineerings oder des ML-Algorithmus. 

Der MLOps-Prozess ist ein kontinuierlicher Ablauf, der ständig durchlaufen wird. Die verschiedenen Stufen des CI/CD-Prinzips, das Pipes and Filters Architekturmuster, und die Verwendung von Repositories dienen dabei als systemrelevante Prinzipien. 
