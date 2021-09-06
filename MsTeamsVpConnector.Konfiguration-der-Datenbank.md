# Schema
### Diagramm
![Datenbankdiagramm](https://github.com/Trojahn-Horse-GmbH/public-documentation/raw/main/images/MsTeamsVpConnector/MsTeamsVPConnector.DB_Diagram.PNG)
### SQL
Die benötigten Tabellen können durch Ausführung [des Skripts](https://github.com/Trojahn-Horse-GmbH/MsTeamsVpConnector/raw/main/doc/MsTeamsVpConnector.sql) unkompliziert angelegt werden.
# Benötigte Einträge
Sowohl der [Authenticator](https://github.com/Trojahn-Horse-GmbH/public-documentation/wiki/MsTeamsVpConnector.Authenticator) als auch der [Synchronisationsdienst](https://github.com/Trojahn-Horse-GmbH/public-documentation/wiki/MsTeamsVpConnector.SynchronisationService) benötigen einige Einträge in der "Configuration"-Tabelle um zu funktionieren.
|key|Bedeutung des "value"-Eintrags|
|---|---|
|client_id|"Anwendungs-ID (Client)" aus der App-Seite [im Azure-Portal](https://github.com/Trojahn-Horse-GmbH/public-documentation/wiki/MsTeamsVpConnector.Registrierung-einer-Anwendung-im-Azure-Portal)|
|client_secret|Die Zeichenfolge, die beim geheimen Clientschlüssel [im Azure-Portal](https://github.com/Trojahn-Horse-GmbH/public-documentation/wiki/MsTeamsVpConnector.Registrierung-einer-Anwendung-im-Azure-Portal) unter "Wert" zu finden ist|
|redirect_uri|Die URI, die auch [im Azure-Portal](https://github.com/Trojahn-Horse-GmbH/MsTeamsVpConnector/wiki/MsTeamsVpConnector.Registrierung-einer-Anwendung-im-Azure-Portal) eingetragen wurde|
|scope|Berechtigungen, die vom [Synchronisationsdienst](https://github.com/Trojahn-Horse-GmbH/public-documentation/wiki/MsTeamsVpConnector.SynchronisationService) bei der Graph-API angefragt werden. Hier kann immer "offline_access user.read tasks.read" eingetragen werden, die Parametrisierung dient lediglich der späteren Erweiterbarkeit|
|tenant|Verzeichnis-ID (Mandant) aus [dem Azure-Portal](https://github.com/Trojahn-Horse-GmbH/public-documentation/wiki/MsTeamsVpConnector.Registrierung-einer-Anwendung-im-Azure-Portal)|