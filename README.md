![BriefHilfe-DE — 130 Vorlagen für Briefe auf Deutsch](banner.svg)

<div align="center">

**[Brief schreiben](https://annasokolovskaa239-cyber.github.io/BriefHilfe-DE/)** · [Швидкий старт](#uk) · [Как пользоваться](#ru) · [English](#en) · [MIT](LICENSE)

</div>

# Briefe auf Deutsch schreiben

Sie haben Unterlagen abgegeben und möchten wissen, ob alles angekommen ist? Wählen Sie **Jobcenter → Eingang meiner Unterlagen**. Der Entwurf bittet um eine schriftliche Bestätigung und fragt nach fehlenden Dokumenten.

BriefHilfe-DE erstellt bearbeitbare deutsche Briefe aus festen Textvorlagen. Die Oberfläche ist auf Deutsch, Ukrainisch, Russisch und Englisch verfügbar. Kein Konto, kein API-Schlüssel, keine Installation.

## Themen

Wählen Sie unter zehn Empfängern. Neben sechs allgemeinen Vorlagen gibt es 14 eigene Themen für jede der ersten sechs Stellen und zehn für jede der vier weiteren Stellen. **6 + 6 × 14 + 4 × 10 = 130 Briefe.**

Über **PDF speichern** erhalten Sie den bearbeiteten Brief im A4-Format. Das Mondsymbol schaltet auf die dunkle Ansicht um. Der PDF-Hintergrund bleibt weiß.

| Empfänger | Beispiele |
| --- | --- |
| Alle | Bearbeitungsstand, Eingangsbestätigung, Termin, Unterlagen, Ersatztermin, Fristverlängerung |
| Jobcenter | Ausstehende Zahlung, Berechnung, Unterkunft und Heizung, Rückzahlungen |
| AOK | Zahlungsaufschub, Reha-Zuzahlung, Bescheinigung, Gesundheitskarte |
| Ausländerbehörde | Verlängerung, Fiktionsbescheinigung, Abholung, Verlust der Karte |
| Familienkasse | Kindergeldzahlung, Kindergeldnummer, Bescheinigung, Kinderzuschlag |
| Agentur für Arbeit | Stellensuche, Weiterbildung, Anerkennung, Bewerbungsunterlagen |
| Kita | Betreuungsplatz, Eingewöhnung, Bescheinigung, Betreuungszeiten |
| Schule | Schulanmeldung, Sprachförderung, Klassenfahrt, Schulwechsel |
| Vermieter | Heizung, Kaution, Reparaturen, Wohnungsübergabe |
| Bank | Kontoauszüge, Schließungsbestätigung, Gebühren |
| Energieversorger | Abschlag, Verbrauch, Abrechnung, Tarif |

> **Vor dem Versand**  
> Prüfen Sie Empfänger, Namen, Sachverhalt und Fristen. Ergänzen Sie bei Bedarf Anschriften, Daten, Anlagen und Unterschrift. Die Vorlagen bieten sprachliche Hilfe und ersetzen keine Rechtsberatung. Die Website versendet keine Nachrichten.

<a id="uk"></a>
### Українською

Виберіть мову, установу й тему. За бажанням додайте ім’я, номер справи й дату. Перевірте німецький текст, доповніть його та скопіюйте, збережіть у PDF чи TXT або роздрукуйте. Надішліть лист самостійно.

<a id="ru"></a>
### По-русски

Выберите язык, учреждение и тему. По желанию укажите имя, номер дела и дату. Отредактируйте немецкий текст, проверьте подпись и сохраните письмо в PDF или TXT до закрытия страницы. Отправить его нужно самостоятельно.

<a id="en"></a>
### English

Choose a language, recipient and topic. Add optional details, then edit the German draft. Copy, download as PDF or plain text or print it before closing the page. You are responsible for reviewing and sending it.

## Privacy and limitations

- The app generates letters in the browser. It has no analytics, accounts, remote fonts or application server. The hosting provider receives normal web requests.
- Only the light/dark theme preference is stored by the app. The app does not persist drafts. Copies and downloads can remain on your device. Use fictional details when testing.
- Changing the interface language preserves your edits. Switching templates or changing form details asks before replacing edited text.
- Free-form text is not translated. Verify facts and any procedural requirements yourself.

## PDF export

PDFs are generated locally with selectable text and automatic page breaks. German, Ukrainian and Russian letters are supported. For unsupported symbols, use Print to PDF. The embedded DejaVu Sans subset includes its own Bitstream Vera license in the last script and font metadata. The MIT license covers the application code.

## Run locally

Download [index.html](index.html) and open it in a modern browser. All styles, templates and scripts are included. If clipboard access is unavailable, the text is selected for manual copying.

## Contribute

[Report a problem or suggest a template](https://github.com/annasokolovskaa239-cyber/BriefHilfe-DE/issues). Include the interface language, topic, expected result and actual result. **Never post real letters, case numbers or personal records.**

For a template change, edit the `templates` array in `index.html`. Each row contains the recipient index, Russian, Ukrainian, German and English labels, then the German body. Use `-1` for shared templates. Keep the German subject clear and update counts if needed.

Before opening a pull request, test all four languages, change the recipient, edit a draft, cancel a replacement, and compare the TXT and print outputs with the draft. Check a narrow phone screen and a desktop browser.

[Source code](index.html) · [MIT license](LICENSE)
