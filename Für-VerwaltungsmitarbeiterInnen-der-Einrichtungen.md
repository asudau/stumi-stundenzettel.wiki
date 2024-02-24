Sobald die benötigte Plugin Rolle erteilt wurde, können unter Tools → Hilfskraft-Stundenzettelverwaltung die Studentischen/Wissenschaftlichen MitarbeiterInnen der eigenen Einrichtung eingesehen werden (sofern die jeweilige Funktion/Gruppe passend konfiguriert wurde, siehe hierzu [Hinweise zur Konfiguration](https://github.com/asudau/stumi-stundenzettel/wiki/F%C3%BCr-VerwaltungsmitarbeiterInnen-der-Einrichtungen#hinweise-zur-konfiguration))  
  
## Vertrag anlegen
Für jede/n Mitarbeiter/in müssen nun zunächst Grunddaten eines bestehenden Vertrages eingegeben
werden:  

* Vertragsbeginn
* Vertragsende
* Stundenumfang
* Verantwortliche/r Mitarbeiter/in bzw. Vorgesetzte/r  _(Erklärung: hier handelt es sich um die Person die in der Papierversion die zweite Unterschrift leisten würde)_  
  
Sollte ein Vertrag bereits länger bestehen und die **elektronische Erfassung erst zu einem späteren Zeitpunkt beginnen**, kann dies zusammen mit bereits genommenem Urlaub und dem aktuellen Stundenkonto ebenfalls hinterlegt werden, um eine korrekte Berechnung von Resturlaub und Stundenkonto sicherzustellen:  
_Zeitpunkt für Beginn digitaler Erfassung definieren_  
Sofern dieser Zeitpunkt zwischen dem 01.01. und 31.03. des aktuellen Jahres liegt, kann auch eventuell bestehender Resturlaub aus dem Vorjahr mit angegeben werden. Dieser wird dann mit vor dem 31.03. beantragtem Urlaub verrechnet.  
  
Verträge mit manuell definiertem Beginn der digitalen Erfassung sind mit einem Info-Icon am Startzeitpunkt markiert. Hier kann der definierte Zeitpunkt der digitalen Erfassung eingesehen werden. Eine Anpassung dieser Daten ist bei Bedarf auch später noch möglich, falls erforderlich. Dies ist insbesonder Hilfreich, da bei einem Laufenden Aufzeichnungsbeginn für den nächsten Monat die Plus- oder Minusstunden des aktuellen (noch nicht digital erfassten) Monats ggf. noch nicht feststehen.  

Weitere Verträge und Vertragsänderungen:
* Studentische MitarbeiterInnen können grundsätzlich **mehrere Verträge** haben, z.B. Folgeverträge, aber auch weitere Verträge bei anderen Einrichtungen. Mehrere parallele Verträge im selben Zeitraum in derselben Einrichtung sind allerdings derzeit noch nicht möglich.
* **Änderungen an bestehenden Verträgen** können von Personen mit Verwaltungsrechten jederzeit vorgenommen werden. Urlaubsanspruch und Stundenkonto werden bei Änderungen der Laufzeit oder der Monatsstunden jederzeit dynamisch angepasst/neuberechnet. In der Praxis werden solche Änderungen aber voraussichtlich über Änderungs-/Neuverträge abgebildet und bei bestehenden Verträgen dann die Laufzeit verkürzt. 
  
## Übersicht über bestehende Verträge
![Bildschirmfoto vom 2021-08-24 15:44:23](https://user-images.githubusercontent.com/11834384/130627710-95ae6d75-a3df-4ab8-998a-b5a67c32f4d2.png)

Automatisch generierte Daten in der Übersicht (zur Information aber auch zur Überprüfung):

* Vertragslaufzeit in Monaten
* Tagessatz (wird automatisch für Krankheits- und Feiertage an Werktagen veranschlagt)
* Stundenkonto (Überstunden und Fehlstunden im Rahmen des jeweiligen Vertrags)
* Urlaub
    * bereits im jeweiligen Kalenderjahr in Anspruch genommen (automatisch aus eingereichten Stundenzetteln errechnet)
    * Gesamtanspruch im jeweiligen Jahr (errechnet aus Vertragsgrunddaten)
* Resturlaub
  
## Stundenzettel einsehen
* Aus Verwaltungssicht können die eingereichten Stundenzettel der Hilfskräfte der eigenen Einrichtung eingesehen werden, sobald diese vom den MiatarbeiterInnen jeweils explizit digital eingereicht wurden
* Änderungen können dort aber derzeit durch VerwaltungsmitarbeiterInnen nicht vorgenommen werden. Im Rahmen des zukünftigen Prozesses der digitalen Einreichung/Freigabe können hier bei Bedarf noch Anpassungen vorgenommen werden bzw. Prozesse definiert werden, unter welchen Bedingungen eine Änderung durch VerwaltungsmitarbeiterInnen erlaubt ist und in welcher Form diese eventuell dokumentiert werden müssen etc.

In Vertragsübersicht auf einen Namen klicken -> Übersicht über Stundenzettel eines Vertrags:
![Bildschirmfoto vom 2021-08-24 15:41:55](https://user-images.githubusercontent.com/11834384/130627275-e2e7387c-9772-44a5-ab88-aae95a210873.png)

Status-Icons:
* Für jeden Stundenzettel geben die Statusicons folgendes an:
    * Stundenzettel wurde digital eingereicht
    * Stundenzettel wurde vom/von der verantwortlichen MitarbeiterIn geprüft und freigegeben
    * Stundenzettel ist in Papierform im Sekretariat eingetroffen
    * Vorgang abgeschlossen -> (Zukünftig) Stundenzettel wurde ans Personaldezernet weitergereicht
* die Farben signalisieren, ob ein Schritt erfolgt ist (grün) oder bereits Fristen überschritten wurden (rot)


Übersicht über Stundenzettel nach Monat:


## Hinweise zur Konfiguration
![Bildschirmfoto vom 2021-08-20 11:41:03](https://user-images.githubusercontent.com/11834384/130214119-6aa76c6d-5ed1-49e6-b30e-885dcc951fc2.png)

Derzeit müssen zwei Dinge konfiguriert werden, um das Plugin für eine Einrichtung zu nutzen:
* **Auswahl der Statusgruppe(n)** der Einrichtung, welchen Hilfskräfte zugeordnet sind. Die zugeordneten Personen erscheinen dann automatisch in Vertrags-Verwaltungsübersicht im Stundenzettelplugin.
* **Emailadresse der verantwortlichen Stelle** innerhalb der Einrichtung (z.B. Sekretariat). Diese wird beispielsweise als Absender von automatischen Erinnerungsmails angegeben.

![Bildschirmfoto vom 2021-08-20 11:39:43](https://user-images.githubusercontent.com/11834384/130213978-78591a03-554a-4786-ac64-72401e31701e.png)


