# Probleme die im Projekt aufgetreten sind

## Raspberry Pi 

### Image-Größe

Bei dem Bau von Paketen oder anderen Programmen kann es dazu kommen, dass die Imagegröße nicht ausreicht. Weiterhin kann es sein, dass die Größe der Auslagerungsdatei zu klein ist. Es wird empfholen beides vor dem bauen angemessen zu vergrößern.

`sudo vim /etc/dphys-swapfile`

In dieser Datei wird die Zeile mit "CONF_SWAPSIZE=100" in "CONF_SWAPSIZE=2048" geändert. Die Grösse wird in MB angegeben.

Auslagerungsdatei vergrößern

`sudo dphys-swapfile setup`

Auslagerungsdatei wieder aktivieren

`sudo dphys-swapfile swapon`


# Python

## Parallelisierung in Python

Anscheinend verhindert der Global Interpreter Lock (GIL), dass Python Threads wirklich parallel ausführt. Anscheinend werden die Threads durch GIL immer wieder unterbrochen. Dies fürht dazu, dass nicht wirklich eine Performancesteigerung stattfindet. 
Alternativ kann man Jython oder ironPython verwenden. Diese besitzen kein GIL.

Es kann allerdings zu Problemen mit bestimmten Bibliotheken kommen. Dies haben wir allerdings noch nicht getestet, da wir "noch" keine all zu großen Performance-Probleme haben.


# Testdata creation

## Kaskadenerstellung Generell

Bei der Erstellung der Kaskaden müssen UNBEDINGT gewisse Parameter beachtet werden. Beispielsweise sollte die Größe der Bilder, die für das positive boosting verwendet werden, nicht 100x100 überschreiten.
Die Natur der Pi Kamera gibt vor, dass die Bilder im 4:3 Format sind, weshalb die Auflösung nie rechteckig sein wird.
Es wird empfohlen eine Auflösung von 32x32, bzw in unserem Fall 32x24 (abzulesen aus den erstellten Bildern der Kamera) zu verwenden. Diese Werte müssen beim erlernen der Kaskaden angegeben werden.

## Opencv_annotations

Die Dreiecke, die im Programm gezogen werden, müssen wirklich so präzise wie möglich gezogen werden. Sie sind der Indikator für später, welches Dreieck gezogen wird. Man sollte sich eine "interne" Regel erstellen. Beispiel:
Pylonen. Ich ziehe das Dreieck immer unten links an der Ecke, an dem der Kegel in die Bodenform übergeht.
Dieses Schema soll sich über alle Bilder ziehen, da es den Algorithmus sonst beim lernen verwirrt.

## Opencv_createsamples

Dieser Befehl ist vielseitig verwendbar (4 Anwendungsfälle). Ursprünglich dachten wir, wir nehmen die einfache Version, einfach die Liste an positiven Bildern (In der Regel info.dat oder info.txt durch opencv_annotations erzeugt) und speisen diese ein, sowie die bg.txt, die für die negativen Bilder steht, geben ihm den vector in den es soll und fertig.

`opencv_createsamples -info ./info.dat -vec pos.vec -num 20 -w 32 -h 32`

In diesem Beispiel wurden nur die positiven samples aus der info.dat genommen, die Höhe und breite mit 32 festgelegt (was übrigens falsch ist... es müsste 32x24 sein, aber hey, man lernt dazu und nie aus), und das ganze in die pos.vec geschrieben, die dann für das trainieren verwendet wird.
Das Problem ist nun, dass der Befehl sehr vielseitig ist. obiger Befehl hat uns 20 samples erzeugt, solange er 20 samples erzeugen konnte. -num ist hierbei der limitierende Faktor.
Lässt man -num weg, werden soviele samples wie möglich erzeugt. Hierbei entsteht übrigens ein parsing Fehler, weil das Programm jede Zeile liest, und keine Fehlerbehandlung für eine leere Zeile hat, und diese versucht mit zu lesen... Wow. Such Program. Much Engineering. Many Parsings. Gorgeous.
Wir hätten jedoch das Programm auch so nutzen können, dass ein Bild mit mehreren Hintergründen verwendet wird und die annotations hierzu gelesen und neu generiert werden. Dieser Befehl sieht so aus:

`opencv_createsamples -img ./positive/img$i.jpg -num 10 -info ./info.dat -bg ./bg$bgcount.txt -maxxangle 0.6 -maxyangle 0 -maxzangle 0.3 -maxidev 100 -bgcolor 0 -bgthresh 0 -w 32 -h 24`

Hier werden per Schleifeniteration alle positiven Bilder gewählt, 10 samples erstellt, die info.dat gelesen mit den annotations, wo die Pylonen im Bild sind, ein neuer Background aus bgX.txt gewählt (X ist eine Zahl zwischen 0 und 9), eine Winkelverzerrung in x,y und z Richtung angewandt, maximale Intensitätsabweichung für vermeidung von Kanten, Hintergrundfarbe und dessen Farbtoleranz.
Dieser Befehl kann also aus 100 Samples sehr "einfach" 1000 machen. 
ABER: die erstellten Samples werden schlecht random generiert. Anscheinend über die Zeit. Deshalb MUSS bei der Erstellung der Samples ein sleep eingehalten werden. Wir haben den Sleep Wert von einer Sekunden gewählt. Ergo dauert die Erstellung von 1000 samples mindestens 100 Sekunden alleine durch den Sleep Timer.
Durch nutzen der sleep Funktion sind die Namen der erstellten Samples unterschiedlich, ansonsten wären diese gleich und würden überschrieben werden.
Dies erklärt auch die 3600 Samples die ursprünglich raus kamen... Der Prozess hat circa 36 Sekunden gedauert alle 1000 Samples zu erstellen, ergo gab es nur 360 samples.

## opencv_traincascade

Mögliche Fehlerfälle:
1.  Killed -> Speicher zu klein. Es werden harte Kopien von den Bildern gemacht (durch OpenCV), ergo kann der Speicher mal schnell zu klein sein.
Lösung:
Precalc memory erhöhen, Samples kleiner wählen (meistens 32x24) und beten.
2.  a) Branch terminating (oder so ähnlich...) Fehler beim einlesen der bg.txt. Kontrollieren, dass wirklich alle Files vorhanden sind, am besten den Befehl `find /"NEGATIVE_SAMPLES_ORDNER" -iname "*.jpg" > bg.dat` ausführen, um die bg.dat zu generieren.
b) Ein weiterer Fehler kann sein, dass man für die gegebene Anzahl an Stages bereits bei einer so hohen Rate ist, dass weitere Bilder zu laden für den Algorithmus keinen Sinn ergibt (Bspw.: -numStages 10 und bei Stage 8 wird der Fehler geworfen). Man kann dann die Anzahl an Stages erhöhen auf bspw. 13 und den Trainingsvorgang neu laden.
3.  Bei einer Stage sind nur wenige Rounds: Es sollten bei den niedrigeren Stages zwar weniger Rounds sein, aber je höher die Stage ist, desto mehr Rounds sollte es geben. Du hast zu wenige Samples, wenn er nach 2 Rounds in Stage 10 durch ist.
4.  Kryptischer Fehler, der sagt, dass col und rows vom Bild nicht passen. Dies bedeutet, dass in der pos.vec, die durch die opencv_createsamples generiert wurde, andere Werte für Höhe und Breite angegeben wurden. Die Werte müssen in beiden Fällen übereinstimmen.
5.  Overfitting. Es sollte eine acceptanceRatio von irgendetwas mit 0.0004... angestrebt werden, ansonsten ist das Ergebnis im Zweifel overfitted. In manchen Fällen kann es jedoch sein, dass ein kleinerer Wert erzielt werden muss!
6.  "out of positive samples". Es kann passieren, dass die Stage so hoch geht, dass mehr positive samples verwendet werden, als vorhanden sind. Pro Stage werden immer mehr positive samples verwendet (bsp.: auf Stage 9 werden bei gestarteten 850 Samples schon 933 verwendet), also immer weniger samples angeben als man eigentlich verwendet. Faustregel sind 10% abziehen, je nachdem wieviele Stages es jedoch sind, noch mehr abziehen (bei 10 Stages gehen 10%, bei mehr wird es eng).
7.  "Out of Range error" aka Most fucked up error ever. Es waren leere samples bei uns im Ordner gelegen. Wir haben dies nur herausgefunden, weil wir die Bilder auf das Onedrive geladen haben. Hier hat der Uploader einen Fehler geworfen, dass 3 Dateien (Also Bilder) leer sind. Das hat uns dazu gebracht, diese zu überprüfen. Samples 500-502 waren korrumpiert. Wir haben diese gelöscht, die bg.dat neu generiert, sowie die pos.vec und das programm läuft durch.
8.  `-nonsym` und `-baseFormatSave` vergessen. Diese beiden Commands müssen im Befehl unbedingt angeführt werden. Ansonsten ist das Format, welches für die Kaskaden generiert wird, nicht korrekt.
9.  "Training terminated due to marked leaf false alarm rate achieved" ist an sich kein Fehler, sondern zeigt, dass auf der entsprechenden Stage mit der FalseAlarmRate und der HitRate ein gutes Trainingsergebnis erzielt wurde. Wird dieses Trainingsergebnis in einer frühen Stage erzielt, ist der Klassifizierer sehr wahrscheinlich unbrauchbar, da dies bedeuten würde, dass ein guter Klassifizierer auf Stage 4 bereits gefunden wurde, was nicht sein kann.