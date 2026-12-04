# Webseite der Initiative – Möglichkeiten, Einschränkungen, Entscheidungshilfe

Stand: 04.12.2026 · Status: Entwurf, 3. Fassung

Dieses Dokument soll den Mitstreiterinnen der Initiative eine **Entscheidung ermöglichen**. Es
stellt die Möglichkeiten mit ihren Vor- und Nachteilen dar und spricht keine Empfehlung aus.
Grundlage sind die Fragen aus dem [Fragenkatalog](fragenkatalog.md).

Alle Preise sind recherchierte Richtwerte inklusive MwSt. Vor einer Entscheidung sind sie auf den
Anbieterseiten zu prüfen, denn Lockangebote gelten meist nur im ersten Jahr und die Vergleichsportale
widersprechen sich teilweise.

---

## 1. Ausgangslage

- **Neue, eigenständige Webseite:** Die Webseite der Initiative wird neu aufgebaut, mit eigenem
  Design und eigenem Hosting-Paket.
- **Getrennt von anderen Webseiten:** Das Paket ist bewusst von anderen Webseiten der Beteiligten
  getrennt. So bleiben Vertrag, Kosten und Zugänge unabhängig, und die Initiative und die einzelnen
  Beteiligten können sich jederzeit getrennt weiterentwickeln.
- **Anbieter offen:** Der Hoster wird nach Preis, Leistung und Einschränkungen gewählt. Strato ist dem
  technischen Berater bereits bekannt, steht aber gleichrangig neben anderen Anbietern.
- **Angebot des technischen Beraters:**
  - Die Beratung, also dieses Dokument und die Klärung der Fragen, ist **kostenlos**.
  - Die **Ersteinrichtung** und **regelmäßige Betreuung** übernimmt er gegen ein **kleines Honorar**.
    Die Höhe ist noch offen, Aufwandsschätzungen stehen in Abschnitt 6.
  - Wer die laufende Pflege selbst übernimmt oder eine andere Person beauftragt, ist offen.

## 2. Feste Rahmenbedingungen

Diese Punkte gelten für jede Option. Was sie nicht erfüllt, scheidet aus.

| # | Rahmenbedingung | Folge |
|---|---|---|
| R1 | **Hosting in Deutschland, mindestens in der EU** (DSGVO). Kein US-Anbieter. | Nur Anbieter mit Sitz und Rechenzentrum in Deutschland oder der EU. Das gilt auch für Zusatzdienste wie Formulare, Login, Redaktionssystem, Buchungswerkzeug oder Newsletter. |
| R2 | **Rechtliche Pflichten:** Impressum, Datenschutzerklärung, Auftragsverarbeitungsvertrag (AVV) mit dem Hoster. | Gilt unabhängig von der Technik. Es muss geklärt sein, wer im Impressum steht und wer die Verträge abschließt. |

## 3. Entscheidungskriterien

Diese Kriterien sind keine Bedingungen. Die Optionen erfüllen sie mehr oder weniger. Wie stark jedes
Kriterium zählt, entscheidet die Initiative.

| # | Kriterium | Frage dahinter |
|---|---|---|
| K1 | **Inhalte selbst pflegen** | Können die Mitstreiterinnen Texte, Bilder und Termine ohne Hilfe ändern? |
| K2 | **Laufende Kosten** | Was kostet es jeden Monat oder jedes Jahr (Hosting, Domain, E-Mail, Plugins, Betreuung)? |
| K3 | **Einmalige Kosten** | Was kostet der Start (Einrichtung, Design, Fotos, Honorar)? |
| K4 | **Einheitliches Erscheinungsbild auf Dauer** | Bleibt die Gestaltung einheitlich, wenn mehrere Personen Inhalte pflegen? |
| K5 | **Abhängigkeit von einer Person** | Was passiert, wenn der technische Berater nicht verfügbar ist? Findet sich leicht Ersatz? |
| K6 | **Sicherheit und Pflegeaufwand** | Wie groß ist die Angriffsfläche, und wie viel regelmäßige Pflege ist nötig? |
| K7 | **Erweiterbarkeit** | Lassen sich später Blog, Terminkalender, Formulare, Buchung oder Newsletter ergänzen? |
| K8 | **Geschwindigkeit von Änderungen** | Wie schnell ist eine Änderung online? |

---

## 4. Die Optionen

Im Überblick:

| Option | Kurzbeschreibung |
|---|---|
| **1** | WordPress auf klassischem Webhosting, selbst gepflegt |
| **2** | WordPress als Managed-Paket, der Hoster pflegt WordPress |
| **3** | Statische Seite, der technische Berater pflegt alle Inhalte |
| **4** | Statische Seite mit Redaktionsoberfläche, die Mitstreiterinnen pflegen Inhalte selbst |

### Was ist WordPress? (gilt für Option 1 und 2)

WordPress ist das verbreitetste Redaktionssystem. Die Mitstreiterinnen melden sich im Browser an und
bearbeiten Seiten direkt. WordPress selbst ist Open Source und hat **keine Lizenzkosten**. Es braucht
ein Hosting mit PHP und einer Datenbank.

**Vorteile von WordPress**
- Die Mitstreiterinnen pflegen Inhalte selbst und sehen sofort, wie die Seite aussieht.
- Das **Design lässt sich festlegen und sperren**:
  - Moderne WordPress-Themes werden über eine Konfigurationsdatei (`theme.json`) und Vorlagen gebaut.
    Darin werden Farben, Schriften und Abstände vorgegeben, und die freie Farb- und Schriftwahl lässt
    sich abschalten.
  - Layouts können gesperrt werden, sodass nur Text und Bilder änderbar sind.
  - Die Mitstreiterinnen bekommen die Rolle „Redakteurin“. Damit können sie keine Plugins installieren
    und das Design nicht verändern.
- **Leicht ersetzbare Betreuung.** Viele Freiberufler und Agenturen können WordPress-Seiten übernehmen.
- **Sehr gut erweiterbar** über Plugins, zum Beispiel für Kontaktformular, Terminkalender oder Newsletter.

**Nachteile von WordPress**
- **Laufende Pflege ist Pflicht.** WordPress, Theme und Plugins brauchen regelmäßig Updates. Veraltete
  Plugins sind die häufigste Einbruchsursache bei Webseiten.
- **Größere Angriffsfläche** als eine statische Seite. Dazu gehören das Login, PHP, die Datenbank und
  die Plugins.
- **Einarbeitung nötig.** Der technische Berater hat bisher kaum WordPress-Erfahrung. Das verlängert
  die Ersteinrichtung.
- **DSGVO-Fallstricke**, die bei der Einrichtung zu beachten sind:
  - Schriften lokal einbinden, keine Google Fonts von Google-Servern laden.
  - Kommentare und Gravatar abschalten, wenn sie nicht gebraucht werden.
  - Externe Einbettungen wie YouTube oder Karten nur mit Einwilligung.
  - Formulardaten nur speichern, wenn es nötig ist.
- **Wildwuchs bei Plugins vermeiden.** Jedes Plugin ist zusätzliche Angriffsfläche und muss gepflegt
  werden. Page-Builder wie Elementor sollten vermieden werden, weil sie Lizenzkosten, Ballast und
  Abhängigkeit bringen.

### Option 1 – WordPress auf klassischem Webhosting

WordPress wird in einem normalen Webhosting-Paket installiert. Updates und Backups überwacht der
technische Berater oder eine andere beauftragte Person.

- **Kosten:** ca. 2–10 €/Monat für das Hosting.
- **Vorteil:** günstigste WordPress-Variante. Freie Wahl des Hosters (Abschnitt 5).
- **Nachteil:** Updates, Backups und Sicherheit liegen vollständig in eigener Verantwortung. Das
  bedeutet etwa 1 Stunde Betreuung pro Monat.

### Option 2 – Managed WordPress

Ein Paket speziell für WordPress. Der Hoster kümmert sich um WordPress-Updates und Backups und bietet
oft eine Testumgebung, in der Änderungen vor dem Livegang ausprobiert werden können.

- **Kosten:** ca. 6–17 €/Monat für das Hosting.
- **Vorteil:** deutlich weniger laufender Aufwand und weniger Risiko durch vergessene Updates.
- **Nachteil:** teurer als Option 1, kleinere Auswahl an Anbietern. Plugins und Theme müssen
  trotzdem im Blick bleiben.

### Option 3 – Statische Seite, Pflege durch den technischen Berater

Die Seite besteht aus fertig erzeugten HTML-Dateien, ohne Datenbank und ohne Login. Der technische
Berater baut sie mit Werkzeugen, die er bereits kennt, und pflegt alle Inhalte.

**Vorteile**
- **Sehr sicher.** Es gibt kein Login, keine Datenbank und keine Plugins, also nichts zu patchen.
- **Günstigstes Hosting**, denn ein Kleinst-Paket reicht (ca. 2–6 €/Monat).
- **Volle Gestaltungsfreiheit**, und das Design bleibt garantiert einheitlich (K4).
- **Keine Einarbeitung** in neue Technik.

**Nachteile**
- **Kein K1:** Jede Änderung läuft über den technischen Berater, auch ein Tippfehler oder ein neuer
  Termin.
- **Laufende Kosten steigen mit der Zahl der Änderungen**, entweder durch Honorar oder durch Wartezeit.
- **Hohe Abhängigkeit von einer Person (K5).** Ein Nachfolger muss diese Technik beherrschen und sich
  in den Aufbau einarbeiten.
- Erweiterungen wie Formulare oder Kalender sind Handarbeit oder brauchen einen Zusatzdienst, der
  ebenfalls in der EU laufen muss.

### Option 4 – Statische Seite mit Redaktionsoberfläche

Wie Option 3, aber mit einem Redaktionssystem im Browser, zum Beispiel **Sveltia CMS** oder **Decap CMS**
(beide Open Source und kostenlos). Die Mitstreiterinnen füllen Formulare aus, etwa „Neuer Termin“
oder „Angebot bearbeiten“. Die Inhalte werden als Dateien gespeichert, und eine automatische Pipeline
baut die Seite neu und lädt sie hoch.

**Vorteile**
- Die Mitstreiterinnen pflegen Inhalte selbst, allerdings **in festen Feldern**.
- **Das Design bleibt garantiert einheitlich (K4)**, weil es über die Redaktionsoberfläche nicht
  veränderbar ist.
- Die Sicherheit liegt nahe an Option 3, und es gibt kaum regelmäßige Pflege.

**Nachteile**
- **Braucht einen Git-Server mit Anmeldung in der EU (R1).** Die üblichen Dienste GitHub und
  GitLab.com sind US-Anbieter und scheiden aus.
  - **Codeberg** (gemeinnütziger Verein aus Berlin) ist kostenlos. Seine Nutzungsbedingungen sind aber
    auf Open-Source-Projekte ausgerichtet. Ob die Inhalte einer kommerziellen Seite erlaubt sind, ist
    **ungeklärt**.
  - Ein **eigener Git-Server** bei einem EU-Hoster kostet einige €/Monat. Dann gibt es aber einen
    Server, der abgesichert und gepflegt werden muss, und der Sicherheitsvorteil gegenüber
    WordPress schrumpft.
- **Jede Mitstreiterin braucht ein Konto** auf dem Git-Server.
- **Kein freier Seitenbau.** Neue Seitentypen oder Felder muss der technische Berater anlegen.
- **Änderungen sind erst nach ein bis zwei Minuten online**, weil die Seite neu gebaut wird.
- **Die Einrichtung ist am aufwendigsten** (Anmeldung, Pipeline, Upload). Die Machbarkeit unter R1
  muss vorher ein kleiner Prototyp zeigen.
- **Abhängigkeit von einer Person** wie bei Option 3. Nur wenige Dienstleister kennen diese Kombination.

---

## 5. Anbieter in Deutschland und der EU (Auswahl)

Alle genannten Anbieter haben ihren Firmensitz in Deutschland, betreiben ihre Rechenzentren laut
eigenen Angaben in Deutschland und bieten einen AVV an. Das ist beim Abschluss zu prüfen.

| Anbieter | Sitz | Passend für Option | Richtpreis | Anmerkungen |
|---|---|---|---|---|
| **Strato** | Berlin | 1, 2, 3, 4 | Hosting ab ca. 6 €/Monat, Managed WordPress ca. 6 / 10 / 17 €/Monat, jeweils + ca. 10 € Einrichtung | Dem technischen Berater bekannt. Aktionspreise ab 1 € gelten nur im 1. Jahr. ISO 27001. |
| **All-Inkl** | Friedersdorf (Sachsen) | 1, 3, 4 | ab ca. 4,95 €/Monat | Gilt in Vergleichen oft als Preis-Leistungs-Sieger. Keine Mindestlaufzeit. Domain und Postfächer inklusive. |
| **netcup** | Karlsruhe | 1, 3, 4 | Webhosting 2000 ca. 3,25 €, 4000 ca. 6,50 €/Monat | Sehr günstig. Domains und Postfächer inklusive (Anzahl je Tarif). |
| **Hetzner** | Gunzenhausen | 1, 3, 4 | Webhosting S–XL ca. 1,90–19,90 €/Monat | Preisstand unsicher, Hetzner hat 2026 Preise erhöht. |
| **Raidboxes** | Münster | 2 | ca. 8 € (Mini) bis 16 €/Monat (Fully Managed) | Auf WordPress spezialisiert, mit Testumgebung und deutschem Support. Teurer als die anderen. Neukundenrabatt im 1. Jahr. |

Weitere Kosten bei allen Anbietern:
- **.de-Domain:** ca. 10–16 €/Jahr, in vielen Hosting-Paketen enthalten.
- **E-Mail-Postfächer:** in Hosting-Paketen meist enthalten, die Anzahl ist je Tarif zu prüfen.

---

## 6. Aufwand für Einrichtung und Betreuung

Die Stunden sind **grobe Schätzungen** für die Arbeit des technischen Beraters. Die Initiative kann
damit die Größenordnung des Honorars einschätzen. Der **Stundensatz bzw. die Pauschale ist noch
festzulegen**. Ob die Einarbeitung in neue Technik berechnet wird, legt der technische Berater fest.

Angenommen ist ein **komplett neues Design**. Die Gestaltung (Farben, Schriften, Seitenaufbau,
Abstimmung mit der Initiative) kostet bei allen Optionen etwa gleich viel. Die technische Umsetzung
unterscheidet sich je nach Option.

| | Option 1 | Option 2 | Option 3 | Option 4 |
|---|---|---|---|---|
| **Einrichtung** (Hosting, Domain, Postfächer, Grundgerüst, Rechtstexte einbinden) | ca. 4–6 Std. | ca. 3–5 Std. | ca. 3–4 Std. | ca. 5–8 Std. |
| **Einarbeitung** in neue Technik | ca. 5–8 Std. (WordPress) | ca. 5–8 Std. (WordPress) | – | in Prototyp enthalten |
| **Prototyp / Machbarkeit** | – | – | – | ca. 4–8 Std. |
| **Gestaltung** (Entwurf, 1–2 Abstimmungsrunden) | ca. 8–15 Std. | ca. 8–15 Std. | ca. 8–15 Std. | ca. 8–15 Std. |
| **Technische Umsetzung des Designs** | ca. 12–20 Std. (WordPress-Theme) | ca. 12–20 Std. (WordPress-Theme) | ca. 10–18 Std. (Vorlagen) | ca. 12–20 Std. (Vorlagen + Redaktionsfelder) |
| **Einweisung der Mitstreiterinnen** | ca. 2 Std. | ca. 2 Std. | entfällt | ca. 2 Std. |
| **Summe einmalig** | **ca. 31–51 Std.** | **ca. 30–50 Std.** | **ca. 21–37 Std.** | **ca. 31–53 Std.** |
| **Laufend: Technik** (Updates, Backups prüfen) | ca. 1 Std./Monat | ca. 0,5 Std./Monat | kaum | kaum (mehr, falls eigener Git-Server) |
| **Laufend: Inhalte** | durch die Initiative | durch die Initiative | **jede Änderung** durch den Berater | durch die Initiative |
| **Laufend: Design-Änderungen, neue Funktionen** | nach Bedarf | nach Bedarf | nach Bedarf | nach Bedarf |

Nicht enthalten sind Logo, Texte, Fotos und die Rechtstexte selbst.

---

## 7. Antworten auf den Fragenkatalog

**Wo läuft die Webseite? Gibt es Lizenzkosten?**
- Die Seite läuft bei einem Hoster in Deutschland (Abschnitt 5), in einem **eigenen Paket** der
  Initiative.
- WordPress und die Werkzeuge für statische Seiten sind Open Source, es gibt **keine Lizenzkosten**.
- Kosten können für Premium-Plugins oder Premium-Themes entstehen. Sie sind meist nicht nötig.

**Kosten für Plugins, Wartung/Updates, Backups, Sicherheit, E-Mail?**
- **Plugins:** mit Standard-Theme und kostenlosen Plugins 0 €, sonst grob 0–100 €/Jahr. Fällt nur bei
  WordPress an (Option 1 und 2).
- **Wartung/Updates:**
  - Bei Managed WordPress (Option 2) sind sie im Preis enthalten.
  - Sonst laufen sie über das Honorar des technischen Beraters (Abschnitt 6) oder einen externen
    Wartungsvertrag (ab ca. 35 €/Monat).
  - Bei statischen Seiten (Option 3 und 4) fallen kaum Wartungskosten an.
- **Backups:** bei den genannten Hostern im Paket enthalten, der Umfang hängt vom Tarif ab.
- **Sicherheit:** Das SSL-Zertifikat ist bei allen genannten Hostern kostenlos.
- **E-Mail:** Postfächer sind in Hosting-Paketen meist enthalten.

**Kosten für Hosting und Domain?**
- Hosting: ca. 2–10 €/Monat bei klassischem Webhosting (Option 1, 3, 4), ca. 6–17 €/Monat bei Managed
  WordPress (Option 2).
- .de-Domain: ca. 10–16 €/Jahr, oft im Paket enthalten.

**Welche Kosten gibt es noch?**
- **Einmalig:**
  - Honorar für Einrichtung und Gestaltung (Abschnitt 6)
  - Logo
  - Fotos (ein professionelles Gruppenshooting ist oft der größte Posten)
  - Texte
  - Einrichtungsgebühr des Hosters (0–15 €)
- **Laufend:**
  - Hosting und Domain
  - ggf. Betreuungshonorar
  - Rechtstexte: Generatoren kostenlos bis ca. 10 €/Monat
  - ggf. Termin- oder Buchungswerkzeug, Newsletter-Dienst (EU-Anbieter, R1)
- **Organisatorisch:** Wer ist Vertragspartnerin beim Hoster und im Impressum verantwortlich? Eine
  Person oder eine gemeinsame GbR?

**Sicherheit: Wer macht Updates, worum müssen wir uns kümmern?**
- **Updates:**
  - Bei Option 1 macht sie der technische Berater gegen Honorar, alternativ werden automatische
    Updates eingeschaltet und regelmäßig kontrolliert.
  - Bei Option 2 übernimmt der Hoster die WordPress-Updates. Plugins bleiben trotzdem im Blick.
  - Bei Option 3 und 4 fallen kaum Updates an.
- **Zugänge:**
  - Jede Person bekommt ein eigenes Konto mit starkem Passwort und Zwei-Faktor-Anmeldung.
  - Nur eine Person hat Administratorrechte.
  - Ausscheidende Mitstreiterinnen werden sofort deaktiviert.
- **Backups:** automatisch und mindestens täglich. Eine Wiederherstellung sollte **einmal getestet**
  werden.
- **DSGVO:**
  - AVV mit dem Hoster abschließen.
  - Die Datenschutzerklärung nennt alle eingesetzten Dienste.
  - Formulare laufen nur verschlüsselt und mit möglichst wenigen Pflichtfeldern.
  - Kein Tracking ohne Einwilligung.
- **Pflichtseiten:** Impressum und Datenschutzerklärung aktuell halten, sonst droht eine Abmahnung.

---

## 8. Entscheidungshilfe

| Wenn der Initiative besonders wichtig ist … | … passt am ehesten |
|---|---|
| Inhalte selbst und spontan ändern, später erweitern | **Option 1 oder 2** |
| dazu möglichst wenig Technikpflege | **Option 2** |
| möglichst geringe laufende Kosten | **Option 1** oder **Option 3** (bei Option 3 nur, wenn selten etwas geändert wird) |
| möglichst geringe Einrichtungskosten | **Option 3** |
| Design bleibt garantiert einheitlich, auch wenn viele mitschreiben | **Option 3 oder 4** (bei Option 1 und 2 durch gesperrte Vorlagen weitgehend erreichbar) |
| Betreuung leicht ersetzbar, falls der technische Berater ausfällt | **Option 1 oder 2** |
| maximale Sicherheit | **Option 3** |
| selbst pflegen **und** einheitliches Design **und** wenig Pflege | **Option 4**, sofern der Prototyp die Fragen zum Git-Server löst |

---

## 9. Offene Punkte

- [ ] **Initiative:** Wer pflegt Inhalte? Wie viele Personen, wie oft?
- [ ] **Initiative:** Welche Inhalte und Funktionen sind geplant? Zum Beispiel Angebotsseiten,
      Vorstellung der Mitstreiterinnen, Blog/News, Terminkalender, Kontaktformular, Online-Buchung,
      Newsletter, Bezahlung.
- [ ] **Initiative:** Gibt es Vorstellungen zur Gestaltung oder schon ein Logo?
- [ ] **Initiative:** Ist der Wunsch-Domainname frei?
- [ ] **Initiative:** Wie viele E-Mail-Adressen werden gebraucht, und wofür (gemeinsames Postfach,
      persönliche Postfächer)?
- [ ] **Initiative:** Rechtsform und Verantwortliche für Impressum und Verträge.
- [ ] **Initiative:** Budget, einmalig und laufend.
- [ ] **Technischer Berater:** Honorar festlegen (Stundensatz oder Pauschale für Einrichtung und
      Betreuung).
- [ ] **Technischer Berater:** Preise der gewählten Anbieter auf deren Seiten bestätigen.
- [ ] **Bei Option 4:** Nutzungsbedingungen von Codeberg prüfen oder Kosten für einen eigenen
      Git-Server ermitteln; Prototyp bauen.

---

## Quellen

- [STRATO – Webhosting](https://www.strato.de/webhosting/)
- [STRATO – Managed WordPress](https://www.strato.de/hosting/wordpress-hosting/managed-wordpress/)
- [hosttest.de – STRATO Webhosting](https://www.hosttest.de/vergleich/strato-webhosting.html)
- [hosttest.de – All-Inkl Webhosting](https://www.hosttest.de/vergleich/all-inkl-webhosting.html)
- [trusted.de – All-Inkl Kosten](https://trusted.de/all-inkl-webhosting-kosten)
- [trusted.de – netcup Kosten](https://trusted.de/netcup-kosten)
- [netcup – Webhosting-Tarife](https://www.netcup.com/en/hosting/hosting-comparison)
- [trusted.de – Hetzner Kosten](https://trusted.de/hetzner-kosten)
- [heise – Hetzner erhöht Preise](https://heise.de/-11185981)
- [Raidboxes – Preise](https://raidboxes.io/en/wordpress-hosting-pricing/)
- [m8d.io – WordPress-Hosting-Vergleich 2026](https://m8d.io/de/wordpress-hosting-vergleich/)
- [hosttest.de – WordPress-Wartungsvertrag](https://www.hosttest.de/artikel/wordpress-wartungsvertrag)
- [hosttest.de – Domain-Kosten](https://www.hosttest.de/artikel/domain-kosten)
- [WordPress Developer – theme.json / Editor kuratieren](https://developer.wordpress.org/block-editor/how-to-guides/curating-the-editor-experience/theme-json/)
- [WordPress Core – Locking-APIs und theme.json](https://make.wordpress.org/core/2022/02/09/core-editor-improvement-curated-experiences-with-locking-apis-theme-json/)
- [Decap CMS – Gitea/Forgejo-Backend](https://decapcms.org/docs/gitea-backend)
- [Sveltia CMS](https://github.com/sveltia/sveltia-cms)
