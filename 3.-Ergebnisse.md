# Anzahl der durchgeführten Prozeduren
Es erfolgte zunächst eine Auswertung aller durchgeführten Prozeduren.
Insgesamt wurden in dem beobachteten Patientenkollektiv 9.116 Prozeduren durchgeführt. Das Kollektiv umfasste 805 Patienten.


Top 5 durchgeführte Prozeduren vor Covid19:

Prozedur    | Anzahl
-------- | --------
Dialyse | 1174
Elektrische Kardioversion | 970
Medikationsabgleich | 702
Colonoscopy | 490
Beurteilung des uterinen Fundus | 387



Top 5 durchgeführte Prozeduren 2020:

Prozedur    | Anzahl
-------- | --------
Elektrische Kardioversion | 123
Sauerstofftherapie mittels Maske | 123
Bauchlagerung | 122
Applikation einer Maske | 90
Colonoscopy | 55


Anzahl der durchgeführten Prozeduren in den letzten 10 Jahren.

![](https://user-images.githubusercontent.com/97403300/152688202-a7b731c0-92fa-4fc0-be76-3789b1c9256f.png)

In dem vorliegenden Datensatz kam es zu einem deutlichen Sprung der durchgeführten Prozeduren ab dem Jahr 2010. Trotz der Corona-Pandemie und der Verschiebung von elektiven Eingriffen wurden in diesem Datensatz im Jahr 2020 die meisten Prozeduren durchgeführt.

# Vorhersage des Covid-Infektionsstatus anhand von Labor-/Vitalparametern
Zunächst erfolgte eine graphische Darstellung der ausgewählten Parameter. Hierbei sollte dargestellt werden, inwiefern sich die Parameter zwischen der Covid-Gruppe und Vergleichsgruppe unterscheiden, um daraufhin die besten Parameter für die Entwicklung des Classifiers auszuwählen

![image](https://user-images.githubusercontent.com/97396567/151697964-a921f2f3-64a5-4cfe-b46d-63c5a0ab2493.png)
![Kreisljj](https://user-images.githubusercontent.com/97396567/151698197-c564255f-b695-4325-9af7-710bbde03bfb.jpg)
![image](https://user-images.githubusercontent.com/97396567/151698299-92e60ef3-d73c-41a9-b646-494ccee64c17.png)

Gute Differenzen der Werte zwischen den Gruppen zeigten sich für die GFR, die Atemfrequenz, die Herzfrequenz und ALT. Die anderen Werte scheinen sich zwischen den Gruppen nur geringfügig zu unterscheiden. Die Werte für die Gesamtproteinmenge der Covid-Gruppe scheint für 100% der Messwerte gleich zu sein, was die Realität nicht sinnvoll widerspiegelt. Daher entschieden wir uns den Wert nicht für die Entwicklung des Classifiers miteinzubeziehen.

Wie unter Material & Methoden beschrieben wurde nun ein XGBoost-Classifier trainiert, den Covid-Status der Patienten vorherzusagen. 
Der finale Inputdataframe für den Classifier hatte folgende Struktur, wobei ALT, GFR, Heart_rate und Respiratory_rate als Features definiert waren und Covid als Zielwert.
![image](https://user-images.githubusercontent.com/97396567/151698737-5bfdf4e6-c447-46a4-8f42-6abf78f66c47.png)
Insgesamt lagen 1053 Zeilen mit Covid = 0 (Kontrollgruppe) sowie 2278 Zeilen mit Covid = 1 (Covid-Gruppe) vor. 

NaN-Werte wurden von dem Classifier akzeptiert. Eine Reduktion des Datensatzes auf nur vollständige Eintragungen ohne NaN-Werte hätte die Größe der Kontrollgruppe auf n = 6 und damit in unakzeptablem Maße reduziert.

Nach dem Splitting des Inputdataframes ergaben sich folgende Größen:
Trainset = (2406,4)
Validationset = (425,4)
Testset = (500, 7)

Nach Trainieren des Classifiers zeigte sich eine Accuracy für das Trainset und Validationset von ca. 98%.

Für das Testset ergibt sich folgende Confusionmatrix:

![image](https://user-images.githubusercontent.com/97396567/152700590-e64423d1-616b-417b-883a-10e84c6a3cd4.png)

Daraus errechnet ergibt sich auch hier eine Accuracy von ca. 98%. 

Eine Darstellung der fehlerhaften Klassifizierungen ergibt, das diese ausschließlich bei Einträgen mit nur zwei Laborwerten vorkommen. 
![image](https://user-images.githubusercontent.com/97396567/152700674-0f12cdd7-0ae8-4ff3-ad75-dc316b18c181.png)

Als Feature schon die Herzfrequenz am relevantesten zu sein, wie folgende Grafik zeigt. 
![image](https://user-images.githubusercontent.com/97396567/152700701-ae969151-f46b-4368-9809-cff3d1de90fb.png)

Zur besseren Nachvollziehbarkeit der Funktionsweise des Algorithmus folgend ein beispielhafter Ausschnitt eines Entscheidungsbaums:
![image](https://user-images.githubusercontent.com/97396567/152701303-7f2c6d38-d64d-48f8-a42a-ea810d6add03.png)





