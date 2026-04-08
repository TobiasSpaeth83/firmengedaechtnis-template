# /start — Session beginnen

**Startet eine neue Arbeitssession im Firmengedächtnis.**

---

## WORKFLOW

### SCHRITT 1: GIT PULL
```yaml
Ausführen: git pull origin main
Bei Fehler "index.lock": Lock-Datei löschen, nochmal versuchen
Bei Fehler "authentication": Hinweis "gh auth login" ausführen
```

### SCHRITT 2: PERSON IDENTIFIZIEREN
```yaml
Frage: "Wer bist du?"
Falls erkennbar (z.B. "/start Max") → direkt weiter
```

### SCHRITT 3: KONTEXT LADEN (still, nicht ausgeben)
```yaml
Lesen:
  1. KERNPROFIL.md
  2. AKTUELLES.md (nur NEU und DRINGEND)
```

### SCHRITT 4: PERSÖNLICHEN STAND LADEN
```yaml
Lesen:
  1. Arbeitsstaende/ARBEITSSTAND-[Name].md (letzter Eintrag)
  2. Aufgaben/AUFGABEN-MASTER.md (nur Aufgaben dieser Person)
```

### SCHRITT 5: BRIEFING AUSGEBEN

```markdown
## Guten Morgen [Name]! Session gestartet

**Git:** Auf neuestem Stand

### Was ist NEU seit deiner letzten Session?
- [Wichtige Punkte aus AKTUELLES.md]

### Dein letzter Stand ([Datum])
- Erledigt: [Zusammenfassung]
- Offen: [Was noch offen war]

### Deine Aufgaben heute
| # | Aufgabe | Prio |
|---|---------|------|
| 1 | [Aufgabe] | [Prio] |

### Vorschlag
[Was wäre der sinnvollste erste Schritt heute?]

---
Womit sollen wir anfangen?
```

## REGELN
- IMMER mit git pull beginnen
- Kurz halten — Briefing in 30 Sekunden lesbar
- Offen-Punkte aus letztem Arbeitsstand = wichtigste Aufgaben
- Bei Dringend-Aufgaben diese zuerst nennen
