Für das Engineering von MLOps Systemarchitekturen finden einige Praktiken Anwendung, die nachfolgend definiert werden. 

# Essenzielle Praktiken
Die Praktiken ‚Versionierung von Code, Model, Daten‘, das ‚Experiment Tracking‘, und ‚Monitoring‘ sind essenziell und ergeben sich durch den Aufbau von MLOps Systemen. Da diese Praktiken wesentlich sind im Vergleich zu Software-Systemarchitekturen ohne ML-Komponente werden sie nachfolgend näher erläutert. 

## Versionierung Code, Model, Daten
Eine Herausforderung von Softwaresystemen mit ML-Komponente liegt in der engen Verknüpfung von Daten, Model und Code nach dem Prinzip ‚Changing Anything Changes Everything‘. Die Abbildung stellt den Zusammenhang nochmal grafisch dar.

![image](https://github.com/FWissmann/MLOps/assets/105710205/8d381fd1-34a0-4dfc-80c4-fdfe621d4d9c)

_Zusammenhang Code, Model, Daten_

Aufgrund der Eigendynamik von ML-Systemen können Änderungen in der Datenqualität eintreten, was zur Alterung des ML-Modells führen kann. Folglich können Änderungen im ML-Modell, Code, oder in der Data Preparation notwendig sein. Um den Überblick zu behalten ist die Versionierung von Code, Model und Daten unabdingbar. Weiters ist der Datenschutz im Umgang mit Daten ein wichtiger Aspekt. Je nach Use Case kann es notwendig sein, sensitive Daten besonders zu schützen und die Versionierung von Code, Model und Daten in unterschiedlichen Repositories durchzuführen.   

## Experiment Tracking
Um im Experimentierteil den Überblick über die Ergebnisse von verschiedenen ML-Modellen zu behalten ist das Logging von Parameter, Metriken und Modellen signifikant. Das Experiment Tracking ermöglicht eine einfache Organisation der Komponenten und die Wiederherstellung von Experimenten. So können Experimente einfach miteinander verglichen, Ursachen analysiert, und das beste Experiment ausgewählt werden.

## Monitoring
Das Monitoring überprüft das Systemverhalten in Abhängigkeit der Daten. Im Gegensatz zum Logging werden Daten nicht nur gespeichert, sondern das Systemverhalten auf Abweichungen geprüft. Zeigt das System eine Abnomalie (Trigger), müssen entsprechende Maßnahmen eingeleitet werden, um das Systemverhalten zu korrigieren. Unterschiedliche Parameter können gemonitort werden, wie z.B. die numerische Stabilität von ML-Modellen. Je nach Use Case muss festgelegt werden, welche Parameter für den Use Case aussagekräftig sind, um eine Abnomalie feststellen zu können. Das Monitoring ist bei ML-Systemen aufgrund der Eigendynamik unabdingbar. 

# Weiterführende Praktiken
Zwei weitere Praktiken, das Serving und der Data Unit Test, werden im nächsten Abschnitt näher beleuchtet. Die zwei Praktiken sind nicht spezifisch und nicht essenziell für ML-Systeme, doch haben sich als empfehlenswerte Praktiken erwiesen in der Implementierung von ML-Systemen. 

## Serving
Der Enduser möchte als Service eine Prediction erhalten. Die Prediction kann z.B. als ‚Batch Prediction‘ anhand von historischen Daten erfolgen, oder als ‚Real-time prediction‘ anhand von neu verfügbaren Input Daten. Um den Prediction Service zur Verfügung zu stellen stehen u.a. die Deployment Ansätze Forecast, Web-Service und Online Learning zur Verfügung. Für eine Real-time-Prediction finden Web-Services sehr häufig Anwendung. Nach der Trainingsphase wird ein ML-Modell in die Produktionsumgebung gegeben, das Feature Engineering auf die Daten angewendet, und z.B. eine REST API zur Verfügung gestellt, um über GET/predict die Vorhersage auf Abruf abgreifen zu können. In der Abbildung ist der Systemaufbau visualisiert dargestellt.

![image](https://github.com/FWissmann/MLOps/assets/105710205/5d49f961-bd98-4e58-a1e0-e04d86466fbe)

_Serving 'Web Service'_

Da das ML-Modell je nach Use Case nicht der Hauptbestandteil der Softwarekomponente sein muss, eignet sich das Serving z.B. als Web Service, besonders gut für das Deployment von ML-Modellen. Eine Integration in das übergeordnete Softwaresystem wird durch das Serving über eine API unkompliziert ermöglicht und erlaubt eine simple Durchführung von Änderungen im ML-Modell, ohne weitere Softwarekomponenten stark zu beeinflussen.
Abschließend ist festzuhalten, dass das Deployment über eine Installationsdatei für ML-Systeme im Vergleich zur traditioneller Software nicht zu empfehlen und keine gängige Praxis ist. 

## Data Unit Tests
Mithilfe von Data Unit Tests ist zu überprüfen, ob Daten bestimmen Anforderungen entsprechen. Es kann verglichen werden mit einem ‚Monitoring für die Input-Daten‘. Besonders bei ML-Systemen haben sich Data Unit Tests als bewährte Praktik gezeigt, da die Qualität der Daten eine wichtige Voraussetzung ist, um gute Ergebnisse in der Prediction zu erhalten. Mitunter aufgrund des zusätzlichen Aufwands werden Data Unit Test aktuell noch wenig gepflegt.  
