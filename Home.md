# Hilfskraft-Stundenzettelverwaltung

Das Plugin zur Stundenzettelverwaltung von Studentischen MitarbeiterInnen sieht grundsätzlich
drei Rollen vor:

Administrations/Verwaltungsrolle:
* diese kann einer Person **von einem Administrator erteilt** werden und gilt jeweils **nur**
**für die Einrichtung, der diese Person zugeordnet ist** (Details auf der Seite [Für Systemadministratoren](https://github.com/asudau/stumi-stundenzettel/wiki/F%C3%BCr--Systemadministratoren)) 

Studentische/Wissenschaftliche Hilfskräfte:
* Für Einrichtungen kann gewählt werden, welchen Gruppe(n) die Hilfskräfte zugeordnet werden (**Einrichtung → Funktionen/Gruppen**)
* Personen, die dieser Funktion in StudIP zugeordnet sind, **erscheinen automatisch in**
**der Verwaltungsübersicht** für die Stundenzettelverwaltung **der jeweiligen**
**Einrichtung**
* Personen mit Verwaltungsrolle können für diese Personen dann **Vertragsdaten**
**eingeben, um die Stundenzettelerfassung** über StudIP für die jeweilige Person
**freizuschalten**  
* Details zur Nutzung finden Hilfskräfte auf der Seite [Für wissenschaftliche und studentische Hilfskräfte](https://github.com/asudau/stumi-stundenzettel/wiki/F%C3%BCr-Wissenschaftliche-und-Studentische-Hilfskr%C3%A4fte) 

Verantwortliche MitarbeiterInnen
* Stundenzettel werden üblicherweise von einer/einem verantwortlichen
MitarbeiterIn/Vorgesetzten überprüft und die Korrektheit bestätigt.
* Personen die im Rahmen eines Vertrages als verantwortliche/r MitarbeiterIn angegeben
wurden, können die entsprechenden Vertragsgrunddaten und Stundenzettel einsehen und
im Rahmen des digitalen Abgabeprozesses eines Stundenzettels ihre Freigabe erteilen.


## Für Wissenschaftliche/Studentische MitarbeiterInnen
Sobald Vertragsdaten für eine/n Wissenschaftliche/Studentische/n MitarbeiterIn hinterlegt wurden, hat
diese/r MitarbeiterIn Zugriff auf einen eigenen Verwaltungsbereich für digitale Stundenzettel.  

* Aufruf des **aktuellen Stundenzettels** über **Tools → Stundenzettel**
* Übersicht über alle eigenen bereits erstellten **Stundenzettel** (inkl. Monatssumme etc.)
* Übersicht über **Grunddaten des eigenen Vertrags** (oder ggf. mehrerer Verträge bei dieser Einrichtung)
* weitere Details zur Nutzung finden Hilfskräfte auf der Seite [Für wissenschaftliche und studentische Hilfskräfte](https://github.com/asudau/stumi-stundenzettel/wiki/F%C3%BCr-Wissenschaftliche-und-Studentische-Hilfskr%C3%A4fte) 

Stundenzettel ausfüllen:  
* Bei Eintrag von **Beginn** und **Ende** (plus evtl. **Pause**) für einen bestimmten Tag wird die Tagessumme (**Dauer**) automatisch berechnet.
* Das Feld **Aufgezeichnet am** wird automatisch auf den aktuellen Tag gesetzt, kann aber im Rahmen der Vorgaben jederzet angepasst werden (_Vorgaben: Arbeitszeit muss innerhalb von 7 Tagen erfasst werden, der zugehörige Datepicker ist entsprechend auf die erlaubte Zeit eingeschränk und manuelle Angaben außerhalb dieses Zeitraums werden als Fehler erkannt und verhindern das Speichern des Dokuments_)
* Krankheit und Urlaub werden unter **Bemerkung** eingetragen. Die Berechnung der zu berücksichtigenden Arbeitszeit für diesen Tag erfolgt basierend auf den Vertragsgrunddaten im Krankheitsfall automatisch. Urlaubsstunden können individuell eingegeben werden.
* Weiter Kommentare können optional unter **sonstige Bemerkung** eingetragen werden
* Feiertage (im Screenshot nicht zu sehen) werden vom System ebenfalls automatisch eingetragen (**Bemerkung**) und ggf. mit den jeweiligen Tagesstundensätzen verbucht (außer wenn Sie auf ein Wochenende fallen)
* Für **Arbeitstage die in der Zukunft liegen** können keine Einträge gemacht werden. Entsprechende Felder/Stundenzettel sind für die Bearbeitung gesperrt. Eine Ausnahme ist das Eintragen vo Urlaub. Dieser kann über das Feld 'Bemerkung' auch im Voraus eingetragen werden.
* Über die Dropdown-Felder **Monat** und **Jahr** kann bei Bedarf zwischen Stundenzetteln
verschiedener Monate gewechselt werden

![](https://user-images.githubusercontent.com/11834384/102198719-03e7cd80-3ec3-11eb-916f-117cdcf8123b.png)

* Stundenzettel ausdrucken/einreichen:
    * Um den fertigen Stundenzettel auszudrucken und zu unterschreiben geibt es die Aktion: **PDF zum Ausdruck generieren**, welche alle Daten in das vorgesehene PDF Formular einträgt
    * **_Ausblick_**:
        * zukünftig wird es einen parallelen digitalen Abgabeprozess geben, der z.B. eine Vorabüberprüfung durch verantwortliche/n MitarbeiterIn und ggf. Verwaltung voraussetzt, bevor ein PDF Ausdruck generiert werden kann.
        * In diesem Zuge würde die weitere Bearbeitung des Stundenzettels durch den Stumi nach Weitergabe zur Prüfung natürlich gesperrt.
        * Automatische Benachrichtigungen bei fehlenden Stundenzettel am Monatsanfang etc. können zukünftig ebenfalls vom System verschickt werden.
* Vertragsdaten und -status einsehen
    * Studentische Mitarbeitende können die Grunddaten ihrer Verträge einsehen aber nicht bearbeiten
        * Start- und Endzeitpunkt
        * Monatsstunden
        * aktuelles Stundenkonto (Überstunden oder Minusstunden)
        * Urlaubskonto für das aktuelle Kalenderjahr
        * verantwortliche/n MitarbeiterIn

![](https://user-images.githubusercontent.com/11834384/102198907-3e516a80-3ec3-11eb-9190-cb8ab9913042.png)

## Für VerwaltungsmitarbeiterInnen
Sobald die benötigte Plugin Rolle erteilt wurde, können unter Tools → Hilfskraft-Stundenzettelverwaltung die Studentischen/Wissenschaftlichen MitarbeiterInnen der eigenen Einrichtung eingesehen werden (sofern die jeweilige Funktion/Gruppe passend konfiguriert wurde, s.o.).  
  
Für jede/n Mitarbeiter/in müssen nun zunächst Grunddaten eines bestehenden Vertrages eingegeben
werden:  

* Vertragsbeginn
* Vertragsende
* Stundenumfang
* (opt.) Verantwortliche/r MitarbeiterIn
Sollte ein Vertrag bereits länger bestehen und die **elektronische Erfassung erst zu einem späteren Zeitpunkt beginnen**, kann dies zusammen mit bereits genommenem Urlaub und dem aktuellen Stundenkonto ebenfalls hinterlegt werden, um eine korrekte Berechnung von Resturlaub und Stundenkonto sicherzustellen:  
_Zeitpunkt für Beginn digitaler Erfassung definieren_  
  
Verträge mit manuell definiertem Beginn der digitalen Erfassung sind mit einem Info-Icon am Startzeitpunkt markiert. Hier kann der definierte Zeitpunkt der digitalen Erfassung eingesehe werden. Eine Anpassung dieser Daten ist auch später noch möglich, falls erforderlich.  
  
Übersicht über bestehende Verträge:
![](https://user-images.githubusercontent.com/11834384/102198966-532dfe00-3ec3-11eb-821c-0bcb6d969dd9.png)

Automatisch generierte Daten in der Übersicht (zur Information aber auch zur Überprüfung):

* Vertragslaufzeit in Monaten
* Tagessatz (wird automatisch für Krankheits- und Feiertage an Werktagen veranschlagt)
* Stundenkonto (Überstunden und Fehlstunden im Rahmen des jeweiligen Vertrags)
* Urlaub
    * bereits im jeweiligen Kalenderjahr in Anspruch genommen (automatisch aus eingereichten Stundenzetteln errechnet)
    * Gesamtanspruch im jeweiligen Jahr (errechnet aus Vertragsgrunddaten)
* Resturlaub
  
Weitere Verträge und Vertragsänderungen:
* (**Ausblick**) Studentische MitarbeiterInnen können grundsätzlich **mehrere Verträge** haben, z.B. Folgeverträge, aber auch weitere Verträge bei anderen Einrichtungen. Dies ist im Datenmodell bereits vorgesehen aber in der Oberfläche derzeit noch nicht enthalten und noch nicht an allen Stellen berücksichtigt (z.B. Berechnugn des Urlaubsanspruches).
* **Änderungen an bestehenden Verträgen** können von Personen mit Verwaltungsrechten jederzeit vorgenommen werden. Urlaubsanspruch und Stundenkonto werden bei Änderungen der Laufzeit oder der Monatsstunden jederzeit dynamisch angepasst/neuberechnet. In der Praxiswerden solche Änderungen aber voraussichtlich über Änderungs-/Neuverträge abgebildet und bei bestehenden Verträgen dann die Laufzeit verkürzt.  
  
Stundenzettel einsehen:
* Aus Verwaltungssicht können die Stundenzettel der Studentischen MitarbeiterInnen ebenfalls eingesehen werden, sobald diese vom den MiatarbeiterInnen jeweils explizit digital eingereicht wurden
* Änderungen können dort aber derzeit durch VerwaltungsmitarbeiterInnen nicht vorgenommen werden. Im Rahmen des zukünftigen Prozesses der digitalen Einreichung/Freigabe können hier bei Bedarf noch Anpassungen vorgenommen werden bzw. Prozesse definiert werden, unter welchen Bedingungen eine Änderung durch VerwaltungsmitarbeiterInnen erlaubt ist und in welcher Form diese eventuell dokumentiert werden müssen etc.

In Vertragsübersicht auf einen Namen klicken -> Übersicht über Stundenzettel eines Vertrags:
![](https://user-images.githubusercontent.com/11834384/105985363-a5a23300-609b-11eb-9308-42a5f4de896a.png)

Status-Icons:
* Für jeden Stundenzettel geben die Statusicons folgendes an:
    * Stundenzettel wurde digital eingereicht
    * Stundenzettel wurde vom/von der verantwortlichen MitarbeiterIn geprüft und freigegeben
    * Stundenzettel ist in Papierform im Sekretariat eingetroffen
    * Stundenzettel wurde ans Personaldezernet weitergereicht/Vorgang abgeschlossen
* die Farben signalisieren, ob ein Schritt erfolgt ist (grün) und bereits Fristen überschritten wurden (rot)


Übersicht über Stundenzettel nach Monat:
