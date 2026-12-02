# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/).

## [3.0.10] - 2026-12-02

### Fixed

- Deutsche Übersetzungen vollständig: fehlende Texte ergänzt, Deutsch (Schweiz) und Deutsch (Österreich) vollständig.

## [3.0.9] - 2026-12-02

### Behoben

- Touch: Die Kopf- und Zeilenschalter in der Einstellungstabelle der Benachrichtigungen und die Vorschaubilder im Aktivitätenstrom haben eine 44 Pixel große Fläche (vorher 24 bis 32).

## [3.0.8] - 2026-11-24

### Behoben

- Die Einstellungstabelle der Benachrichtigungen hat keinen leeren Spaltenkopf mehr.

## [3.0.7] - 2026-11-23

### Behoben

- Die Aktivitätsseite springt beim ersten Laden nicht mehr.

## [3.0.6] - 2026-11-20

Enthält main bis 2.8.7 (Merge).

### Behoben

- Aktivitäts-Mails: Ein fehlender Parameterwert bricht den Versand nicht mehr ab.
- Installation: Steht die Tabelle `activity_mq` schon, werden die fehlenden Tabellen einzeln angelegt, statt die Einrichtung abzubrechen.

## [3.0.5] - 2026-11-13

### Behoben

- Die Filter der Aktivität stehen als Auswahl über dem Strom statt als zweite Liste in der Seitenleiste; die Seitenleiste bleibt auf jeder Seite gleich.
- Der RSS-Feed wird in den persönlichen Einstellungen unter Benachrichtigungen eingeschaltet (nicht mehr über einen Knopf „Einstellungen“ in der Seitenleiste).
- Das Anlegen des Stammordners eines Kontos erscheint nicht mehr als Eintrag im Strom.
- „und N mehr“ reagiert auf die Leertaste ohne doppelte Auslösung.

## [3.0.4] - 2026-10-29

### Behoben

- Aktivitätsstrom und Seitenleiste: Avatare werden von Sprachausgaben nicht mehr mitgelesen.

## [3.0.3] - 2026-10-29

### Behoben

- Einstellungen „Aktivität“: Spalten- und Zeilenschalter im Redesign-Stil, mit sichtbarem Fokus.
- Aktivitätsstrom und Seitenleiste: Auszeichnung für Hilfsmittel vervollständigt, Farben nach den Redesign-Token.

## [3.0.2] - 2026-10-08

### Behoben

- Aktivität (App und Seitenleiste der Dateien): Betreff und Text brechen um,
  statt mit „…“ zu enden oder rechts abzureißen – lange Dateinamen, Adressen
  und zusammengesetzte Wörter sind ganz lesbar. Der Name des Handelnden bricht
  ebenfalls um.

## [3.0.1] - 2026-10-07

Redesign-Linie: enthält main bis 2.8.5 (Merge, u. a. `occ activity:rewrite-legacy-links`).

### Fixed

- Sprache: Tooltip und Sprachausgabe des Einstellungs-Knopfs in der Aktivitäts-App („Settings“), die Sprachausgabe „RSS feed URL“ und die versteckten Beschriftungen der Häkchen in den Aktivitäts-Einstellungen („%1$s via %2$s“) fehlten in allen deutschen Katalogen. Die Häkchen nannten den Kanal außerdem englisch („… via Mail“); er läuft jetzt ebenfalls über den Katalog.
- Spaltenkopf „Mail“ heißt in de, de_DE und de_CH „E-Mail“ (de_AT schon so).
- de_DE: Einzahl der Sammelzeile „{parameterList} and {linkStart}ein weiterer{linkEnd}“ mit englischem „and“ → „und“.
- Anrede: „Dir/Deine/Du“ in de und de_CH klein; die Mailzeile „If the button does not work …“ siezte in de_AT und de_CH.
- de_AT: vier genutzte Texte ergänzt (Sammelzeilen im Stream, „List your own file actions in the stream“, „As soon as possible“).

## [3.0.0] - 2026-09-16

Vollständiger Durchgang; die Befunde sind mit
`tests/visual/pruefe-aktivitaeten.js` (15/15) und
`tests/visual/rss-sperre.sh` belegt.

Nachgebessert am 17.09.2026, ohne neue Versionsnummer: Voraussetzung ist jetzt
owncloud.online 11.1. Die Sammelmail bindet `html.mail.header`,
`html.mail.button` und `html.mail.end` aus dem Kern ein, und die gibt es nur im
Redesign-Kern. Auf einem 11.0.x-Kern brach der Versand mit „template file not
found“ ab. Für 11.0.x bleibt 2.8.x (Zweig `main`).

### Security

- **Ein gesperrtes Konto liest über sein RSS-Token nicht mehr mit.** Die Route
  trägt `@PublicPage`, der Kern prüft dort keine Anmeldung, und
  `getUserFromToken()` fragt nur nach Länge und Eindeutigkeit des Tokens — nicht
  danach, ob das Konto noch aktiv ist. Damit überlebte der Strom jede Sperrung:
  Sitzungen, App-Passwörter und WebDAV waren abgeschnitten, der Feed lieferte
  weiter, und zwar auch Einträge, die nach der Sperre entstanden. Gemessen:
  WebDAV 401, RSS 200 mit 16 Einträgen inklusive neuer Freigaben. Ein
  Passwortwechsel half nicht, das Token hängt nicht daran.
- Die Anrede der Sammelmail gab den Anzeigenamen unmaskiert aus. Ein
  Administrator kann Namen fremder Konten setzen — damit stand fremdes Markup in
  einer Mail, die der Server unter der Marke der Instanz verschickt.
- `limit` und `count` der Aktivitäts-APIs sind auf 200 gedeckelt. Sie gingen
  ungeprüft in `setMaxResults()`, und jede gelieferte Zeile wird voll
  aufbereitet; ein angemeldeter Nutzer konnte mit einem Aufruf die halbe Tabelle
  anfordern. Negative Werte ließen die Abfrage mit einer ungefangenen Ausnahme
  auflaufen.

### Changed

- Die Sammelmail benutzt den gemeinsamen Mailrahmen der Instanz statt eines
  eigenen Layouts von 2015 (600-Pixel-Tabelle, Verdana in 0,8em, farbige
  Kopfzelle). Das Logo hängt jetzt als Anhang an der Mail — vorher lud es über
  eine absolute Adresse auf die Instanz und blieb bei jedem Empfänger außerhalb
  des Netzes leer. Neu ist eine Schaltfläche „Alle Aktivitäten ansehen".
- Die Mailvorlage wird mit der Sprache des Empfängers erzeugt. Der Rahmen bindet
  Signatur und Schaltfläche über `inc(['app' => 'core'])` ein, und dort entsteht
  das Sprachobjekt aus der Sprache **des Blattes**: die Einträge waren deutsch,
  „Best regards, your owncloud.online Team" darunter englisch.

### Fixed

- `occ activity:send-emails` drehte sich endlos, sobald ein Versand scheiterte.
  Ein gescheitertes Konto bleibt in der Warteschlange und wird sofort wieder
  geholt; die Abbruchbedingung zählte aber die *geholten* statt der *erledigten*
  Konten. Jetzt endet der Lauf mit einer Meldung, wenn kein Fortschritt mehr
  entsteht.
- „und 3 mehr" im Strom ließ sich nicht aufklappen: `parseMessage` liegt in
  `OCA.Activity.Formatter`, der Aufruf ging an das falsche Objekt und endete in
  „self.parseMessage is not a function". Der Schalter trägt jetzt außerdem
  `role="button"`, reagiert auf die Leertaste und hängt kein `#` an die Adresse.
- Der Guard gegen doppelte Vorschau-Verweise aus 2.8.3 griff nie: er verglich
  rohe `href`-Attribute, aber der Betreff-Verweis ist absolut und der
  Vorschau-Verweis relativ. Verglichen werden jetzt die aufgelösten Adressen;
  vorher blieben 36 von 36 Verweisen im Tastaturlauf stehen.
- Der Strom meldet Nachladen und Ende an Sprachausgaben (`role="feed"`,
  `aria-busy`, zwei Statuszeilen). Vorher wuchs die Liste von 37 auf 67 Einträge,
  ohne dass eine Sprachausgabe davon erfuhr.
- Die Umschalter auf der Einstellungsseite sind echte Schalter mit eigenem Namen.
  Vorher hingen sie an 13 Tabellenzellen: nicht fokussierbar, ohne Rolle, und der
  Mauszeiger blieb der normale Pfeil.
- Das Speichern der Einstellungen schaltete `file_moved` und `file_renamed` still
  ab, solange `enable_move_and_rename_activities` nicht gesetzt ist — das
  Formular zeigt diese Typen gar nicht an, die Schleife schrieb trotzdem eine 0.
- Der Sammelmail-Auftrag erkennt jetzt selbst, ob er auf der Kommandozeile
  läuft. Der Container konnte den untypisierten Parameter `$isCLI` nicht füllen,
  er blieb `null`, und der Lauf nahm immer den Web-Zweig mit 25 Mails je
  Durchgang — bei vielen Konten wurde die Warteschlange nie leer.

## [2.8.5] - 2026-09-26

### Added

- `occ activity:rewrite-legacy-links --old-base-url <URL>` schreibt nach dem
  Umzug einer Datenbank die Spalte `link` übernommener Aktivitäten auf diese
  Instanz um. Die Altinstanz (10.x) hat sie absolut gespeichert, mit ihrem
  Host und Webroot (`FilesHooks`: `linkToRouteAbsolute`); nach einem Host- oder
  Webroot-Wechsel zeigten der RSS-Feed, die API für die Clients und der Strom
  bei Einträgen ohne Dateiverweis auf die alte Adresse. Umgeschrieben wird nur,
  was auf dem alten Host oder unter dem alten Webroot liegt; fremde Hosts und
  Verweise dieser Instanz bleiben unberührt, ein zweiter Lauf ist ein No-op.
  Die Tabelle wird in Stapeln über den Primärschlüssel gelesen, geänderte
  Zeilen je Stapel in einer Transaktion geschrieben. Belegt in
  `tests/unit/LegacyLinkRewriterTest.php` und
  `tests/unit/Command/RewriteLegacyLinksTest.php`.

### Changed

- README: `activity_expire_days` steht in der `config.php`, nicht in der
  Datenbank. Wer eine Datenbank umzieht, muss den Wert vor dem ersten Cron
  übertragen, sonst löscht der mitgezogene Aufräumauftrag alles, was älter als
  365 Tage ist.

## [2.8.4] - 2026-09-24

Rückportiert aus der Redesign-Linie (dort 3.0.0), ohne deren neuen Mailrahmen.
Gegen den 11.0-Kern geprüft mit `tests/visual/pruefe-aktivitaeten.js` (15/15)
und den Unit-Tests (409/409, vorher 398/398). Die Feed-Sperre ist in
`tests/unit/Controller/FeedTest.php` belegt (gesperrtes und gelöschtes Konto);
`tests/visual/rss-sperre.sh` stellt sie an einer laufenden Instanz nach.

### Security

- **Ein gesperrtes Konto liest über sein RSS-Token nicht mehr mit.** Die Route
  trägt die Annotation PublicPage, der Kern prüft dort keine Anmeldung, und
  `getUserFromToken()` fragt nur nach Länge und Eindeutigkeit des Tokens, nicht
  danach, ob das Konto noch aktiv ist. Damit überlebte der Feed jede Sperrung:
  Sitzungen, App-Passwörter und WebDAV waren abgeschnitten, der Feed lieferte
  weiter, auch Einträge, die nach der Sperre entstanden. Ein Passwortwechsel
  half nicht, das Token hängt nicht daran. Gesperrte und gelöschte Konten
  bekommen jetzt dieselbe Antwort wie ein ungültiges Token.
- Die Anrede der HTML-Sammelmail gab den Anzeigenamen unmaskiert aus. Ein
  Administrator kann Namen fremder Konten setzen; damit stand fremdes Markup in
  einer Mail, die der Server unter der Marke der Instanz verschickt.
- `limit` und `count` der Aktivitäts-APIs sind auf 1 bis 200 gedeckelt. Sie
  gingen ungeprüft in `setMaxResults()`, und jede gelieferte Zeile wird voll
  aufbereitet; ein angemeldeter Nutzer konnte mit einem Aufruf die halbe
  Tabelle anfordern. Negative Werte ließen die Abfrage mit einer ungefangenen
  Ausnahme auflaufen.

### Fixed

- `occ activity:send-emails` drehte sich endlos, sobald ein Versand scheiterte:
  ein gescheitertes Konto bleibt in der Warteschlange und wird sofort wieder
  geholt, die Abbruchbedingung zählte aber die *geholten* statt der
  *erledigten* Konten. Jede Runde schrieb einen Fehler samt Stacktrace ins
  Protokoll. Jetzt endet der Lauf mit einer Meldung, sobald ein Stapel keinen
  Fortschritt mehr bringt.
- Der Sammelmail-Auftrag erkennt jetzt selbst, ob er auf der Kommandozeile
  läuft. Der Container konnte den untypisierten Parameter `$isCLI` nicht
  füllen, er blieb `null`, und der Lauf nahm immer den Web-Zweig mit 25 Konten
  je Durchgang; bei vielen Konten wurde die Warteschlange nie leer. Die
  CLI-Schleife bricht ab, sobald ein voller Stapel nichts erledigt hat, sonst
  hätte sie sich bei einem nicht erreichbaren Mailserver genauso endlos
  gedreht wie `activity:send-emails`.
- „und 3 mehr" im Strom ließ sich nicht aufklappen: `parseMessage` liegt in
  `OCA.Activity.Formatter`, der Aufruf ging an das falsche Objekt. Der Schalter
  trägt jetzt außerdem `role="button"`, reagiert auf die Leertaste und hängt
  kein `#` an die Adresse.
- Der Guard gegen doppelte Vorschau-Verweise aus 2.8.3 griff nie: er verglich
  rohe `href`-Attribute, aber der Betreff-Verweis ist absolut und der
  Vorschau-Verweis relativ. Verglichen werden jetzt die aufgelösten Adressen.
- Der Strom meldet Nachladen und Ende an Sprachausgaben (`role="feed"`,
  `aria-busy`, zwei Statuszeilen).
- Die Umschalter auf der Einstellungsseite sind echte Schalter mit eigenem
  Namen statt anklickbarer Tabellenzellen ohne Rolle und ohne Zeigerhand.
- Das Speichern der Einstellungen schaltete `file_moved` und `file_renamed`
  still ab, solange `enable_move_and_rename_activities` nicht gesetzt ist: das
  Formular zeigt diese Typen gar nicht an, die Schleife schrieb trotzdem eine 0.
- Die Mailvorlagen werden mit der Sprache des Empfängers erzeugt, damit auch
  eingebundene Kernbausteine (Fußzeile) in dieser Sprache erscheinen. Die
  Textfassung endet mit einem Verweis auf den Aktivitätenstrom.

## [2.8.3] - 2026-08-16

### Fixed

- Vorschaubilder in der Aktivitaetsliste sassen in Verweisen ohne zugaenglichen
  Namen (WCAG 2.4.4/4.1.2) und hielten den Tastaturlauf einmal je Zeile auf.
  Fuehrt die Zeile zum selben Ziel, ist die Vorschau nur noch Illustration;
  ohne Verweis der Zeile bleibt sie erreichbar.

## [2.8.2] - 2026-08-13

### Changed

- Produktname, Beschreibung und uebersetzte Zeichenketten nennen owncloud.online;
  Verweise auf Fehlerbereich, Repository und Dokumentation zeigen auf das eigene
  Repository. Screenshots aus fremden Repositories entfernt.

## [2.8.0] - 2026-03-23

### Changed

- Ready for ownCloud 11


## [2.7.3] - 2025-09-22

### Changed

- Dependency updates


## [2.7.2] - 2023-07-27

### Changed

- [#1173](https://github.com/owncloud/activity/pull/1173) - Always return an int from Symfony Command execute method
- Minimum core version 10.11, minimum php version 7.4
- Dependency updates
- String updates


## [2.7.1] - 2022-08-30

### Fixed

- [#1118](https://github.com/owncloud/activity/pull/1118) - Remove the time from the mail, keep the date


## [2.7.0] - 2021-12-22

### Added

- Include federated share activity in sidebar [#972](https://github.com/owncloud/activity/pull/972)
- Implement activities for rename and move actions [#1018](https://github.com/owncloud/activity/pull/1018)


## [2.6.1] - 2021-06-17

### Changed

- Add shareExpire-param to indicate if a share was removed due to its expiry - [#944](https://github.com/owncloud/activity/issues/944)
- Automations in activity stream - [#942](https://github.com/owncloud/activity/issues/942)

### Fixed

- Expired public share has wrong activity message - [#965](https://github.com/owncloud/activity/issues/965)


## [2.6.0] - 2020-10-16

### Added

- Files/folders in HTML emails are now clickable - [#893](https://github.com/owncloud/activity/issues/893)


## [2.5.4] - 2020-08-07

### Fixed

- If object_name empty for file activity, derive file path from filecache info path - [#875](https://github.com/owncloud/activity/issues/875)

### Changed

- Bump libraries


## [2.5.3] - 2020-03-10

### Added

- Add a config option to send notifications ASAP - [#833](https://github.com/owncloud/activity/issues/833)

### Fixed

- Skip disabled users and do not break the cronjob on the first unsent email - [#842](https://github.com/owncloud/activity/issues/842)

## [2.5.2] - 2019-12-23

### Added

- occ command to send all pending notifications - [#811](https://github.com/owncloud/activity/issues/811)

### Removed

- Drop Support for PHP 7.0 - [#806](https://github.com/owncloud/activity/issues/806)

### Fixed

- Avatars in activity stream for public link uploads - [#801](https://github.com/owncloud/activity/issues/801)

## [2.5.1] 2019-09-11

### Added

- Url Formatter [#744](https://github.com/owncloud/activity/pull/744)

## [2.5.0] 2019-06-21

### Fixed

- Error handling when a group no longer exists [#738](https://github.com/owncloud/activity/pull/738)

### Changed

- Icons renamed to be adblock-friendly [#728](https://github.com/owncloud/activity/pull/728)

### Removed

- Dropped php 5.6 support [#718](https://github.com/owncloud/activity/pull/718)

## [2.4.2] - 2019-02-13

- Handle no longer existing groups - [#738](https://github.com/owncloud/activity/pull/738)

### Fixed

- Properly identify user from federation instance in activity entries, requires core 10.1.0 to work - [#672](https://github.com/owncloud/activity/pull/672)

## [2.4.1] - 2018-11-30

### Changed

- Set max version to 10 because core platform switches to Semver

## [2.4.0] - 2018-11-13

### Fixed

- Add missing migrations for longtext and indices - [#654](https://github.com/owncloud/activity/issues/654)

## [2.3.8] - 2018-09-25
### Added

- New mail footers to template files. - [#639](https://github.com/owncloud/activity/issues/639)

### Fixed

- Prepare for jquery 2 update - [#638](https://github.com/owncloud/activity/issues/638)

## [2.3.7] - 2018-07-11

### Fixed

- Adjust preview URL generation based on new endpiont - [#631](https://github.com/owncloud/activity/pull/631)
- Fix grouping for share messages - [#626](https://github.com/owncloud/activity/issues/626)
- Add missing HTML template to activity email notification - [#620](https://github.com/owncloud/activity/issues/620)
- Don't try to delete items when no users in context - [#604](https://github.com/owncloud/activity/issues/604)
- Chunk deleting of rows from the activity table for cluster environments - [#610](https://github.com/owncloud/activity/issues/610)
- Fix for when avatars are disabled - [#600](https://github.com/owncloud/activity/issues/600)

## [2.3.6]

### Fixed

- Don't package vendor folder - [#588](https://github.com/owncloud/activity/issues/588)
- Migrate to bigint - [#584](https://github.com/owncloud/activity/issues/584)
- Show displayName instead of group id - [#582](https://github.com/owncloud/activity/issues/582)
- Catch mail exceptions and still remove sent emails from queue - [#574](https://github.com/owncloud/activity/issues/574)


[Unreleased]: https://github.com/owncloud/activity/compare/v2.7.2...master
[2.7.2]: https://github.com/owncloud/activity/compare/v2.7.1...v2.7.2
[2.7.1]: https://github.com/owncloud/activity/compare/v2.7.0...v2.7.1
[2.7.0]: https://github.com/owncloud/activity/compare/v2.6.1...v2.7.0
[2.6.1]: https://github.com/owncloud/activity/compare/v2.6.0...v2.6.1
[2.6.0]: https://github.com/owncloud/activity/compare/v2.5.4...v2.6.0
[2.5.4]: https://github.com/owncloud/activity/compare/v2.5.3...v2.5.4
[2.5.3]: https://github.com/owncloud/activity/compare/v2.5.2...v2.5.3
[2.5.2]: https://github.com/owncloud/activity/compare/v2.5.1...v2.5.2
[2.5.1]: https://github.com/owncloud/activity/compare/v2.5.0...v2.5.1
[2.5.0]: https://github.com/owncloud/activity/compare/v2.4.2...v2.5.0
[2.4.2]: https://github.com/owncloud/activity/compare/v2.4.1...v2.4.2
[2.4.1]: https://github.com/owncloud/activity/compare/v2.4.0...v2.4.1
[2.4.0]: https://github.com/owncloud/activity/compare/v2.3.8...v2.4.0
[2.3.8]: https://github.com/owncloud/activity/compare/v2.3.7...v2.3.8
[2.3.7]: https://github.com/owncloud/activity/compare/v2.3.6...v2.3.7
[2.3.6]: https://github.com/owncloud/activity/compare/v10.0.2...v2.3.6
