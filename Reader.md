## DER READER

Die Tweets, mit denen gearbeitet wird und die bei der Entwicklung als Trainingsdaten dienten, mussten zunächst aus Twitter heruntergeladen werden. Von SemEval wurde dafür ein Skript zur Verfügung gestellt und eine Datei mit den Identifikationsnummern aller zu verwendenden Nachrichten.   
Die verwendete Textdatei mit allen Trainings- und auch Developmentdaten bestseht hier aus 11338 Zeilen. In jeder Zeile der Datei  stehen jeweils zwei Identifikationsnummer, die richtige Klassifizierung des Tweets und natürlich die Nachricht selber. Die einzelnen Bestandteile jeder Zeile wurden durch Tabstops getrennt.    
**Hier ein Ausschnitt dieser Datei, der das Beschriebene verdeutlicht:**

![BildTweets](https://cloud.githubusercontent.com/assets/15377322/13723215/94695cae-e85e-11e5-84bc-c6eba52a30a0.jpg)

Die Datei wird beim Reader (_Reader_Twitter.class_) zunächst eingelesen und in der String-Liste _lines_ gespeichert. Solange die Länge dieser Liste größer ist als die Anzahl der bisher durchgegangenen Zeilen, die in der Integer-Variable _currentLine_ gespeichert wird, läuft der Reader weiter. 

Damit die Datei am Ende richtig eingelesen wird und auch in diesem Projekt verwendet werden kann, wurde die Tatsache ausgenutzt, dass die einzelnen Bestandteile jeder Zeile durch einen Tabstop getrennt sind. Dadurch ist es möglich, jede Zeile in vier einzelne Teile (_parts_) zu unterteilen, wobei besonders der der dritte (_parts[2]_) und der vierte (_parts[3]_) für das weitere Arbeiten mit der Datei relevant sind.   
* _parts[2]_ beinhaltet die richtige Klassifikation des Tweets und wird jedem Cas in der zuvor erstellten Annotation _TweetOpinion_ als _opinion_ hinzugefügt. 
* _parts[3]_ beinhaltet die geschriebene Nachricht und wird jedem Cas als DocumentText hinzugefügt. 

Der UnitTest zum Reader heißt _ReaderTest_. 