# /arbeitsdoku — Session beenden & dokumentieren

**Dokumentiert den Arbeitsstand und pusht alles auf GitHub.**

---

## WORKFLOW

### SCHRITT 1: PERSON IDENTIFIZIEREN
```yaml
Frage (falls nicht klar): "Mit wem habe ich gerade gearbeitet?"
Falls aus Kontext erkennbar → direkt weiter
```

### SCHRITT 2: SESSION ZUSAMMENFASSEN
```yaml
Aus Gesprächsverlauf extrahieren:
  - Was wurde ERLEDIGT?
  - Was ist noch OFFEN?
  - Gibt es BLOCKER?
  - Neue Aufgaben entdeckt?
```

### SCHRITT 3: ARBEITSSTAND SCHREIBEN
```yaml
Datei: Arbeitsstaende/ARBEITSSTAND-[Name].md

OBEN einfügen (neueste zuerst):

  ## [DATUM] — [Name]
  **Erledigt:**
  - [Punkt 1]
  - [Punkt 2]

  **Offen:**
  - [Was noch fehlt]

  **Blockiert:** (nur wenn zutreffend)
  - [Worauf gewartet wird]
  ---
```

### SCHRITT 4: AUFGABEN-MASTER AKTUALISIEREN
```yaml
Datei: Aufgaben/AUFGABEN-MASTER.md
  - Erledigte: Status auf ✅ + Datum
  - Neue Aufgaben: Einfügen
  - Blockierte: Status auf ⏳ Wartend
```

### SCHRITT 5: GIT PUSH
```yaml
git add .
git commit -m "Arbeitsstand: [Name] [Datum]"
git push
```

### SCHRITT 6: ZUSAMMENFASSUNG AUSGEBEN
```markdown
## Session dokumentiert!

**Person:** [Name]
**Datum:** [Heute]

- X erledigte Punkte
- Y offene Punkte
- Aufgaben aktualisiert
- Auf GitHub gepusht
```

## REGELN
- Arbeitsstand IMMER oben einfügen (neueste zuerst)
- Niemals alte Einträge löschen
- Erledigte Aufgaben nie aus MASTER löschen (nur ✅ markieren)
- IMMER mit git push beenden
