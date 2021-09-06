Um mit dem [Synchronisationsdienst](https://github.com/Trojahn-Horse-GmbH/public-documentation/wiki/MsTeamsVpConnector.SynchronisationService) zu funktionieren benötigt eine Planung bestimmte Dimensionen, Hierarchien, Formulare & Filter. Diese sind hier beschrieben. Außerdem muss für einen Nutzer mit Schreibrechten ein [API-Key erstellt](https://github.com/Trojahn-Horse-GmbH/public-documentation/wiki/MsTeamsVpConnector.Konfiguration-der-Planung#erstellung-eines-api-keys) werden. Eine rudimentäre Planung kann entweder als [VPS](https://github.com/Trojahn-Horse-GmbH/MsTeamsVpConnector/raw/main/doc/TEST_MsTeamsSync.vps) oder als [VPI](https://github.com/Trojahn-Horse-GmbH/MsTeamsVpConnector/raw/main/MsTeamsVpConnector.SynchronisationService/TEST_MsTeamsSync.vpi) heruntergeladen werden.

# Dimensionen
## Datendimensionen
Diese Dimensionen enthalten die Aufgabenunabhängige Informationen aus dem Planner. Sie sind als Stammdaten-Dimensionen zu betrachten.
### MsTeams_Bucket
|Feld in der Planung|Typ|Entsprechung im Microsoft Planner|
|---|---|---|
|Name|Text(100)|Name des Buckets|
|[ID]|Text(100)|Eindeutige Kennung des Buckets in der Microsoft Graph API|
|Deleted|Boolesche|Wird auf "true" gesetzt, wenn das Bucket im Planner nicht mehr gefunden wird|
### MsTeams_Nutzer
|Feld in der Planung|Typ|Entsprechung im Microsoft Planner|
|---|---|---|
|Name|Text(100)|Vorname & Nachname eines Nutzers|
|Email|Text(100)|Email eines Nutzers|
|[ID]|Text(100)|Eindeutige Kennung des Nutzers in der Microsoft Graph API|
|Deleted|Boolesche|Wird auf "true" gesetzt, wenn der Nutzer keine Tokens mehr in der Datenbank hat|
## Statusdimensionen
Diese Dimensionen stellen zusätzliche Informationen zum Bearbeitungsstatus der Aufgaben bereit und bieten sich somit auch zur Einfärbung von Vorgängen an.
### MsTeams_Priorität
_Diese Dimension ist dafür vorgesehen, die Priorität die einer Aufgabe im Planner zugeordnet ist in der Planung darzustellen. Die aktuelle Produktivversion der Graph-API stellt diese Information aber noch nicht bereit, weshalb sie ignoriert wird._
|Feld in der Planung|Typ|Entsprechung im Microsoft Planner|
|---|---|---|
|[Name]|Text(100)|Name der Priorität|
|Deleted|Boolesche||
### MsTeams_Status_Aufgabe
Die Graph-API liefert einen Prozentwert, der den Fortschritt der Bearbeitung wiedergibt. Nach aktuellem Kenntnisstand kommen aber lediglich folgende Werte vor:
|Wert|"Status" im Planner|
|---|---|
|0|"Nicht begonnen"|
|50|"In Arbeit"|
|100|"Erledigt"|

Es bietet sich entsprechend an, 6 Status anzulegen: für alle drei möglichen Prozentwerte jeweils gelöscht und nicht gelöscht.
|Feld in der Planung|Typ|Entsprechung im Microsoft Planner|
|---|---|---|
|[Name]|Text(100)|Frei wählbarer Name des Status (z.B. "In Bearbeitung")|
|Deleted|Boolesche|Legt fest, ob der Status einer gelöschten oder existierenden Aufgaben zugeordnet werden soll|
|MinProgress|Numerisch(0.00)|Inklusive Untergrenze, ab welcher der Status einer Aufgabe zugeordnet wird|
|MaxProgress|Numerisch(0.00)|Inklusive Obergrenze, bis zu welcher der Status einer Aufgabe zugeordnet wird|
### MsTeams_Status_ChecklistItem
Eine Aufgabe im Planner kann optional Unterpunkte enthalten, die einzeln als erledigt markiert werden können ("Checklist Item"). Hier sind also vier Zustände möglich: _Erledigt_/_Nicht Erledigt_ jeweils kombiniert mit _Gelöscht_/_nicht Gelöscht_.
|Feld in der Planung|Typ|Entsprechung im Microsoft Planner|
|---|---|---|
|[Name]|Text(100)|Frei wählbarer Name des Status (z.B. "In Bearbeitung")|
|Deleted|Boolesche|Legt fest, ob der Status einem gelöschten oder existierenden Unterpunkt zugeordnet werden soll|
|Checked|Boolesche|Legt fest, ob der Status einem erledigten oder einem unerledigten Unterpunkt zugeordnet werden soll|

# Formulare
Formulare enthalten die Daten zu den Aufgaben und Unterpunkten
### MsTeams_Aufgabe
Dieses Formular enthält die zu einer Aufgabe gehörenden Daten
|Feld in der Planung|Typ|Entsprechung im Microsoft Planner|
|---|---|---|
|Name|Text(100)|Name der Aufgabe|
|Notiz|Mehrzeiliger Text|Notiz zur Aufgabe|
|[ID]|Text(100)|Eindeutige Kennung der Aufgabe in der Microsoft Graph API|
### MsTeams_ChecklistItem
Dieses Formular enthält die zu einem Unterpunkt gehörenden Daten
|Feld in der Planung|Typ|Entsprechung im Microsoft Planner|
|---|---|---|
|Name|Text(100)|Name des Unterpunktes|
|[ID]|Text(100)|Kennung des Unterpunktes in der Microsoft Graph API|

# Hierarchien
Es wird lediglich eine Hierarchie benötigt, um eine Aufgabe mit Unterpunkten abzubilden. Die Einrückung des Textes zeigt die Ebene an, um obligatorische Ressourcen sind eckige Klammern gesetzt.

### MsTeams_Aufgabe
* [MsTeams_Nutzer]
* [MsTeams_Bucket]
* [MsTeams_Status_Aufgabe]
* MsTeams_Priorität
  * [MsTeams_Status_ChecklistItem]

# Filter
Verschiedene Filter werden von [MsTeamsVpConnector.SynchronisationService](https://github.com/Trojahn-Horse-GmbH/public-documentation/wiki/MsTeamsVpConnector.SynchronisationService) genutzt, um Daten aus der Planung abzurufen. Alle Filter können als "Nur für Einstellungen" konfiguriert werden. Soll-Werte, die mit einer Raute (#) beginnen, sind Parameternamen. Soll-Werte in Anführungszeichen (") sind fest.
## Vorgangsfilter
### #MsTeams_Aufgaben
|Art des Kriteriums|Vergleichsfeld|Vergleichsart|Soll-Wert|
|---|---|---|---|
|Kriterium auf Vorgang|Hierarchie|=|"MsTeams_Aufgabe - Level 1"|
### #MsTeams_Aufgaben_Aktiv
|Art des Kriteriums|Vergleichsfeld|Vergleichsart|Soll-Wert|
|---|---|---|---|
|Kriterium auf Vorgangsfilter||ist im Filter|"MsTeams_Aufgaben"|
|Kriterium auf Rubrik von|MsTeams_Status_Aufgabe|=|false|
### #MsTeams_AufgabeNachID
|Art des Kriteriums|Vergleichsfeld|Vergleichsart|Soll-Wert|
|---|---|---|---|
|Kriterium auf Vorgangsfilter||ist im Filter|"MsTeams_Aufgaben"|
|Kriterium auf Formular|MsTeams_Aufgabe-ID|=|#ID|
## Ressourcenfilter
### MsTeams_Bucket: #NachID
|Art des Kriteriums|Vergleichsfeld|Vergleichsart|Soll-Wert|
|---|---|---|---|
|Kriterium auf Rubrik|ID|=|#ID|
### MsTeams_Nutzer: #NachID
|Art des Kriteriums|Vergleichsfeld|Vergleichsart|Soll-Wert|
|---|---|---|---|
|Kriterium auf Rubrik|ID|=|#ID|
### MsTeams_Status_Aufgabe: #AufgabePassenderStatus
|Art des Kriteriums|Vergleichsfeld|Vergleichsart|Soll-Wert|
|---|---|---|---|
|Kriterium auf Rubrik|Deleted|=|#Deleted|
|Kriterium auf Rubrik|MinProgress|<=|#Progress|
|Kriterium auf Rubrik|MaxProgress|>=|#Progress|
### MsTeams_Status_ChecklistItem: #ChecklistItemPassenderStatus
|Art des Kriteriums|Vergleichsfeld|Vergleichsart|Soll-Wert|
|---|---|---|---|
|Kriterium auf Rubrik|Deleted|=|#Deleted|
|Kriterium auf Rubrik|Checked|=|#Checked|
# Erstellung eines API-Keys
Zur Erstellung eines API-Keys rechtsklickt man im Admin-Center zunächst auf die Planung und wählt im sich öffnenden Kontextmenü die Option "Ändern". Anschließend können unter "WebService" API-Keys hinzugefügt werden. Für die Verwendung mit dem [Synchronisationsdienst](https://github.com/Trojahn-Horse-GmbH/public-documentation/wiki/MsTeamsVpConnector.SynchronisationService) ist es wichtig, das der gewählte Nutzer Schreibrechte hat, also Vorgänge & Ressourcen anlegen und verändern darf.
Eine detaillierte Anleitung ist auf der [Seite des Herstellers](https://www.visual-planning.com/documentation/en/home/webservices-api) zu finden.