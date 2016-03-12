## DIE AUFGABE 

Bei der hier vorgestellten Aufgabe handelt sich um Aufgabenteil B der Aufgabe 10 der SemEval-Challenge 2015. Dieser wird auf der offiziellen Seite wie folgt beschrieben: 

> Subtask B: Message Polarity Classification: Given a message, classify whether the message is of positive, negative, or neutral sentiment. For messages conveying both a positive and negative sentiment, whichever is the stronger sentiment should be chosen.

Es geht also, wie bereits in der Einleitung beschrieben, darum, einen gegebenen Tweet als positiv, negativ oder neutral zu klassifizieren. Sollte eine Nachricht sowohl Positives, als auch Negatives enthalten, ist diese nicht zwangsläufig neutral. Es soll stattdessen geprüft werden, ob eines dieser Gefühle durch die Wahl der Worte stärker zum Ausdruck gebracht wird als das andere. Bei der Bestimmung des Gefühls wird das Thema des Tweets nicht in die Analyse mit einbezogen. Es geht nur um das Gefühl, das vermittle wird, und nicht um die Meinung bzw. Gefühle des Authors gegenüber einem Thema.   
Weitere Informationen zur Challenge finden Sie unter [SemEval-2015 Task 10](http://alt.qcri.org/semeval2015/task10/). 

Zusätzlich zu der Lösung der gestellten Aufgabe, ging es bei diesem Projekt auch darum, DKPro richtig zu benutzen. Weiterhin sollten so viele UnitTests wie möglich durchgeführt werden, um sicher zu gehen, dass die einzelnen Klassen auch wirklich ihren Zweck erfüllen. 