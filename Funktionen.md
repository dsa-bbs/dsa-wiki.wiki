Die_ Digitale Schüleranmeldung_ (DSA) ist ein WebTool zur Verwaltung digitaler Schüleranmeldungen an BBSn mit edoo.sys RLP.
Das Projekt läuft als open source unter der [GPL-3.0 license](https://github.com/dsa-bbs/dsa-verwaltung?tab=GPL-3.0-1-ov-file#).


### Anmeldeformular

<ul>
<li>Anmeldeformular mit edoo.sys-Wertelisten</li>
<li>Auswahl des Ausbildungsbetriebes</li>
<li>Automatische Generierung der Liste an der Schule verfügbarer Ausbildungsberufe</li>
<li>Automatische Generierung der Liste der den Beruf ausbildenden Ausbildungsbetriebe</li>
<li>Vorausgefüllte Felder bei weiterenn Anmeldungen</li>
<li>Plausibilisierungen von höchst. all. Abschluss, Schulform, Geburtsdatum usw.</li>
<li>Vermeidung Doppelter Anmeldungen für eine Schulform</li>
<li>Priorisierung mehrerer Anmeldungen für unterschiedlicher Schulformen</li>
<li>Generierung eines Anschreibens als PDF-Datei zur Zusendung der Bewerbungsunterlagen</li>
<li>Upload von Bewerbungsdokumenten (bei der Anmeldung und zu einem späteren Zeitpunkt)</li>
</ul>

### Verwaltung eingegangener Anmeldungen
<ul>
<li>Liste eingegangener Anmeldungen</li>
<li>Filterung und Sortierung</li>
<li>Ein-/Ausblenden fertig bearbeiteter und fehlerfreier Datensätze</li>
<li>Datensatzansicht (Registerkarten analog zu edoo.sys RLP)</li>
<li>Anzeige hochgeladener Bewerbungsunterlagen</li>
<li>Regelmäßiger Abgleich mit edoo.sys-Daten</li>
<li>Generierung einer ToDo-Liste mit fehlenden Einträgen und Eingabefehlern</li>
<li>Automatische Anpassung des Anmeldestatus</li>

<li>Automatische Verlinkung von Anmeldungen an mehreren Schulformen</li>
<li>Registrierung fehlender Anmeldeunterlagen</li>
<li>Notizmöglichkeit für jede eingegangene Anmeldung</li>
<li>Einfache Kontaktaufnahem per E-Mail</li>

<li>Generierung der Import-Excel-Datei für edoo.sys</li>
<ul>
	<li>Es werden jeweils die aktuell gefiltereten Datensätze mit Status <i>vollständig</i> exportiert.</li>
	<li>Weil die eingegangenen Anmeldungen regelmäßig mit edoo.sys verglichen werden, werden niemals bereits erfasste Daten exportiert.
		<br>Außerdem verhindert die Import-Schnittstelle von edoo.sys den Import doppelter SuS.</li>
	<li>Die Bewerber werden den in edoo.sys angelegten Bewerbungszielen zugeordnet.<br>
		Aus diesen gerneriert sich auch automatisch die Auswahlliste im Anmeldeformular.</li>
	<li>Leider können über die für edoo.sys vorgegebene Excel-Datei nicht alle Daten importiert werden.<br>
		Alle Daten betreffend des Ausbildungsverhältnisses müssen händisch ergänzt werden.<br>
		Dabei unterstützt und überprfüft aber die Funkton <i>ToDo-Liste</i></li>
	</ul>

</ul>