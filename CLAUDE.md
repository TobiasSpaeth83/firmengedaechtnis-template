# CLAUDE.md — Einstieg für KI-Instanzen

**Version:** 1.0
**Stand:** [DATUM]

---

## Firmengedächtnis-Standort

Das Firmengedächtnis liegt unter: **`[PFAD]`**
Es ist ein privates GitHub-Repo. Alle Änderungen werden per git commit + push synchronisiert.

---

## Session-Workflow

```yaml
0. git pull origin main         ← Neuesten Stand holen!
   ↓
1. KERNPROFIL.md lesen          ← Wer wir sind, was wir tun
   ↓
2. AKTUELLES.md lesen           ← Was ist NEU, DRINGEND
   ↓
3. AUFGABEN-MASTER.md lesen     ← Welche Tasks sind relevant
   ↓
4. START mit der Aufgabe!
```

## Wo finde ich was?

| Thema | Ordner | Index |
|-------|--------|-------|
| Wer wir sind | KERNPROFIL.md | — |
| Was gerade wichtig ist | AKTUELLES.md | — |
| Alle Aufgaben | Aufgaben/ | AUFGABEN-MASTER.md |
| Wer macht was | Arbeitsstaende/ | — |
| Kundenprojekte | Kunden/ | Kunden/INDEX.md |
| Strategie & Vision | Strategie/ | Strategie/INDEX.md |
| Technik & Tools | Technik/ | Technik/INDEX.md |
| Workflows & Anleitungen | Prozesse/ | Prozesse/INDEX.md |
| Marketing & Content | Marketing/ | Marketing/INDEX.md |
| Buchhaltung | Finanzen/ | — |
| Vorlagen | Vorlagen/ | — |
| Laufende Projekte | Projekte/ | — |
| Eingangskorb | Ablage/ | — |
| Archiv | _archive/ | — |

## Git-Workflow (PFLICHT)

```yaml
SESSION-START:
  git pull origin main

NACH WICHTIGEN ÄNDERUNGEN:
  git add <dateien>
  git commit -m "Docs: Beschreibung"
  git push

SESSION-ENDE:
  git add .
  git commit -m "Session-Ende: Zusammenfassung"
  git push                    ← OHNE PUSH SEHEN ANDERE NICHTS!
```

### Commit-Nachrichten

```
Docs: [Was dokumentiert wurde]
Update: [Was aktualisiert wurde]
Fix: [Was korrigiert wurde]
New: [Was neu erstellt wurde]
Cleanup: [Was aufgeräumt wurde]
Arbeitsstand: [Person] [Datum]
```

## Dokumentationsregeln (Kurzfassung)

- Jedes neue Dokument braucht einen **Metadaten-Header** (Stand, Version, Status, Autor)
- **Update vor Duplikat** — bestehendes Dokument aktualisieren, nicht neu erstellen
- **Niemals löschen** — immer in `_archive/` verschieben
- Nach jeder Session: **AUFGABEN-MASTER.md aktualisieren**
- Neues Dokument erstellt? → **INDEX.md des Ordners aktualisieren**

### Metadaten-Header (Pflicht)

```markdown
# Dokumenttitel

**Stand:** [Datum]
**Version:** 1.0
**Status:** AKTUELL | ENTWURF | VERALTET
**Autor:** [Name]
**Kategorie:** [Themenbereich]
**Typ:** Wissensartefakt | Strategie | Prozess | Projekt | Logbuch | Vorlage | Referenz
```

## Session-Ende Checkliste

```yaml
[ ] Alle Änderungen committed?
[ ] git push ausgeführt?
[ ] AUFGABEN-MASTER.md aktualisiert?
[ ] Arbeitsstand geschrieben? (bei Team-Sessions)
[ ] Neue Dokumente im INDEX eingetragen?
[ ] Keine sensiblen Daten (Passwörter) committed?
```

## Berechtigungen

- ✅ Dateien lesen, verschieben, umbenennen, erstellen
- ✅ INDEX.md, AKTUELLES.md, AUFGABEN-MASTER.md aktualisieren
- ⚠️ Dateien löschen → besser in `_archive/` verschieben
- ❌ NIEMALS Kundendaten oder Verträge löschen
- ❌ NIEMALS Passwörter/Credentials committen
