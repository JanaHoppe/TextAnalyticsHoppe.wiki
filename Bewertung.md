## DIE BEWERTUNG

**ScoreDetector1 & ScoreDetector2**      
Die Wörterbücher bilden die Grundlage für die Bewertung. Aus ihnen werden die Bewertungen der einzelnen Wörter entnommen, durch die der Tweet insgesamt klassifiziert werden kann. Zunächst wird in den beiden Klassen _ScoreDetector1_ und _ScoreDetector2_ die jedem Tweet eine Bewertung eine Bewertung basierend auf nur einem der beiden Wörterbücher zugeordnet.    
Beim ScoreDetector1 wird jedes einzelne Wort eines Tweets durch eine for-Schleife durchlaufen und mit den einzelnen Wörtern des AFINN-Wörterbuchs abgeglichen, das zuvor in der Initialize-Methode erstellt wurde. Entspricht eines der Wörter des Tweets einem Wort im Wörterbuch und hat eine positive Bewertung (>0), dann wird dieser Wert der Variable _positiv_ hinzugefügt. Entspricht eines der Wörter des Tweets einem Wort im Wörterbuch und hat eine negativen Bewertung (<0), dann wird dieser Wert der Variable _negativ_ hinzugefügt. Wenn ein Tweet komplett durchlaufen wurde, werden die beiden Werte aufaddiert und in der Variable _gesamt_ gespeichert. Dieser Wert wird dann jedem Cas unter der zuvor erstellten Annotation _OpinionScore1_ als _opinionScore_ hinzugefügt.   
Beim ScoreDetector2 wird nach dem gleichen Prinzip gerechnet, jedoch mit den Wörtern und Bewertungen des Subjclueslen1-HLTEMNLP05. Hier werden die am Ende erhaltenen Werte ebenfalls aufaddiert und in der Variable _gesamt_ gespeichert. Dieser Wert wird hier dann jedem Cas unter der zuvor erstellten Annotation _OpinionScore2_ als _opinionScore_ hinzugefügt. 

Die zu diesen Klassen gehörenden UnitTests heißen _ScoreDetector1Test_ und _ScoreDetector2Test_. 

**OpinionFinder**    
bla bla 

Der zu dieser Klasse gehörende UniTest heißt _OpinionFinderTest_.