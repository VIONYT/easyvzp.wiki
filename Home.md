# EasyVZP-Wiki

**EasyVZP** ist eine selbst gehostete Web-App, mit der Firmen der Verkehrssicherung **Verkehrszeichenpläne**
direkt auf der Karte erstellen: Schilder setzen, Absperrungen und Arbeitsbereiche zeichnen, maßstäblich als
PDF ausgeben und mit Behörden oder Bauherren teilen. Die App läuft per Docker auf einem eigenen Server; der
Browser spricht nur mit diesem Server. Lizenz: AGPL-3.0.

## Für wen ist welche Seite?

| Ich möchte … | Seite |
|---|---|
| EasyVZP auf einem Server installieren | [Installation](Installation) |
| Einstellungen (`.env`) nachschlagen | [Konfiguration](Konfiguration) |
| sichern, aktualisieren, Passwort retten | [Betrieb und Wartung](Betrieb) |
| nach der Installation loslegen | [Erste Schritte](Erste-Schritte) |
| Projekte und Pläne verwalten | [Projekte und Pläne](Projekte-und-Plaene) |
| im Editor zeichnen | [Editor](Editor) |
| Tastenkürzel nachschlagen | [Tastenkürzel](Tastenkuerzel) |
| PDF, CSV oder DXF erzeugen | [Export](Export) |
| einen Plan ohne Konto zeigen | [Teilen (Lese-Links)](Teilen) |
| Nutzer, Firmendaten, Bereinigung verwalten | [Administration](Administration) |
| wissen, woher Karten und Luftbilder kommen | [Karten und Datenquellen](Karten-und-Datenquellen) |
| Sicherheit und Datenschutz prüfen | [Sicherheit und Datenschutz](Sicherheit-und-Datenschutz) |
| den Aufbau der Software verstehen | [Architektur](Architektur) |
| die HTTP-Schnittstelle nachschlagen | [API](API) |
| mitentwickeln, testen, veröffentlichen | [Entwicklung](Entwicklung) |
| ein Problem lösen | [Fehlerbehebung und FAQ](FAQ) |

## Funktionen im Überblick

- **Hintergrund:** Grundkarte (basemap.de), Luftbilder aller 16 Bundesländer oder weißes Blatt mit festen Maßen;
  zusätzlich ein eigener **Lageplan** (Bild oder PDF), mit zwei Passpunkten eingepasst.
- **Zeichnen:** Schilderkatalog (StVO-Zeichen, Zusatzzeichen, eigene Texttafeln), Linien, Absperrungen,
  Schutzplanken, Markierungen, Pfeile, Maßband, Flächen, Arbeitsbereiche, Rechtecke, Kreise, Punkte, Texte und
  Schilder entlang einer Linie. Ebenen (z. B. Bauphasen), Vorlagen mit Ordnern, Favoriten.
- **Arbeiten im Team:** alle sehen alle Projekte; automatisches Speichern; ein Bearbeiter je Plan (Sperre).
- **Export:** maßstäbliche PDFs A4–A0 mit Schriftfeld (UTM 32, Revisionen, Unterschrift, Logo), Legende und
  Schilderübersicht; Schilderübersicht als CSV; Plan als DXF für CAD. Frühere Exporte bleiben abrufbar.
- **Teilen:** Lese-Links mit Ablaufdatum für Personen ohne Konto.
- **Sprachen:** Deutsch und Englisch.
- **Datenschutz:** Karten, Luftbilder und Adresssuche holt der Server; der Browser kontaktiert keine Dritten.

## Stand

Version **0.1.0** (Meilensteine M0–M23, siehe `Umsetzungsplan.md` im Repository). Offene Punkte und
Entscheidungen stehen in `Research.md`.

> Die Quelle dieses Wikis liegt im Repository unter `docs/wiki/`. Der Workflow „Wiki“ veröffentlicht sie bei
> jeder Änderung auf `main` automatisch im GitHub-Wiki – Änderungen bitte im Repository vornehmen (siehe
> [Entwicklung → Wiki](Entwicklung#wiki)).
