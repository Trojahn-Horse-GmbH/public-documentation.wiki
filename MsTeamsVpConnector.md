# Einleitung
MsTeamsVpConnector ist eine Lösung, um Aufgaben aus dem Microsoft Planner in eine "Visual Planning"-Planung zu synchronisieren. Sie besteht aus drei Bestandteilen:
1. Einem [Authenticator](https://github.com/Trojahn-Horse-GmbH/public-documentation/wiki/MsTeamsVpConnector.Authenticator), der es Nutzern ermöglicht dem Synchronisierungsdienst Zugriff auf ihre Aufgaben zu gewähren
2. Einem [Synchronisierungsdienst](https://github.com/Trojahn-Horse-GmbH/public-documentation/wiki/MsTeamsVpConnector.SynchronisationService) der Aufgaben aus dem Planner ausliest und in eine Planung schreibt
3. Einer [Microsoft SQL Datenbank](https://github.com/Trojahn-Horse-GmbH/MsTeamsVpConnector/wiki/Konfiguration-der-Datenbank) in der gemeinsame Konfigurationsvariablen sowie für den Zugriff auf die [Microsoft Graph API](https://docs.microsoft.com/en-us/graph/overview) notwendige Codes und Tokens gespeichert werden.
# Einrichtung
### Infrastruktur
Benötigt werden:
* Eine Visual Planning-Planung
* Ein Microsoft SQL Server
* (mindestens) ein Linux- oder Windows Server mit [.NET 5](https://dotnet.microsoft.com/download/dotnet/5.0). Authenticator und Synchronisationsdienst müssen nicht auf dem selben Server laufen.

Es gelten außerdem folgende Rahmenbedingungen:
* Der Server auf dem der Authenticator läuft muss von den Rechnern der Nutzer aus erreichbar sein
* Der Datenbankserver muss für den Authenticator und den Synchronisationsdienst erreichbar sein
* Die Planung muss für den Synchronisationsdienst erreichbar sein

## Schritte zur Einrichtung
### Planung
Es bietet sich an, als ersten Schritt die Planung wie benötigt zu konfigurieren. Das ist [hier](https://github.com/Trojahn-Horse-GmbH/public-documentation/wiki/MsTeamsVpConnector.Konfiguration-der-Planung) im Detail erklärt. Wichtig ist, den API-Key zu notieren.

### Anwendung im Azure-Portal anlegen
Nun kann [eine Anwendung im Azure-Portal registriert werden](https://github.com/Trojahn-Horse-GmbH/public-documentation/wiki/MsTeamsVpConnector.Registrierung-einer-Anwendung-im-Azure-Portal). Besonders wichtig ist es, sich den Wert des geheimen Clientschlüssels aufzuschreiben, da dieser später nicht mehr eingesehen werden kann.

### Anlegen der Datenbank
[Wie beschrieben](https://github.com/Trojahn-Horse-GmbH/public-documentation/wiki/MsTeamsVpConnector.Konfiguration-der-Datenbank) ist nun eine Datenbank auf einem Microsoft SQL-Server anzulegen. Dort werden die benötigten Werte aus dem Azure-Portal eingetragen. Es macht Sinn, einen extra Nutzer für die Verwendung mit dem [Synchronisationsdienst](https://github.com/Trojahn-Horse-GmbH/public-documentation/wiki/MsTeamsVpConnector.SynchronisationService) und dem [Authenticator](https://github.com/Trojahn-Horse-GmbH/public-documentation/wiki/MsTeamsVpConnector.Authenticator) anzulegen.

### Einrichtung der Dienste
Nun können der [Authenticator](https://github.com/Trojahn-Horse-GmbH/public-documentation/wiki/MsTeamsVpConnector.Authenticator) und der [Synchronisationsdienst](https://github.com/Trojahn-Horse-GmbH/public-documentation/wiki/MsTeamsVpConnector.SynchronisationService) als Dienst eingerichtet werden. Unter Linux ist das [mit systemd](https://swimburger.net/blog/dotnet/how-to-run-a-dotnet-core-console-app-as-a-service-using-systemd-on-linux) zu bewerkstelligen, unter Windows bietet sich [NSSM](https://nssm.cc/download) an. Nachdem ein Nutzer sich unter [Server]:[Port(5001)] registriert hat, sollten innerhalb von zwei bis drei Minuten die ihm zugewiesenen Aufgaben als Vorgänge in der Planung erscheinen. Tun sie dies nicht, kann ein Blick in das Logfile, was im Anwendungsordner des Synchronisationsdienstes zu finden ist bei der Fehlersuche helfen.

# Beispiel Screenshots
|Teams|Visual Planning|
|---|---|
|![Screenshot der Buckets mit Aufgaben & Checklist-Items in MS Teams zeigt](https://github.com/Trojahn-Horse-GmbH/public-documentation/raw/main/images/MsTeamsVpConnector/Aufgaben.Teams.PNG)|![Screenshot der Erzeugte Vorgänge (Aufgaben) und Kindvorgänge (Checklist Items) sowie ein entferntes Checklist Item zeigt](https://github.com/Trojahn-Horse-GmbH/public-documentation/raw/main/images/MsTeamsVpConnector/Aufgaben.VP.PNG)|