# XML

Alle Methoden beziehen sich auf die editXML.scala - Klasse.

## Funktionen
1. Objekt der Klasse erstellen: `val xml = new editXML()`
1. Objekt zum ersten Mal einspeisen (beim Erstellen): `xml.addElem(elem:Elem, id:String) : Unit`
1. Objekt laden: `xml.loadObject(id:String) : NodeSeq`
1. Objekt sichern (nach Änderung): `xml.saveObject(elem:Elem, id:String) : Unit`
1. Objekt löschen: `xml.removeObject(id:String) : Unit`

## Beispiele
```
val xml = new editXML()

xml.addElem(<device id="test1234"><name>Lampe</name></device>, "test1234")

xml.loadObject("test1234") 
scala:   scala.xml.NodeSeq: <device id="test1234"><name>Lampe</name></device>

xml.saveObject(<device id="test1234"><name>Lampe</name><type>433</type></device>, "test1234")

xml.removeObject("test1234")
```