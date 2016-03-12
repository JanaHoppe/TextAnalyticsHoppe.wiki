## DIE WÖRTERBÜCHER 

Die Wörterbücher bilden beim hier verwendeten Ansatz die Grundlage für die Bewertung. Sie enthalten englische Wörter, die bei der Klassifikation helfen können, mit einer dazu passenden Bewertung im Bezug darauf, welches Gefühl dieses Wort ausdrückt.   
Für den hier vorgestellten Ansatz werden zwei verschiedene Wörterbücher verwendet, die beide unterschiedlich aufgebaut sind und deshalb auch auf unterschiedliche Art eingelesen werden müssen. 

### AFINN & Smileys
Das AFINN-Wörterbuch besteht aus 2477 englischen Wörtern und Phrasen. Jedem dieser Wörter wird genau ein Wert im Bereich zwischen -5 (sehr negativ) und 5 (sehr positiv) zugeordnet. Es wird also nicht einfach zwischen positiven, negativen und neutralen Wörtern unterschieden, sondern jedes Wort wird genauer eingestuft. So wird beispielsweise dem Wort hate (deutsch: hassen oder Hass) der Wert -3 zugeordnet, während das Wort afflicted (deutsch: behaftet) der Wert -1 zugeordnet wird, d.h. dieses eine weniger stark negative Bedeutung hat.   
In jeder Zeile des AFINN-Wörterbuchs steht immer jeweils genau ein Wort und die dazugehörige Bewertung. Sie sind durch einen Tabstop getrennt, was hier auch beim Einlesen der Datei wieder ausgenutzt werden konnte.   
**Hier ein Ausschnitt des Wörterbuches:** 

![Bild_AFINN](https://cloud.githubusercontent.com/assets/15377322/13723389/b011faec-e863-11e5-85a9-470bf6024738.jpg)

Um besser mit dem Wort und der Bewertung umgehen zu können, wurden zwei Klassen erstellt. In beiden Klassen wird die Datei zunächst durch einen File- und Buffered-Reader eingelesen und durch die Trennung durch den Tabstop in zwei Teile (_parts_) aufgeteilt. 
In der Klasse _WoerterbuchWoerter_, durch die ein Array mit allen Wörter entstehen soll, ist besonders der erste Teil einer Zeile (_parts[0]_) relevant, da jede Zeile mit einem Wort beginnt und diese in dieser Klasse erfasst werden sollen. Durch eine for-Schleife, in der das Wort der gerade gelesenen Zeile im String _words_ zwischengespeichert wird, wird dann jedes Wort dem Array (_String[] woerterArray_) hinzugefügt, sodass am Ende ein Array aus 2477 Wörtern entsteht.   
In der Klasse _WoerterbuchBewertung_ wird genau das gleiche gemacht, nur das in diesem Fall der zweite Teil der Zeile (_parts[1]_) von Relevanz ist. Ebenfalls durch eine for-Schleife werden hier alle Bewertungen einem Array (_int[] bewertungArray_) hinzugefügt. 

Die gleichen Klassen wurden auch verwendet, um die Smileys und ihre dazugehörigen Bewertungen aus der Datei Emoticons.txt einzulesen und daraus Arrays zu erstellen. Diese Datei besteht aus den wichtigsten Smileys/Emotiocons und wurde zuvor selber erstellt, da es bisher kein einheitliches Wörterbuch hierzu gibt. Auch die Bewertungen entsprechen der eingehen Einschätzung. 

Die UnitTests zu den Klassen heißen _WoerterbuchWoerterTest_ und _WoerterbuchBewertungTest_. 

### Subjclueslen1-HLTEMNLP05

Das zweite Wörterbuch, mit dem hier gearbeitet wird, unterscheidet sich stark vom AFINN. Das Subjclueslen1-HLTEMNLP05 besteht insgesamt aus 8222 Wörter und Bewertungen. In jeder Zeile steht wie auch beim AFINN jeweils ein Wort, jedoch sind diese Zeilen gänzlich anders aufgebaut, wie dieses Bespiel zeigt: 
  
type=weaksubj len=1 word1=abandoned pos1=adj stemmed1=n priorpolarity=negative  
 
Für den hier vorgestellten Ansatz sind dabei nur der Typ, das Wort selbst und die Bewertung relevant. Der Typ gibt an, ob ein Wort schwach oder stark subjektiv ist. Die Bewertung erfolgt nicht anhand einer Skala, sondern es wir nur festgelegt, ob ein Wort positiv, negativ oder neutral ist.    
Bei diesem Wörterbuch wurden insgesamt vier Klassen erstellt, von denen drei dem reinen Einlesen und Erstellen eines Arrays dienen und eine die Bewertung an die durch das AFINN vorgenommene Bewertung anpassen soll. Auch hier werden die einzelnen Zeilen zunächst wieder in Teile (_parts_) unterteilt, was in diesem Fall durch Leerzeichen zwischen den einzelnen Teilen geschieht. Relevant sind dabei der ersten Teil (_parts[0]_), der den Typen enthält, der dritte Teil (_parts[2]_), der das Wort enthält, und der letzte Teil (_parts[5]_), der die Bewertung enthält.     
In der Klasse _WoerterbuchWoerter2_ wird ein Array mit allen Wörter erstellt. Nach der Unterteilung der gesamten Zeile in einzelne Teile, muss auch der String _words_, der beispielsweise "word1=abandoned" enthalten könnte, noch einmal in zwei Teile aufgespalten werden, um am Ende nur das Wort selbst im Array speichern zu können. Dies geschieht anhand der Trennung durch das "="-Zeichen. So kann jedes Wort durch eine for-Schleife einzeln im Array (_String[] woerterArray_) abgespeichert werden. Genau so funktionieren auch die Klassen _WoerterbuchBewertung2_ und _WoerterbuchStaerke_, in denen aus den einzelnen Bewertungen und Typen Arrays (_String[] bewertungArray_ und _String[] staerkeArray_) erstellt werden. 
Um die Art der Bewertung des AFINN und des Subjclueslen1-HLTEMNLP05 aneinander anzupassen, werden in der Klasse _WoerterbuchBewertung3_ andere Bewertungen für das Subjclueslen1-HLTEMNLP05 errechnet. Jedem Wort mit starker Subjektivität und der Bewertung "positiv" wird der Wert 2 zugewiesen und jedem Wort mit schwacher Subjektivität und der Bewertung "positiv" wird der Wert 1 zugewiesen. Jedem Wort mit starker Subjektivität und der Bewertung "negativ" wird der Wert 3 zugewiesen und jedem Wort mit schwacher Subjektivität und der Bewertung "negativ" wird der Wert 1 zugewiesen. Wörtern mit der Bewertung "neutral" wird immer der Wert 0 zugewiesen.  Die beiden Arrays mit den enthaltenen Bewertungen und Stärken werden dafür gemeinsame durch eine for-Schleife durchgegangen, sodass anhand von Bedingungsabfragen ein neues Array (_int [] bewertungArray_) mit einer neuen Bewertung erstellt werden kann.   
**Dies sieht als Code wie folgt aus:**

~~~ 	
public static int[] erstelle() {
			
			String[] bewertung2 = WoerterbuchBewertung2.erstelle("src/test/resources/test/subjclueslen1-HLTEMNLP05.txt");
	        String[] staerke = WoerterbuchStärke.erstelle("src/test/resources/test/subjclueslen1-HLTEMNLP05.txt");
	        int [] bewertungArray = new int[bewertung2.length]; 
	   
			
			for (int i = 0; i < bewertungArray.length; i++) { 
				
				if ((bewertung2[i].equals("positive")) && (staerke[i].equals("strongsubj"))) {
					bewertungArray[i]=2; 
				} 
				else if ((bewertung2[i].equals("positive")) && (staerke[i].equals("weaksubj"))) {
					bewertungArray[i]=1; 
				} 
				else if ((bewertung2[i].equals("negative")) && (staerke[i].equals("strongsubj"))) {
					bewertungArray[i]=-3; 
				} 
				else if ((bewertung2[i].equals("negative")) && (staerke[i].equals("weaksubj"))) {
					bewertungArray[i]=-1; 
				} 
				else if (bewertung2[i].equals("neutral")) {
					bewertungArray[i]=0; 
				}
			}
			
			return bewertungArray; 
		
	} 
 ~~~

Die UnitTest zu den Klassen heißen _WoerterbuchWoerter2Test_, _WoerterbuchBewertung2Test_, _WoerterbuchStaerkeTest_ und _WoerterbuchBewertung3Test_. 