# Abwesenheitsynchronisation.Trigger
## Übersicht
Dieses Projekt implementiert das [ICsvHandler-Interface](https://github.com/Trojahn-Horse-GmbH/Trigger_VP/blob/main/Trigger_VP.CsvHandler/ICsvHandler.cs) aus dem ["Trigger_VP"](https://github.com/Trojahn-Horse-GmbH/Trigger_VP)-Projekt. Durch eine entsprechende Konfiguration von Vorgangsexporten können so (anonymisierte) Kopien von Abwesenheiten angelegt werden, ohne das eine periodische Abfrage von Änderungen nötig ist.
## Resultat
Im Ergebnis sieht das ganze so aus, das eine Mitarbeiter, der z.B. Urlaub hat für den Zeitraum desselben einen anonymen Abwesenheitsvorgang hat und eine eventuelle verkürzte Kopie desselben auf allen Dispositionsvorgängen, die diesen Urlaub schneiden:
![Screenshot aus der Planung](https://raw.githubusercontent.com/Trojahn-Horse-GmbH/public-documentation/main/images/Getriggerte%20Abwesenheitssynchronisation/Ansicht.png)
## Einrichtung der Planung
In der Planung müssen bestimmte Elemente vorhanden sein, damit die Zusammenarbeit mit dem Handler funktioniert. Eine Beispiel-VPS ist [hier](https://github.com/Trojahn-Horse-GmbH/Strabag_Zueblin/raw/main/TestApp/Abwesenheitsynchronisation.Trigger/docs/Visual%20Planning/2C-EV-CC.vps) zu finden.
### Ressourcen
Sollen anonyme Kopien angelegt werden, so ist eine Abwesenheit mit der Bezeichnung "Abwesend" nötig
### Filter
##### Ermittlung von sich überschneidenden Vorgängen
Zur Ermittlung von sich überschneidenden Vorgängen wird in allen Filtern das Prinzip `VorgangA.Startdatum <= VorgangB.Enddatum && VorgangA.Enddatum >= VorgangB.Startdatum` genutzt. Beispiel:

![Diagramm von sich überschneidenden Vorgängen](https://raw.githubusercontent.com/Trojahn-Horse-GmbH/public-documentation/main/images/Getriggerte%20Abwesenheitssynchronisation/Szenarien_Vorgangsueberschneidung.png)
|Szenario|Gesucht sind|Ergebnis|
|---|---|---|
|Szenario 1|Alle Projekte, die "Abwesenheit 1" schneiden|`Projekt A.Start` (03.03.2021) <= `Abwesenheit 1.Ende` (13.03.2021)<br>`Projekt A.Ende` (14.03.2021) >= `Abwesenheit 1.Start` (04.03.2021)<br>`Projekt A` wird gefunden|
|Szenario 2|Alle Projekte, die "Abwesenheit 2" schneiden|`Projekt B.Start` (02.03.2021) <= `Abwesenheit 2.Ende` (14.03.2021)<br>`Projekt B.Ende` (05.03.2021) >= `Abwesenheit 2.Start` (02.03.2021)<br>`Projekt C.Start` (11.03.2021) <= `Abwesenheit 2.Ende` (14.03.2021)<br>`Projekt C.Ende` (15.03.2021) >= `Abwesenheit 2.Start` (02.03.2021)<br>`Projekt B` & `Projekt C` werden gefunden|

Beginnt ein Vorgang `A` _nach_ einem anderem Vorgang `B`, so ist `A`'s Startdatum  größer als `B`'s Enddatum, und es wird keine Überschneidung festgestellt. Entsprechend kann `VorgangA.Startdatum <= VorgangB.Enddatum && VorgangA.Enddatum >= VorgangB.Startdatum` auch als `!(VorgangA.Startdatum > VorgangB.Enddatum || VorgangA.Enddatum < VorgangB.Startdatum)` dargestellt werden.
#### ##NachUID
Dieser Filter dient lediglich dazu, einen Vorgang mit einer bestimmten UID abzurufen, da dies über die SOAP-Schnittstelle nicht ohne diesen Zwischenschritt möglich ist.
![](https://raw.githubusercontent.com/Trojahn-Horse-GmbH/public-documentation/main/images/Getriggerte%20Abwesenheitssynchronisation/%23%23NachUID.PNG)
#### ##AbwesenheitenVonBis
Ruft alle nicht-anonymen Abwesenheitsvorgänge eines Mitarbeiters ab, die einen bestimmten Zeitraum überschneiden.<br>_Kriterium auf Abwesenheit_ muss durch eine Hierarchie-Bedingung ersetzt werden, wenn Kopien nicht anonymisiert werden!
![](https://raw.githubusercontent.com/Trojahn-Horse-GmbH/public-documentation/main/images/Getriggerte%20Abwesenheitssynchronisation/%23%23AbwesenheitenVonBis.png)
#### ##ProjektVonBis
Ruft alle Projektzuordnungen eines Mitarbeiters ab, die einen bestimmten Zeitraum überschneiden.
![](https://raw.githubusercontent.com/Trojahn-Horse-GmbH/public-documentation/main/images/Getriggerte%20Abwesenheitssynchronisation/%23%23ProjektVonBis.png)
#### ##AbwesenheitenMitMasterUID
Ruft alle anonymisierten Abwesenheiten ab.<br>_Kriterium auf Abwesenheit_ muss hier ebenfalls durch eine Hierarchie-Bedingung ersetzt werden, wenn Kopien nicht anonymisiert werden!
![](https://raw.githubusercontent.com/Trojahn-Horse-GmbH/public-documentation/main/images/Getriggerte%20Abwesenheitssynchronisation/%23%23AbwesenheitenMitMasterUID.PNG)
### Vorgangs-Exporte
Sowohl für Abwesenheiten als auch für Projektzuordnungen ("Disposition") eines Mitarbeiters muss ein Vorgangsexport angelegt werden, der beim anlegen oder verändern eines Vorgangs automatisch ausgelöst wird. Der Exportpfad ist dabei immer `http://[Trigger-IP]:[Trigger-Port]/HandleAbwesenheit?planner=[Planungsname]&mode=[Modus, entspricht der Art der Vorgänge]` wobei der Planungsname frei wählbar ist.
#### Export der Abwesenheiten
Hier ist der Query-Parameter `mode` im Export-Pfad auf "Abwesenheit" zu setzen.
##### Korrespondenz
|Eigenschaft|Ziel|
|---|---|
|Interne Kennung (UID)|Vorgang-Interne Kennung (UID)|
|Starttag|Vorgang-Starttag|
|Endtag|Vorgang-Endtag|
|Vorgangsart|Vorgang-Vorgangsart|
|Arbeit|Vorgang-Arbeit|
|Abwesenheit-Interne Kennung (UID)|Abwesenheit-Interne Kennung (UID)|
|Mitarbeiter-GO-ID|Mitarbeiter-GO-ID|
##### Vorgänge Filtern
Über die Option "Vorgänge Filter" müssen Vorgänge so selektiert werden, das nur die ursprünglich von Hand angelegten Abwesenheiten exportiert werden. Auch dieser Filter ist für nicht-anonyme Vorgangskopien anzupassen.
![](https://raw.githubusercontent.com/Trojahn-Horse-GmbH/public-documentation/main/images/Getriggerte%20Abwesenheitssynchronisation/ExportAbwesenheitenFilter.PNG)
#### Export der Projektzuordnungen
Hier ist der Query-Parameter `mode` im Export-Pfad auf "Disposition" zu setzen.
##### Korrespondenz
|Eigenschaft|Ziel|
|---|---|
|Interne Kennung (UID)|Vorgang-Interne Kennung (UID)|
|Starttag|Vorgang-Starttag|
|Endtag|Vorgang-Endtag|
|Vorgangsart|Vorgang-Vorgangsart|
|Arbeit|Vorgang-Arbeit|
|Mitarbeiter-GO-ID|Mitarbeiter-GO-ID|
|Projekt-Interne Kennung (UID)|Projekt-Interne Kennung (UID)|
##### Vorgänge Filtern
Über die Option "Vorgänge Filter" müssen Vorgänge so selektiert werden, das nur Dispositionsvorgänge exportiert werden.
![](https://raw.githubusercontent.com/Trojahn-Horse-GmbH/public-documentation/main/images/Getriggerte%20Abwesenheitssynchronisation/ExportDispoFilter.PNG)
## Einrichtung des ["Trigger_VP"](https://github.com/Trojahn-Horse-GmbH/Trigger_VP)-Projekts
### Dateien
Alle Dateien mit Ausnahme der Debugsymboldateien (*.pdb) aus dem Ausgabeordner dieses Projekts müssen in den "Handlers"-Ordner des Trigger-Programms kopiert werden.
### Anpassung der `HandleAbwesenheit.config.json`
Diese Datei enthält die Daten, die das Tool braucht um in der Planung Vorgänge anzulegen, zu modifizieren & zu löschen. Sie kann Einträge für mehrere Planungen enthalten.
```
{
  [...]
  "[Planungsname]": {
    "Url": "[Planungsurl]/ws/soap?wsdl",
    "Apikey": "[Apikey]",
    "ProjektDimensionsName": "[Projektdimensionsname]"
  },
  [...]
}
```
|Parameter|Bedeutung|
|---|---|
|Planungsname|Dient der Identifizierung, muss mit dem Namen aus dem Query-Parameter übereinstimmen|
|Planungsurl|Die URL der Planung|
|Apikey|Apikey für die Planung, der einem Nutzer mit Schreibrechten zugeordnet ist|
|Projektdimensionsname|Name der Dimension, auf die Disponiert wird. Bsp.: "Projekt"|
### Binding-Redirect
Damit dieser Handler funktioniert, muss die Assembly "System.Runtime.CompilerServices.Unsafe" von Version `4.0.4.1` auf `5.0.0.0` umgebogen werden. Das geschieht durch folgenden Eintrag in der *.config-Datei im Stammverzeichnis des Trigger-Dienstes:
```
<?xml version="1.0"?>
<configuration>
  [...]
  <runtime>
    [...]
    <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
      <dependentAssembly>
        <assemblyIdentity name="System.Runtime.CompilerServices.Unsafe"
          publicKeyToken="b03f5f7f11d50a3a"
          culture="neutral" />
        <bindingRedirect oldVersion="4.0.4.1" newVersion="5.0.0.0" />
      </dependentAssembly>
    </assemblyBinding>
  </runtime>
</configuration>
```