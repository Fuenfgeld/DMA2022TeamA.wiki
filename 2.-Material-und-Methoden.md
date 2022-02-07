# Ursprung der Daten

Bei den in diesem Projekt verwendeten Daten handelt es sich um durch den "Synthea Patient Generator" synthetisch hergestellte Patientendaten im CSV-Format.

Die Quelldaten wurden in einem geteilten Google-Drive Ordner gespeichert auf den nur die Autoren Zugriff haben.

Architektur der *.csv- Dateien (modifiziert nach Synthea Wiki):

Datei    | Beschreibung
-------- | --------
allergies.csv | Patientenbezogene Allergien
careplans.csv | Patientenbezogener Pflegeplan, inklusive Ziele
claims.csv | Finanzielle Forderungen
claims_transactions.csv | Finanzielle Transaktionen
conditions.csv   | Pateintenbezogene Diagnosen und Erkrankungszustand
devices.csv | Patientenbezogene medizinische Geräte
encounters.csv   | Patientenbezogene Informationen über Konsultationen
imaging_studies.csv  | Durchgeführte radiologische Diagnostik
immunizations.csv | Immunisierungsstatus der Patienten
medications.csv | Patientenbezogene Medikation
observations.csv | Patientenbezogene Messdaten
patients.csv | Demographische Daten
payer_transitions.csv | Finanzielle Transaktionen durch Konstenträger
payers.csv | Informationen zum Kostenträger
procedures.csv | Patientenbezigene Informationen zu durchgeführten Proceduren
providers.csv | Medizinisches Personal
suplies.csv | Verbrauchsmaterialien

# Implementierung der Quelldatenbank
Zunächst erfolgte die Erstellung einer Quelldatenbank, welche sämtliche .csv-Dateien der synthetisch hergestellten Patientendaten aller Krankheiten in eine .db-Datei zusammenfasst. 
Zur Implementierung hierzu siehe https://github.com/Fuenfgeld/DMA2022TeamA/blob/main/Quelldatenbank.ipynb.

# ETL-Prozess
Der ETL (Extract, Transform, Load)-Prozess diente der Erstellung eines Datawarehouses, welches auf unsere Fragestellung zugeschnitten ist. Hierbei war die Erstellung eines Sternschemas von zentraler Bedeutung. Ferner wurden Redundanzen und Unstimmigkeiten in den Quelldaten erfasst, welche durch das Joinen von verschiedenen Tabellen entstanden waren.

# Implementierung des Datawarehouse
Anhang der Quelldatenbank wurde evaluiert, welche Daten der Ursprungsdatenbank zur Beantwortung der Fragestellung des Projekts relevant sind. Diese Daten wurden dann in ein Datawarehouse, welches im Sinne eines Sternschemas strukturiert ist und aus einer zentralen und mehreren Dimensionstabellen besteht.
Eine Übersicht des Struktur des Datawarehouses ist unter der Überschrift "Entity-Relationship-Modell" einsehbar. 
Zur Implementierung hierzu siehe https://github.com/Fuenfgeld/DMA2022TeamA/blob/main/Datawarehouse.ipynb.


# Entity-Relationship-Modell
![image](https://user-images.githubusercontent.com/97396567/152654855-cd440672-a777-4da6-bbf6-31b8f553c96c.png)

Zentrumtabelle
Spaltenname    | Datentyp | Beschreibung | Quelldatenbank
-------- | -------- | -------- | -------- 
PATIENT_ID    | object | Patienten ID | Source-DB
ENCOUNTER_ID    | object | Patienten ID | Source-DB
OBSERVATION_ID    | float64 | Patienten ID | Source-DB
PROCEDURE_DATE    | object | Patienten ID | Source-DB
CONDITIONS_CODE    | object | Patienten ID | Source-DB

dim_Patients
Spaltenname    | Datentyp | Beschreibung | Quelldatenbank
-------- | -------- | -------- | -------- 
ID    | object | Patienten ID | Source-DB
DATASET_ORIGIN  | object | Datenursprung | Source-DB

dim_Observations
Spaltenname    | Datentyp | Beschreibung | Quelldatenbank
-------- | -------- | -------- | -------- 
ID    | object | Obersvations ID | Source-DB
ENCOUNTER_ID    | object | Patienten ID | Source-DB
CODE    | object | Prozeduren Code | Source-DB
DESCRIPTION    | object | Beschreibung der Observation | Source-DB
VALUE    | object | Dokumentierter Wert | Source-DB
UNITS    | object | Einheit | Source-DB
DATE    | object | Datum des Eintrags | Source-DB

dim_Encounters
Spaltenname    | Datentyp | Beschreibung | Quelldatenbank
-------- | -------- | -------- | -------- 
ID    | object | ID der Behandlung | Source-DB
START    | object | Beginn der Behandlung | Source-DB
END    | object | Ende der Behandlung | Source-DB
ENCOUNTERCLASS    | object | Art der Behandlung | Source-DB
CODE    | object | Code der durchgeführten Behandlung | Source-DB
DESCRIPTION    | object | Beschreibung der Behandlung | Source-DB

dim_Procedures
Spaltenname    | Datentyp | Beschreibung | Quelldatenbank
-------- | -------- | -------- | -------- 
DATE    | object | Datum der Prozedur | Source-DB
PATIENT_ID    | object | Patienten ID | Source-DB
ENCOUNTER_ID    | object | Patienten ID | Source-DB
CODE    | object | Code der Prozedur | Source-DB
DESCRIPTION    | object | Beschreibung der Prozedur | Source-DB

# Durchführung der Analysen
## Berechnung der Anzahl der durchgeführten Prozeduren abhängig von dem Jahr
Um zu erfassen, welchen Einfluss Covid19 auf die Anzahl der durchgeführten Prozeduren hat, musste zunächst die Daten aus dem COVID19-Datensatz entfernt werden. Dies hätte sonst zu einer Verzerrung der Daten geführt, da im Jahr 2020 ein zusätzlicher Datensatz vorhanden gewesen wäre.
Hierzu wurde ein eigenes Dataframe erstellt und darin enthaltene Duplikate entfernt.

Um eine bessere Bestimung der pro Jahr durchgeführten Prozeduren zu erhalten wurde das Datum in das Format YYYY geändert und das Dataframe nach der Jahreszahl geordnet.

Anschließend konnte mittels Seaborn ein Countplot erstellt werden.

## Vorhersage des Covid-Infektionsstatus anhand von Labor-/Vitalparametern
### Import, Cleaning und Vorbereitung der Daten
Zunächst wurde ein Pandas-Dataframe mittels SQL-Abfrage aus dem Datawarehouse erstellt, welcher die Patient ID, Datenursprung sowie die Laborwerte inkl. Abnahmedatum und Codes beinhaltet.

Duplikate wurden im Folgenden entfernt und verschiede Operationen zum besseren Verständnis der Daten durchgeführt. 

Der Tabelle wurde daraufhin eine neue Spalte mit dem Covid-Status der Patienten hinzugefügt (0 = kein Covid-Nachweis, 0 = Covid-Nachweis). Patienten mit Nebendiagnose "Covid" der Allergy-Cohorte ohne Dokumentation eines positiven Covid-Tests wurden hierbei ausgeschlossen. 

Die Struktur des Dataframes wurde anschließend dahingehend geändert, dass alle zu dem selben Zeitpunkt erhobenen Laborwerte eines Patienten, die Patienten-ID sowie der Covid-Status in einer Zeile aufgelistet waren. 

Die Datentypen der Spalten "Value" und "Covid" wurden zu Zahlendatentypen (Float, Integer) geändert, um ein Plotting zu ermöglichen.

### Entwicklung des Classifiers
Zur Vorhersage des Covid-Status anhand der Laborparameter wurde Entscheidungsbaum-basierter Machine Learning Algorithmus namens XGBoost verwendet [3].
Die Entscheidung für XGBoost fiel unter anderem daraus, dass XGBoost auch mit "NaN"-Einträgen in dem Input-Datensatz zurechtkommt. Dies war deshalb relevant, weil in der Kontrollegruppe nur in n=6 Fällen alle vier zur Vorhersage relevanten Laborparameter zusammen vorlagen.

Um zukünftig in einem ähnlichen Fall auch Classifier zu verwenden, die nicht mit fehlenden Einträgen zurecht kommt, könnte auch ein "Aufüllen" der fehlenden Parameter anhand von Durchschnittswerten o.Ä. erwogen werden. 

[3]
Chen, T. & Guestrin, C., 2016. XGBoost: A Scalable Tree Boosting System. In Proceedings of the 22nd ACM SIGKDD International Conference on Knowledge Discovery and Data Mining. KDD &#x27;16. New York, NY, USA: ACM, pp. 785–794. Available at: http://doi.acm.org/10.1145/2939672.2939785.

# Datenmanagementplan
# Datenschutzfolgeabschätzung
Die DSFA kann unter  https://github.com/Fuenfgeld/DMA2022TeamA  eingesehen werden.
# Git-Repository
Das Git-Repository kann unter [https://github.com/Fuenfgeld/DMA2022TeamA](COVPAC) eingesehen werden.


