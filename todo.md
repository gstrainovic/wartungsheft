# todo.md

- [ ] **Frage 1321: Zweiter Klon `~/projects/auto-service` (Windows-PC) aufräumen?** Er zeigt auf dasselbe Repo und
      denselben Commit wie `~/projects/wartungsheft`. Nur dort liegen die ignorierten Dateien `deploy/billing.mjs` und
      `deploy/reminders.mjs` sowie eine eigene `.env`. Empfehlung a): löschen, nachdem geprüft ist, dass diese Dateien
      hier oder auf dem Server vorhanden sind; b) behalten.

- [ ] **Beim nächsten Deploy Service-Worker-Update prüfen:** Der Fix (registerSW lädt neu, Update-Prüfung beim
      Zurückkehren) ist seit 11.10. live. In einem Browser mit installiertem Stand prüfen, dass schon die erste
      Navigation nach dem Deploy den neuen Stand zeigt.
Reihenfolge, nicht Themen. Erst produktiv verkaufen (Bestellung und Rechnung für Betriebe), dann messen
(business-plan/09-validierung.md), dann alles andere. Direktansprache ist erlaubt: E-Mails an Betriebe, Verbände
und Multiplikatoren, Forenbeiträge, alles, was zahlende Kunden bringt (Listen und Versand in `~/projects/wartungsplan`).

## Zuerst: mit echten Menschen testen

Bisher hat ein fremdes Konto die App benutzt (italienisch, Android): Fahrzeug per Formular angelegt, danach keine
Rechnung und keine Wartung erfasst. Werbung bleibt pausiert (Google, Bing), bis die groben
Stolperstellen behoben sind; sonst kosten Klicks Geld, die an der App scheitern.

### Vom Nutzer
- [ ] Fünf Nutzertests nach `../business/auto-service/nutzertest.md` mit Leuten aus dem Umfeld (drei Privathalter,
      zwei mit Firmenfahrzeugen), je rund 20 Minuten:
      lautes Denken, Bildschirm aufnehmen, nicht helfen. Persönlich oder per Mail fragen
- [ ] App-Texte in FR und IT (`src/texte/app/`) von je einer welschen und Tessiner Person gegenlesen lassen,
      besonders Fachbegriffe (expertise/collaudo, bouclement, train roulant) und Bestell- und Rechnungstexte

### Danach
- [ ] Befunde nach Schwere ordnen und beheben, die schweren vor jeder Werbung
- [ ] UX- oder Design-Profi nur, wenn die Tests zeigen, dass Optik oder Aufbau bremsen, dann gezielt für diese Stellen
- [ ] Werbung wieder einschalten (`ads enable`, `bing enable`, IDs in `business-plan/05-go-to-market.md` Kanal 5)

## Jetzt: produktiv gehen

### Vom Nutzer
- [ ] Auslöser für den nächsten Punkt ist die erste Anmeldung (Mail «Wartungsheft: neue Anmeldung» an
      info@wartungsheft.ch, täglich 07:00 UTC)
- [ ] Geschäftskonto mit QR-IBAN und camt.054 eröffnen: `../business/geschaeftskonten-vergleich.md`. Bis dahin stellt
      der Proxy QR-Rechnungen auf Gorans Swissquote-IBAN (SCOR-Referenz); danach `INVOICE_IBAN` in der `.env` des
      AI-Proxys auf der Instanz tauschen, nicht ins Repo. Beide Konten gehören Goran, Kunden brauchen keinen Hinweis.

### Von Claude
- [ ] Sobald das Geschäftskonto camt.054 liefert: Zahlungseingänge regelmässig mit `billing.mjs camt <datei.xml>`
      buchen (Abruf der Datei und Platz im Tagescheck festlegen)
- [ ] Fahrzeuggrenze wirklich sperren, sobald ein Zahlungsweg existiert: `vehicleLimit` meldet heute nur, solange
      `VITE_BILLING_ENABLED=true` gesetzt ist; ohne Kaufweg wäre eine Sperre bloss ein Ärgernis

### Ab 25.09.2026
- [ ] Kleininserat: Bestellung an vanessa.ukoh@tcs.ch liegt ungesendet als Gmail-Entwurf (Betreff «Inseratbestellung
      Rubrik «Marktplatz», Touring Nr. 11 (29.10.2026)»); deren Anzeigenschluss 07.10. ist vorbei. Frage an Goran:
      Entwurf auf die Ausgabe vom 26.11. (Anzeigenschluss 04.11.) umstellen und senden, oder Versuch lassen. Nach
      Erscheinen `/tcs` auswerten: `business-plan/05-go-to-market.md` «Versuch: Kleininserat im TCS-Magazin»

### Google Play
- [ ] App in Google Play: `business-plan/05-go-to-market.md` «Kanal: Google Play»

### Marketing-Video
- [ ] Sprechertexte FR, IT, EN von Muttersprachlern prüfen lassen (`video-scripts/sprechertexte.md`, letzter
      Abschnitt); geänderte Sätze kosten neue Credits, das ElevenLabs-Abo (Creator) läuft weiter, weil ki-tel es für die Sprachausgabe braucht
- [ ] Kurzfassungen für Social veröffentlichen: `video-out/social-<name>.mp4` (je rund 20 Sekunden, 1080×1920) beim
      ersten Beitrag oder der ersten Anzeige einsetzen

### Auffindbar, wenn jemand eine KI fragt

Text, Metadaten, `robots.txt`, `sitemap.xml` und `llms.txt` stehen (Skill `app-hilfe`, Abschnitt «Hilfe und Auffindbarkeit»).
Google über die Search Console, Bing über die Bing Webmaster Tools (Import aus der Search Console, Sitemap
eingereicht) und IndexNow (`npm run indexnow`), search.ch per Add-URL. Einstiegsseiten und Ratgeber sind fertiges HTML.

- [ ] **Deutsche Ratgeber indexieren:** `/ratgeber/mfk-aufgebot` und `/ratgeber/wartungsintervalle` sind seit dem
      Antrag vom 14.10.2026 indexiert (`gsc inspect` 31.10.: «Gesendet und indexiert»); `/ratgeber/serviceheft-verloren`
      steht am 06.11. auf «Gefunden – zurzeit nicht indexiert» (noch nicht gecrawlt), Indexierung am 06.11. erneut
      beantragt («Indexierung wurde beantragt»). Mitte November `gsc --site wartungsheft.ch inspect <url>`; bleibt es bei
      «gecrawlt, nicht indexiert», liegt es am Inhalt, nicht am Antrag. Gesamtbild `gsc coverage` 15.10.: 36 von 52
      Sitemap-Seiten indexiert; nicht indexiert sind fast nur Ratgeber (de: `was-kostet-ein-auto`,
      `werkstattrechnung-verstehen`, `occasion-verkaufen-serviceheft`; fr/it/en mehrere), dazu `/fr/anlagen`.
      «Gecrawlt, nicht indexiert» bei sieben Seiten heisst: Google hält sie für zu dünn oder doppelt.
- [ ] **Ratgeber gestärkt (Entscheid 29a), Wirkung prüfen:** Am 18.10. die dünnen Artikel `was-kostet-ein-auto`,
      `werkstattrechnung-verstehen` und `occasion-verkaufen-serviceheft` mit belegtem Inhalt ausgebaut, doppelte
      Abschnitte gekürzt und verlinkt, Titel nach Search-Console-Anfragen; nicht zusammengelegt, weil Google bei keiner
      Seite eine andere als massgeblich wählt. Alle Sprachen sind seit 18.10. live. Indexierung am 18.10. beantragt für
      die vier deutschen Artikel (`was-kostet-ein-auto`, `werkstattrechnung-verstehen`,
      `occasion-verkaufen-serviceheft`, `serviceheft-verloren`), am 19.10. für fr und it je
      `werkstattrechnung-verstehen`, `occasion-verkaufen-serviceheft`, `serviceheft-verloren`, `wartungsintervalle`,
      `servicebuch-vorlage` und en `occasion-verkaufen-serviceheft` (davor alle «nicht auf Google» ausser fr
      `werkstattrechnung-verstehen`). Vier Wochen danach mit
      `gsc --site wartungsheft.ch coverage` prüfen. Bis dahin keine neuen Ratgeber. Prüfung 18.11.: 42 von 52
      Sitemap-Seiten indexiert (15.10.: 36). Nicht indexiert: de `was-kostet-ein-auto` (gecrawlt 10.11., nicht
      indexiert), de `serviceheft-verloren` und `occasion-verkaufen-serviceheft` (Google nicht bekannt), fr und it
      `servicebuch-vorlage`, fr `serviceheft-verloren` (gecrawlt, nicht indexiert), fr/it/en
      `occasion-verkaufen-serviceheft`, `/fr/anlagen`. Ob die deutschen Quellen in fr/it ersetzt werden: Frage 1131.
      Offen aus der Analyse:
      - fr- und it-Fassungen verlinken überwiegend deutschsprachige Quellen, möglicher Grund der schlechteren
        Indexierung. Links auf TCS, AGVS, Autoscout24, Hersteller, justement.ch und ch.ch zeigen auf die
        Sprachfassung derselben Seite (Test in `ratgeber.test.ts` für justement.ch und ch.ch). Je Sprache bleiben
        rund 80 deutsch: ADAC, Kantone Zürich, Basel, St. Gallen, Aargau, SRF, Blick, Nau, mediacar. Entscheid
        145c: erst mit der `coverage`-Prüfung vier Wochen nach den Anträgen entscheiden, ob diese je Aussage durch
        Quellen in der Sprache (TCS fr/it, Kantone VD, GE, TI, RTS, RSI) mit Text von Fable ersetzt werden.
      - Laut API sind de `serviceheft-verloren` und `occasion-verkaufen-serviceheft` «Google nicht bekannt», obwohl
        beantragt bzw. gecrawlt; in der Search Console prüfen, ob der Antrag vom 14.10. registriert ist.
- [ ] **«servicebuch auto» nach oben bringen:** 2400 Suchen/Monat, Wettbewerb tief, Platz 9,7 bei nur 9 Impressionen in
      90 Tagen. Steht im Titel der Startseite; «Occasion verkaufen» und «Serviceheft verloren» verlinken mit Ankertext
      «Servicebuch» auf die Startseite (live seit 18.10.). Stand 18.11. (`gsc queries --days 28`): «servicebuch» Platz
      5,7 bei 3 Impressionen, «servicebuch auto» Platz 6,0 bei 1 Impression, noch kein Klick; Ende Dezember erneut prüfen

### Messen, nebenbei
- [ ] Wöchentlich Zahlen ziehen (Caddy-Log, `events`, Anmeldungen, Bestellungen, Postfach, README Abschnitt 6) und in
      Kapitel 9 notieren, dazu die Tabelle Suchmaschinen und KI-Antworten («Was ist wartungsheft.ch?»); nach drei
      Monaten Auswertung gegen die Abbruchkriterien
- [ ] Beobachten (M1) ergänzen: Schweizer KMU-Stimmen (Gewerbeverbände, LinkedIn-Gruppen); Erstfassung steht in
      `business-plan/beobachtungen.md`

## Sobald über die Schweiz hinaus verkauft wird (DACH oder global)

Sprache (DE, FR, IT, EN) und Format je Sprache sind wählbar (Skill `texte-und-sprachen`); Währung (CHF als Standard)
und Kilometer sind fest im Code. Vor dem ersten Kunden ausserhalb der Schweiz:
- [ ] Deploy-Standards pro Installation: Währung, Zahlen- und Datumsformat, Kilometer/Meilen als Konfiguration (`VITE_*` oder Server-Einstellung), nicht als Konstante
- [ ] Nutzer-Einstellungen im Profil: Formate (heute an die Sprache gebunden, de-CH-Format auch für fr/it) überschreiben die Deploy-Standards; Rechnungen behalten ihre Original-Währung
- [ ] Mail mit dem Anmelde-Code kommt deutsch (Vorlage des InstantDB-Servers): je Sprache, falls der Server das kann
- [ ] Preise und Pläne pro Land (`plans.ts`): Währung, MWST-Hinweis, Zahlungsanbieter je Region (Kapitel 4 und 6 im Businessplan: EU-Privatkunden nur mit OSS-Registrierung oder Merchant of Record)

## Nach dem Entscheid

Bei bestätigter Kleinbetriebs-Hypothese (H1):
- [ ] Mehrere Nutzer pro Konto (Fahrer wirft Rechnung ein, Inhaber sieht alles)

Bei bestätigter Privathalter-Hypothese (H2):
- [ ] Jahresabo 25 CHF per QR-Rechnung an die angemeldeten Nutzer nach der Testzeit, Kanäle aus Kapitel 5

Kartenzahlung, erst wenn die QR-Rechnung nicht mehr reicht; nur als einmalige Zahlung pro Jahr, keine Kartenabos mit
automatischer Abbuchung (`~/projects/find-jobs/akquise/abo-regeln.md`; Abwägung und Preise in business-plan/04):
- [ ] Kartenanbieter wählen (Payrexx oder Stripe)
- [ ] Konto beim gewählten Anbieter anlegen, verifizieren, Testmodus, API-Key und Webhook-Secret notieren
- [ ] ai-proxy: austauschbare Billing-Schnittstelle, gewählten Anbieter als einmalige Jahreszahlung anbinden (Stripe
      Checkout ohne `mode: 'subscription'`, Payrexx Gateway ohne Abo); die Zahlung trägt das Jahr ein wie `paid`; Tests
      gegen dokumentierte Payloads
- [ ] App anbinden, Checkout im Testmodus durchspielen
- [ ] Preise je Plan beim Anbieter hinterlegen (`privat` 25 CHF im Jahr, `betrieb` 36 CHF pro Fahrzeug und Jahr mit Menge)
- [ ] Datenschutzerklärung: gewählten Anbieter ergänzen
- [ ] Settings: nach Rückkehr vom Checkout Nutzung neu laden und Toast zeigen
- [ ] Limit-Meldung im Chat mit Link zu den Einstellungen statt nur Text

- [ ] InstantDB-Server in Produktion läuft auf Corretto 26.0.2.1 (Image vom 13.09.2026); JDK 26 bekommt keine Updates
      mehr, die CVEs des OpenJDK-Advisories vom 17.11.2026 bleiben offen. Java4Shell selbst ist auf der Instanz nicht
      ausnutzbar (EPYC-Rome ohne AVX-512). Prüfen, ob ein neueres `ghcr.io/instantdb/server` mit JDK 25.0.5.0.3+ oder
      27.0.1.0.3+ läuft, und neu ziehen. Beleg: `../find-jobs/sicherheit/java4shell-2026-11.md`.
      Java4Shell selbst ist mit `-XX:-UseBASE64Intrinsics` in `JAVA_OPTS` abgeschwächt (Gorans Entscheid 1174a);
      das Flag nach einem Image mit gefixtem JDK wieder entfernen, auch aus dem README.

## Geparkt

- [ ] InstantDB-Client auf 1.x heben (`@instantdb/core` + `@instantdb/admin` auf 0.22.121 gepinnt, lokaler Server-Checkout `~/instant` vom 02.02.2026; Produktion läuft schon mit Server-Image `latest`). Erst lokalen Server aktualisieren, dann beide Pakete gemeinsam, dann E2E + `npm run test:unit`. Nicht während eines laufenden Pilots.
