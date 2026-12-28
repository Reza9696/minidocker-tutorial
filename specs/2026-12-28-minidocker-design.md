# Design: minidocker-tutorial

Stand: 2026-12-28 · Status: Entwurf v3 (Linux auf host01), wartet auf Freigabe

## Ziel und Warum

Verstehen, wie Docker innen funktioniert, indem man jedes Konzept selbst nachbaut —
mit den **echten Linux-Bausteinen**, die Docker auch benutzt, in Python. Das Ergebnis ist
ein **Tutorial**: Schritt für Schritt, jeder Schritt erlebbar, erklärt und als eigener
Pull Request nachvollziehbar.

**Erfolg =** Eine kleine Webseite wird über den eigenen Mini-Docker lokal ausgerollt:

```
sudo minidocker build -t web ./web       → Image "web" (OverlayFS-Schichten)
sudo minidocker run -d -p 8080:8000 web  → Container mit eigenem Dateisystem, eigener IP,
                                            RAM-Grenze, eigener Webserver darin
Browser (Mac oder iPhone, über Tailscale): http://host01:8080 → "Hallo Welt"
sudo minidocker stop <id>                → Seite weg
```

## Ziele

- Jedes Docker-Kernkonzept einmal selbst bauen: Lebenszyklus, Image/Dateisystem,
  Namespaces, cgroups, OverlayFS, build, Netzwerk.
- Eigener minimaler Webserver (nur `socket`-Modul) als App im Container.
- Jeder Schritt hat etwas zum Ausprobieren und Spielen.
- Jeder Schritt hat eine Anleitung, die das Konzept erklärt.

## Nicht-Ziele

- Sicherheit auf Produktionsniveau (seccomp, Capabilities, AppArmor, User-Namespaces) —
  in der Anleitung erwähnt, nicht gebaut.
- Kompatibilität mit echtem Docker (CLI-Optionen, Image-Format im Detail).
- Webdesign: `index.html` ist reines "Hallo Welt", kein CSS, kein Markdown.
- Ins Internet stellen (Contabo) — höchstens späterer Bonus, nicht Teil dieses Designs.

## Anti-Ziele (wäre ein Fehlschlag, selbst wenn es läuft)

- Code, den ein Lernender nicht mehr nachvollziehen kann.
- Ein Schritt, der mehrere Konzepte auf einmal einführt.
- Ein Schritt ohne etwas Erlebbares.

## Rahmenbedingungen

- Ausführung auf einem **Ubuntu-Rechner**. Bei Reza: Laptop `host01` (Ubuntu, sonst
  ungenutzt), erreichbar per SSH über Tailscale. Für Leser ohne Linux-Rechner:
  Lima-VM auf dem Mac (Anleitung in Schritt 00).
- Der Code wird auf dem Mac geschrieben, über GitHub verteilt (`git pull` auf `host01`)
  und dort ausprobiert und geprüft.
- Python 3 (Version auf `host01` in Schritt 00 prüfen; `os.unshare` braucht 3.12 —
  sonst den Befehl `unshare` per `subprocess`), **nur Standardbibliothek**. Wo Python einen Systemaufruf
  nicht anbietet (z. B. `mount`), werden die Linux-Befehle (`mount`, `ip`) per
  `subprocess` aufgerufen — die sieht der Lernende auch in der Anleitung.
- minidocker läuft mit `sudo` (Namespaces, cgroups, Netzwerk brauchen root).
- Öffentliches GitHub-Repo `Reza9696/minidocker-tutorial`.
- Arbeitsbranch `Reza`; pro Schritt ein PR `Reza → main`, nächster Schritt erst nach Merge.

## Repo-Aufbau

```
minidocker-tutorial/
├─ README.md                Übersicht, Reihenfolge, Voraussetzungen
├─ specs/ · plans/          Design und Pläne
├─ schritt-00-labor/        Ubuntu-Rechner vorbereiten (oder Lima-VM) + Repo klonen
├─ schritt-01-mini-web/     index.html + server.py
├─ schritt-02-run/          minidocker run/ps/stop/logs/rm
├─ schritt-03-dateisystem/  Alpine-Rootfs als Image, Container per chroot/pivot_root
├─ schritt-04-namespaces/   UTS, PID, Mount
├─ schritt-05-cgroups/      RAM- und CPU-Grenze (cgroup v2)
├─ schritt-06-overlayfs/    Image-Schicht + Container-Schicht
├─ schritt-07-build/        Minifile (FROM/COPY/RUN/CMD) → Schichten
├─ schritt-08-netzwerk/     Net-Namespace, veth + bridge, Port-Mapping  (= fertige Version)
└─ schritt-09-pull/         Bonus: Image von Docker Hub laden
```

Jeder Ordner ist der **komplette, allein lauffähige Stand** dieses Schritts und enthält:

- `ANLEITUNG.md` — Was machen wir? · Konzept im Klartext (Was ist es? · Warum gibt es das?
  · Wie funktioniert es? · Wo trifft man es? · Merksatz) · Was ist neu? · Probier's aus
- `pruefung.sh` — prüft den Schritt automatisch, meldet grün/rot

## Die Schritte

| # | Was gebaut wird | Docker-Konzept | Erlebbar |
|---|---|---|---|
| 00 | Ubuntu-Rechner prüfen (Kernel, cgroup v2, Python), Repo klonen | (Labor) | `ssh host01` → du bist in Linux, Prüfskript zeigt: alles da |
| 01 | `index.html` + Webserver auf nacktem Socket | (die App) | Browser über Tailscale :8000 zeigt "Hallo Welt" |
| 02 | `minidocker run/ps/stop/logs/rm`, Prozessgruppe, Log-Datei | Container-Lebenszyklus | Server per `run -d` starten, `ps`, `logs`, `stop` |
| 03 | Alpine-Minirootfs als Image, Container = eigene Kopie, `chroot` | Image + Dateisystem | `run alpine sh` → `cat /etc/os-release` zeigt Alpine |
| 04 | `unshare` UTS/PID/Mount, eigenes `/proc` | Namespaces | `hostname` und `ps` im Container zeigen nur dessen Welt |
| 05 | cgroup v2: `memory.max`, `cpu.max` | Ressourcen-Grenzen | RAM-Fresser wird bei 100 MB beendet |
| 06 | OverlayFS: Image unten (nur lesen), Container oben | Layer + Copy-on-Write | Zwei Container aus einem Image, Änderungen getrennt |
| 07 | `build` liest `Minifile`, jeder Schritt eine Schicht | Dockerfile | Minifile ändern, neu bauen, Schichten ansehen |
| 08 | Net-Namespace, veth-Paar, Bridge `md0`, Port-Mapping | Container-Netzwerk | Container hat eigene IP; Browser über Tailscale :8080 → Webseite ✅ |
| 09 | Registry-API: Manifest + Schichten laden | `docker pull` | `pull alpine` holt das echte Image |

## Ansätze (betrachtet)

**Umgebung**
- Nativ macOS — erst gewählt, dann verworfen: ohne Namespaces/cgroups/OverlayFS bleiben
  die Kernkonzepte unbaubar.
- Contabo-Server — verworfen für die Entwicklung: root-Arbeit am Netzwerk kann SSH
  aussperren, Seite wäre öffentlich, Leser brauchen eigenen Server.
- Lima-VM auf dem Mac — zweite Wahl, bleibt Weg für Leser ohne Linux-Rechner: kostenlos, Ports werden
  automatisch zum Mac weitergeleitet.
- **Eigener Ubuntu-Laptop `host01` über Tailscale** — gewählt: echtes Linux ohne VM-Schicht,
  sonst ungenutzt (Kaputtmachen ist egal), Webseite über Tailscale von Mac und iPhone erreichbar.

**Sprache**
- Bash — sichtbare Befehle, aber unübersichtlich bei Verwaltung.
- Go — wie Docker selbst, aber neue Sprache + Installation.
- **Python** — gewählt: lesbar; Python 3.12 bietet `os.unshare`.

**Sichtbarkeit des Neuen pro PR**
- Ordner bauen aufeinander auf — verworfen: kein Ordner allein lauffähig.
- **Zwei Commits pro PR** — gewählt: Commit 1 kopiert den vorigen Ordner unverändert,
  Commit 2 enthält nur die Änderungen. Zusätzlich "Was ist neu?" in jeder Anleitung.

## Festgelegt von Claude (korrigierbar)

- Anleitungen auf Deutsch.
- Webserver: liest die Anfragezeile, liefert die Datei oder 404 — mehr nicht; lauscht auf
  `0.0.0.0`, damit er später auch hinter der Container-IP erreichbar ist.
- Daten von minidocker liegen unter `/var/lib/minidocker/` (images, containers) — wie
  Docker unter `/var/lib/docker`.
- Container-IDs: kurze Zufalls-IDs wie bei Docker.
- Bridge-Netz `10.88.0.0/24`, Bridge-Name `md0`.

## Offen für die Umsetzung

- Genaues Minifile-Format (Schritt 07).
- Port-Mapping per `iptables`-DNAT oder kleinem Weiterleiter (Schritt 08) — die Anleitung
  erklärt beide, gebaut wird das Einfachere.
- Python im Alpine-Image: per `apk add python3` beim Aufbau des Images (Schritt 03).
