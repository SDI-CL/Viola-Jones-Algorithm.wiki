# VJCMS
Viola-Jones Camshift (VJCMS) dient dazu Verkehrszeichen und Pylonen im Videostream der PiCamera zu erkennen und deren Position mit einem entsprechenden Label auszugeben.

## [Requirements](requirements)


## Parameter

| Parameter | Werte | Default| Bemerkung |
|-----------|-------|--------|-----------|
| --debug | {0,1} | 0 | 0 = use PiCamera, 1 = use Video|
| --mode | {0,1,2} | 0 | 0 = detect and track, 1 = detect, 2 = optimized|
| --video | {True,False} | False | True = Videoaufzeichnung der Aktuellen Session|
| --network | {0,1,2} | 0 |0 = use local monitor, 1 = stream to server, 2 = no stream|
| --ip | string |localhost| ip address of server|
| --port | int | 5001| port of server |
| --verbose | {0,1,2} | 2| 0 = alle, 1 = WARNING, ERROR , 2 = ERROR|
| --track | int |50 | Number of frames you want to track the object after detection|
| --skip | int | 5 | Number of frames to be skipped if no object is found|
| --objects | {cone,face,stop,way} | cone | append objects to be tracked |

### `--debug`
Der Debug-Modus nutzt ein Video, dass anstelle der PiCamera verwendet wird. Dieses Video liegt in `/videos`. 

### `--mode` 
Es werden zwei Modus unterstützt. Zum einen `detect_and_track`, zum anderen `detect`.

#### detect_and_track
Bei diesem Modus werden die Objekte nicht nur erkannt, sonndern auch für `--track` Frames getrackt. Dabei wir Camshift für die Verfolgung der Objekte genutzt. Weiterhin wird die Position jedes erkannten Objektes ausgegeben. Allerdings immer nur dann, wenn das Objekt gerade durch Viola-Jones erkannt wurde und nicht während diese durch Camshift getrackt wird.

#### detect
In diesem Modus werden die Objekte nur erkannt und die Position ausgeben. Dazu wird jeder Frame untersucht und nur die Frames über die Ausgabe angezeit, die auch mindestens ein Objekt enthalten.

#### optimized
Mit diesem Modus sollen einige Optimierungen  getestet werden, die die Performance des Programmes erhöhen sollen. Dieser Modus macht nur in Verbindung mit der Erkennung von Verrlehrsschildern Sinn, da hier das mittlere Drittel des Frames ignoriert wird und nur die beiden äußeren Drittel durch Viola-Jones untersucht werden. 

Grob beschrieben, wir der Frame in zwei gleichgroße Subframes geteilt. Jeder Subframe ist ein drittel es ursprünglichen Frames groß. Dabei wird der Frame allerdings nur in der horrizontalen aufgeteilt.  Für jeden Subframe gibt es nun eine Viola Instanz, die diesen nach den entsprechenden Objekten untersucht und die Ergebnisse zurückgibt. 
Die Ergebnise des rechten Subframes werden jetzt noch auf die Kodrinaten des orginalen Frames umgerechent und die Bounding-Boxes werden eingezeichnet.

### `--network`
Im Network-Modus wird die Ausgabe des Programs über das Netzwerk an einen Server geschickt. Dazu müssen die IP-Adresse (`--ip`) und der Port (`--port`) des Servers angegeben. Die Ausgabe des Streams erfolgt dann über [monitor.py](https://i3gitlab.cs.fau.de/SDI/Viola-Jones/wikis/monitor). Alternativ kann man über `--network 2` einstellen, dass überaupt kein Ausgabe-Stream erzeugt wird. 

### `--objects` 

Als Default werden Cones erkannt. Möchte man z.B. nur Gesichter erkennen gibt man dies mittels `--objects face` an. Will man aber jetzt noch Stopschilder erkenen gibt man `--objects face --objects stop`

### `--verbose`
Über die Option `--verbose` kann angeben werden, mit welchem Level geloggt werden soll. Es gibt folgende Level:

|ID | Name | Bemerkung|
|---|------|----------|
| 0 | INFO, WARNING, ERROR |Alle Meldungen werden ausgegeben und ins Log geschrieben|
| 1 | INFO,WARNING |Bis auf kritische Fehler werden alle Meldungen ausgegeben|
| 2 | ERROR | Nur kritische Fehler, die auch zum Abbruch führen werden ausgegeben|

### Beispiele

#### Szenario 1
```bash
python VJCMS.py --mode 1 --network 1 --ip 192.168.0.5
```
In diesem Beispiel verwenden wir den Modus 1, sprich es wird nur Viola-Jones verwendet und die Objekte nicht getrackt. Weiterhin streamen wir das Video an unseren Server mit der IP-Adresse 192.168.0.5. Nachdem wir nicht explizit angegeben haben welche Objekte wir erkennen möchten, werden automatisch nur Cones erkannt.

#### Szenario 2
```bash
python VJCMS.py --debug 1 --objects face --objects stop
```
Mit diesem Befehl verwenden wir anstelle der PiCamera das in dem Ordner /videos bereitgestellte Testvideo. Weiterhin wollen wir in diesem Fall Gesichter und Stopschilder erkennen.




## How-To

### Neues Objekt hinzufügen

Um ein neues Objekt hinzufügen zu können benötigt man natürlich als erstes einen entsprechenden Klassifizierer. Der Klassifizierer kommt in den Ordner `/code/python/cascades` . 
Im nächsten Schritt muss man ein entsprechendes Object in der Datei `/code/python/utils/Viola.py` hinzufügen. Dazu in der Funktion `find_objects` einfach eine neue if-Bedingung hinzufügen und darunter, entsprechende dem namen des Objects folgende Zeilen hinzufügen:

```python
wayDetect = ObjDetector('cascades/vorfahrt_cascade.xml')
wayRects = wayDetect.detect(gray, scaleFactor = 1.1, minNeighbors = 5, minSize = (10, 10))
allRects.append(self.tag_list(wayRects,"Right_of_way"))

```
Im ersten Schritt wird ein neuer Detector angelegt und diesem der Klassifier übergeben. Im zweiten Schritt werden im aktuellen Frame die Objekte erkannt und die umgebenden Rechtecke (Bounding Boxes) zurückgegeben. Als letztes werden die Einträge der Liste mit dem entsprechenden Label versehen und einer Liste angehängt, die am Ende der Funktion `find_objects` zurückgegeben wird.

Zum Schluss muss (kann) man die Datei VJCMS.py bearbeiten. Zu Begin der Datei werden die einzelnen Eingabeparameter initialisiert und auch deren Hilfe-Text definiert. Hier sollte man in der Zeile für den Parameter `--objects` das neue Object, bzw. dessen Abkürzung im Hilfe-Text mit angeben.
