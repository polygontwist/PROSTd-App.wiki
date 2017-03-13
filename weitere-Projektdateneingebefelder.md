Benötigt man unter "meine Projekte" im Projekt noch weitere Datenfelder, kann man sie relativ einfach hinzufügen.
Dazu öffne man die entsprechende Projektdatei in einem Texteditor. Dort befindet sich ein Objekt "info":
> "info":{
> 	"isended":false,
> 	"auftraggeber":"",
> 	"projektleiter":"",
> 	"startdatum":"2017-02-23",
> 	"enddatum":"",
> 	"status":"",
> 	"defaulttyp":"R",
> 	"projektart":[],
> 	"gruppe":[]
> }

Nun kann man dort z.B. "Bemerkung":"" hinzufügen. **Achtung, es dürfen nicht die Kommas vergessen werden!**
> "info":{
> 	"isended":false,
> 	"auftraggeber":"",
> 	"projektleiter":"",
> 	"startdatum":"2017-02-23",
> 	"enddatum":"",
> 	"status":"",
> 	"defaulttyp":"R",
> 	"projektart":[],
> 	"gruppe":[],
> 	"Bemerkung":""
> }
Hier muß hinter "gruppe":[] ein Komma gesetzt werden, danach kommt der neue Eintrag.

Nun steht ein neues eingabefeld zur Verfügung.