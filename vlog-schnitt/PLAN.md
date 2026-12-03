# Vlog-Schnitt: „A Day in Our Life“ – Schulaufgabe

> **Anweisung für Claude (am Mac):** Lies diese Datei komplett, bevor du irgendetwas tust.
> Arbeite die Schritte unten der Reihe nach ab. Frag nach, wenn etwas unklar ist, statt zu raten.
> Schneide in **Palmier Pro** über den MCP-Server `palmier-pro`. Prüfe zuerst, ob er verbunden ist
> (`/mcp`). Wenn nicht: Palmier öffnen und einmalig
> `claude mcp add --transport http palmier-pro http://127.0.0.1:19789/mcp` ausführen
> (Quelle: palmier.io/docs/agent-and-mcp).

---

## 1. Eckdaten (fest vereinbart)

| Punkt | Vorgabe |
|---|---|
| Art | Schulaufgabe, 10. Klasse: Vlog über einen Alltag – vom Aufstehen über Schule und Training bis zum Schlafengehen |
| Personen | 2 Schüler, **beide** sind im Video zu sehen |
| Sport | **Leichtathletik** |
| Länge | **maximal 5:00 Min.** (Ziel: 3:00–4:30, nichts künstlich strecken) |
| Rohmaterial | ca. 12–13 kurze Clips im Ordner `vlogs`, gemischt quer **und** hoch gefilmt, Dateien sind von uns benannt |
| Format | **16:9 quer, 1920×1080**. Hochkant-Clips: Bild mittig, links/rechts derselbe Clip vergrößert + stark unscharf als Hintergrund |
| Ton | **Englisches Voice-Over mit unseren eigenen Stimmen** (keine KI-Stimme!), wird **nach** dem Rohschnitt aufgenommen |
| Extras | kurzes **Intro** und **Abspann** |
| Stil | **professioneller Vlog** – ruhig, sauber, nicht überladen |
| Abgabe | **morgen** |

---

## 2. Ablauf

### Schritt 1 – Material sichten
1. Alle Clips im Ordner `vlogs` auflisten (Name, Länge, Format quer/hoch).
2. Uns eine Tabelle zeigen: Clip → was zu sehen ist → quer/hoch → Länge.
3. Clips mit Originalton (jemand spricht in die Kamera) markieren.
4. **Warten auf unser OK zur Reihenfolge.**

### Schritt 2 – Rohschnitt (ohne Voice-Over)
Chronologische Reihenfolge, grob nach diesem Gerüst (an echtes Material anpassen):

| # | Abschnitt | Inhalt | Richtwert |
|---|---|---|---|
| 0 | **Intro** | Titelkarte + schnelle Montage der besten 4–5 Shots | 0:10–0:15 |
| 1 | Morgen | Wecker, Aufstehen, Fertigmachen, Frühstück | ~0:35 |
| 2 | Schulweg | Weg zur Schule (gern Zeitraffer) | ~0:15 |
| 3 | Schule | Unterricht/Pause, Freunde | ~0:45 |
| 4 | Nachmittag | Essen, Hausaufgaben | ~0:30 |
| 5 | **Training (Leichtathletik)** | Hinweg, Aufwärmen, Sprint/Sprung/Wurf – Höhepunkt des Videos | ~0:50 |
| 6 | Abend | Abendessen, Entspannen | ~0:30 |
| 7 | Schlafen | Licht aus, „Good night“ | ~0:10 |
| 8 | **Abspann** | Credits | 0:10–0:15 |

Schnittregeln:
- Einzelne Einstellungen meist **2–5 Sek.**, Wackler/Leerlauf am Anfang und Ende jedes Clips wegschneiden.
- Wege und Wartezeiten als **Zeitraffer** (2–4×).
- **Uhrzeit-Einblendung** pro Abschnitt als roter Faden, z. B. `6:45 AM – Wake up`, schlicht, weiße Schrift, unten links, ca. 2 Sek.
- Übergänge: überwiegend **harte Schnitte**, höchstens kurze Überblendungen zwischen Abschnitten. Keine Effekt-Spielereien.
- Beim Training: Bewegungen auf den **Beat** der Musik schneiden, gern 1 Shot in Zeitlupe (wenn das Material 50/60 fps hat).
- Farbe: Clips grob angleichen (Helligkeit/Weißabgleich), damit quer und hoch zusammenpassen.
- Gesamtlänge **≤ 5:00** prüfen.

**Danach: Rohschnitt-Länge und Abschnitts-Zeitmarken an uns melden.**

### Schritt 3 – Voice-Over-Skript schreiben
- Erst **nach** dem Rohschnitt, passend auf die Zeitmarken der Abschnitte.
- **Englisch, Niveau 10. Klasse (ca. B1/B2):** natürlich und locker, kurze Sätze, keine Fremdwörter, die wir nicht benutzen würden. Es soll nach uns klingen, nicht nach KI.
- Aufteilen auf **Sprecher A / Sprecher B** (abwechselnd, ungefähr gleich viel).
- Pro Abschnitt Sprechdauer angeben. Faustregel: **ca. 2,3 Wörter pro Sekunde**, dazu Pausen lassen, nicht jede Sekunde vollreden.
- Format:

```
[1 – Morning | 0:15–0:50 | ~30 s Sprechtext]
A: ...
B: ...
```

- Uns das Skript zum Lesen geben und Änderungswünsche einbauen.

### Schritt 4 – Wir nehmen auf
- Wir nehmen das Voice-Over **selbst** auf (iPhone-Sprachmemo, ruhiger Raum, Handy ca. 20 cm vom Mund).
- Am besten **eine Datei pro Abschnitt**, Name z. B. `vo_01_morning.m4a`, in den Ordner `vlogs/voiceover/`.

### Schritt 5 – Fertigschnitt
1. Voice-Over-Dateien an die Abschnitte legen, Bild bei Bedarf leicht anpassen.
2. **Audio-Mix:** Voice-Over klar im Vordergrund. Musik unter Sprache stark absenken (Ducking), in Pausen etwas lauter. Originalton nur wo sinnvoll (z. B. Wecker, Startschuss).
3. **Musik:** nur **lizenzfrei** (z. B. YouTube Audio Library) oder in Palmier generiert. **Vorher fragen**, falls die Generierung Credits kostet.
4. **Untertitel** (englisch) optional – vorher fragen. Palmier kann transkribieren.
5. **Intro:** Titel z. B. *„A Day in Our Life“* + Untertitel *„School · Track & Field · Everyday Life“* über der Montage.
6. **Abspann (Platzhalter, wir füllen aus):**
   ```
   Filmed & edited by: [Name A] & [Name B]
   Voice-over: [Name A] & [Name B]
   Music: [Titel / Quelle]
   [Schule] · [Fach] · [Lehrkraft] · [Datum]
   Thanks for watching!
   ```
7. Komplett durchschauen lassen, Korrekturen einarbeiten.

### Schritt 6 – Export
- **MP4 (H.264), 1920×1080, 30 fps** (oder Original-fps), AAC-Audio.
- Dateiname: `vlog_day_in_our_life_final.mp4`.
- Länge final prüfen: **≤ 5:00**.
- Zusätzlich das Palmier-Projekt speichern, falls wir später noch etwas ändern müssen.

---

## 3. Hinweise
- **KI-Nutzung:** Wir klären mit der Lehrkraft, ob KI-Hilfe beim Schnitt erlaubt ist. Alle Entscheidungen (Reihenfolge, Musik, Text) treffen wir selbst – Claude schlägt vor.
- **Datenschutz:** Wenn andere Personen erkennbar zu sehen sind (Mitschüler, Lehrkräfte, Trainer), brauchen wir deren Einverständnis – sonst rausschneiden oder unkenntlich machen.
- **Zeitdruck:** Lieber ein sauberer, kürzerer Schnitt (3–4 Min.) als ein langer mit Füllmaterial.
