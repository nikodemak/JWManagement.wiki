**<a href="#1">Wie funktioniert ein Bewerbungsmodus mit automatischer Zusage und ohne Schichtbericht?</a>**<br/>
**<a href="#2">Welchen Einfluss haben Teilnehmer mit einer Teamleiter-Rolle?</a>**<br/>
**<a href="#3">Welchen Einfluss hat es, wenn ein Teilnehmer manuell hinzugefügt wird?</a>**<br/>


***

### <a Name="1"/>Bewerbungen automatisch Zusagen ohne Schichtberichte<br/>
Man möchte ein Bewerbungsmodus einrichten mit automatischer Zusage, ohne Einwirken von Schichteinteiler oder Schichtleiter. Wer sich zuerst bewirbt, dem wird zuerst Zugesagt.<br/>
Vorbereitungen: 
- Alle Teilnehmer bekommen die Rolle "Ersatz-Teamleiter"
- Schichten mit "Sofort Zusagen" anlegen
- mindest Teilnehmer und maximal Teilnehmer bestimmen.<br/>
<img src="/JWDeveloper/JWManagement/wiki/images/bsp1-1.png">

***
### <a Name="2"/>Bewerbungen automatisch Zusagen mit Teamleiter und Schichtbericht<br/>
Man möchte ein Bewerbungsmodus einrichten, in denen ein Teamleiter pro Schicht benötigt wird. Teamleiter werden für Schichtberichte benötigt und Aufgaben die eine Versammlung für sich selbst bestimmt haben.<br/>
Vorbereitungen: 
- Ausgewählte Teilnehmer bekommen die Rolle "Ersatz-Teamleiter" oder "Teamleiter" 
- Schichten mit "Sofort Zusagen" anlegen
- mindest Teilnehmer: bestimmen die automatische Zusagen wenn ein Teamleiter vorhanden ist
- maximal Teilnehmer: schließt das Team, wenn ein Teamleiter vorhanden ist.<br/>
<img src="/JWDeveloper/JWManagement/wiki/images/bsp2-1.png">

***
### <a Name="3"/>Hinzufügen von Teilnehmern in Schichten<br/>
Man möchte für bestimmte Schichten, bestimmte Teilnehmer schon vorher hinzufügen. Ein Schichteinteiler oder Schichtleiter haben diese Rechte.<br/> ⚠️ Alle nachfolgenden Teilnehmer werden automatisch Zugesagt und Teilnehmer mit Teamleiter-Rolle, sowie die mindest Teilnehmeranzahl haben keinen Einfluss mehr.<br/>
Vorbereitungen: 
- Ein ausgewählte Teilnehmer wird zu einer Schicht hinzugefügt 
- Schichten mit "Sofort Zusagen" anlegen
- mindest Teilnehmer: haben keinen Einfluss mehr auf die Zusagen
- maximal Teilnehmer: schließt das Team, wenn maximum erreicht wurde, auch wenn kein Teamleiter vorhanden ist.<br/>
<img src="/JWDeveloper/JWManagement/wiki/images/bsp3-1.png">

