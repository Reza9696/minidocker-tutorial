# Schritt 01 „Mini-Web" Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ordner `schritt-01-mini-web/` mit `index.html` („Hallo Welt") und eigenem Webserver auf nacktem Socket, Anleitung und Prüfskript — läuft in der Lima-VM `minidocker` (Schritt 00); Browser auf dem Mac unter `http://localhost:8000` zeigt die Seite.

**Architecture:** `server.py` trennt eine reine Funktion `antwort_bauen()` (Anfrage-Bytes rein → Antwort-Bytes raus, gut testbar) von der Socket-Schleife `starten()`. Jede Anfragezeile wird auf stdout geschrieben — das nutzt Schritt 02 später für `minidocker logs`.

**Tech Stack:** Python 3.12 Standardbibliothek (`socket`, `pathlib`, `unittest`), Bash, `curl`.

**Spec:** `specs/2026-12-28-minidocker-design.md`

## Global Constraints

- Läuft in der Lima-VM `minidocker` (Ubuntu 24.04), Python 3.12, nur Standardbibliothek, nichts installieren.
- `index.html` ist reines „Hallo Welt", kein CSS.
- Webserver: liest die Anfragezeile, liefert die Datei oder 404 — mehr nicht.
- Kein `http.server`, nur `socket`.
- Jeder Ordner ist allein lauffähig und enthält `ANLEITUNG.md` + `pruefung.sh`.
- Anleitungen auf Deutsch; Konzept-Teil im Aufbau: Was ist es? · Warum gibt es das? · Wie funktioniert es? · Wo trifft man es? · Merksatz.
- Branch `Reza`; Push/PR erst nach ausdrücklichem „Go" von Reza.

## Review Focus

1. Leere Anfrage (Browser öffnet Verbindung, schickt nichts) → Server stürzt nicht ab, antwortet 400.
2. Pfad mit `..` (`GET /../../etc/passwd`) → 404, nie eine Datei außerhalb des Ordners.
3. Port schon belegt → verständliche deutsche Fehlermeldung statt Traceback, Exit-Code 1.
4. Server neu starten direkt nach Strg+C → klappt sofort (`SO_REUSEADDR`), Strg+C beendet ohne Traceback.
5. Umlaute in der Seite → werden richtig angezeigt (`charset=utf-8`).

---

### Task 1: Antwort bauen (das HTTP-Herz)

**Files:**
- Create: `schritt-01-mini-web/server.py`
- Create: `schritt-01-mini-web/index.html`
- Test: `schritt-01-mini-web/test_server.py`

**Interfaces:**
- Produces: `antwort_bauen(anfrage: bytes, wurzel: pathlib.Path) -> bytes` — vollständige HTTP/1.0-Antwort (Statuszeile, `Content-Type`, `Content-Length`, Leerzeile, Inhalt).

- [ ] **Step 1: `index.html` anlegen** — minimales HTML5-Dokument, `<title>Mini-Web</title>`, `<h1>Hallo Welt</h1>`, ein Satz „Ausgeliefert von unserem eigenen Webserver."

- [ ] **Step 2: Failing Tests schreiben** (`unittest`, `wurzel = Path(__file__).parent`)

```python
def test_startseite_liefert_index(self):
    a = antwort_bauen(b"GET / HTTP/1.1\r\nHost: x\r\n\r\n", wurzel)
    self.assertTrue(a.startswith(b"HTTP/1.0 200 OK\r\n"))
    self.assertIn(b"Content-Type: text/html; charset=utf-8", a)
    self.assertIn(b"Hallo Welt", a)

def test_content_length_stimmt(self):
    kopf, inhalt = antwort_bauen(b"GET /index.html HTTP/1.1\r\n\r\n", wurzel).split(b"\r\n\r\n", 1)
    self.assertIn(f"Content-Length: {len(inhalt)}".encode(), kopf)

def test_unbekannte_datei_404(self):
    self.assertTrue(antwort_bauen(b"GET /gibtsnicht.html HTTP/1.1\r\n\r\n", wurzel).startswith(b"HTTP/1.0 404"))

def test_pfad_nach_draussen_404(self):
    self.assertTrue(antwort_bauen(b"GET /../../etc/passwd HTTP/1.1\r\n\r\n", wurzel).startswith(b"HTTP/1.0 404"))

def test_leere_anfrage_400(self):
    self.assertTrue(antwort_bauen(b"", wurzel).startswith(b"HTTP/1.0 400"))
```

- [ ] **Step 3: Test laufen lassen** — `cd schritt-01-mini-web && python3 -m unittest -v` → FAIL (`ImportError`/`NameError`).

- [ ] **Step 4: `antwort_bauen` implementieren** — erste Zeile mit `split()` zerlegen (weniger als 2 Teile → 400); `/` → `index.html`; Ziel mit `(wurzel / pfad.lstrip("/")).resolve()` bilden und prüfen, dass es in `wurzel.resolve()` liegt und eine Datei ist, sonst 404; `.html` → `text/html; charset=utf-8`, sonst `text/plain; charset=utf-8`. Kleine Hilfsfunktion `_antwort(status: str, typ: str, inhalt: bytes) -> bytes` vermeidet Wiederholung. Jede Zeile ein kurzer deutscher Kommentar — das ist Tutorial-Code.

- [ ] **Step 5: Tests laufen lassen** — `python3 -m unittest -v` → 5 × OK.

- [ ] **Step 6: Commit** — `git add schritt-01-mini-web && git commit -m "Schritt 01: HTTP-Antwort bauen + Hallo-Welt-Seite"`

### Task 2: Socket-Schleife — Server zum Anfassen

**Files:**
- Modify: `schritt-01-mini-web/server.py`
- Test: `schritt-01-mini-web/test_server.py`

**Interfaces:**
- Consumes: `antwort_bauen` (Task 1).
- Produces: `starten(port: int = 8000, wurzel: Path = Path(__file__).parent) -> None`; Aufruf `python3 server.py [PORT]`. Schreibt pro Anfrage eine Zeile `GET / -> 200` auf stdout (`flush=True`) — Schritt 02 liest das als Log.

- [ ] **Step 1: Failing Test** — startet `starten` in einem Daemon-Thread auf Port 8765, holt `http://127.0.0.1:8765/` mit `urllib.request.urlopen` (bis zu 20 Versuche à 0,1 s, bis der Server lauscht) und prüft `status == 200` und `b"Hallo Welt"` im Inhalt.

- [ ] **Step 2: Test laufen lassen** → FAIL (`starten` fehlt).

- [ ] **Step 3: `starten` implementieren** — `socket.socket()`, `SO_REUSEADDR`, `bind(("0.0.0.0", port))` (später hinter der Container-IP erreichbar), `listen()`, Schleife: `accept` → `recv(65536)` → `antwort_bauen` → `sendall` → `close`. Startmeldung `Mini-Web läuft auf http://localhost:PORT  (Strg+C beendet)`. `__main__`: Port aus `sys.argv[1]`, `KeyboardInterrupt` → „Server beendet.", `OSError` beim `bind` → `Fehler: Port PORT ist schon belegt.` + `sys.exit(1)`.

- [ ] **Step 4: Tests laufen lassen** → 6 × OK.

- [ ] **Step 5: Von Hand ausprobieren** — `python3 server.py` → Browser `http://localhost:8000` zeigt „Hallo Welt"; Terminal zeigt `GET / -> 200`; zweites Terminal `python3 server.py` → Port-belegt-Meldung; Strg+C → kein Traceback, sofortiger Neustart klappt.

- [ ] **Step 6: Commit** — `git commit -am "Schritt 01: Socket-Server mit Log-Zeilen"`

### Task 3: Prüfskript, Anleitung, README

**Files:**
- Create: `schritt-01-mini-web/pruefung.sh` (ausführbar)
- Create: `schritt-01-mini-web/ANLEITUNG.md`
- Create: `README.md`

**Interfaces:**
- Produces: Muster für alle späteren `pruefung.sh`: jede Prüfung eine Zeile `✅ …` / `❌ …`, am Ende `GRÜN` (Exit 0) oder `ROT` (Exit 1).

- [ ] **Step 1: `pruefung.sh` schreiben** — läuft aus dem eigenen Ordner (`cd "$(dirname "$0")"`); prüft: (1) `python3 -m unittest` grün, (2) Server auf Port 8766 im Hintergrund starten, `curl -s localhost:8766/` enthält „Hallo Welt", (3) `curl -s -o /dev/null -w '%{http_code}' localhost:8766/nix` = `404`; Server per `trap` immer beenden.

- [ ] **Step 2: Ausführen** — `./schritt-01-mini-web/pruefung.sh` → drei ✅, `GRÜN`. Gegenprobe: in `index.html` „Hallo Welt" kurz ändern → ❌, `ROT`; zurücksetzen.

- [ ] **Step 3: `ANLEITUNG.md` schreiben** — Abschnitte: *Was machen wir?* · *Konzept im Klartext* (TCP-Socket und HTTP: „HTTP ist nur Text" — echte Anfrage und Antwort als Textblock zeigen) · *Was ist neu?* (alles — Dateiliste mit je einem Satz) · *Probier's aus* (Browser; `curl -v localhost:8000`; `printf 'GET / HTTP/1.0\r\n\r\n' | nc localhost 8000` — HTTP von Hand tippen; Seite ändern + neu laden; 404 provozieren) · *Prüfen* (`./pruefung.sh`) · *Weiter mit Schritt 02* (ein Satz Vorschau).

- [ ] **Step 4: `README.md` schreiben** — Ein Absatz Ziel, Voraussetzungen (Mac mit Lima, Schritt 00), Tabelle der Schritte 00–09 aus der Spec (noch nicht gebaute mit ⬜), Hinweis „Was neu ist, zeigt im PR der zweite Commit".

- [ ] **Step 5: Commit** — `git add -A && git commit -m "Schritt 01: Prüfskript, Anleitung, README"`

### Task 4: GitHub — nur nach „Go"

- [ ] **Step 1: Reza Plan + Diff zeigen, auf „Go" warten.**
- [ ] **Step 2:** `main` auf den Design-Commit setzen (`git branch main 1f6536d`), öffentliches Repo anlegen mit `gh repo create Reza9696/minidocker-tutorial --public`, dann `git remote add origin https://github.com/Reza9696/minidocker-tutorial.git` und `git push origin main Reza` (main = nur Design, Reza = Plan + Schritt 01 → der PR zeigt genau Schritt 01).
- [ ] **Step 3:** `gh pr create --base main --head Reza --title "Schritt 01: Mini-Web"` mit Body: was neu ist, wie man es ausprobiert, `./schritt-01-mini-web/pruefung.sh` = GRÜN.
- [ ] **Step 4:** PR-URL zeigen; geprüft per `gh pr view --web`-Link öffnen.
