PROSTd bietet die Möglichkeit per CSS nach eigenen Wünschen gestaltet zu werden.

## Vorraussetzungen
Im Datenverzeichnis ist eine Datei "style.css" anzulegen. Findet PROSTd beim start diese Datei vor, wird sie eingebunden und benutzt.

## Beispiele
### Projketitem in der Monatsliste einfärben
Dazu wird die Projket-ID benötig. Diese ist unter dem Tab "Projekte" und klick auf das entsprechende Projket zu finden. Sie steht ganz oben. In diesem Beispiel nehme ich mal an sie hieße "testprojekt123".

In der "style.css" schreibe man folgendes: 

`.monatsliste .projektitem .testprojekt123 {background-color: #ff0000;}`

Nach dem Neustart ist der Eintrag rot (#ff0000) hinterlegt.
