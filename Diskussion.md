# Diskussion
## Anzahl der durchgeführten Prozeduren
In dem vorliegenden Datensatz wurden im Jahr 2020 die meisten dokumentierten Prozeduren durchgeführt. Trotz des zu vermutenden Rückgangs an elektiven Eingriffen kam es durch Covid19 also zu keinem Rückgang der Prozeduren.
Mögliche Gründe sind eine anzunehmende Zunahme an Notfalleingriffen. Dies lässt sich jedoch mit den vorliegenden Daten nicht bestätigen.
In der Literatur wird unter anderem ein Rückgang an Notfalleingriffen in der Allgemeinchirurgie [1, 2], Thrombektomien in der Neuroradiologie [3] und Interventionen bei STEMI [4] berichtet.


## Vorhersage des Covid-Infektionsstatus anhand von Labor-/Vitalparameter
Der Covid-Infektionsstatus konnte im Rahmen dieser Studie in ca. 98% der Fälle korrekt vorhergesagt werden. 

Bei der Datenanalyse stellten sich die synthetisch generierten Laborwerte jedoch teils als unrealistisch dar. Beispielsweise zeigte sich für alle Covid-positiven Patienten der exakt gleiche Wert der Gesamtproteinkonzentration. Weiterhin zeigten sich bei den Covid-positiven Patienten durchschnittlich niedrigere Werte für die Alanin-Aminotransferase (ALAT, ALT) als in der Kontrollgruppe, wovon in der Realität nicht auszugehen ist. Im Gegenteil sind hier tendenziell höhere Werte zu erwarten [5].

Die gute Performance des Classifiers lässt sich durch die deutlichen Unterschiede der verwendeten Parameter GFR, Atemfrequenz, Herzfrequenz und ALT zwischen den Studiengruppen erklären. Dies ermöglichte eine korrekte Vorhersage auch wenn beispielsweise nur Werte für die Atemfrequenz und Herzfrequenz vorlagen, welche in der Covid-Gruppe deutlich erhöht waren. Da zahlreiche Erkrankungen und Notfallsituation oder auch Schmerzzustände mit einer Erhöhung dieser beiden Parameter einhergehen, ist in der Realität hier jedoch von keiner starken Performance des Classifiers auszugehen. 


## Referenzen
1. Cano-Valderrama et al., Acute Care Surgery during the COVID-19 pandemic in Spain: Changes in volume, causes and complications. A multicentre retrospective cohort study. Int J Surg. 2020 Aug;80:157-161. doi: 10.1016/j.ijsu.2020.07.002. Epub 2020 Jul 15. PMID: 32679205; PMCID: PMC7361112.
2. Bellio Get al., Trend of emergency general surgery procedures during COVID-19 pandemic. Minerva Surg. 2021 Oct;76(5):397-406. doi: 10.23736/S2724-5691.21.08517-8. Epub 2021 May 28. PMID: 34047527.
3. Nogueira RG et al., Global impact of COVID-19 on stroke care. Int J Stroke. 2021 Jul;16(5):573-584. doi: 10.1177/1747493021991652. Epub 2021 Mar 29. PMID: 33459583; PMCID: PMC8010375.
4. Vlachakis PK et al., Concerns for management of STEMI patients in the COVID-19 era: a paradox phenomenon. J Thromb Thrombolysis. 2020 Nov;50(4):809-813. doi: 10.1007/s11239-020-02236-y. PMID: 32734526; PMCID: PMC7391023.
5.Rodriguez-Morales AJ et al., Clinical, laboratory and imaging features of COVID-19: A systematic review and meta-analysis. Travel Med Infect Dis. 2020 Mar-Apr;34:101623. doi: 10.1016/j.tmaid.2020.101623. Epub 2020 Mar 13. PMID: 32179124; PMCID: PMC7102608.