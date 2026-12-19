# Countdown in Newsletter einbauen: Warum der Timer nach dem Hochladen stehen bleibt, wie er in Outlook und Apple Mail läuft und was er wirklich kostet

Einen Countdown in den Newsletter einbauen heißt technisch: ein Bild einbinden, dessen Adresse auf einen Server zeigt. Bei jedem Öffnen berechnet dieser Server die Restzeit neu und liefert sie als animiertes GIF zurück. Daraus folgt der häufigste Fehler: Lädst du das Bild über die Upload-Funktion deines Mail-Tools hoch, landet eine Momentaufnahme in dessen Medienbibliothek — und aus dem Countdown wird eine Statik, die für immer dieselbe Restzeit zeigt. Richtig eingebaut wird er deshalb über einen HTML-Codeblock, niemals über den Bild-Upload.

Bevor du für ein Zusatztool bezahlst, lohnt ein Blick auf dein Mail-Programm. CleverReach, KlickTipp, MailerLite und Omnisend bieten inzwischen eingebaute Countdown-Elemente. Reicht dir ein festes Enddatum für alle Empfänger, brauchst du nichts dazuzukaufen. Soll der Timer dagegen bei jedem Empfänger einzeln laufen — Willkommensgutschein, Warenkorbabbrecher, Ablaufdatum aus dem CRM — kommst du um einen spezialisierten Dienst nicht herum. Ein bekannter Anbieter dafür ist Sendtric, ein Tool, das Countdown-Timer als Bild-URL ausliefert; die kostenlose Version umfasst 10.000 Bildaufrufe pro Monat.

> **Schnell entschieden:** Festes Enddatum für alle plus natives Countdown-Feature in deinem Mail-Tool? Dann Editor-Block nutzen, kein Zusatztool nötig. Kein natives Feature oder individuelle Timer pro Empfänger? Dann ein Bild-URL-Dienst wie Sendtric — der Einstieg ist kostenlos (10.000 Views pro Monat, ohne Kreditkarte). 👉 [Sendtrics kostenlosen Countdown-Timer ausprobieren](https://sendtric.com/html-countdown-timer?via=794S6q)

## Der Einbau: HTML-Codeblock statt Bild-Upload

Dein Timer-Anbieter stellt dir eine Bild-URL bereit, meist als fertiges HTML-Snippet. Das kommt in den HTML- bzw. Code-Block deines Editors. Sauber eingebaut sieht das so aus (URLs als Beispiel):

html
<a href="https://www.example.com/aktion">
  <img src="https://timer.example.com/t/abc123.gif"
       width="600"
       alt="Die Aktion endet am Sonntag um 23:59 Uhr"
       style="display:block; width:100%; max-width:600px; height:auto; border:0;">
</a>


Vier Dinge entscheiden darüber, ob der Timer überall funktioniert:

1. **Als HTML einfügen, nicht hochladen.** Sobald dein Mail-Tool das Bild in die eigene Medienbibliothek übernimmt, bleibt die Restzeit eingefroren. Das ist der Fehler, den wir am häufigsten sehen — und der sich hinterher nicht mehr beheben lässt, weil die Server-Verbindung gekappt ist.
2. **Alt-Text mit dem Datum.** Wer Bilder blockiert, sieht sonst nur ein leeres Feld. Im Alt-Text steht, wie lange das Angebot läuft.
3. **Verlinken.** Der Timer ist meist das auffälligste Element der Mail; ein Klick sollte zur Aktionsseite führen.
4. **Frist auch im Text nennen.** Körpertext oder Button-Umgebung brauchen dieDeadline in Worten — dafür gleich mehr bei Outlook.

Zum Design: Der Timer sitzt üblicherweise weit oben und läuft in der Breite der Inhaltsspalte, also meist 600 Pixel. Lass das Bild in doppelter Größe generieren und über das width-Attribut auf die Hälfte verkleinern, dann bleiben die Ziffern auf hochauflösenden Displays scharf. Die Beschriftung gehört in die Sprache des Newsletters — im deutschen Newsletter also „Tage, Stunden, Minuten, Sekunden", keine englischen Labels. Und weil Newsletter gern Wochen später geöffnet werden, sollte nach Ablauf ein Ersatzbild erscheinen, das auf dein aktuelles Angebot führt, statt einer Nuller-Reihe.

## Welcher Timer-Typ zu deinem Anlass passt

Der Timer funktioniert nur, wenn die Frist real ist — dazu unten mehr unter Recht. Welcher Typ passt, hängt vom Anlass ab:

| Timer-Typ | Ablauf | Typisches Beispiel |
| --- | --- | --- |
| Festes Datum | Die Aktion endet für alle zur gleichen Zeit | Sale bis Sonntag, 23:59 Uhr |
| Start ab erster Öffnung | Jeder Empfänger hat seine eigene Frist | Gutschein 48 Stunden nach Anmeldung gültig |
| Enddatum aus dem CRM | Ein Merge Tag zieht die Frist je Kontakt | Punkte, Abo oder Angebot mit individuellem Ablauf |
| Wiederkehrend | Die Frist wiederholt sich regelmäßig | Bestellschluss für Versand am selben Tag |

Das feste Datum ist der Klassiker für Kampagnen. Automatisierungen wie Willkommens-Journeys oder Warenkorbabbruch brauchen dagegen Fristen pro Empfänger. Hier liegt eine Grenze, die viele übersehen: nicht jeder Anbieter unterstützt alle vier Typen, und bei manchen stecken sie nur in teureren Tarifen. Vor der Buchung also kurz prüfen, welchen Typ du wirklich brauchst.

Für CRM-Fristen hängt dein Mail-Tool das Enddatum jedes Empfängers als Parameter an die Bild-URL an:

html
<img src="https://timer.example.com/t/abc123.gif?end=*|DEADLINE|*"
     width="600" alt="Dein Gutschein läuft bald ab">


Der Platzhalter kommt von deiner Mail-Plattform, Parametername und Datumsformat vom Timer-Anbieter:

| Plattform | Platzhalter (Beispiel) |
| --- | --- |
| Mailchimp | `*\|DEADLINE\|*` |
| Klaviyo | `{{ person\|lookup:'Deadline' }}` |
| Brevo | `{{ contact.DEADLINE }}` |
| Salesforce Marketing Cloud | `%%Deadline%%` |

Wichtig ist, dass das Datum im erwarteten Format ankommt, in der Regel mit Uhrzeit und Zeitzone. Ein Testversand an einen Kontakt mit bekanntem Ablaufdatum zeigt sofort, ob es passt.

## Hast du überhaupt ein Zusatztool nötig?

Vier gängige Plattformen bringen einen Countdown von Haus aus mit:

| Plattform | Wo das Feature sitzt | Einschränkungen, die zählen |
| --- | --- | --- |
| CleverReach | Countdown-Element unter den Standard-Elementen des Editors, per Drag & Drop | Enddatum, Schriftart, Größe und Farbe einstellbar |
| KlickTipp | Erst unter Automatisierung → Countdowns anlegen, dann als Baustein oder Platzhalter einfügen | Anzeige stoppt nach zwei Minuten (läuft im Hintergrund korrekt weiter); Vorschau-Mails zeigen immer die Standard-Zwei-Minuten; maximal 30 Tage im Voraus planbar |
| MailerLite | Block unter „Special" → „Countdown" | Das GIF loopt 90 Sekunden; in Outlook 07/10/13 erscheint eine Statik; Zeitzonen läuft über die Account-Einstellungen |
| Omnisend | Countdown-Timer im Email Builder | Nur im Standard- und Pro-Tarif; festes Enddatum für alle Empfänger, kein Evergreen |

Diese nativen Varianten decken den klassischen Fall ab: ein gemeinsames Enddatum für eine Aktion. Sie erzeugen keine individuellen Timer pro Empfänger — Omnisend sagt das in seiner Hilfe ausdrücklich, und für den Evergreen-Fall verweist der Anbieter selbst auf einen HTML-Block mit Third-Party-Timer und Personalisierungs-Tags.

Ein Zusatztool wie Sendtric wird also in drei Situationen relevant: dein Mail-Tool hat kein natives Feature, dein Tarif schließt es aus (Omnisend Free), oder du brauchst Timer, die pro Empfänger laufen. 👉 [Sendtrics Tarife und aktuelle Preise ansehen](https://sendtric.com/pricing?via=794S6q)

## Sendtric im Überblick: kostenlos starten, Views im Blick behalten

Sendtric erzeugt den Timer im Browser: Optionen ausfüllen, Code generieren, E-Mail-Adresse bestätigen, HTML einfügen. Für die kostenlose Version braucht es keine Kreditkarte. Die Abrechnung läuft über Views, also Bildaufrufe: **10.000 pro Monat gratis**. Wird das Limit überschritten, erscheint ein Wasserzeichen, bis sich das Limit zurücksetzt — die Timer laufen weiter. Bezahlte Tarife zeigen nie ein Wasserzeichen, auch bei Überschreitung. Rate Limits gibt es laut Preisseite in keinem Tarif; alle Varianten laden über ein globales CDN.

| Tarif | Views pro Monat | Timer-Typen | Design & Apple-Mail-Extras | Preis & Link |
| --- | --- | --- | --- | --- |
| Free | 10.000 | Festes Datum | 1 Standardschrift, Sprache und Zeitzone einstellbar | kostenlos —  [ausprobieren](https://sendtric.com/html-countdown-timer?via=794S6q) |
| Micro | 150.000 (Jahresabo: 1,8 Mio.) | + Start ab erster Öffnung, Timer pro Nutzer | 900+ Schriften, Templates, Timer bei Apple Mail ausblendbar | [Preis ansehen](https://sendtric.com/pricing?via=794S6q) |
| Standard | 1.000.000 (12 Mio./Jahr) | wie Micro | + Zusatz-Styles, vertikaler Timer, Ablaufbild, Count-Up | [Preis ansehen](https://sendtric.com/pricing?via=794S6q) |
| Power | 5.000.000 (60 Mio./Jahr) | + Start bei E-Mail-Versand, dynamische Events | + eigenes Fallback-Bild für Apple Mail | [Preis ansehen](https://sendtric.com/pricing?via=794S6q) |
| Enterprise | bis unbegrenzt | alle | alle, inklusive eigener Schriften | nur als Jahresplan, Kontakt zum Anbieter |

Konkrete Euro- oder Dollarbeträge für Micro, Standard und Power listet Sendtric auf seiner Preisseite; die Tarifgrenzen und Funktionszuordnung stammen aus der offiziellen Vergleichstabelle. Zur Einordnung: Free reicht für das feste Datum, Micro bringt den Start-ab-erster-Öffnung-Timer und individuelle Nutzer-Timer für CRM-Fristen mit, den Start beim E-Mail-Versand gibt es erst ab Power. Analytics gibt es ab Micro (sechs Monate Historie), erst ab Power lückenlos. In Rezensionen auf G2 (4,6 von 5 Punkten, Stand Ende 2026) fällt vor allem die einfache Einrichtung und derSupport positiv auf. Alternativen wie Mailtimers funktionieren nach demselben Bild-URL-Prinzip.

## Die Test-Checkliste vor dem Versand

Ein Timer, der zur falschen Stunde abläuft, ist schlimmer als gar keiner. Vor dem Senden prüfen:

- **Zeitzone:** Läuft der Timer auf 23:59 Uhr deutscher Zeit ab, auch nach der Sommerzeit-Umstellung? Der einfachste Test ist ein Datum wenige Minuten in der Zukunft. Achte darauf, welche Basis dein System nutzt — MailerLite rechnet mit der Zeitzone im Account, Omnisend mit der Store-Zeitzone.
- **Ablaufverhalten:** Was zeigt der Timer nach Fristablauf? Nuller-Reihe, Meldung oder Ersatzbild — das stellst du beim Anbieter ein.
- **Outlook für Windows:** Ältere Versionen (07/10/13 und ältere Builds) zeigen nur den ersten Frame des GIF. Die Restzeit stimmt beim Öffnen, sie zählt nur nicht sichtbar weiter. Deshalb steht die Frist im Alt-Text und im Körpertext.
- **Apple Mail:** Mit Mail Privacy Protection lädt Apple Bilder über eigene Server vor und cached sie. Eine erneut geöffnete Mail kann dann eine veraltete Restzeit zeigen, und ein „Start ab Öffnung"-Timer beginnt unter Umständen schon bei Zustellung. Manche Anbieter bieten dafür eigene Einstellungen — bei Sendtric können Micro und höher den Timer bei Apple Mail ausblenden, ab Power gibt es ein dediziertes Apple-Mail-Fallback-Bild.
- **Dark Mode:** Transparenter Hintergrund plus dunkle Ziffern verschwinden auf dunklem Untergrund. Ein einfarbiger Hintergrund im Bild selbst ist die sichere Wahl.
- **Smartphone:** Sind die Ziffern bei 320 Pixel Breite noch lesbar?

## Die Rechtslage in Deutschland: Fristen müssen real sein

Ein Countdown ist ein Druckmittel, und genau dafür gibt es in Deutschland eine klare Grenze. Ein vorgetäuschter Endzeitpunkt — der Sale, der „heute endet" und nächste Woche wieder läuft — ist gegenüber Verbrauchern nach der Anlage zu § 3 Abs. 3 Nr. 7 UWG, dem Gesetz gegen den unlauteren Wettbewerb, untersagt. Die im Timer stehende Frist muss auch die gelten: Der Gutschein läuft wirklich ab, die Aktion endet wirklich. Davon abgesehen kostet eine Fake-Frist Vertrauen, das sich nur schwer zurückgewinnt.

## Was der Timer wirklich kostet: Views statt Empfänger

Die meisten Timer-Anbieter rechnen nach Bildaufrufen ab, und jeder Aufruf zählt — auch der zweite und dritte Öffnungsvorgang derselben Person. Rechne deshalb mit Empfängerzahl × Sendungen × durchschnittlichen Öffnungen pro Empfänger, nicht mit der Listengröße. Eine Liste mit 500.000 Empfängern und vier Newslettern pro Monat kommt so schnell auf über eine Million Views — mehr als das Doppelte der Empfängerzahl. Die kostenlose Sendtric-Version mit 10.000 Views ist für den ersten Test oder einen kleinen Verteiler gedacht; bei aktivem Versand ist das Limit schnell erreicht, und dann führt der Weg über Micro mit 150.000 Views pro Monat. 👉 [Views-Limits und Preise auf Sendtrics Preisseite prüfen](https://sendtric.com/pricing?via=794S6q)

## Datenschutz: ein Absatz, der du dir durchlesen solltest

Beim Laden des Timer-Bilds erhält der Server des Anbieters die IP-Adresse des Empfängers. Wenn du der DSGVO unterliegst, gehören vor der Auswahl drei Punkte auf deine Checkliste: Sitz des Anbieters, Standort der Server und ein Auftragsverarbeitungsvertrag (DPA). Die Bewertung deines konkreten Falls überlässt du deiner Datenschutzberatung — die Einordnung hier ersetzt keine Rechtsberatung.

## Wirkung messen: Klicks statt Öffnungen

Öffnungsraten sagen wenig über die Wirkung des Timers, weil Apple Mail durch das Vorladen von Bildern die Öffnungen verfälscht. Vergleiche stattdessen Klicks, Bestellungen und Umsatz. Am saubersten ist ein A/B-Test: dieselbe Mail mit und ohne Timer, gleiche Betreffzeile, gleiche Sendezeit. So isolierst du den Effekt des Countdowns von allen anderen Einflüssen.

## Welcher Weg passt zu deinem Setup

Am Ende lässt sich die Entscheidung auf drei Regeln verdichten:

- **Festes Enddatum für alle, natives Feature vorhanden** (CleverReach, KlickTipp, MailerLite; Omnisend ab Standard-Tarif) → nutze den Editor-Block deines Mail-Tools, kaufe nichts dazu.
- **Kein natives Feature oder Tarif ohne Countdown** (etwa Omnisend Free) → ein Bild-URL-Tool wie Sendtric; der kostenlose Einstieg mit 10.000 Views kostet nichts außer der Einrichtungszeit.
- **Timer pro Empfänger** (Start ab Öffnung oder Frist aus dem CRM) → ein Tool mit Evergreen- und Merge-Tag-Unterstützung; bei Sendtric ab Micro, für den Start bei Versand ab Power.

Bevor du einen Bezahl-Tarif buchst, stehen zwei Dinge auf der kurzen Checkliste: die geschätzten Views pro Monat gegen die Tarifgrenze rechnen, und klären, ob der Anbieter einen DPA und Serverstandort anbietet, mit dem du leben kannst. Die aktuellen Beträge und Tarifdetails stehen auf der Preisseite. 👉 [Sendtrics Preisseite mit allen Bezahl-Tarifen öffnen](https://sendtric.com/pricing?via=794S6q)
