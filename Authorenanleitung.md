# Anleitung für Autorinnen und Autoren

Mit dieser Anleitung erstellen Sie:

1. ein Lernmodul,
2. einen Kurs aus einem oder mehreren Modulen und
3. eine PDF-Datei.

Sie brauchen dafür keine eigenen Kenntnisse in Python oder Docker. Öffnen Sie alle Befehle in einem Terminal im Projektordner.

## Vorbereitung

Für diese Variante wird **Docker** verwendet. Docker erledigt die Installation und Ausführung der benötigten Programme.

### Windows

1. Installieren Sie [Docker Desktop](https://www.docker.com/products/docker-desktop/) und starten Sie es.
2. Warten Sie, bis Docker Desktop meldet, dass Docker läuft.
3. Öffnen Sie den Projektordner in VS Code.
4. Öffnen Sie in VS Code das Terminal mit **Terminal → Neues Terminal**.

### Linux

1. Installieren Sie Docker Engine und Docker Compose.
2. Starten Sie den Docker-Dienst.
3. Öffnen Sie den Projektordner in VS Code.
4. Öffnen Sie in VS Code das Terminal mit **Terminal → Neues Terminal**.

Falls Docker ohne `sudo` nicht funktioniert, richten Sie Docker nach der Installation für Ihren Benutzer ein oder verwenden Sie zunächst `sudo docker compose ...`.

## Projekt herunterladen oder öffnen

Wenn das Projekt noch nicht auf Ihrem Computer liegt:

```sh
git clone https://github.com/EwanBisschoff/Software_Engineering_Project_ModularMaterials.git
cd Software_Engineering_Project_ModularMaterials
```

Wenn das Projekt bereits heruntergeladen ist, öffnen Sie den Projektordner und wechseln Sie mit dem Terminal in diesen Ordner.

Kontrollieren Sie, ob Sie sich im richtigen Ordner befinden. Dieses Kommando sollte die Datei `docker-compose.yml` anzeigen:

```sh
ls
```

Unter Windows in PowerShell verwenden Sie statt `ls` bei Bedarf:

```powershell
Get-ChildItem
```

Docker kann das Projekt auch selbst installieren und aktualisieren. Beim ersten Start werden die notwendigen Docker-Bilder erzeugt:

```sh
docker compose build
```

Dies kann beim ersten Durchlauf mehrere Minuten dauern.

# Schritt 1: Modul erstellen

Das Modul-Skript stellt Fragen und legt anschließend eine Markdown-Datei in `Modules/` an.

Starten Sie den Generator:

```sh
docker compose run --build --rm module-generator
```

Geben Sie nacheinander ein:

- **Module title:** Der Titel des Moduls
- **Author:** Ihr Name
- **Version [1.0]:** Normalerweise `1.0` eingeben oder Enter drücken
- **Tags:** Stichwörter, durch Kommas getrennt

Das Modul wird anschließend unter anderem Namen in `Modules/` gespeichert. Beispiel:

```text
Module title: Einführung in Python
Author: Maria Muster
Version [1.0]: 1.0
Tags: Python, Programmierung, Grundlagen
```

Daraus entsteht ungefähr:

```text
Modules/einfuehrung-in-python.md
```

## Modulinhalt bearbeiten

1. Öffnen Sie die neue Datei in VS Code.
2. Ersetzen Sie die Platzhaltertexte unter den Überschriften.
3. Verwenden Sie normale Markdown-Überschriften:

```markdown
## Neue Überschrift

Ein Absatz mit Text.

- Ein Listenpunkt
- Ein weiterer Listenpunkt
```

Eine neue Folie können Sie mit einem Trenner beginnen:

```markdown
---

## Neue Folie

Der Inhalt der neuen Folie.
```

Speichern Sie die Datei mit **Strg+S** unter Windows oder **Linux**.

# Schritt 2: Kurs zusammenstellen

Ein Kurs ist eine kleine YAML-Datei im Ordner `Courses/`. Sie enthält nur den Titel und die Liste der Module.

## Neue Kursdatei erstellen

Erstellen Sie in `Courses/` eine Datei zum Beispiel mit dem Namen:

```text
mein-kurs.yaml
```

Unter Windows in PowerShell:

```powershell
New-Item Courses\mein-kurs.yaml
```

Unter Linux:

```sh
nano Courses/mein-kurs.yaml
```

Öffnen Sie die Datei in VS Code oder Ihrem Editor und tragen Sie ein:

```yaml
title: Mein Kurs
modules:
  - id: einfuehrung-in-python
```

Wichtig:

- `title` ist der Name des Kurses.
- `id` entspricht dem Dateinamen des Moduls ohne `.md`.
- Für mehrere Module verwenden Sie mehrere Einträge.
- Die Reihenfolge der Einträge ist die Reihenfolge im Kurs.

Beispiel mit zwei Modulen:

```yaml
title: Mein Kurs
modules:
  - id: einfuehrung-in-python
  - id: fortgeschrittene-python-themen
```

Alternativ können Sie ein Modul außerhalb der festen Liste direkt mit einem Pfad referenzieren:

```yaml
title: Mein Kurs
modules:
  - path: ../Modules/einfuehrung-in-python.md
```

Der Pfad ist relativ zur Kursdatei. Für neue Kurse ist `id` einfacher.

## Kurs überprüfen

Prüfen Sie, ob alle angegebenen Moduldateien existieren:

```sh
docker compose run --build --rm course-composer Courses/mein-kurs.yaml
```

Bei Erfolg zeigt das Programm den Kurstitel und die Module in der richtigen Reihenfolge an.

Bei einer Fehlermeldung prüfen Sie:

- Schreibweise des Dateinamens,
- ob die Datei wirklich in `Modules/` liegt,
- ob die Endung `.md` angegeben wurde.

# Schritt 3: PDF erstellen

Erzeugen Sie aus der Kursdatei eine PDF-Datei:

```sh
docker compose run --build --rm marp Courses/mein-kurs.yaml --renderer local
```

Die fertige PDF-Datei erscheint unter:

```text
output/mein-kurs.pdf
```

Die Kursdatei erzeugt gleichzeitig eine zusammengestellte Markdown-Datei unter:

```text
build/mein-kurs.md
```

Diese Zwischendatei wird normalerweise nicht bearbeitet.

## Beispielkurs sofort testen

Mit dem vorhandenen Beispiel können Sie die Installation testen:

```sh
docker compose run --build --rm marp
```

Die Beispieldatei erscheint unter:

```text
output/shared-assets-and-fhtw-design.pdf
```

# Bilder verwenden

Bilder werden zentral im Ordner `Assets/images/` gespeichert.

Fügen Sie in einem Modul zum Beispiel ein:

```markdown
![Beschreibung](../Assets/images/mein-bild.png)
```

Bei einem Leerzeichen im Dateinamen verwenden Sie:

```markdown
![Beschreibung](<../Assets/images/mein Bild.png>)
```

Unterstützte Formate sind unter anderem PNG, JPEG, GIF, WebP und SVG.

Wenn beim PDF-Build eine Bilddatei fehlt, nennt das Programm den Namen der fehlenden Datei und den Modulnamen.

# Wichtige Dateien und Ordner

- `Modules/` – fertige Lernmodule
- `Courses/` – Kursdateien
- `Assets/images/` – gemeinsame Bilder
- `Theme/your.css` – gemeinsames FHTW-Aussehen
- `Templates/module_template.md` – Vorlage für neue Module
- `build/` – erzeugte kombinierte Markdown-Dateien
- `output/` – erzeugte PDF-Dateien

# Häufige Befehle

## Modul erstellen

```sh
docker compose run --build --rm module-generator
```

## Kurs prüfen

```sh
docker compose run --build --rm course-composer Courses/mein-kurs.yaml
```

## PDF erstellen

```sh
docker compose run --build --rm marp Courses/mein-kurs.yaml --renderer local
```

## Docker-Dateien aktualisieren

```sh
docker compose build
```

# Fehlerbehebung

## Docker meldet „permission denied“ unter Linux

Verwenden Sie zunächst:

```sh
sudo docker compose run --build --rm marp Courses/mein-kurs.yaml --renderer local
```

Dauerhaft sollte Docker für Ihren Benutzer eingerichtet werden. Folgen Sie dafür der Docker-Dokumentation für Linux.

## Modul oder Kurs wird nicht gefunden

Prüfen Sie:

1. Befindet sich das Terminal im Projektordner?
2. Ist der Modulname korrekt geschrieben?
3. Liegt die Kursdatei wirklich in `Courses/`?
4. Liegt das Modul wirklich in `Modules/`?
5. Endet die Kursdatei auf `.yaml`?
6. Endet das Modul auf `.md`?

## Modul soll nicht überschrieben werden

Der Generator erstellt keine Datei, wenn bereits eine Datei mit demselben Titel vorhanden ist. Verwenden Sie einen anderen Modulnamen oder benennen Sie die vorhandene Datei um.

## PDF wird nicht erzeugt

Prüfen Sie zuerst den Kurs:

```sh
docker compose run --build --rm course-composer Courses/mein-kurs.yaml
```

Danach prüfen Sie alle Bilder und führen Sie den PDF-Befehl erneut aus:

```sh
docker compose run --build --rm marp Courses/mein-kurs.yaml --renderer local
```

# Schneller Ablauf

```sh
# 1. Modul erstellen
docker compose run --build --rm module-generator

# 2. Modul in Modules/ bearbeiten

# 3. Kursdatei in Courses/ erstellen und prüfen
docker compose run --build --rm course-composer Courses/mein-kurs.yaml

# 4. PDF erstellen
docker compose run --build --rm marp Courses/mein-kurs.yaml --renderer local

# 5. PDF in output/ öffnen
```
