LifeLogr - Der Life-Logger Bot
Systemspezifikation
 



 
 
Inhaltsverzeichnis
 

1. Revisionshistorie	2
2. Daten des Systems	3
3. Verhalten des Systems	5
4. Funktionen des Systems	6
5. Grafische Benutzerschnittstellen (GUI) des Systems	13
6. Ergänzungen	15

 
 





1. Revisionshistorie

Rev. Nr.	Datum	Name	Änderung
0.1	18.11.2016	Schlimbach	Anlegen der ersten Version des Dokuments.
0.2	23.11.2016	Pham	Beschreibung der “Daten des Systems”, UML zur Datenbank, Grafische Benutzeroberfläche
0.3	27.11.2016	Kretz	Verhalten des Systems
0.4	27.11.2016	Schlimbach	Funktionen des Systems
0.5	28.11.2016	Pham, Kretz, Schlimbac	Abnahme der einzelnen Punkte
1.0	29.11.2016	Pham, Kretz, Schlimbac	Änderungen und letzte Anpassungen aufgrund der Abnahme
2.0	09.12.2016	Schlimbach	LF30, LF80 und LF130 aufgrund der Ausscheidung von Herrn Avrenliev entfernt
3.0	23.01.2017	Schlimbach	LF60 entfernt


 

2. Daten des Systems

Hier werden die zu speichernden Daten des Life-Logger Bots spezifiziert. Zur Speicherung der Daten wird eine dokumentbasierte Datenbank (MongoDB) eingesetzt. Das Wurzeldokument ist dabei das User-Objekt. In Abbildung 2 sind die Daten des Systems grafisch dargestellt.

User: 
Ein User hat Attribute, welche zur Identifikation dienen (_id, telegramId, chatId, username, birthDate, createdAt). Der User besitzt die Liste trackingObects, welche die Tracking-Objekte enthält. Weiterhin besitzt der User noch Attribute (token, tokenExpirationDate, doNotDisturbUntil), welche für bestimmte Funktionen benötigt werden wie beispielsweise für den Login am Webinterface.

_id: Die eindeutige Identifikationsnummer des Dokuments in der Datenbank.
telegramId: Die eindeutige Identifikationsnummer des Anwenders bei Telegram.
chatId: Die eindeutige Identifikationsnummer des aktuellen Chats bei Telegram. Wird benötigt, um mit dem Anwender zu kommunizieren.
username: Beim erstmaligen Kontakt mit dem Bot muss der Benutzer sich registrieren, indem er unter anderem einen Benutzernamen angibt. Mit Diesem kann er sich danach auch am Webinterface anmelden.
nickname: Der Benutzer hat die Möglichkeit, sich einen Spitznamen zu geben. Wenn ein Spitzname vergeben wird, spricht der Bot den Benutzer nur mit seinem Spitznamen an.
token: Benötigt zum Anmelden am Webservice. Das token wird generiert, wenn der Anwender ein token über die Telegram-App oder per Webservice anfordert. Dieses hat eine Gültigkeitsdauer von 90 Sekunden. Nach Ablauf verfällt es.
tokenExpirationDate: Ablaufzeitpunkt des token.
doNotDisturbeUntil: Der Anwender hat die Möglichkeit einen Ruhezeitraum anzugeben, welcher in diesem Attribut gespeichert wird.

TrackingObject:
Informationen über ein vom Anwender angelegtes Tracking-Objekt. name und unit des TrackingObject wird vom Benutzer selbst festgelegt. Das TrackingObject besitzt eine Liste tracks mit einen oder mehreren Track-Objekten.
Unit: Die Maßeinheit des Tracking Gegenstandes. Der Wert kann m, cm, l, ml, m, g oder null enthalten..
category: Zur Kategorisierung der Trackingobjekte. Je nachdem in welcher Kategorie ein Objekt sich befindet, sind die Werte im Laufe der Zeit summierbar (Tassen Kaffe pro Tag, gegessene Bananen) oder haben einen festen Wert pro Track (Gewicht, Größe).




Track: 
Enthält die Informationen zum Update eines trackingObject, die der Nutzer dem Lifelog-Bot übermittelt.
count: Menge/Anzahl
date: Datum wann das Update übermittelt wurde..













 

Abbildung 2: Grafische Darstellung der persistenten Daten

 

3. Verhalten des Systems
 

Abbildung 3.1: Aktivitätsdiagramm - Kommando ausführen
*Nur bei Anwendungsfällen, welche Zugriff auf die Datenbank benötigen


 

Abbildung 3.2: Aktivitätsdiagramm - Benachrichtigung an Anwender senden

4. Funktionen des Systems

Anwendungsfall: (LF10) Willkommensnachricht anzeigen 
Beteiligte Akteure: Anwender, Bot
Kurzbeschreibung: Dem Anwender wird eine Willkommensnachricht angezeigt.
Auslöser: Der Anwender kommuniziert erstmalig mit dem Bot.
Vorbedingungen: Der Anwender hat den Bot als Kontakt hinzugefügt.
Eingehende Informationen: UserID, ChatID
Standardablauf: 
1. Überprüfung, ob bereits ein Anwenderprofil besteht
2. Willkommensnachricht senden
Ausnahmen und Variationen:
1.1 Anwender besitzt bereits ein Profil
	a. Information an den Anwender senden
b. Anwendungsfall abbrechen
Prüfbare Ergebnisse des Standardablaufs: -

________________________________________

Anwendungsfall: (LF20) Anwenderprofil anlegen
Beteiligte Akteure: Anwender, Bot
Kurzbeschreibung: Der Anwender erstellt ein Profil.
Auslöser: Der Anwender sendet dem Bot das Kommando /start oder einen entsprechenden freien Text.
Vorbedingungen: Der Anwender besitzt noch kein Profil.
Eingehende Informationen: UserID, ChatID, Benutzername, Geburtsdatum, Gewicht, Körpergröße
Standardablauf: 
	1. Überprüfung, ob bereits ein Anwenderprofil besteht
	2. Abfrage von Benutzername, Geburtsdatum, Gewicht und Körpergröße
	3. Anwenderprofil mit den Daten in der Datenbank anlegen
	4. Bestätigung an den Anwender senden
Ausnahmen und Variationen:
	1.1 Anwender besitzt bereits ein Profil
		a. Information an den Anwender senden
		b. Anwendungsfall abbrechen
	2.1 Anwender macht eine leere Eingabe
		a. Information an den Anwender senden
		b. Warten, bis der Anwender eine korrekte Eingabe macht
Prüfbare Ergebnisse des Standardablaufs:
	1. Anwenderprofil wurde mit den korrekten Daten in der Datenbank angelegt







Anwendungsfall: (LF30) Anwenderprofil löschen
Beteiligte Akteure: Anwender, Bot
Kurzbeschreibung: Der Anwender löscht sein Profil.
Auslöser: Der Anwender sendet dem Bot das Kommando /end oder einen entsprechenden freien Text.
Vorbedingungen: Der Anwender besitzt ein Profil.
Eingehende Informationen: UserID, ChatID
Standardablauf: 
	1. Anwenderprofil anhand der UserID in der Datenbank suchen
	2. Bestätigungsanfrage an den Anwender senden
	3. Bestätigung einlesen
	4. Anwenderprofil aus der Datenbank entfernen
Ausnahmen und Variationen:
	1.1 Anwender wird in der Datenbank nicht gefunden
		a. Information an den Anwender senden
		b. Anwendungsfall abbrechen
	3.1 Anwender bestätigt die Anfrage nicht
		a. Information an den Anwender senden
		b. Anwendungsfall abbrechen
Prüfbare Ergebnisse des Standardablaufs:
	1. Anwenderprofil wurde aus der Datenbank entfernt 

________________________________________

Anwendungsfall: (LF40) Tracking-Objekt hinzufügen
Beteiligte Akteure: Anwender, Bot
Kurzbeschreibung: Der Anwender fügt ein Tracking-Objekt hinzu.
Auslöser: Der Anwender sendet dem Bot das Kommando /track <Name> oder einen entsprechenden freien Text.
Vorbedingungen: Der Anwender besitzt ein Profil. Das Tracking-Objekt besteht nicht in der Datenbank.
Eingehende Informationen: UserID, ChatID, Name
Standardablauf: 
	1. Anwenderprofil anhand der UserID in der Datenbank suchen
	2. Einheit via XML-Tabelle zuordnen
	3. Tracking-Objekt in der Datenbank anlegen
	4. Bestätigung an den Anwender senden
Ausnahmen und Variationen:
	1.1 Anwender wird in der Datenbank nicht gefunden
		a. Information an den Anwender senden
		b. Anwendungsfall abbrechen
	2.1 Einheit in XML-Tabelle nicht gefunden
		a. Tracking-Objekt ist einheitslos
	3.1 Tracking-Objekt besteht bereits in der Datenbank
		a. Information an den Anwender senden
		b. Anwendungsfall abbrechen
Prüfbare Ergebnisse des Standardablaufs:
	1. Tracking-Objekt wurde mit den korrekten Daten in der Datenbank angelegt
	2. Tracking-Objekt ist mit dem Anwenderprofil verbunden



Anwendungsfall: (LF50) Tracking-Objekt aktualisieren
Beteiligte Akteure: Anwender, Bot
Kurzbeschreibung: Der Anwender aktualisiert ein Tracking-Objekt.
Auslöser: Der Anwender sendet dem Bot das Kommando /track <Name> <Wert> oder einen entsprechenden freien Text.
Vorbedingungen: Der Anwender besitzt ein Profil. Das Tracking-Objekt besteht in der Datenbank.
Eingehende Informationen: UserID, ChatID, Name, Wert
Standardablauf: 
	1. Anwenderprofil anhand der UserID in der Datenbank suchen
	2. Tracking-Objekt anhand des Namens in der Datenbank suchen
	3. Tracking-Objekt um den Wert in der Datenbank aktualisieren
	4. Bestätigung an den Anwender senden
Ausnahmen und Variationen:
	1.1 Anwender wird in der Datenbank nicht gefunden
		a. Information an den Anwender senden
		b. Anwendungsfall abbrechen
	2.1 Tracking-Objekt wird in der Datenbank nicht gefunden
		a. Information an den Anwender senden
		b. Anwendungsfall abbrechen
3.1 Anwender gibt einen ungültigen Wert an
		a. Information an den Anwender senden
		b. Anwendungsfall abbrechen
	3.2 Anwender gibt keinen Wert an
		a. LF50 wird ausgeführt

Prüfbare Ergebnisse des Standardablaufs:
	1. Tracking-Objekt wurde mit den korrekten Daten in der Datenbank aktualisiert

________________________________________

Anwendungsfall: (LF71) Erinnerung senden
Beteiligte Akteure: Bot
Kurzbeschreibung: Der Bot erinnert den Anwender an ein Ereignis.
Auslöser: Datenanalyse der Tracking-Objekte.
Vorbedingungen: Der Anwender besitzt ein Profil. Es besteht mindestens ein Tracking-Objekt zum Anwender in der Datenbank.
Eingehende Informationen: -
Standardablauf: 
	1. Datenanalyse der Tracking-Objekte
	2. Erinnerung an den Anwender senden
Ausnahmen und Variationen: 
	2.1 Erinnerung enthält eine Frage
		a. Eingabe einlesen
		b. Tracking-Objekt entsprechend der Eingabe in der Datenbank aktualisieren
Prüfbare Ergebnisse des Standardablaufs: -




Anwendungsfall: (LF72) Empfehlung senden
Beteiligte Akteure: Bot
Kurzbeschreibung: Der Bot sendet dem Anwender eine Empfehlung.
Auslöser: Datenanalyse der Profildaten und der Tracking-Objekte.
Vorbedingungen: Der Anwender besitzt ein Profil. Es besteht mindestens ein Tracking-Objekt zum Anwender.
Eingehende Informationen: -
Standardablauf: 
	1. Datenanalyse der Profildaten und der Tracking-Objekte
	2. Empfehlung an den Anwender senden
Ausnahmen und Variationen: -
Prüfbare Ergebnisse des Standardablaufs: -

________________________________________

Anwendungsfall: (LF80) Nachricht empfangen
Beteiligte Akteure: Anwender, Bot
Kurzbeschreibung: Der Anwender empfängt eine Nachricht vom Bot.
Auslöser: Der Bot sendet dem Anwender eine Bestätigungsanfrage, Erinnerung oder Empfehlung.
Vorbedingungen: Der Anwender besitzt ein Profil.
Eingehende Informationen: Bestätigungsanfrage, Erinnerung, Empfehlung
Standardablauf: 
	1. Nachricht empfangen
Ausnahmen und Variationen: 
	1.1 Nachricht ist eine Bestätigungsanfrage
		a. Anwender muss die Anfrage bestätigen oder abbrechen
	1.2 Nachricht ist eine Erinnerung mit einer Fragestellung
		a. Eingabe einlesen
		b. entsprechende Daten in der Datenbank aktualisieren
Prüfbare Ergebnisse des Standardablaufs: -

________________________________________

Anwendungsfall: (LF90) Ruhemodus aktivieren
Beteiligte Akteure: Anwender, Bot
Kurzbeschreibung: Der Anwender aktiviert den Ruhemodus, sodass er für einen Zeitraum keine Benachrichtigungen mehr erhält.
Auslöser: Der Anwender sendet dem Bot das Kommando /sleep [Zeitraum] oder einen entsprechenden freien Text.
Vorbedingungen: Der Anwender besitzt ein Profil.
Eingehende Informationen: UserID, ChatID, Zeitraum
Standardablauf: 
	1. Anwenderprofil anhand der UserID in der Datenbank suchen
	2. Ruhemodus für den Zeitraum aktivieren (Flag setzen)
	3. Bestätigung an den Anwender senden





Ausnahmen und Variationen:
	1.1 Anwender wird in der Datenbank nicht gefunden
		a. Information an den Anwender senden
		b. Anwendungsfall abbrechen
	2.1 Anwender gibt keinen Zeitraum an
		a. Ruhemodus wird bis zur Deaktivierung aktiviert
Prüfbare Ergebnisse des Standardablaufs:
	1. Flag zu dem Anwenderprofil ist in der Datenbank gesetzt

________________________________________

Anwendungsfall: (LF100) Ruhemodus deaktivieren
Beteiligte Akteure: Anwender, Bot
Kurzbeschreibung: Der Anwender deaktiviert den Ruhemodus.
Auslöser: Der Anwender sendet dem Bot das Kommando /wakeup oder einen entsprechenden freien Text.
Vorbedingungen: Der Anwender besitzt ein Profil. Der Ruhemodus ist aktiviert.
Eingehende Informationen: UserID, ChatID
Standardablauf: 
	1. Anwenderprofil anhand der UserID in der Datenbank suchen
	2. Ruhemodus deaktivieren (Flag setzen)
	3. Bestätigung an den Anwender senden
Ausnahmen und Variationen:
	1.1 Anwender wird in der Datenbank nicht gefunden
		a. Information an den Anwender senden
		b. Anwendungsfall abbrechen
	2.1 Ruhemodus ist nicht aktiviert
		a. Information an den Anwender senden
		b. Anwendungsfall abbrechen
Prüfbare Ergebnisse des Standardablaufs:
	1. Flag zu dem Anwenderprofil ist in der Datenbank gesetzt

________________________________________


Anwendungsfall: (LF110) Übersicht aller verfügbaren Bot-Kommandos anzeigen
Beteiligte Akteure: Anwender, Bot
Kurzbeschreibung: Der Anwender lässt sich alle verfügbaren Bot-Kommandos mit Kurzbeschreibung anzeigen.
Auslöser: Der Anwender sendet dem Bot das Kommando /help oder einen entsprechenden freien Text.
Vorbedingungen: Der Anwender hat den Bot als Kontakt hinzugefügt.
Eingehende Informationen: UserID, ChatID
Standardablauf: 
	1. Liste aller Bot-Kommandos mit Kurzbeschreibung an den Anwender senden
Ausnahmen und Variationen: -
Prüfbare Ergebnisse des Standardablaufs: -




Anwendungsfall: (LF120) Token generieren
Beteiligte Akteure: Anwender, Bot
Kurzbeschreibung: Der Anwender generiert einen Token in Form eines PIN-Codes.
Auslöser: Der Anwender sendet dem Bot das Kommando /token oder einen entsprechenden freien Text.
Vorbedingungen: Der Anwender besitzt ein Profil.
Eingehende Informationen: UserID, ChatID
Standardablauf: 
	1. Anwenderprofil anhand der UserID in der Datenbank suchen
	2. Token generieren
	3. Token mit Anwender in der Datenbank verknüpfen
	4. Token an den Anwender senden
Ausnahmen und Variationen:
	1.1 Anwender wird in der Datenbank nicht gefunden
		a. Information an den Anwender senden
		b. Anwendungsfall abbrechen
Prüfbare Ergebnisse des Standardablaufs: 
	1. Speicherung des Tokens zum Anwender in der Datenbank

________________________________________

Anwendungsfall: (LF130) Am Webinterface anmelden
Beteiligte Akteure: Anwender
Kurzbeschreibung: Der Anwender meldet sich am Webinterface an.
Auslöser: Der Anwender ruft die Website https://www.lifelogr.de auf.
Vorbedingungen: Der Anwender besitzt ein Profil. Der Anwender hat sich ein Authentifizierungstoken generieren lassen.
Eingehende Informationen: Authentifizierungstoken
Standardablauf: 
	1. Verifizierung des Token
	2. Anwenderprofil anhand des Token in der Datenbank suchen und laden
	3. Anwender am Webinterface anmelden
	4. Weiterleitung zur Landingpage
Ausnahmen und Variationen: 
	1.1 Token ist ungültig
	1.1.1 Token ist falsch
		a. Information an den Anwender senden
		b. Anwendungsfall abbrechen
1.1.2 Token ist abgelaufen
		a. Information an den Anwender senden
		b. Anwendungsfall abbrechen
Prüfbare Ergebnisse des Standardablaufs: 
	1. Anwender ist am Webinterface angemeldet

________________________________________

Anwendungsfall: (LF140) Vom Webinterface abmelden
Beteiligte Akteure: Anwender
Kurzbeschreibung: Der Anwender meldet sich am Webinterface ab.
Auslöser: Der Anwender betätigt den Button “Abmelden”.
Vorbedingungen: Der Anwender ist am Webinterface angemeldet.
Eingehende Informationen: -
Standardablauf: 
	1. Anwender am Webinterface abmelden
	2. Bestätigung an den Anwender senden
Ausnahmen und Variationen: 
	1.1 Anwender ist nicht am Webinterface angemeldet
		a. Button “Abmelden” ausblenden
Prüfbare Ergebnisse des Standardablaufs:
	1. Anwender ist am Webinterface abgemeldet


________________________________________


Anwendungsfall: (LF150) Persönliche Statistik im Webinterface anzeigen
Beteiligte Akteure: Anwender
Kurzbeschreibung: Dem Anwender wird eine Statistik der Werte aller seiner Tracking-Objekte über der Zeit angezeigt.
Auslöser: Anmeldung am Webinterface.
Vorbedingungen: Der Anwender ist am Webinterface angemeldet.
Eingehende Informationen: -
Standardablauf: 
	1. persönliche Statistik des Anwenders anzeigen
Ausnahmen und Variationen: -
Prüfbare Ergebnisse des Standardablaufs:
	1. Statistik wird mit den korrekten Daten angezeigt

________________________________________

Anwendungsfall: (LF151) Persönliche Statistik im Webinterface filtern
Beteiligte Akteure: Anwender
Kurzbeschreibung: Der Anwender filtert seine Statistik nach den Kriterien “Zeitraum” oder “Tracking-Objekt”.
Auslöser: Der Anwender setzt über das entsprechende Feld einen Filter.
Vorbedingungen: Der Anwender ist am Webinterface angemeldet.
Eingehende Informationen: Kriterium bzw. Filter
Standardablauf: 
	1. Filter einlesen
	2. persönliche Statistik des Anwenders aktualisieren
Ausnahmen und Variationen: -
Prüfbare Ergebnisse des Standardablaufs:
	1. Statistik wird mit dem korrekten Filter angezeigt





5. Grafische Benutzerschnittstellen (GUI)



 
Abbildung 5.1: Anmeldeseite des Webservice




Auf der Anmeldeseite des Webservice (https://www.lifelogr.de) kann der Anwender sich mit einem Token anmelden. Dieses muss er zuerst über das Kommando /token vom Bot anfordern. Durch die Eingabe des Tokens in das entsprechenden Feld wird der Anwender am Webservice angemeldet und kann nun auf der Startseite seine persönliche Statistik ansehen.






 
Abbildung 5.2: Benutzerdiagramm zur persönlichen Statistik im Bezug auf die Tracking-Objekte




Auf dieser Seite hat der Anwender die Möglichkeit alle seine bisherigen Tracks anzeigen zu lassen. Die Statistik lässt sich durch Filterfunktionen (Zeitraum oder Tracking-Objekt) an die eigenen Bedürfnisse anpassen.
Der Anwender kann sich durch den Button “Abmelden” wieder am Webservice abmelden.






6. Ergänzungen



 

Abbildung 6: Kommunikation mit dem Bot in der Telegram-App 

