# Design: minidocker-tutorial

Stand: 2026-12-28 · Status: Entwurf, wartet auf Freigabe

## Ziel und Warum

Verstehen, wie Docker innen funktioniert, indem man jedes Konzept selbst nachbaut —
nativ auf macOS, in Python. Das Ergebnis ist ein **Tutorial**: Schritt für Schritt,
jeder Schritt erlebbar, erklärt und als eigener Pull Request nachvollziehbar.

**Erfolg =** Eine kleine Webseite wird über den eigenen Mini-Docker lokal ausgerollt:

```
minidocker build -t web ./web     → Image "web" (Schichten als .tar)
minidocker run -d -p 8080:8000 web → Container läuft, eigener Webserver darin
Browser http://localhost:8080      → "Hallo Welt"
minidocker stop <id>               → Seite weg
```

## Ziele

- Jedes Docker-Kernkonzept einmal selbst bauen, so weit macOS es zulässt.
- Eigener minimaler Webserver (nur `socket`-Modul) als App im Container.
- Jeder Schritt hat etwas zum Ausprobieren und Spielen.
- Jeder Schritt hat eine Anleitung, die das Konzept erklärt.

## Nicht-Ziele

- Isolation/Einsperren: keine Namespaces, keine Sandbox, kein `chroot`. Ein Container
  läuft einfach in seinem eigenen Ordner.
- Echte cgroups, eigene IP pro Container (gibt es auf macOS nicht).
- Images von Docker Hub (enthalten Linux-Programme, laufen auf macOS nicht).
- Webdesign: `index.html` ist reines "Hallo Welt", kein CSS, kein Markdown.

## Anti-Ziele (wäre ein Fehlschlag, selbst wenn es läuft)

- Code, den ein Lernender nicht mehr nachvollziehen kann.
- Ein Schritt, der mehrere Konzepte auf einmal einführt.
- Ein Schritt ohne etwas Erlebbares.

## Rahmenbedingungen

- macOS (Apple Silicon), Python 3.9+ (System-Python), **nur Standardbibliothek**.
- Öffentliches GitHub-Repo `minidocker-tutorial`.
- Arbeitsbranch `Reza`; pro Schritt ein PR `Reza → main`, nächster Schritt erst nach Merge.

## Repo-Aufbau

```
minidocker-tutorial/
├─ README.md               Übersicht, Reihenfolge, Voraussetzungen
├─ specs/                  dieses Design
├─ schritt-01-mini-web/    index.html + server.py
├─ schritt-02-run/         minidocker run/ps/stop/logs/rm
├─ schritt-03-images/      Image (.tar) + Container (APFS-Klon, cp -c)
├─ schritt-04-build/       Minifile (FROM/COPY/RUN/CMD) + Schichten
├─ schritt-05-limits/      CPU-Zeit, Anzahl Prozesse (resource.setrlimit)
└─ schritt-06-ports/       Port-Mapping 8080 → 8000  (= fertige, lauffähige Version)
```

Jeder Ordner ist der **komplette, allein lauffähige Stand** dieses Schritts und enthält:

- `ANLEITUNG.md` — Was machen wir? · Konzept im Klartext (Was ist es? · Warum gibt es das?
  · Wie funktioniert es? · Wo trifft man es? · Merksatz) · Was ist neu? · Probier's aus
- `pruefung.sh` — prüft den Schritt automatisch, meldet grün/rot

## Die Schritte

| # | Was gebaut wird | Docker-Konzept | Erlebbar |
|---|---|---|---|
| 01 | `index.html` + Webserver auf nacktem Socket | (die App) | Browser :8000 zeigt "Hallo Welt" |
| 02 | `minidocker run/ps/stop/logs/rm`, Prozessgruppe, Log-Datei | Container-Lebenszyklus | Server per `run -d` starten, `ps`, `logs`, `stop` |
| 03 | Image = Ordner als `.tar`; Container = APFS-Klon davon | Image vs. Container | Zwei Container aus einem Image, Änderung in einem bleibt dort |
| 04 | `build` liest `Minifile`, jeder Schritt eine Schicht | Dockerfile + Layer | Minifile ändern, neu bauen, Schichten ansehen |
| 05 | Grenzen per `setrlimit` | cgroups (Ersatz) | Endlosschleife wird nach N Sek. CPU beendet |
| 06 | `-p HOST:CONTAINER` mit kleinem Weiterleiter | Port-Mapping (docker-proxy) | Browser :8080 → Seite aus dem Container |

## Ansätze (betrachtet)

**Umgebung**
- Linux-VM (Lima) mit echten Namespaces/cgroups — verworfen: soll nativ auf dem Mac laufen.
- **Nativ macOS** — gewählt; was es dort nicht gibt, fällt weg.

**Sprache**
- Bash — sichtbare Befehle, aber unübersichtlich bei Verwaltung (ps/stop/logs).
- Go — wie Docker selbst, aber neue Sprache + Installation.
- **Python** — gewählt: lesbar, vorinstalliert.

**Sichtbarkeit des Neuen pro PR**
- Ordner bauen aufeinander auf (keine Kopien) — verworfen: kein Ordner allein lauffähig.
- **Zwei Commits pro PR** — gewählt: Commit 1 kopiert den vorigen Ordner unverändert,
  Commit 2 enthält nur die Änderungen. Zusätzlich "Was ist neu?" in jeder Anleitung.

## Festgelegt von Claude (korrigierbar)

- Anleitungen auf Deutsch.
- Webserver: liest die Anfragezeile, liefert die Datei oder 404 — mehr nicht.
- Daten von minidocker liegen unter `~/.minidocker/` (images, containers).
- Container-IDs: kurze Zufalls-IDs wie bei Docker.

## Offen für die Umsetzung

- Genaues Minifile-Format im Detail (Schritt 04).
- Weiterleiter: Thread pro Verbindung oder `selectors` (Schritt 06) — das Einfachere gewinnt.
