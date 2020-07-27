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

In der Tabelle "Product" werden alle Daten zu dem Produkt gespeichert. Man hat eine eindeutige Product_Id, den Namen des Produktes, aus was das Produkt besteht, eine kurze Beschreibung zum Produkt und den Nettopreis. Die Tabelle "Customer" enthält die Typischen Kundendaten wie, KundenId, Kunden Name und Vorname, Addresse, Stadt, Land und ob Sie einer Firma angehörig sind. In der Tabelle "Order", werden die Daten einer Bestellung gespeichert, wie die orderId, productId als Foreign Key, customerId als Foreign Key, der Bruttopreis, Nettopreis und Datum der Bestellung. In der Tabelle orderedItems sollten die zwei Foreign Keys orderId und productId gespeichert werden, sowie die Anzahl der Bestellungen.

Da eine Bestellung ein oder meherer Produkte beinahlten kann und ein Produkt in ein oder mehreren Bestellungen beinhaltet sein kann, besteht eine N zu M verbindung und daher die Tabelle orderedItems. 

DIe UI besteht aus 5 verschiendenen Tabs. Im ersten Tab "Select Order" sieht man groß eine Produkt-List aus welcher man sachen in den Warenkorb hinzufügen kann. Auf der rechten Seite oben soll der Warenkorb dargestellt werden und drunter die Gesamtkosten. Bevor man eine Bestellung aufnimmt muss man noch seine Kundennummer eintragen. 

Im Zweiten Tab "Orderings" kann man auf der linken Seite die verschiedenen Bestellungen mit der zugehörigen KundenId finden. Wenn man auf einer dieser Bestellungen drückt, öffnet sich auf der rechten Seite die Details der Bestellung. Mit dem GetOrders button aktualisiert man die Bestellungen und mit FinishOrder werden diese Bestllungen abgefertigt. 

In dem Tab "OrderLog" werden alle Orders gespeichert, damit man diese zurückverfolgen kann. 

Im "Update Customer" und "Update Product" kann man Kunden und Produkte in die Datenbank einfügen. Dort hat man die Option neue Kunden und Produkte einzutragen, zu löschen oder zu suchen.

Geplant war ein Trigger der fertige Bestellungen aus dem "Order" Tabelle löscht und in finishedOrder einfügt. Da aktuell noch einige Probleme bestehen, kann dies nicht implementiert und getestet werden. 

Leider funktioniert die Anwendung noch nicht, da es zu viele Fehler gibt. Aktuell kann man Produkte und Kunden eintragen und sich ausgeben lassen. Die Daten werden in der Datenbank gespeichert und in der GUI angezeigt. Aktuell fehlen noch die Trigger und Cursor funktionen. Es wurde geplant eine Stored Procedure zu verwenden um Orders die abgeliefert wurden aus der Order liste zu löschen und eine Cursor der über die OrderLog drüber schaut um zu schauen ob die Netto und Brutto preise auch stimmen und keine Fehler vorhanden sind. Da es schon früher probleme gab und man keine Order abschließen konnte, konnte dies noch nicht implementiert und getestet werden.

##Trigger 1
Dieser Trigger soll aktuell dazu dienen die Bestellungen die fertig sind aus den beiden Tabellen Order und OrderedItems zu löschen.

USE SWB_DB2_Projekt;
```
GO
CREATE TRIGGER Adel_createTrigger
on Adel_order
instead of DELETE
as 
Begin
	Delete From Adel_order where orderId in (select orderId from deleted)
	Delete From Adel_orderedItems where orderId in (select orderId from deleted)
END
GO
```

##Trigger 2
Dieser Trigger sollte dazu dienen wenn man eine Bestellung aufnehmen will, aber keine Kundennummer hat, dass dann die Bestellung nicht aufgenommen werden kann und eine Meldung kommt. 

```

create Trigger Adel_TriggerCheckCustomer
on Adel_order
after insert
as 
if EXISTS (select * from Adel_order as o
		   join Adel_customer as c
		   on o.customerId = c.customerId
		   where c.customerId != 0
		   )
Begin
RAISERROR ('Customer is not in the Databank! Please enter customer information before ordering a product.', 16 , 1);
Rollback transaction; 
Return end;
```

Beide Trigger konnten nicht getestet werden, da die Features der UI nicht richtig funktionieren. 

## Schwierigkeiten 
Die größte Schwierigkeit für mich bestand daran in der kurzen Zeit mich in JavaFX einzulesen, da ich vorher noch nie damit gearbeitet haben. Da parallel noch das Softwareprojekt im 4 Semester läuft, war die Zeit sehr begrenzt. Ein weiteres problem bestand daran, dass es kaum aktuelle Beispiele zu diesem Thema gefunden wurden, wie man eine einfach JavaFX Anwendung mit der Datenbank verbinden kann und SQL einbaut. Nachdem ich einige Tutorials mir angeschaut hatte, war mir ungefähr klar wie das Gerüst für das Projekt aussehen muss. Eine weitere Schwierigkeit war, das sich die Logik im laufe des Projektes immer wieder geändert hatte, sowie auch die Tabellen für das Projekt, da ich änderung vornehmen musste und immer wieder anpassen musste. Zudem war eine genaue Planung schwierig, da es neben dem Projekt vom 4. Semester das zweite mal ist wo ich ein freies Projekt selber erarbeiten muss, in einem Bereich wo ich noch keine Erfahrung drin habe. 

## Fazit
Als Fazit kann ich schließen, dass letztenendlich mehr Zeit und eine bessere Plannung für ein besseres Ergebnis benötigt waren. Jedoch wurden einige Erfahrung in diesem Projekt gesammelt, da vorher nur ein wenig in OOS2 mit Java gearbeitet wurde und hier nochmal deutlich vertieft wurde, sowie das Prinzip der Objekt-Orientierten Programmierung. Zusätzlich wurden auch neue Erfahrung gesammelt, wie man eine Datenbank verbindung mit Java aufbaut und diese mit Java verarbeitet.
Erfahrung gesammelt:
1. Java-Programmierung
>* Kapselung von Daten und Logik in Klassen und Packages
>* Objekt-Orientieres Programmieren     
2. JavaFX
>* Umgang mit JavaFX Controller und verknüpfung mit verschiedenen Daten und Klassen
>* TableViews, TableColumns, Buttons, Textfield, SplitPanes, TabPanes
>* ObservableList um Informationen in der Anwendung zu Speichern
>* Eingabe der Daten über die UI
>* Ausgabe der Daten über die UI
>* JavaFX SceneBuilder





