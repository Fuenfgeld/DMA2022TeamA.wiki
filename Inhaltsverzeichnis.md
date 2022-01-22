# Einleitung & Fragestellung
COVID-19 hat die Gesundheitssysteme der Welt fest im Griff. Die WHO gibt zum 18.01.2022 die Gesamtanzahl an COVID-19 Infektionen mit 328.532.929 Fällen und die Gesamtzahl an Todesopfern mit 5.542.359 an. Um die  rasante Ausbreitung des Virus zu verlangsamen und die Gesundheitssysteme vor einer Überlastung zu schützen wurden weltweit weitreichende Maßnahmen ergriffen. Unter anderem wurden in vielen Ländern elektive Eingriffe reduziert um Kapazitäten freizuhalten [1]. Ferner wurde eine Reduktion an Krankenhauseinweisungen mit anderen Diagnosen außer COVID-19 beobachtet [2].

Mögliche Auswirkungen auf die Lebensqualität und -erwartung durch die weitreichenden Folgen der COVID-19 Pandemie sind bisher unzureichend erforscht.

Es soll im Folgenden u.a. untersucht werden, welche gesundheitsökonomischen Folgen die COVID-19 Pandemie hat. Dazu wird der Einfluss der Pandemie auf die Anzahl elektiv durchgeführter Eingriffe und die Liegedauer von Patienten mit anderen Diagnosen außer COVID-19 untersucht. 

Zukünftige Varianten des Sars-CoV 2 Virus lassen sich, bei entsprechenden Veränderungen, ggf. nicht mehr mit Hilfe der bekannten Testverfahren (Schnelltest/PCR) nachweisen. Um in diesem Fall dennoch eine mögliche Infektion festzustellen, soll weiterhin untersucht werden, inwiefern anhand der Laborparameter von erkrankten Patienten eine Vorhersage des Infektionsstatus (infiziert/ nicht infiziert) möglich ist.




# Material und Methoden

## Ursprung der Daten
Bei den in diesem Projekt verwendeten Daten handelt es sich um durch den "Synthea Patient Generator" synthetisch hergestellte Patientendaten im CSV-Format.

Die Quelldaten wurden in einem geteilten Google-Drive Ordner gespeichert auf den nur die Autoren Zugriff haben.

 	Column Name 	Data Type 	Required? 	Description
	Start
("Date", prior to v3.0.0 ) 	iso8601 UTC Date (yyyy-MM-dd'T'HH:mm'Z') 	true 	The date and time the procedure was performed.
	Stop 	iso8601 UTC Date (yyyy-MM-dd'T'HH:mm'Z') 	false 	The date and time the procedure was completed, if applicable.
:old_key: 	Patient 	UUID 	true 	Foreign key to the Patient.
:old_key: 	Encounter 	UUID 	true 	Foreign key to the Encounter where the procedure was performed.
	Code 	String 	true 	Procedure code from SNOMED-CT
	Description 	String 	true 	Description of the procedure.
	Base_Cost 	Numeric 	true 	The line item cost of the procedure.
	ReasonCode 	String 	false 	Diagnosis code from SNOMED-CT specifying why this procedure was performed.
	ReasonDescription 	String 	false 	Description of the reason code.

### Datenbank


#### Ursprung der Daten
#### Datenbankimplementierung
#### Entity-Relationship-Modell
#### Codeentwicklung

## Datenmanagementplan

## Datenschutzfolgeabschätzung

## Git-Repository
### ETL-Prozess
### Datenbereinigung

# Ergebnisse

 #Diskussion

# Schlussfolgerung

# Literaturverzeichnis
1. Diaz A, Sarac BA, Schoenbrunner AR, Janis JE, Pawlik TM. Elective surgery in the time of COVID-19. Am J Surg. 2020;219(6):900-902. doi:10.1016/j.amjsurg.2020.04.014
2. Birkmeyer JD, Barnato A, Birkmeyer N, Bessler R, Skinner J. The Impact Of The COVID-19 Pandemic On Hospital Admissions In The United States. Health Aff (Millwood). 2020;39(11):2010-2017. doi:10.1377/hlthaff.2020.00980