# Firmengedaechtnis — KI-gestütztes Firmengedächtnis (Template)

**Ein strukturiertes Markdown-Repository, das KI-Assistenten sofort Firmenkontext gibt — ohne RAG, ohne Vektordatenbank, ohne laufende Infrastruktur.**

---

## Was ist das?

Ein **Firmengedächtnis** ist ein privates GitHub-Repo mit Markdown-Dateien, das so strukturiert ist, dass Claude Code (oder jeder andere KI-Assistent) dein Unternehmen in unter 2 Minuten versteht — ohne Embeddings, ohne Pinecone, ohne monatliche Kosten.

### Warum kein RAG?

| | RAG/Vektordatenbank | Firmengedächtnis |
|---|---|---|
| **Setup** | Embedding-Pipeline, Vektor-DB, Chunking | `git init` — fertig |
| **Kosten** | ~20-100 EUR/Monat | 0 EUR (GitHub privat) |
| **Wartung** | Re-Embedding bei Änderungen | `git push` — fertig |
| **Team** | Technisches Wissen nötig | Jeder kann Markdown |
| **Skalierung** | Sinnvoll ab 300+ Docs | Perfekt für 50-300 Docs |

## Architektur: 4 Gedächtnisschichten

```
┌─────────────────────────────────────────────────────────┐
│                    FIRMENGEDÄCHTNIS                       │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  EINSTIEG           ARBEITSGEDÄCHTNIS    ORIENTIERUNG    │
│  CLAUDE.md          AKTUELLES.md         INDEX.md        │
│  KERNPROFIL.md      AUFGABEN-MASTER      Sub-Indizes    │
│                     Arbeitsstaende/                       │
│                                                          │
│  LANGZEITWISSEN                                          │
│  Strategie/ · Technik/ · Prozesse/ · Kunden/            │
│                                                          │
│  VERLAUFSGEDÄCHTNIS        IDEENSPEICHER                 │
│  Projekte/Logbuch-*.md     Strategie/ideenliste.md      │
│                                                          │
│  INFRASTRUKTUR                                           │
│  Git/GitHub (privat) · .gitignore · Claude Code          │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

| Schicht | Funktion | Wo |
|---------|----------|----|
| **Langzeitwissen** | Dauerhaft relevantes Wissen | Strategie/, Technik/, Prozesse/ |
| **Arbeitsgedächtnis** | Woran wird gerade gearbeitet? | AKTUELLES.md, AUFGABEN-MASTER, Arbeitsstaende/ |
| **Verlaufsgedächtnis** | Was war vor 3 Monaten? | Projekte/Logbuch-*.md |
| **Ideenspeicher** | Rohideen, Chancen | Strategie/ideenliste.md |

## Quick Start (10 Minuten)

### 1. Repo klonen

```bash
git clone https://github.com/TobiasSpaeth83/firmengedaechtnis-template.git mein-firmengedaechtnis
cd mein-firmengedaechtnis
```

### 2. Eigenes privates Repo erstellen

```bash
# Remote auf dein eigenes Repo umstellen
gh repo create mein-firmengedaechtnis --private
git remote set-url origin https://github.com/DEIN-USERNAME/mein-firmengedaechtnis.git
```

### 3. Dateien anpassen

1. **KERNPROFIL.md** — Deine Firma, dein Team, deine Prioritäten eintragen
2. **CLAUDE.md** — Ist bereits generisch, funktioniert sofort
3. **AKTUELLES.md** — Erste aktuelle Punkte eintragen
4. **FIRMENZIELE.md** — Deine Jahresziele definieren

### 4. Erster Commit

```bash
git add .
git commit -m "Initial: Firmengedächtnis aufgesetzt"
git push -u origin main
```

### 5. Claude Code starten

```bash
cd mein-firmengedaechtnis
claude
```

Claude liest automatisch die `CLAUDE.md` und kennt dein Unternehmen.

## Enthaltene Skills (Slash-Commands)

| Befehl | Beschreibung |
|--------|-------------|
| `/start` | Session beginnen — git pull + persönliches Briefing |
| `/arbeitsdoku` | Session beenden — Arbeitsstand dokumentieren + git push |
| `/sync` | Aufgaben synchronisieren zwischen Team-Dateien |
| `/doku` | Dokumentation erstellen mit korrektem Header |

## Ordnerstruktur

```
firmengedaechtnis/
├── CLAUDE.md              ← KI liest diese Datei zuerst
├── KERNPROFIL.md          ← Firma in 30 Sekunden
├── AKTUELLES.md           ← Was gerade wichtig ist
├── FIRMENZIELE.md          ← Strategische Jahresziele
├── INDEX.md               ← Landkarte: Was liegt wo?
│
├── Aufgaben/              ← Tasks & Tracking
│   ├── AUFGABEN-MASTER.md
│   └── Team-Aufgaben/
├── Arbeitsstaende/        ← Wer macht gerade was
├── Kunden/                ← Ein Ordner pro Kunde
├── Strategie/             ← Vision, Pläne, Roadmap
├── Technik/               ← Technische Doku
├── Prozesse/              ← Workflows & Anleitungen
├── Marketing/             ← Content, Social Media
├── Finanzen/              ← Buchhaltung (sensibel!)
├── Projekte/              ← Logbücher für Langläufer
├── Vorlagen/              ← Templates
├── Ablage/                ← Eingangskorb (wird eingeordnet)
└── _archive/              ← Archiv (nie löschen!)
```

## Täglicher Workflow

```
Morgens:  git pull → Claude: "/start"
Arbeiten: Normal Dateien bearbeiten
Abends:   Claude: "/arbeitsdoku" → git push
```

## Anti-Overengineering

Was du bewusst NICHT brauchst:

- **Vektordatenbank** — Erst ab 300+ Docs sinnvoll
- **Knowledge Graph** — Unter 5 Personen nicht wartbar
- **Tag-/Taxonomie-System** — Wird nie konsistent gepflegt
- **YAML-Frontmatter** — Einfacher Markdown-Header reicht
- **Dashboard** — AKTUELLES.md erfüllt denselben Zweck

## Ausbaustufen

| Phase | Wann | Was |
|-------|------|-----|
| **1: Fundament** | Sofort | Dieses Template + deine Daten eintragen |
| **2: Konsolidierung** | Monat 2-3 | Logbücher, Freitags-Check, INDEXe pflegen |
| **3: Strukturierung** | Ab Q3 | YAML-Frontmatter, Skills formalisieren |
| **4: Intelligenz** | Erst bei 300+ Docs | Auto-Index, Vektorsuche |

## Credits

Entwickelt von [Tobias Späth / MiraSmart Solutions](https://www.mirasmart.de) — im Produktiveinsatz mit 4-Personen-Team und 150+ Dokumenten.

Basierend auf dem [Firmenhirn-Konzept](https://www.businessstart.eu) — 6 Iterationen mit Claude, ChatGPT und menschlichem Input.

## Lizenz

MIT — Nimm es, pass es an, bau darauf auf.
