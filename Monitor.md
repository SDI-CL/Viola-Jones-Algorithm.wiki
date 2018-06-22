# monitor.py

Mit monitor.py kann der Video-Stream von VJCMS angezeigt werden, falls dort die Option mittels dem Parameter network ausgewählt wurde. Es ist wichtig für die Funktionsweise, dass die IP des Servers über die Parameter mit angegeben wird.

## Parameter

| Parameter | Werte | Default| Bemerkung |
|-----------|-------|--------|-----------|
| --ip | String | localhost | IP-Adresse des Servers|
| --port | int | 5001 | Port des Servers|

## Logging
Auch monitor.py verwendet die gleiche Klasse für das Logging wie VJCMS. In diesem Fall ist aber festgeschrieben, dass alle Meldungen angezeigt und entsprechend ins Log-File eingetragen werden.

