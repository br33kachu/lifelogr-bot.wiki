

LifeLogr - Der Life-Logger Bot

Systemdokumentation


 

Inhaltsverzeichnis

Inhaltsverzeichnis	2
1 Ziele des Systems	3
1.1 Einsatzgebiet, Benutzer	3
1.2 Übersicht über realisierte Funktionalität	4 
1.3 Wesentliche Eigenschaften und Stärken des Systems	5
2 Beschreibung der Architektur	5
2.1 Architektur des Gesamtsystems	5
2.1.1 Komponenten-Diagramm	5
2.1.1.1 Bootloader	6
2.1.1.2 Communicator	6
2.1.1.3 DB-Connector	6
2.1.1.4 Notifier	6
2.1.1.5 Webservice	6
2.1.3 Schnittstellen des Systems zur Umgebung (andere Systeme, Dateien, etc.)	7
2.1.4 Verteilung des Systems	7
2.2 Komponenten des Systems	7
2.2.1 Communicator	7
2.2.2 Translator	8
2.2.3 Notifier	9
2.2.4 Webservice	10
2.2.5 DB-Connector	11
2.2.6 Bootloader	12
3 Umgesetzte Funktionalität	13
3.1 Welche Anwendungsfälle des Lastenhefts wurden durch welche Komponenten im
fertigen System implementiert?	13
3.2 Welche Anwendungsfälle konnten nicht oder nur teilweise implementiert werden?	13
4 Erweiterungsmöglichkeiten	14
4.1 Mögliche neue Funktionen	14
4.2 Verbesserungsvorschläge für bestehende Funktionen	14


 

1 Ziele des Systems
1.1 Einsatzgebiet, Benutzer
Der “LifeLogr” ist ein Chatbot, welcher über der Nachrichtendienst Telegram eingerichtet und verwendet werden kann. Er dient zur Protokollierung jeglicher Aktivitäten wie z.B. getrunkenem Wasser, Stimmung oder gegessene Bananen. Anhand von Diagrammen im Webinterface können Verläufe angeschaut und ausgewertet werden. Der Benutzer soll damit einen Überblick über sein Verhalten bekommen und, falls ihm Unstimmigkeiten auffallen, diese dann in seinem Alltag anpassen und optimieren können.

Es gibt keine festgelegte Zielgruppe. Der Chatbot kann von jedem Benutzer, welcher über ein Smartphone oder Computer mit Internetzugang verfügt, benutzt werden.
































1.2 Übersicht über realisierte Funktionalität


 
Abbildung 1.2 - Anwendungsfall-Diagramm

1.3 Wesentliche Eigenschaften und Stärken des Systems
Die wesentliche Eigenschaften sind eine unkomplizierte Anwendung, generisches Verhalten im Bezug auf die getrackten Gegenstände und das intelligente Reagieren auf bestimmte Aktionen des Nutzers wie z.B. sehr viel Alkoholkonsum. Der Chatbot soll außerdem so “menschlich” wie möglich wirken und pflegt daher eine “lockere Umgangsart”.


2 Beschreibung der Architektur
2.1 Architektur des Gesamtsystems
2.1.1 Komponenten-Diagramm
 
2.1.1.1 Bootloader
Der Bootloader dient dem Zusammenführen der einzelnen Komponenten und startet diese in der richtigen Abfolge, sodass ein reibungsloser Betrieb gewährleistet wird.

2.1.1.2 Communicator
Der Communicator dient als Schnittstelle zur Telegram-API, über welche das System Nachrichten von Benutzern empfangen sowie Nachrichten an Benutzer versenden kann. Er registriert den Chatbot an der Telegram-API und stellt die Kommandos bereit, welche dem Benutzer die Möglichkeit bieten, dem Chatbot Anweisungen mitzuteilen. Hierzu zählt z.B. das Anzeigen der Hilfe oder das Hinzufügen und Updaten eines Tracking-Gegenstands.

2.1.1.3 Translator
Der Translator ist die Komponente, welche freien Text in von dem Communicator ausführbare Kommandos übersetzt. Da ein Benutzer nicht nur über reine Kommandos wie z.B. “/track Banane 1.0” kommunizieren will, bietet die Komponente die Möglichkeit freien Text entgegenzunehmen (z.B. “Ich hab eine Banane gegessen”). Das Übersetzen funktioniert durch reguläre Ausdrücke, daher gibt es einen begrenzten Pool von möglichen freien Texten.

2.1.1.4 DB-Connector
Der DB-Connector stellt für alle anderen Komponenten die Schnittstelle zur Datenbank dar. Er bietet CRUD-Operationen für die User-Objekte an und stellt die Verbindung zur Datenbank sicher.

2.1.1.5 Notifier
Der Notifier ist der Datenanalyst des Systems. Er interpretiert die getrackten Gegenstände eines Benutzers und sendet diesem aufgrund von spezifischem Verhalten Erinnerungen und Empfehlungen.

2.1.1.7 Webservice
Der Webservice ist die Komponente, welche das Webinterface verwaltet. Es kümmert sich um das Starten eines Webservers, sodass Anfragen über den Browser entgegengenommen werden können und bietet dem Benutzer eine Website mit seiner persönlichen Statistik an.

2.1.3 Schnittstellen des Systems zur Umgebung (andere Systeme, Dateien, etc.)
Das System greift auf eine externe Datenbanksoftware zu (MongoDB-Server), welche entweder auf dem gleichen oder auf einem anderen Server laufen kann.
Des Weiteren gibt es die Verbindung zur Telegram-API, welche ebenfalls auf einem externen Server zur Verfügung gestellt wird.

2.1.4 Verteilung des Systems
Die Anwendung sowie der Datenbankserver laufen auf dem gleichen physikalischen Gerät, was jedoch nicht zwingend erforderlich ist. Die Klientsoftware zum Interagieren mit dem System läuft auf den Betriebssystemen aktueller Smartphones (Android, iOS, Blackberry) und kann aus den dortigen App-Stores bezogen werden. Des Weiteren gibt es eine Web-Applikation unter https://web.telegram.org.

2.2 Komponenten des Systems
2.2.1 Communicator

 

Abbildung 2.2.1 - Aufbau der Komponente “Communicator” 

2.2.2 Translator

 

Abbildung 2.2.2 - Aufbau der Komponente “Translator”


2.2.3 Notifier
 
                                                                                                                                         Abbildung 2.2.3 - Aufbau der Komponente “Notifier”
2.2.4 Webservice
 

Abbildung 2.2.4 - Aufbau der Komponente “Webservice”
2.2.5 DB-Connector
             Abbildung 2.2.5 - Aufbau der Komponente “DB-Connector”
2.2.5 Bootloader
 
                                                                                                                                     Abbildung 2.2.6 - Aufbau der Komponente “Bootloader”

 

3 Umgesetzte Funktionalität

3.1 Welche Anwendungsfälle des Lastenhefts wurden durch welche Komponenten im fertigen System implementiert?


Lastenfall	Komponente/n
LF10	Communicator
LF20, LF30, LF40, LF50	Communicator, DBConnector
LF71, LF72	Notifier, Communicator, DBConnector
LF80	Communicator
LF90, LF100, LF110, LF120	Communicator, DBConnector
LF130, LF140, LF150, LF151	Webservice, DBConnector


3.2 Welche Anwendungsfälle konnten nicht oder nur teilweise implementiert werden?
Aufgrund von teaminternen Komplikationen, welche zum Ausschluss eines der Teammitglieder geführt hat, mussten folgende Lastenfälle verworfen werden:

1.	TrackingObjekt löschen
2.	TrackingObjekt mit Einheit versehen
3.	Werteverlauf eines TrackingObjekts im Chatfenster anzeigen lassen
4.	Letzte Eingabe rückgängig machen
 

4 Erweiterungsmöglichkeiten

4.1 Mögliche neue Funktionen
Die Möglichkeit neuer Funktionen sind sehr vielseitig. Es wäre denkbar eine Spracherkennung einzubauen, sodass der Benutzer den Chatbot über aufgenommene Sprachnachrichten steuern kann. Auch wäre es möglich, das Interpretieren des freien Textes sowie die Analyse des Nutzerverhaltens über eine künstliche Intelligenz zu realisieren.
Weiterhin könnte der Chatbot auch auf anderen Plattformen wie z.B. WhatsApp und Threema zur Verfügung gestellt werden können.

4.2 Verbesserungsvorschläge für bestehende Funktionen
1.	Mehr mögliche, freie Texte, welche in Kommandos interpretiert werden.
2.	Detailliertere und umfangreichere Darstellung der Nutzerstatistik.
3.	Echte, künstliche Intelligenz zum Analysieren von Nutzerverhalten.
