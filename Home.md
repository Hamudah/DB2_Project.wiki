Welcome to the DB2_Project wiki!

# Projektsteckbrief
## Einführung
Für das Labor in DB2 wurde eine Projektaufgabe uns erteilt, wo wir ein inhaltlich sinnvolles Anwendungsbeispiel darstellen sollten. Zu beginn hatte ich mir überlegt gehabt welche Problemstellung ich mit meinem Projekt lösen will und hatte mich im Internet erkundigt. In der selben Zeit hatte ich Besuch von einem Verwandeten aus Dubai erhalten, welcher ein Juweliergeschäft dort führt. Er hatte mich gefragt ob ich Ihm ein Programm schreiben kann, wo er seine Kunden und Produkte verwalten kann. Sowie neue Bestellungen und alte Bestellung speichert. Ich hatte mir zuerst überlegt ob das ein passendes Thema für das Projekt ist und habe mich dann dafür entschieden. 

## Projektanforderungen
Als nächstes hatte ich mir die Projektanforderungen angeschaut welche folgende sind: 
* Anwendung soll ein inhaltlich sinnvolles Anwendungsbeispiel darstellen
* Bei der Programmierung werden bisher erlernte Grundlagen angewendet. Insbesondere ist auf geeignete Strukturierung und Kommentierung Wert zu legen!
* Datenbankverbindung zu MS-SQl Server Datenbank
* Java-Applikation mit GUI (SWING, SWt, AWT oder JavaFX); Alternativ mit C#- Applikation oder Website (HTML, PHP, Django, ...)
* Die Logik so möglichst von der DB übernommen werden. Mindestens 1 Trigger, 1 Cursor, 1 Function/Stored Procedure
* 6 Seiten Projektdokumentation mit folgendem Inhalt: Projektsteckbrief, Projektbeschreibung, Schwierigkeiten, Fazit, Lessons Learned

## Projektbeschreibung
In diesem Projekt habe ich mich für eine JavaFX anwendung entschieden, da ich schon mehrere Web-Application mit Typescript und Python (Django) geschrieben habe und daher etwas neues für das Projekt probieren wollte. Die Anwendung sollte dem Geschäftsführer dazu dienen Bestellung aufnehmen zu können und verwalten zu können. Sowie neue Produkte und Kunden verwalten zu können. Was in diesem Projekt noch nicht in Angriff genommen wurde, ist es auch den Lagerbestand in Betracht zu ziehen. 
Als erstes habe ich ein ERM erstellt um übersicht über die benötigten Tabellen zu erhalten (ERM.png im Ordner Dokumentation in groß). 
![](https://github.com/Hamudah/DB2_Project/blob/master/Dokumentation/ERM.png)

In der Tabelle "Product" werden alle Daten zu dem Produkt gespeichert. Man hat eine eindeutige Product_Id, den Namen des Produktes, aus was das Produkt besteht, eine kurze Beschreibung zum Produkt und den Nettopreis. Die Tabelle "Customer" enthält die Typischen Kundendaten wie, KundenId, Kunden Name und Vorname, Addresse, Stadt, Land und ob Sie einer Firma angehörig sind. In der Tabelle "Order", werden die Daten einer Bestellung gespeichert, wie die orderId, productId als Foreign Key, customerId als Foreign Key, der Bruttopreis, Nettopreis und Datum der Bestellung. 

Eine Bestellung kann ein oder mehrere Produkte beinhalten


