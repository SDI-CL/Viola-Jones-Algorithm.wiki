# Viola-Jones

In diesem Abschnitt soll erklärt werden, wie man am besten (zumindest nach unserer Erfahrung) einen Classifier für Viola-Jones antrainiert. Für ein besseres Verstädnis für den Algorithmus und dessen Funktionsweise sind folgende Seite/Artikel recht empfehlenswert.

https://en.wikipedia.org/wiki/Viola%E2%80%93Jones_object_detection_framework
https://www12.informatik.uni-erlangen.de/edu/mpa/ss11/talks/violajones.pdf

Besonders empfehlenswert ist hier natürlich das uhrsprüngliche Paper von Viola und Jones
https://www.cs.cmu.edu/~efros/courses/LBMV07/Papers/viola-cvpr-01.pdf

## Planung
Nachdem wir uns mit dem Algorithmus vertraut gemacht haben sollten wir uns nun gedanken darüber machen was wir anlernen möchten und was das für einen entsprechenden Aufwand mit sich bringet.

Grundsätzlich gilt: 
>  Je komplexer das Objekt, desto mehr Bilder werden benötigt

In Zahlen ausgedrückt kann dies bedeuten, dass man für ein einfaches Objekt, wie z.B. einem Verkehrsschild nur wenige positive Bilder braucht, für die Erkennung von Gesichtern hingegen mehrere tausend.

Nachdem wir uns nun für ein Objekt entschieden haben (in diesem Beispiel das Vorfahrtsschild) müssen wir uns noch klar werden aus welchen Winkeln wir das Object erkennen können wollen.
![1519653372661](/uploads/ccff452e58cbc51a8c80d0c46e2257ee/1519653372661.jpg)

In unserem Fall wollen wir das Schild nur von vorne erkennen. Auf Grund der Funktionsweise des Algorithmus ist nur ein begrenzter Winkel horizontal und vertikal möglich. 

## Positives

In vielen Online-Tutorials wurde empfohlen möglichst viele Bilder mit dem Objekt zu machen. Besonders wichtig sei dabei, dass das Objekt vor möglichst vielen Hintergründe fotografiert werde, um so dem Classifier zu ermöglichen möglich start zu generalisieren.

In unserem Fall hat dies nicht zu den gewünschten Erbenisen geführt. Wir haben einen anderen Ansatz  verfolgt, der recht schnell zu gute Resultaten geührt hat. Der Grunsatz dahinter war, dass wir ein Bild von unserem Objekt vor einem möglichts konsistenen Hintergrund (Green-Screen, weiße Wand) gemacht haben und aus dem Bild dann den Hintergrund entfernt haben, sodass nur noch unser Objekt in dem Bild war.

### Bilder aufnehmen

Hier empfiehlt es sich entweder das eigene Smarthpone oder eine Kamera (z.B. DSLR) zu verwenden.
Wir haben nun in einem ersten Schritt Bilder aus verschiedenen Winkeln gemacht, wobei wir darauf geachtet haben, dass diese nicht zu "extrem" von der frontalen Ansicht abweichen.
![_MG_0005](/uploads/3dec26d66411994cb4bf1f952dba8566/_MG_0005.JPG)

### Bilder aufbereiten
In einem zweiten Schritt haben wir nun die Rohbilder für die weitere Verwendung aufbereitet. In diesem Tutorial werden wir Photoshop CC 2018 verwenden. Natürlich kann an dieser Stelle auch jedes andere Bildbearbeitungsprogram genutzt werden, dass Funktionen wie das erstellen verschiedener Ebenen und die Belichtungskorektur erlauben. Beispielhaft wäre hier zum Beispiel GIMP (https://www.gimp.org/) zu erwähnen.

#### Schritt 1: Bild croppen
Der erste Schritt in unserem Aufbereitunsprozess ist des die Bilder zu "croppen" und somit auf eine Art und Weise zuzuschneiden, dass die Bildmaße der minimal umgebenden Box um das gewünschte Objekt ergibt.

![cropping](/uploads/f1ee77e4381838d0c9f68210a7f71b7f/cropping.png)

In Photoshop nutzen wir dazu das Freistellungswerkzeug. Wichtig dabei ist es, dass wir relativ genau arbeiten und am Ende nur das Objekt in dem Bild haben.

#### Schritt 2: Hintergrund entfernen#

In diesem Schritt wollen wir den Hintergrund aus dem Bild entfernen. Dazu stehen uns eine Vielzahl von Werkzeugen zur Verfügung. Ziel ist es das Objekt zu markieren und dann die Auswahl zu invertieren um alles außer das Objekt selbst zu entfernen. 

Bevor wir das machen müssen wir die Ebene in Photoshop von einer "Hintergrund Ebene" in eine normale Ebene konvertieren. Dies machen wir, in dem wir auf die Ebene doppelt klicken.

![ebene](/uploads/dbf33cc8390f5cc97807b1b159665717/ebene.png)

In dem nun auftauchenden Dialog klicken wir auf OK und nun haben wir eine normale Ebene, mit der wir weiter arbeiten können.

Zur Auswahl des Objektes hat sich die Funktion Motivauswahl (Auswahl -> Motivauswahl) als sehr hilfreich gezeigt.
Diese versucht automatisch ein Motiv/Objekt in dem Bild zu erkennen und dieses zu markieren.
![auswahl](/uploads/5affb51cb4dd923a2292b225b2985b63/auswahl.png)

Wie wir sehen können ist diese erste Auswahl nicht schlecht, bedarf aber noch einiger Nacharbeiten.

Dazu kann man das Zauberstabwerkzeug verwenden. Mit der Kombination Shift + Linksklick kann man neue Bereiche hinzufügen und mit Alt + Linksklick kann man wieder Bereiche entfernen. Das macht man so lange bis das gewünschte Objekt ausgewählt ist. 

Alternativ kann man auch das Farbbereichs Auswahl Werkzeug verwenden (Auswahl -> Farbbereich. Damit kann man eine bestimmte Farbe auswählen (inklusive Toleranz) und das Tool versucht dann die entsprechenden Bereiche zu markieren.

![fabre](/uploads/f0d9c47832f413f1811a25a9f004a75b/fabre.png)

Nachdem man die entsprechenden Bereiche ausgewählt hat kann man diese mit Entf entfernen. 
![fitted](/uploads/79c501770ae06d85daecd99e084a50af/fitted.png)

Wie man in diesem Bild sehen kann haben wir nur den Bereich umgeben durch den schwarzen Rand übrig gelassen. Der Grund dafür ist der, dass alles außer halb des Randes nicht entscheiden für das Erkennen des Schildes ist und von daher nur "stören" würde. Nach dem entfernen des Hintergrundes kann es nochmal wichtig sein, dass man das Bild cropped.

#### Helligkeit/Kontrast

Je nach Qualität des Bildes kann es sinnvoll sein sowohl die allgemeine Helligkeit aus auch den Kontrast in dem Bild zu erhöhen. Dies kann man über das Werkzeug Helligkeit/Kontrast machen.
![helligkeit](/uploads/b0e705fc42cdf02f1b6a34ab13e23492/helligkeit.png)

#### Neuen Hintergrund einfügen

Es kann sein, dass es für die weitere Verarbeitung der Bilder, insbesondere bei der Erstellung der positive Sample nötig sein kann, dass man einen Hintergrund mit einer bestimmten Graustufe in dem Bild einfügt. Eine Genauere Erläuterung der Hintergründe folgt in einem späteren Kapitel.

In Photoshop kann man über Ebene -> Neu -> Ebene... eine neue leere Ebene einfügen. Diese wir im Standard über die bestehende Bildebene gelegt. Mittels Drag & Drop kann man diese allerdings darunter verschieben. Um diese Ebenen nun mit eine Farbe zu füllen nutzen wir das Füllwerkzeug. 

![fill](/uploads/39bcf59a330e0021a78c96a60e036106/fill.png)

Dazu müssen wir allerdings als erste eine entsprechende Farbe über das Farbauswahl Werkzeug bestimmen. Es empfiehlt sich hierbei vor allem Graustufen zu verwenden. Danach kann man mit dem Füllwerkzeug einfach in die zuvor ausgewählte Hintergrundebene klicken und diese wird gefüllt.

#### Bild speichern
Das nun fertig bearbeitete Bild, egal ob mit oder ohne transparenten Hintergrund sollten nun als PNG gespeichert werden.

## Negatives

Je nach Tutorial und Komplexität des zu erkennden Objektes wird eine unterschiedliche Anzahl an negativ Bildern empfohlen. Grundsätzlich kann man aber an dieser Stelle sagen.
>  "Viel hilft viel" - Maximilian Langohr, 23.03.2018

Für die Akquise dieser negativ Bilder gibt es verschiedene Ansätze. Grundsätzlich sollten aber folgende Regeln/Empfehlungen eingehalten werden. 
1. In den Bildern sollte sich keines der Objekte befinden, welche man später erkennen möchte
2. Die Bilder sollten nicht all zu groß sein 
3. Am besten eignen sich Bilder die schon als Graustufenbild vorliegen.

### Quellen für Bilder
Im Grunde gibt es 3 Quellen für solche Bilder.
1. Bilder selbst machen (z.B. Smartphone, DSLR usw.)
2. Ganze Packages (Sammlungen usw)  mit Bilder nutzen. (https://github.com/JoakimSoderberg/haarcascade-negatives/tree/master/images Sammlung mit 3000 Bilder)
3. Bilder mittels Google Image API downloaden (https://github.com/hardikvasa/google-images-download)

## Klasifizierer erstellen

### Vorraussetzungen

1. Ein Datensatz an originalen positiven Bildern. (siehe Kapitel [Positives](# Positives)
2. Zu dem Datensatz mit positiven Bildern muss es eine Lsite geben, die alle Vorkomnisse an Objekten in einem positiven Bild enthält. Diese wird meist als info.txt abgespeichert und hat die Form:

```python
[Verzeichnis/Bildername] [Anzahl vorkommender Objekte] [X-Position Y-Position Breite Höhe]

Als Beispiel:
abc/test.jpg 1 50 50 100 100
```
3. En Datensatz mit negativen Bildern, siehe Kapitel [Negative](# Negatives) Hierzu muss ebenfalls eine Liste erstellt werden, die alle Bilder vereint. Diese Liste wird in der Regel bg.txt genannt und hat die Form 

````python
[Verziechnis/Bildname]

Zum BeispieL:

abc/test1.jpg
```



### OpenCV Annotations

#### Parameter

```python
opencv_annotations -annotations [info.txt] -images [Bilder]
```
|Parameter|Erklärung|
|---------|---------|
|`-images`|Pfad zu dem Ordner mit den positiven Bildern|
|`-annotations`|Datei in die geschrieben werden soll|

Startet man das Programm via der Konsole, erscheint ein Fenster, idem das spezifizierte Bild, bzw. das erste Bild im Ordner, angezeigt ist. Mit dem ersten Linksklick wird die Aufnahme der annotation gestartet. Das Bewegen der Maus erzeugt ein rotes Rechteck, dass vom ursprünglichen Mausklickpunkt startet. Ist das Rechteck korrekt gezogen, bestätigt ein zweiter Mausklick das gezogene Rechteck. Die Eingabe wird mit 'c' bestätigt. Wird anschließend ein weiteres Objekte markiert, wird das vorherige Rechteck grün gefärbt. Dies indiziert, dass das Rechteck gespeichert wurde. Die gespeicherte Eingabe kann nicht mehr rückgängig gemacht werden. 
Bei der Eingabe von 'n' wird da nächste Bild im Ordner geladen, falls ein Ordner angegeben wurde, ansonsten wird der Prozess beendet und die info.txt mit den entsprechenden Parametern erstellt.

### OpenCV createsamples

#### Parameter 

```python
opencv_createsamples [-img] [-info] [-vec] [-bg] [-num] [-maxidev] [-maxXYZangle] [-w] [-h] [-bgcolor] [-bgthresh] [-show]

```
|Parameter|Erklärung|
|---------|---------|
|`-img`| Beschreit das Bild (siehe Kapitel [Positives](# Positives), welches für die Erstellung der künstlichen Bilder als Grundlage dient. Dieses Bild muss cropped vorliegen. Der Hinergrund muss eine einheitliche Farbe sein, damit das Bild in die Negativbilder ohne Rand oder andere Artefakte eingebettet werden kann|
|`-info`| Spezifiziert den Speicherort, an den die Informationen für die generierten Bilder geschrieben werden. Die Datei wird, falls vorhanden, überschrieben. Sie enthält anschließend zu jedem generierten Bild die Bounding Box für das Objekt in diesem Bild|
|`-vec`| Ist der Pfad zum generierten Vectorfile, dass alle positiven Objektvorkommnisse in den Bildern darstellt|
|`-bg`| Ist die Datei in der die Auflistung der Negativbilder steht|
|`-num`| Gibt die Anzahl an psoitiven Samples an, die erstellt werden soll.|
|`-maxidev`| Gibt die maximale Abweichung des Intensivitätsgrades an|
|`-maxXYZangle`| Gibt die Rotation in X-, Y- und Z-Richtung an. Der Winkel wird in RAD angegeben. Winkel < 10° sind vernachlässigbar, da diese vom Algorithmus automatisch erkannt werden sollen.|
|`-w & -h `| Geben die Breite und Höhe in Pixeln an. Diese Werte sollten entsprechender Form des Objektes gewählt werden. Beispielsweise bei einem Pylon wird circa ein Seitenverhältnis von 1:2 vorhanden sein, weshalb die Höhe zweimal so groß wie die Breiten sein sollte.|
|`-bgcolor`| Gibt den Wert für die Hintergrundfarbe an. am beste ist eine schwarze oder weiße Hintergrundfarbe, da bgcolor dann auf 0 bzw. 255 gesetzt werden kann. Bei richtig gesetztem werden kann|
|`-bgthresh`| Gibt den Threshold Wert an, der um den `-bgcolor` Wert gesetzt wird. Die Abweichung lässt ein größeres Definitionsfeld für transparent gedachte Hintergründe zu|
|`-show`|Wichtiger Debug Tag, der angibt, ob die entstandenen Samples angezeigt werden oder nicht. Wird der Tag weggelassen, sind keine samples sichtbar, wird er mit in den Befehl gesetzt, sind die entstandenen Sampleausschnitte, also der Teil in den das Objekt in das Negativbild projiziert wurde, in der durch `-w` und `-h` spezifizierten Größe sichtbar. Für Debugging kann also eine größere Zahl für w und h gesetzt werden um das Sample besser betrachten zu können|

### OpenCV traincascade

#### Parameter 

```python
`opencv_traincascade [-data] [-vec] [-bg] [-numPos] [-numNeg] [-minHitRate] [-maxFalseAlarmRate] [-numStages] [-numThreads] [-featureType] [-mode] [-w & -h] [-precalcValBufSize] [-precalcIdxBufSize] [-nonsym] [-baseFormatSave]`

```

|Parameter|Erklärung|
|---------|---------|
|`-data`|Ordner in dem die Zwischenschritte der Stages und der finale Classifier abgelegt werden. Ordner muss vorher existieren|
|`-vec`|Pfad zum Vectorfile, dass im vorherigen Schritt erstellt wurde|
|`-bg`|Pfad zur bg.txt Datei, in der die Pafde zu den negativen Bilder liegen|
|`-numPos`|Anzahl positiver Samples anhand derer gelernt wird. Die Zahl muss mehr als 10% kleiner sein als die Maximalzahl die in der createsamples funktioniert spezifiziert wurde. (Bei 3000 samples darf höchstens `-numPos 2900` sein. Selbst dieser Wert kann noch zu hoch sein, also lieber 15% nehmen)|
|`-numNeg`|Anzahl negativer Samples die aus der bg.txt Datei gewählt werden|
|`-minHitRate`|Minimale Erkennungsrate. Dieser Wert sollte sich um 0.995 bewegen. Anhand dieses Wertes werden neue positive Samples pro Stage hinzugezogen. Je höher dieser Wert ist, desto weniger Sampels werden hinzugezogen (Bsp. 0.995 und 15 Stages, 3000 positive Samples -> `-numPos 2900`)|
|`-maxFalseAlarmRate`|Maximale Falsepositiverate für die Weak Classifier während des Trainings. 0.5 ist der Default Wert, der genommen werden sollte. |
|`-numStages`|Anzahl an zu berechnenden Stages. Ein Wert von 13 +-2 hat sich als gut herausgestellt|
|`-numThreads`|Bei paralleler Durchführung des Trainings anzugeben, auf wie viele Threads der Prozess aufgeteilt werden kann|
|`-featureType`|In unserem Fall `HAAR`. Es sind auch andere Optionen möglich, jedoch wurden diese für unser Training nicht verwendet|
|`-mode`|Gibt den Modus für die Weak Classifier an. 3 Modi sind wählbar, je nach Objekt sollte der entsprechende Modus gewählt werden um ein performantes Ergebnis zu erzielen. `ALL` bezieht alle Weak Classifier ein und wurde bei uns aufgrund von 45° Kanten genommen|
|`-w & -h`|Breite und Höhe in die die Subwindows unterteilt werden. Der Wert muss dem entsprechen, der in der Createsamples Funktion gewählt wurde|
|`-precalcValBufSize`|Für Kalkulationen vor dem vorherigen Prozess, dient zur Beschleunigung des eigentlichen Trainings|
|`-precalcIdxBufSize`|Für Kalkulationen vor dem vorherigen Prozess, dient zur Beschleunigung des eigentlichen Trainings. Sollte genau so groß gewählt werden wie `-precalcValBufSize`|
|`-nonsym`|Parameter der angibt, ob die zu erkennenden Objekte symmetrisch sind. Bei uns standardmäßig gesetzt, weil es die besten Ergebnisse erzielte|
|`-baseFormatSave`|Wichtiger Parameter der das Format des finalen Klassifizierers angibt. Muss für die Verwendung unserer Algorithmus gesetzt sein|