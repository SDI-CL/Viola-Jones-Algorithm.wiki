
# Inhalt
### [Probleme im Projekt](probleme)
Eine Übersicht der Probleme und Herausforderungen, die uns während der Bearbeitung des Projektes untergekommen sind.
### [Viola-Jones](https://i3gitlab.cs.fau.de/SDI/Viola-Jones/wikis/classifier)
In diesem Artikel wird ausführlich erklärt, wei man den Viola-Jones Algorithmus auf ein beliebiges Objekt antrainieren kann und was man dabei alles beachten muss.

### [VJCMS.py] (usage)
Eine genaue Dokumentation zu der Funktionsweise und Anwendung unseres Programes


# Ziel

Mittels der Kamera des Raspberry Pi sollen Pylonen und Verkehrsschilder erkannt werden und deren Position im Bild ausgegeben werden. 

Mit Hilfe eines Raspberry Pi 3 und der bereitgestellten Kamera PiCamera sollen eine Reihe von Verkehrsschilder und Pylonen erkannt werden. Im Anschluss soll die Position und ein entsprechendes Label zurückgegeben werden.

# Versuchsaufbau

Ein Rapsberry Pi Modell 3 soll auf dem RC Car montiert werden und mit einer Pi Kamera erweitert werden. Auf dem Raspberry läuft das Betriebssystem ROS. Auf dem ROS wird eine Version von Opencv laufen, die wir für die Umsetzung des Viola Jones Algorithmus verwenden.
Der Klassifizierer für den Viola Jones Algorithmus und die damit einhergehende Erkennung der Pylonen und Schilder (Stop, Vorfahrt beachten und Vorfahrtsstraße) wird auf einem anderen System entwickelt, da hierbei Performance und Arbeitsspeicher wichtig sind um die Klassifizierer anzutrainieren.
Für die Samples wird die Kamera des PI genutzt. Die anschließende Weiterverarbeitung der Bilder für den Algorithmus geschieht mit den Opencv Bibliotheksfunktionen. Diese sind:
Opencv_annotations, Opencv_createsamples, Opencv_traincascade. Die genauen Funktionsaufrufe werden später erklärt.
Die somit erstellten Kaskaden werden dann in den Algorithmus eingebettet.
Für Testzwecke haben wir ein Probevideo von Pylonen und (TODO) Schildern erstellt. Der Algorithmus kann somit direkt auf das Video angewandt werden und dessen Korrektheit sowie Funktionalität somit geprüft werden.
Abschließend gilt es, die oben beschriebenen Funktionalität auf dem RC Car selbst zu testen, da zu Entwicklungszwecken das RC Car außer Acht gelassen wird.

# Status

**17.01.18**

Zur Zeit versuchen wir den Klassifizierer für Pylonen und im zweiten Schritt für Verkehrsschilder anzutrainieren.

---

**18.01.18**

Wir haben es geschafft, einen Klassifizierer für Pylonen, mit 5 positiven und 37 negativen Bildern, zu erstellen. Die Anzahl an Negativbildern entsprang meiner Lust, wie ein blöder mit dem Pi in der Hand rum zu laufen, und je Bild ~7 Sekunden zu warten.
Nachtrag: Der Klassifizierer war schei*e.

---

**11.02.18**

Nachdem wir sehr viel mit den Parametern getuned haben, und das beste was heraus kam ein Klassifizierer war, der die Pylonen halbwegs erkannt hat, aber sehr sehr viele FalsePositives hatte, haben wir erkannt, dass es nicht am traincascade liegt, dass unser Klassifizierer nicht funktioniert. Ergo liegt es an den Bildern.

---

**15.03.18**

Das obige Ergo ist falsch. Die Erstellung der Samples ist der Knackpunkt. Hierbei müssen BGColor und BGThreshold entsprechend gesetzt sein, um gute positive Samples zu erstellen. Außerdem müssen die Bilder der positiven Objekte cropped sein, sodass nur noch das Objekt in ihnen vorkommt.

---

**27.03.2018**

Es können mittlerweile alle Schilder (Stop, Vorfahr gewähren, Vorfahrtsstraße) erkannt werden. Dabei haben wir nur eine sehr kleine False-Positives Rate. 
Verkehrs-Cones hingegen stellen immer noch ein Problem dar. 
Alle wichtigen Funktionalitäten wurde implementiert und weitestgehend dokumentiert.


# Nächster Schritt

**17.01.18**

Testen unserer Implementierung an Hand der vorher antrainierten Klassifizierer.

---

**18.01.18**

Erste Tests zeigten, dass der Klassifizierer nicht genügte. Die Einstellungen waren eine Minhitrate von 0.95, 5 positive sowie 37 negative Bilder. Wir werden die Minhitrate hochschrauben und mehr Bilder zur Verfügung stellen.

---

**12.2.18**

Wir müssen die Bilder für unseren Pylonenklassifizierer komplett neu aufnehmen und fein säuberlich überprüfen. Anschließend werden wir dazum unter Zuhilfenahme der Negativbilder, neue positive Samples mit opencv_createsamples erstellen. Ziel wird es sein, circa 1000 positive samples zu haben.
Anschließend werden wir den traincascade-lauf erneut starten.

