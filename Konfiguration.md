Die Konfiguration des Programmes muss vor dem Start erfolgen.

Sie erfolgt in 2 Konfigurationsdateien, die im Format einer [Java-Properties-Datei](https://de.wikipedia.org/wiki/Java-Properties-Datei) geschrieben sind. Für die Etiketten dienen [SVG-Dateien](https://developer.mozilla.org/de/docs/Web/SVG) als Vorlage.

_Änderungen an den Konfigurationsdateien werden erst nach einem erneuten Start des Programmes aktiviert._

## Konfiguration des Druckers

Der Drucker wird in der Datei `signed_printer.properties` konfiguriert.
Folgende Properties können definiert werden:

Name                                | Wert
------------------------------------|--------------------------------------------------------------------
`signed.printer.name`               | der Name des Druckers an, wie er in der Windows-Systemsteuerung im Bereich "Geräte und Drucker" angezeigt wird.
`signed.printer.page.orientation`   | das Format der Seite, Werte: `portrait` (Hochformat) oder `landscape` (Querformat)
`signed.printer.page.width` 	    | die Breite der Seite in mm
`signed.printer.page.height` 	    | die Höhe der Seite in mm
`signed.printer.page.border.top`    | oberer Rand in mm
`signed.printer.page.border.left`   | linker Rand in mm
`signed.printer.page.border.bottom` | unterer Rand in mm
`signed.printer.page.border.right`  | rechter Rand in mm
`signed.printer.rotation`           | Drehung der Ausgabe (Werte: `0`, `90`, `180`, `270`) 

## Konfiguration des Programms
Die Konfiguration erfolgt in der Datei `signed_cfg.properties`. Folgende Properties stehen zur Verfügung:

### Allgemeines
Name                                | Wert
------------------------------------|--------------------------------------------------------------------
`signed.application.title`          | Name des Programms, der oben in der Titelzeile angezeigt wird.
`signed.application.1stbarcode`     | erster Barcode der beim Programmstart automatisch übernommen wird.
`signed.sru.url`                    | Link zur SRU-Schnittstelle. <br> Der Platzhalter `${barcode}` wird zur Laufzeit mit dem zu suchenden Barcode ersetzt.
`signed.loanindicator.${code}`      | Text für die Anzeige des Ausleihindikators. <br>${code} enthält die ID des Ausleihindikators.
`signed.xpath.object`               | XPath-Ausdruck des Signatur-Feldes im PicaXML-Datensatz.
`signed.xpath.object.signature`     | XPath-Ausdruck für die Signatur innerhalb des Signatur-Feldes.
`signed.xpath.object.location`      | XPath-Ausdruck für den Standort innerhalb des Signatur-Feldes.
`signed.xpath.object.loanindicator` | XPath-Ausdruck für den Ausleihindikator innerhalb des Signatur-Feldes.

#### Beispiel:
``` text
signed.application.title    =UB Rostock: Signaturetikettendruck
signed.sru.url              =http://sru.gbv.de/opac-de-28?version=1.1&operation=searchRetrieve&query=pica.bar%3D${barcode}&maximumRecords=1&recordSchema=picaxml
signed.loanindicator.a      =bestellt/keine Fernleihe
signed.loanindicator.o      =keine Angabe/keine Fernleihe
signed.loanindicator.z      =Verlust/keine Fernleihe                                          
signed.xpath.object         =//pica:datafield[@tag='209A' and ./pica:subfield[@code='x']='00' and following-sibling::pica:datafield[@tag='209G'][1]/pica:subfield[@code='a']='${barcode}'][last()]                                          
signed.xpath.object.signature     =./pica:subfield[@code='a']
signed.xpath.object.location      =./pica:subfield[@code='f']
signed.xpath.object.loanindicator =./pica:subfield[@code='d']
```
	
Für die weitere Konfiguration ist ein grundlegendes Verständnis von Regulären Ausdrücken notwendig. Die Syntax findet man u.a. in der Java-Dokumentation zur Klasse [Pattern](https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html).<br> _Zu beachten ist, dass `\` in Properties-Dateien als `\\` geschrieben werden._

### Templates
Es können mehrere Etikettenvorlagen verwendet werden. Die Auswahl erfolgt über Reguläre Ausdrücke, die der Reihe nach auf die Signatur angewendet werden. Wird kein Regulärer Ausdruck angegeben, erscheint die Vorlage in der Auswahlbox innerhalb der Anwendung und kann von Hand ausgewählt werden.

Name                                       | Wert
-------------------------------------------|--------------------------------------------------------------------
`signed.template.pattern.${num}.${kürzel}` | ein Regulärer Ausdruck, der den Aufbau der Signatur beschreibt, für die das Etikett verwendet werden soll. <br> `${num}` legt die Reihenfolge fest, in der die Regulären Ausdrücke getestet werden sollen. <br> `${kürzel}` ist die ID des Etiketts, die im weiteren Verlauf der Konfiguration für das Etikett verwendet werden soll.

#### Beispiel:
``` text
signed.template.pattern.01.lbb=([!].*(LBB|R116).*[!]).*
signed.template.pattern.02.rvk=([!].*[!])([A-Z][A-Z]\\s).*
signed.template.pattern.03.mag=.*
signed.template.pattern.04.son=
```

### Etiketten

Die Signatur wird mittels Regulärer Ausdrücke in verschiedene Bestandteile zerlegt. Diese Teile werden dann bestimmten Elementen in der Vorlagendatei zugewiesen.
Als Eingabe für den Regulären Ausdruck wird die Pica3-Notation: `!Standort!Signatur` verwendet.

Für die Konfiguration des Etiketts stehen folgende Properties zur Verfügung:

Name                                     | Wert
-----------------------------------------|--------------------------------------------------------------------
`signed.label.${kürzel}.name` 	         | der Name des Etiketts, der in der Anwendung angezeigt wird.<br> `${kürzel}` ist eine der IDs die zuvor definiert worden sind.
`signed.label.${kürzel}.templatefile` 	 | der Dateiname der SVG-Datei, die das Layout des Etiketts beschreibt.
`signed.label.${kürzel}.noprint` 	     | Liste von Elementen in der SVG-Datei, die nur angezeigt, aber nicht gedruckt werden sollen (z.B. Rahmen). <br>_Veraltet: Verwenden Sie die Klasse `noprint` in der SVG-Datei_
`signed.label.${kürzel}.regex`           | Regulärer Ausdruck, der die komplette Signatur beschreibt. Teile die im Etikett gedruckt werden sollen, werden als Named Capturing Group `(?<name>...)` gekennzeichnet.
`signed.label.${kürzel}.line.${line_id}.replace.${alt}=${new}` | ersetzt den Wert `${old}` durch `${new}` in der Zeile `${line_id}` im Etikett `${kürzel}`

#### Beispiel
``` text
signed.label.mag.name         =UB Magazin
signed.label.mag.templatefile =ubr_magazin.svg
signed.label.mag.noprint      =border
signed.label.mag.regex        =^([!].*[!])(?<zeile1>[A-Za-z0-9]+)\\s?(?<zeile2>[-\\.]?[^\\s-\\.]+)\\s?(?<zeile3>[-\\.]?[^\\s-\\.]+)(?<zeile4>.*)$
```

## Etikettenvorlagen

Die Definition der Etikettenvorlagen erfolgt im [SVG-Format](https://developer.mozilla.org/de/docs/Web/SVG). Dieses ist XML-basiert und kann daher mit einem beliebigen Texteditor bearbeitet werden. Außerdem lassen sich SVG-Dateien im Webbrowser anzeigen, um die Konfiguration überprüfen zu können.
* Über das ID-Attribut von `<text>` oder `<tspan>`-Elementen kann das Programm die Stellen erkennen, an denen dynamisch Texte ersetzen werden müssen. Die Textdaten in diesen Elementen dienen zur Orientierung beim Erstellen der Vorlage. Sie werden durch das Programm automatisch gelöscht.
* Durch Setzen des Attributes `class="noprint"` könne bestimmte Elemente (z.B. der Rand) von der Ausgabe auf dem Drucker ausgeschlossen werden. Sie werden dann lediglich in der Vorschau angezeigt.
* Durch Setzen des Attributes `aria-label="Bezeichnung"` kann der Feldname definiert werden, wie er in der Eingabemaske angezeigt werden soll.


#### Beispiel `ubr_magazin.svg`:
``` xml
<?xml version="1.0" encoding="UTF-8"?>
<svg  xmlns="http://www.w3.org/2000/svg"
      xmlns:xlink="http://www.w3.org/1999/xlink"
      width="27mm" height="35mm"
      viewBox="0 0 102 132">
<!--  viewBox wird benötigt für auto-zoom in swing.JSVGCanvas. 
      Berechnung aus width und height (mm -> pixel): x * 96 / 25.4  -->
    <rect id="border" class="noprint" x="0.2mm" y="0.2mm" width="26.6mm" height="34.6mm" rx="3mm" ry="3mm" 
          style="fill:none;stroke:black;stroke-width:0.2mm;" />
    <text x="12px" y="18px" style="fill:black;font-family:Arial;font-size:10pt;">UB Rostock</text>
    <text style="fill:black;font-family:Arial;font-size:14pt;font-weight:bold">
        <tspan id="zeile1" aria-label="Zeile 1" x="12px" y="50px">MED</tspan>
        <tspan id="zeile2" aria-label="Zeile 2" x="12px" y="71px">B</tspan>
        <tspan id="zeile3" aria-label="Zeile 3" x="12px" y="92px">14</tspan>
        <tspan id="zeile4" aria-label="Zeile 4" x="12px" y="113px">-1</tspan>
    </text>
</svg>
```

Die Datei lässt sich in einem Webbrowser anzeigen:
![SVG-Datei im Browser](https://raw.githubusercontent.com/wiki/ubrostock/signaturetikettendruck/images/ubr_magazin_svg.png)