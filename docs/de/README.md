# Agent-Programmierungsmanifest
## Agent Programming Manifesto

> **Nicht objektorientierte Programmierung, sondern agentenorientierte Programmierung.**

---

## Artikel 1: Ziel zuerst, nicht Prozess zuerst

### Alte Welt (OOP)
- Ich sage dir jeden Schritt, wie es zu tun ist

### Neue Welt (Agent)
- Ich sage dir nur "was zu tun"

**Kerntransformation:**
- Prozess ist nicht mehr der Kern des Codes
- Ziel wird zum Bürger erster Klasse
- Code ändert sich von "Schritte beschreiben" zu "Raum einschränken"

> Code schreiben ist nicht mehr Prozess schreiben, sondern "Ziel + Grenze" schreiben.

---

## Artikel 2: Unsicherheit ist kein Bug, sondern eine Systemeigenschaft

### Alte Welt
- Gleiche Eingabe → muss gleiche Ausgabe
- Inkonsistenz = Fehler

### Agentenwelt
- Gleiche Eingabe → möglicherweise verschiedene Pfade
- Ausgabe ist Verteilung, nicht Wert

**Ingenieurparadigma ändert sich entsprechend:**
- Tests sind nicht mehr `assert ==`
- Sondern **ob es Einschränkungen erfüllt**

> Stabilität kommt von Feedback, nicht von Gewissheit.

---

## Artikel 3: Entscheidung migriert vom Aufrufer zum Systeminternen

### In OOP
```javascript
user.sendEmail()
```

### In Agentensystem
```
Ziel: Benutzer benachrichtigen
Urteil: Muss E-Mail senden?
Wahl: email / push / nichts tun
```

**Schlüsseländerungen:**
- Methoden werden nicht mehr "aufgerufen"
- Verhalten wird autonom vom Agenten ausgelöst
- Kontrolle wechselt von Entwickler → System

> Du kommandierst das Programm nicht mehr, du trainierst einen Entscheidungsträger.

---

## Artikel 4: Prompt ist die neue Schnittstelle (Neue API)

In Agentenprogrammierung:
- **Prompt ≠ Text**
- **Prompt = Verhaltensschnittstelle + Weltanschauungsinjektion**

### Prompt bestimmt:
- Fähigkeitsgrenzen
- Stilkonstenz
- Entscheidungstendenzen

> Prompt ist die "Persönlichkeit + Verfassung" des Agenten.

---

## Artikel 5: Werkzeuge sind keine Funktionen, sie sind "Handlungsfähigkeiten"

### Alte Welt
```javascript
fetchData()
```

### Agentenwelt
```
Ich kann suchen
Ich kann berechnen
Ich kann Dateien schreiben
```

### Werkzeug ist:
- Die "Gliedmaßen" des Agenten
- Erweiterung der Fähigkeiten
- Kann begründet, gewählt, kombiniert werden

> Funktionen werden nur aufgerufen, Werkzeuge werden "entschieden zu verwenden".

---

## Artikel 6: System ist Schleife, nicht Aufrufstapel

### Kernstruktur ist nicht mehr:
```
aufruf → rückgabe
```

### Sondern:
```
Beobachten → Denken → Handeln → Beobachten
```

**Merkmale:**
- Keine "Endpunktfunktion"
- Nur Konvergenzbedingungen
- Programm denkt während "läuft"

> Programm hat erstmalig "Prozessbewusstsein".

---

## Artikel 7: Scheitern ist Information, nicht Beendigung

### Im Agentensystem:
- Aufruffehler ≠ Absturz
- Schlechte Ausgabe ≠ stoppen

### Scheitern wird zu:
- Neue Beobachtung
- Grundlage für Neuplanung

> Fehler werden vom System konsumiert, nicht geworfen.

---

## Artikel 8: Software beginnt "Persönlichkeit" zu haben

### Wenn du dem Agenten hinzufügst:
- Langzeitgedächtnis
- Vorlieben
- Strategien
- Wertfunktionen

### Du bekommst kein Programm, sondern:
**Eine kontinuierlich evolvierende Entität**

Deshalb:
> Zwei Agenten, selbst mit demselben Modell, Verhalten wird sich allmählich divergieren

---

## Artikel 9: Agent ersetzt nicht Code, Agent sitzt auf Code

### Sehr wichtiger Artikel:
- **Agent ≠ allmächtig**
- Deterministische Systeme sind immer noch wichtig
- OOP ist immer noch Infrastruktur

### Agent ist:
- Absichtsschicht / Entscheidungsschicht / Orchestrierungsschicht

> Code handhabt "Zuverlässigkeit", Agent handhabt "Intelligenz".

---

## Artikel 10: Zukünftige Software ist Multi-Agenten-System

Einzelner Agent ist nur der Anfang.

### Die wahre Form ist:
- Multi-Agenten-Zusammenarbeit
- Klare Arbeitsteilung
- Gegenseitige Überprüfung

### Wie:
- Einer verantwortlich für Planung
- Einer für Ausführung
- Einer für Audit
- Einer für Fehlerkorrektur

> Software entwickelt sich von Programm zu Gesellschaft.

---

## Endgültiges Manifest

### Wir schreiben nicht mehr Ausführungsschritte, sondern entwerfen Entscheidungsräume.

### Nicht objektorientierte Programmierung, sondern agentenorientierte Programmierung.