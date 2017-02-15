PROSTd bietet die Möglichkeit per CSS nach eigenen Wünschen gestaltet zu werden.

_Tipp: Wenn in den Einstellungen der Developertoolbutton eingeschaltet wird, erscheint neben den Tabs ein Schalter mitdem man den HTML-Inspektor einschalten kann. So kann man die Stylevererbung der Elemente untersuchen oder Dinge ausprobieren._

## Vorraussetzungen
Im Datenverzeichnis ist eine Datei "style.css" anzulegen. Findet PROSTd beim start diese Datei vor, wird sie eingebunden und benutzt.

## Beispiele

### Projektitem in der Monatsliste einfärben
![itemrot](https://cloud.githubusercontent.com/assets/3751286/22729328/94ce138a-ede2-11e6-864c-63643940bf4e.png)

Dazu wird die Projket-ID benötig. Diese ist unter dem Tab "Projekte" und klick auf das entsprechende Projket zu finden. Sie steht ganz oben. In diesem Beispiel nehme ich mal an sie hieße "testprojekt123".

In der "style.css" schreibe man folgendes: 

	.monatsliste .testprojekt123 {background-color: #ff0000;}

Nach dem Neustart von PROSTd ist der Eintrag rot (#ff0000) hinterlegt.

### Projektitem in der Monatsliste wie Wochenende stylen (z.B: für Krankheits-, oder Ausbildungstage)
![krank](https://cloud.githubusercontent.com/assets/3751286/22729244/30c0ff10-ede2-11e6-824b-76186751957b.png)

Dazu wird die Projket-ID benötig. Diese ist unter dem Tab "Projekte" und klick auf das entsprechende Projket zu finden. Sie steht ganz oben. In diesem Beispiel nehme ich mal an sie hieße "krank_5074".

In der "style.css" schreibe man folgendes: 

	.monatsliste .tr_krank_5074{
		background-color:#888888;
	}
	.monatsliste .krank_5074{
		border:0;
		
	}
	.monatsliste .krank_5074 a{
		background-color:transparent;
		color:#fff;
	}
	.monatsliste .krank_5074 .inputKommentar{
		display:none;
	}

Mit `.monatsliste .tr_krank_5074` wird die Zeile in der Tabelle angesprochen und dunkelgrau gefärbt.

Dann wird mit `.monatsliste .krank_5074` der Rand ausgeschaltet. 

Das Projektitem in der besteht Monatsübersicht besteht aus mehreren Elementen, mit `.monatsliste .krank_5074 a` wird der Titel angesprochen und umgefärbt (transparenter Hintergrund, weiße Textfarbe).

Nun werden bei `.monatsliste .krank_5074 .inputKommentar` das nicht benötigte Komantarfeld ausgeblendet.

Damit bei Krankheitstagen auch die monatlichen Gesammtstunden richtig berechnet werden können, muss die **Projektart auf U** stehen. Neben der richtigen Stundenberechnung erbt der Projekteintrag in der Monatsliste auch die Styles von Urlaub (keine Anzeige der Art- und Stundeneingabefelder).
Am besten man stellt die Defaultstundentyp in den Projekteinstellungen auf **U**, dann wird jeder neue Eintrag in der Monatsliste richtig funktionieren.

### Projektliste Projekte gestalten
ab Version 0.1.10 haben die Einträge in der Projektliste auch Klassen zugewiesen und können gestaltet werden.

Die Zeile Urlaub kann man mit folgendem Code einfärben:

	.projektliste tr.pltr_urlaub{
		background-color:rgba(255,204,153,0.2);
	}

`.projektliste tr.pltr_` muss immer sthen, sonst werden die Defaultwerte nicht überschrieben. 