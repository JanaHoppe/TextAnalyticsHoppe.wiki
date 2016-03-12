## DIE ERGEBNISSE 

**EvaluatorExample**   
Besonders wichtig ist natürlich, welche Ergebnisse mit der hier vorgestellten Herangehensweise erzielt werden können. Diese werden in der Klasse _EvaluatorExample_ berechnet.  
Durch die Abfrage von drei If-Bedingungen werden in dieser Klasse zunächst die Anzahlen der wirklich positiven, negativen und neutralen Tweets erfasst und in den Variablen _actualPos_, _actualNeg_ und _actualNeu_ gespeichert.  
Weiterhin wird erfasst, wie viele der Tweets insgesamt korrekt klassifiziert werden. Dies geschieht ebenfalls durch die Abfrage einer If-Bedingung, die den Integer_ correct_ immer um 1 erhöht, wenn das mit dem Algorithmus gefundene Gefühl mit dem wirklich Gefühl des Tweets übereinstimmt.  
Um später sagen zu können, wie zuverlässig der Algorithmus im Bezug auf die einzelnen Gefühlsarten (positiv, negativ, neutral) ist, wurden außerdem durch die Abfrage von Bedingungen noch folgende Werte erfasst: 
* _int positiv_: Anzahl der vom Algorithmus als positiv klassifizierten Tweets      
**→** _correctPositiv_: Anzahl der davon wirklich positiven Tweets (true positive)    
**→** _falseNegativPositiv_: Anzahl der davon eigentlich negativen Tweets    
**→**  _falseNeutralPositiv_: Anzahl der davon eigentlich neutralen Tweets     
* _int negativ_: Anzahl der vom Algorithmus als negativ klassifizierten Tweets   
**→** _correctNegativ_: Anzahl der davon wirklich negativen Tweets (true positive)   
**→** _falsePositivNegativ_: Anzahl der davon eigentlich positiven Tweets    
**→**  _falseNeutralNegativ_: Anzahl der davon eigentlich neutralen Tweets    
* int neutral: Anzahl der vom Algorithmus als neutral klassifizierten Tweets   
**→** _correctNeutral_: Anzahl der davon wirklich neutralen Tweets (true positive)   
**→** _falsePositivNeutral_: Anzahl der davon eigentlich positiven Tweets   
**→** _falseNegativNeutral_: Anzahl der davon eigentlich negativen Tweets   

Mit diesen erfassten Werten können dann noch weitere Werte berechnet werden: 
* _float percent_: Prozent Angabe zu den korrekt erkannten Tweets. Die Variable_ correct_ wird in Prozent umgerechnet, indem man sie durch die Anzahl der Tweets (_nrOfDocuments_) teilt, die bei jedem Durchlauf der Process-Methode um eins erhöht wird.  
* Precision (_precisionPos_, _precisionNeg_, _precisionNeu_): Anzahl der korrekt zu einem Gefühl zugeordneten Tweets dividiert durch die Addition des gleichen Wertes mit den fälschlicherweise einem Gefühl zugeordneten Tweets.  
* Recall (_recallPos_, _recallNeg_, _recallNeu_): Anzahl der korrekt zu einem Gefühl zugeordneten Tweets dividiert durch die Anzahl der insgesamt wirklich zu diesem Gefühl gehörenden Tweets. 
* F-measure (_measurePos_, _measureNeg_, _measureNeu_): Kombination von Precision und Recall. 

**Berechnete Ergebnisse**   
Durch die Verwendung der zwei beschriebenen Wörterbücher und des erklärten Algorithmus konnten folgende Ergebnisse mit den Trainingsdaten erzielt werden: 
* Es wurden 6577 der insgesamt 11338 Tweets richtig klassifiziert.   
**→** Das sind ca. 58 % aller Tweets
* Es wurden insgesamt 4291 Tweets als positiv klassifiziert, von denen 2427 auch wirklich positiv (true positive) waren.   
**→** Dies sind ca. 58% (Recall) aller positiven Tweets. Die Präzision (Precision) liegt dabei bei ca. 57%, was ein F-measure von ca. 57% ergibt. 
* Es wurden insgesamt 1005 Tweets als negativ klassifiziert, von denen 561 auch wirklich negativ (true positive) waren.     
**→** Dies sind ca. 56% (Recall) aller negativen Tweets. Die Präzision (Precision) liegt dabei bei ca. 31 %, was ein F-measure von ca. 40% ergibt. 
* Es wurden insgesamt 6042 Tweets als neutral klassifiziert, von denen 3589 auch wirklich neutral (true positive) waren.    
**→** Dies sind ca. 59% (Recall) aller neutralen Tweets. Die Präzision (Precision) liegt dabei bei ca. 67%, was ein F-measure von ca. 63% ergibt. 

Diese Werte sind besser als die mit der Baseline erreichen Ergebnisse. Die Baseline bedeutet in diesem Fall, dass alle Tweets als neutral klassifiziert werden. Dadurch werden ca. 50% aller Tweets richtig klassifiziert, was mit der Verwendung des hier vorgestellten Algorithmus verbessert werden konnte. 

**Vergleich zu SemEval-Ergebnissen**  
Um die hier erzielten Ergebnisse mit den eingereichten Arbeiten der SemEval-Challenge 2015 vergleich zu können, müssen die beiden F-measures für positive und negative Tweets addiert und durch zwei dividiert werden. Man erhält in diesem Fall einen Wert von ca. 48,55. Damit kann der Algorithmus zwar mit den besten der eingereichten Ergebnisse nicht mithalten, jedoch ist er auch nicht die schlechteste Lösung. 

Alle eingereichten Ergebnisse im Überblick finden Sie unter [SemEval Task 10 Results](https://docs.google.com/document/d/1WV-XTvQDpuH_IfKrjzeZ361s1ykcskDNNuOV3oI39_c/edit?pref=2&pli=1). 