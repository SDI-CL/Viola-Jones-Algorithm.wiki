# Software Requirements

Um VJCMS nutzen zu können sind einige Voraussetzungen nötig. 
Entwickelt und getestet wurde das Ganze auf dem Raspberry Pi 3 mit Ubuntu MATE und ROS.
Das Script funktioniert aber auch auf anderen OS und Geräten, falls diese folgende Software-Voraussetzungen erfüllen. Alle Befehle und Anleitungen in dieser Dokumentation beziehen sich allerdings auf die oben genannten Konfiguration.

### Update des OS
```bash
sudo apt-get update
sudo apt-get upgrade
```
### Installation git

```bash
sudo apt-get install git
```

### Repository clonen


```bash
git clone git@i3gitlab.informatik.uni-erlangen.de:SDI/Viola-Jones.git
```
### pip installieren

```bash
sudo apt-get install python-pip
```
### termcolor installieren

```bash
sudo pip install termcolor
```

### openCV installieren

Für den Raspberry Pi gilt leider, dass man OpenCV selbst bauen muss. Dazu gibt es hier eine gute Anleitung:

https://github.com/Tes3awy/OpenCV-3.2.0-Compiling-on-Raspberry-Pi

ACHTUNG !!
Bei der Installation können zwei größere Probleme auftreten.
1. Der Pi kann auf Grund des hohern Rechenaufwandes überhitzen. Dazu ist es zu empfehlen etweder einen passiven oder am Besten einen aktiven Kühler auf der CPU zu installieren.
2. Der Arbeitsspeicher des Pi reicht nicht aus um OpenCV zu installieren. Es empfiehlt sich dis Swap-File zu erweitern um genügen Speicher zur Verfügung zu haben

Auf einem Desktop Rechner oder vergleichbaren kann openCv wie folgt installiert werden.

```bash
sudo apt-get install python-opencv
```