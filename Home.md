# Manual

**Mitgliedschaftsmodell in der RB**
Es gibt Mitglieder, die nur in der Genossenschaft sind und kein Gemüse beziehen
Es gibt Mitglieder die einzeln oder gemeinsam einen oder mehrere Gemüseanteile mittels eines Gemüseliefervertrages (GLV) beziehen.
Den monatlichen Beitrag (€) für die Dauer von einer Saison kann jedes Mitglied selbst festlegen und ist im GLV hinterlegt.
Es gibt je Gemüseliefervertrag eine verantwortliche Person, diese muss auch Genossenschaftsmitglied sein, also Genossenschaftsanteile gezeichnet haben. Ein Genossenschaftsanteil erfordert eine Einlage von 50€.
Es können je Gemüseliefervertrag mehrere Personen Genossenschaftsmitglied sein und entsprechend Genossenschaftsanteile gezeichnet haben.
Das Gemüse wird entsprechend der Gemüseanteile je Verteilstation in einer wöchentlichen Lieferung an die Verteilstationen ausgeliefert.
Je Gemüseanteil ist man angehalten drei Arbeitseinsätze pro Saison (Juli bis Juni) zu leisten.

Wer neu Gemüse beziehen will füllt einen Gemüseliefervertrag (GLV) und eine Beitrittserklärung zur Genossenschaft, beides inklusive Unterschrift aus, eine Datenschutzerklärung (wäre das ggf. integrierbar bei erster Anmeldung im Juntagrico) und das Statut müssen ebenfalls unterschrieben werden. Dann müssen die Einlagen entsprechend der Genossenschaftsanteile überweisen werden. Der Betrag für das Gemüse wird monatlich/vierteljährlich/halbjährlich/jährlich jeweils im Vorraus überweisen.

## I Mitglieder und Gemüselieferverträge (GLV)
Reihenfolge entsprechend der Hierarchie im Django

### 1."Mitglied" hinzufügen

Erzeugt Mitglied im Juntagrico (Pflichtdaten und ggf. Optionales)
Erzeugt automatisch Benutzer*in im Django

_Zu Beachten:_ Haken bei Überschrift Kontakt "E-Mail-Adresse bestätigt"

### 2. "Depots" hinzufügen

Hier die "Verteilstationen"(RB) als "Depots" anlegen

### 3. "Anteilsscheine" Anlegen

ein "Anteilsschein" = ein "Genossenschaftsanteil" (bei RB 1 Pflichtanteil + freiwillige Anteile)
Diese werden den Mitgliedern zugeordnet
"Anteilsschein Nummer"(RB) bildet die "Mitgliedsnummer der Genossenschaft"(RB) ab

_Zu Beachten:_ Hier fehlen für RB Datenfelder, um die vollständige Genossenschaftsliste nach deutschem Genossenschaftsgesetz zu führen bzw. auszugeben

### 4. Der Weg zum Abo

#### 1. "Abo-Produkt" anlegen _"Gemüse"_

#### 2. "Abo-Größe" anlegen "0,5; 1; 1,5; 2; 3; 4; 5; 6" entsprechen "Anzahl Gemüseanteile / Portionen" (RB) 


#### 3. "Abo-Typ" anlegen -> entspricht "GLV-Nummer bzw. Gemüseanteilsbezeichnung" bei RB (individueller Preis + Größe bzw. "Anzahl Gemüseanteile)

"Abo-Typ" 

Name = GLV-Nummer;

Anzahl benötigter Anteilsscheine = 1 (immer 1 / oder 0,5 & 1 = 1; 1,5 & 2 = 2; 2,5 & 3 = 3 .... );

Größe = Anzahl Anteile;

Anzahl benötigter Arbeitseinsätze = 3;

Anzahl benötigter Kernarbeitseinsätze = 0;

*...was genau ist der Unterschied bei den Arbeitseinsätzen?*



#### 4. "Abo anlegen" 

bringt "Mitglieder" und "Abo-Typen" zusammen"

A "Depot" zuordnen (Verteilstation)

B Startdatum -> 01.07.2021

C Aktivierungsdatum -> 01.07.2021

D "Mitglied" bzw. mehrere "Mitglieder" zuordnen (Bedingung ausreichend Anteilsscheine)     
-> 1.Mitglied ist Hauptverantwortliche Person?

E "Abo-Bestandteil" gemeint ist "Abo-Typ" zuordnen

**FERTIG**

## II Arbeitseinsätze

1. Tätigkeitsbereich anlegen = Arbeitsbereich
2. Jobart anlegen = Art des Arbeitseinsatzes
3. Job anlegen = konkreter Arbeitseinsatz

**Job vervielfältigen**
Jobs -> gewünschten Job in Übersicht auswählen (=Häckchen in Kästchen -> über der Liste "Aktion" auswählen -> "Job mehrfach kopieren" -> "Ausführen bestätigen"

## III Tätigkeitsbereiche (Menu links)

Hier können sich quasi AGs organisieren
Die Tätigkeitsbereiche werden für die Mitglieder angezeigt (außer man klickt auf versteckt)

Notwendig ist ein Name, eine Beschreibung und die Zuordnung einer KoordinatorIn

Man kann die Mitglieder den Tätigkeitsbereichen zuordnen.

Die Mitglieder können sich selber ein- und austragen, die Verwantwortliche Person wird jeweils informiert

## IV Lieferung (NOT WORKING)

## V Kommunikation (Orgaebene)

### Funktion "E-Mail-Versand" (Hauptmenu links)

https://juntagrico.rotebeete.org/my/mails

Als Standardadresse ist **mitgliederverwaltung@rotebeete.org** hinterlegt.

Beim Verschicken von Mails über den "E-Mail-Versand" in Juntagrico **MUSS** die Adresse **mitgliederverwaltung@rotebeete.org** ausgewählt werden 

Hier gibt es verschiedene Optionen für eine Vorauswahl der Mitglieder
- Gemüseanteil-BezieherIn (inkl. Mitessende) -> bspw. für Wochenmail nutzbar
- Alle mit Genossenschaftsanteil -> bspw. für Einladungen zur Generalversammlung
- Alle im System -> nur bei Nachrichten die sehr grundsätzliche Themen der IT berühren oder in "Notfällen"
- Nur an diese Email(s getrennt durch Leerzeichen) -> da könnt ihr selber Adressen einfügen und durch Leerzeichen trennen

HINWEIS: Die Adressen können auch recht einfach durch Markieren (STRG+A) bspw. in den Thunderbird einfügen **(UNBEDINGT AUF BCC ACHTEN!!!)**. Möglichst trotzem bei "An:" eine Empfänger*innen-Adresse (no-reply@rotebeete.org) eingeben, damit die SPAM-Filter nicht gleich anspringen 

## Funktion "E-Mail an diese [ANZAHL] Mitglieder senden" bei Auswahl nach Kriterium

Mit dieser Funktion kann man nach verschiedenen Kriterien eine Auswahl treffen und kann an die entsprechenden Mitglieder eine Nachricht schreiben.

Als Standardadresse ist **mitgliederverwaltung@rotebeete.org** hinterlegt.

Beim Verschicken von Mails über den "E-Mail-Versand" in Juntagrico **MUSS** die Adresse **mitgliederverwaltung@rotebeete.org** ausgewählt werden 



## nötige Anpassungen
> siehe Anteilsscheine
Für die Anteilsscheine bzw. Mitglieder fehlen Datenfelder, um die vollständige Genossenschaftsliste nach deutschem Genossenschaftsgesetz zu führen bzw. auszugeben
_Folgende Angaben sind Pflicht_ (sie bereits bestehenden wären aber eine gute Ergänzung für die Verwaltung)
GenoNr,	Vorname, Name, Straße, PLZ, Wohnort, Tag des Ewerbs, Grund des Erwerbs, Zahl der weiteren Geschäftsanteile, Tag der Zulassung, Tag des Ausscheidens, Grund des Ausscheidens, Tag der Eintragung

* GenoNr- = "Anteilsscheinnummer" (mehrere Anteilsscheine können die gleiche Nummer haben) #Anteilsscheine
* Vorname = "Vorname" #Mitglieder
* Nachname = "Nachname" #Mitglieder
* Straße + HausNr. = "Strasse" #Mitglieder
* Postleihzahl = "PLZ" #Mitglieder
* Ort = "Ort" #Mitglieder
* Tag des Erwebs = "Ausgestellt am" #Anteilsscheine
* Grund des Erwerbs = ???
WUNSCH: Textfeld mit Beschriftung "Grund der Kündigung" ODER Menu "Gründungsmitglied", "Beitrittserklärung", "Erhöhung Geschäftsanteile", Lohn???)
* weitere Geschäftsanteile = "Summe Anteilsscheine" -1 #Anteilsscheine
* Tag der Zulassung = Tag der Zulassung = "Ausgestellt am" #Anteilsscheine
* Tag des Ausscheidens = "Gekündigt auf" #Anteilsscheine
* Grund des Ausscheidens = ??? #Mitglied
WUNSCH: Textfeld mit Beschriftung "Grund des Ausscheidens" ODER Menu "Kündigung" , "Ausschluss", "Tod"
* Tag der Eintragung = Erzeugt am (wird automatisch erzeugt bei Erstellung des Anteilsscheins) #Anteilsschein