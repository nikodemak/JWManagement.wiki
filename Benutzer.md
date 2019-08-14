Beschreibung der Benutzerverwaltung eines Projekts:

- **<a href="#1">Teilnehmerliste</a>**<br/>
- **<a href="#2">Benutzer hinzufügen</a>**<br/>
- **<a href="#3">Berechtigung</a>**<br/>
- **<a href="#4">E-Mail</a>**<br/>
- **<a href="#5">Export als csv-Datei</a>**<br/>
***

### <a Name="1"/>Teilnehmerliste<br/>

In der Benutzerverwaltung sind alle Teilnehmer des Projekts aufgelistet. Ein Teilnehmer wird immer unabhängig vom Projekt angelegt, daher kann er in mehreren Projekten aktiv sein. Die Teilnehmerliste enthält die folgenden  Profildaten auf einen Blick: Vorname, Nachname, E-Mail-Adresse, Telefonnummer und Versammlungsnamen. Mit der ➕Funktion werden pro Teilnehmer mehr Profildaten angezeigt, diese sind: Benutzername, Fremdsprachenkenntnisse, Geschlecht, Dienstvorrecht und Dienstamt. In der mobilen Web-Ansicht werden die Spalten reduziert dargestellt. Über ein Suchfeld kann die Liste gefiltert werden, die Suchfunktion beachtet alle Einträge in der Liste. Durch tippen auf dem Spaltenüberschrift, werden die Einträgen entweder aufwärts oder abwärts sortiert.<br>
  <img src="/JWDeveloper/JWManagement/wiki/images/VB-Liste_1.png" align="Center" width="768"><br/>
VB-Liste_1

### <a Name="2"/>Benutzer hinzufügen<br/>
Es können Teilnehmer manuell angelegt werden oder mit einer csv-Datei importiert werden.
- **Benutzer manuell hinzufügen** <br/>
Ein Benutzer wird mit der Funktion "Neue Verkündiger anlegen" angelegt. Nach Eingabe der E-Mail Adresse, wird von jwmanagement geprüft ob ein Benutzer mit dieser E-Mail Adresse bereits existiert. Wird zu der E-Mail Adresse ein Benutzer erkannt, wird der Vor und Nachname angezeigt. Stimmen die Angaben überein, wird der Benutzer ohne Einladungsmail in das Projekt eingefügt. Ansonsten müssen noch Vorname und Nachname eingesetzt werden. <br>
  <img src="/JWDeveloper/JWManagement/wiki/images/VB-User_add.png" align="Center" width="512"><br/>
VB-User_add

- **Benutzerliste importieren**<br/>
Mit einem Texteditor wird eine Datei im UTF-8 Format angelegt. Folgende Reihenfolge muss beachtet werden. 
(* Felder sind erforderlich): E-Mail*, Vorname*, Nachname*, Geschlecht(m oder w)*, Telefon Nr., Geburtstag (Deutsches-, Englisches- oder ISO 8601-Format), Dienstvorrecht('publisher', 'auxiliary', 'regular', 'special', 'circuit', 'bethelite' oder 'ldc'), Versammlungsvorrecht('publisher', 'servant' oder 'elder'), Versammlung<br/>
Nach dem Import prüft jwmanagement die Teilnehmerliste, ob eines der importierten Benutzer bereits einen Account besitzt. Neue Benutzer werden angelegt und bestehende Benutzer werden dem Projekt hinzugefügt. <br/>
<img src="/JWDeveloper/JWManagement/wiki/images/VB-User_import2.png" align="Center" width="512"><br/>
VB-User_import2<br/>


- **Angelegte Verkündiger einladen** <br/>
Mit der Funktion "Angelegte Verkündiger einladen" können mehrere Verkündiger des Projekts ausgewählt werden und werden per Mail benachrichtigt. > siehe Einladungsmail. Mit der Einladungsmail erhält der Verkündiger die Möglichkeit einen Benutzernamen und Passwort in JW Management einzurichten. Nach seiner Registrierung ist er Mitglied des Projekts. <br/>
Bereits eingeladene Verkündiger werden in "orange" angezeigt.<br>
<img src="/JWDeveloper/JWManagement/wiki/images/VB-User_send.png" align="Center" width="128"><br/>
VB-User_send
<br/>

### <a Name="3"/>Berechtigungen<br/>
Die Benutzerberechtigungen werden in zwei Bereichen eingeteilt: Projekt-Berechtigung und Tag-Rollen

*Projekt-Berechtigung*
- Die **Administrator-Rolle** ist die höchste Berechtigungsstufe. Ein Administrator darf alles. In jedem Projekt muss es mindestens einen Administrator geben. Er hat die Berechtigung neue Benutzer hinzufügen.
- Ein **Schichtplaner** hat die Berechtigungen eines Schichteinteilers und kann darüber hinaus Schichten erstellen, ändern und löschen.
- Ein **Schichteinteiler** hat die Berechtigungen eines Teilnehmers und kann darüber hinaus Schichten einteilen.
- Ein **Literaturdiener** hat die Berechtigungen eines Teilnehmers und kann darüber hinaus die Schichtberichte und das Depot einsehen und bearbeiten. Und hat Zugriff auf die internen Projektnotizen. 
- Ein **Teilnehmer** darf die Informationsseite lesen.<br>
  <img src="/JWDeveloper/JWManagement/wiki/images/VB-User_rolls.png" align="Center" width="128"><br/>
VB-User_rolls
<br/>

*Tag-Rollen*
- Ein **Teamleiter** kann in Schichten des Tags als Teamleiter eingesetzt werden. Damit ist er für die Abgabe des Schicht-Team-Berichts zuständig.
- Ein **Ersatz-Teamleiter** hat die gleiche Berechtigung, wie ein normaler Teamleiter. Aber insofern das System so konfiguriert ist, dass es automatisch zuteilt, wird es immer die Bewerbung eines normalen Teamleiters bevorzugen, falls vorhanden.
- Ein **Teilnehmer** darf die Schichten des Tags sehen und sich auf sie bewerben.
- Bei **"Keine"** kann der Verkündiger die Schichten des Tags weder sehen, noch sich darauf bewerben oder eingeteilt werden.
### <a Name="4"/>E-Mail<br/>
Über die Mail-Funktion werden die E-Mail Adresse der jeweiligen Teilnehmer kopiert. Es wird das persönliche E-Mail Programm des Administrators genutzt und eine Mail-Entwurf geöffnet. Die kopierten E-Mail Adressen werden als BCC eingefügt. Nun kann der Administrator einen frei definierte Nachricht senden.<br/>
Es können an alle Teilnehmer oder an den jeweiligen Teilnehmer eines Tags eine Rundmail gesendet werden.

### <a Name="5"/>Export<br/>
Die exportierte csv-Datei enthält alle Profildaten des Teilnehmers (ohne Passwort) und kann mit einem Tabellenprogramm bearbeitet werden.
