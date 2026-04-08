# /doku — Dokumentation erstellen

**Erstellt ein neues Dokument mit korrektem Header im richtigen Ordner.**

---

## WORKFLOW

### SCHRITT 1: WAS DOKUMENTIEREN?
```yaml
Frage: "Was soll dokumentiert werden?"
Oder aus Kontext ableiten.
```

### SCHRITT 2: ORDNER BESTIMMEN

| Typ | Ordner |
|-----|--------|
| Kundenprojekt | Kunden/[Name]/ |
| Technische Doku | Technik/ |
| Strategie/Konzept | Strategie/ |
| Workflow/Anleitung | Prozesse/ |
| Marketing/Content | Marketing/ |
| Buchhaltung | Finanzen/ |

### SCHRITT 3: DOKUMENT ERSTELLEN

```markdown
# [Titel]

**Stand:** [Heute]
**Version:** 1.0
**Status:** AKTUELL
**Autor:** [Name]
**Kategorie:** [Themenbereich]
**Typ:** [Wissensartefakt|Strategie|Prozess|Projekt|Logbuch|Vorlage|Referenz]

## Übersicht
[1-3 Sätze]

## [Hauptinhalt]

---

## Verwandte Dokumente
- [Dokument](Pfad) — [Bezug]

## Changelog

### Version 1.0 — [Datum]
- Initial: Dokument erstellt
```

### SCHRITT 4: INDEX AKTUALISIEREN
```yaml
Den INDEX.md des Zielordners aktualisieren.
Stand-Datum auf heute setzen.
```

### SCHRITT 5: GIT PUSH
```yaml
git add [neue Datei] [INDEX.md]
git commit -m "Docs: [Titel]"
git push
```
