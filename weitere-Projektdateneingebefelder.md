Benötigt man unter "meine Projekte" im Projekt noch weitere Datenfelder, kann man sie relativ einfach hinzufügen.
Dazu öffne man die entsprechende Projektdatei in einem Texteditor. Dort befindet sich ein Objekt "info":

	"info":{
	 	"isended":false,
	 	"auftraggeber":"",
	 	"projektleiter":"",
	 	"startdatum":"2017-03-13",
	 	"enddatum":"",
	 	"status":"",
	 	"defaulttyp":"R",
	 	"projektart":[],
	 	"gruppe":[]
	 }

Nun kann man dort z.B. "Bemerkung":"" hinzufügen. **Achtung, es dürfen nicht die Kommas vergessen werden!**

	"info":{
	 	"isended":false,
	 	"auftraggeber":"",
	 	"projektleiter":"",
	 	"startdatum":"2017-03-13",
	 	"enddatum":"",
	 	"status":"",
	 	"defaulttyp":"R",
	 	"projektart":[],
	 	"gruppe":[],
	 	"Bemerkung":""
	 }

Hier muß hinter _`"gruppe":[]`_ ein Komma gesetzt werden, danach kommt der neue Eintrag.
Die Reihenfolge ist nicht relevant, man könnte den neuen Eintrag auch vor Status setzen:

	"info":{
		"isended":false,
		"auftraggeber":"",
		"projektleiter":"",
		"startdatum":"2017-02-23",
		"enddatum":"",
		"Bemerkung":"",
		"status":"",
		"defaulttyp":"R",
		"projektart":[],
		"gruppe":[]
	}

Beachte die Kommas!

Nun steht ein neues Eingabefeld zur Verfügung.

Nicht benötigte Felder können auch gelöscht werden.

Daten in _`""`_ sind vom Typ String, _`[]`_ sind Arrays, wenn _`true`_ oder _`false`_ steht wird eine Schalter angezeigt (Typ=Checkbox).